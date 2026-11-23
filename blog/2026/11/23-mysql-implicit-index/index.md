---
slug: mysql-implicit-index
title: MySQL 外键的隐式索引：一次迁移在生产库上的翻车
authors: Achinoise
tags: [mysql, django, database, backend]
---

# MySQL 外键的隐式索引：一次迁移在生产库上的翻车

同一个 Django 迁移，在测试库上跑了好几遍都没问题，到生产库却报"索引不存在"。查到最后发现，这个索引在两个库里名字一样、列也一样，但来历不同：测试库里的是**显式**建的，生产库里的是 MySQL 建外键时**隐式**生成的。隐式索引有一条不太显眼的规则：它可能被 MySQL 悄悄删掉。

<!--truncate-->

## 事故现场

表结构简化后是这样：`shop_orderitem` 有一个外键 `order_id` 指向 `shop_order`，原来 `order_id` 上有一个单列索引。为了优化查询，写了迁移 0008，做两件事：

1. 加复合索引 `(order_id, line_no)`
2. 删掉 `order_id` 的单列索引。复合索引的第一列就是 `order_id`，可以接替它支撑外键，所以外键保留

```python
class Migration(migrations.Migration):
    dependencies = [('shop', '0007_xxx')]

    operations = [
        migrations.AddIndex(
            model_name='orderitem',
            index=models.Index(fields=['order', 'line_no'], name='orderitem_order_line'),
        ),
        # 复合索引已经覆盖 order_id 外键，只删单列索引，外键保留
        migrations.SeparateDatabaseAndState(
            state_operations=[
                migrations.AlterField(
                    model_name='orderitem',
                    name='order',
                    field=models.ForeignKey(db_index=False, on_delete=models.CASCADE, to='shop.order'),
                ),
            ],
            database_operations=[
                migrations.RunSQL(
                    sql='DROP INDEX `shop_orderitem_order_id_3f2a9c1b_fk_shop_order_id` ON `shop_orderitem`',
                    reverse_sql='CREATE INDEX `shop_orderitem_order_id_3f2a9c1b_fk_shop_order_id` '
                                'ON `shop_orderitem` (`order_id`)',
                ),
            ],
        ),
    ]
```

测试库上正向、反向都跑过，没有问题。到了生产库：

```text
Applying shop.0008_xxx...Traceback (most recent call last):
  ...
pymysql.err.OperationalError: (1091, "Can't DROP 'shop_orderitem_order_id_3f2a9c1b_fk_shop_order_id'; check that column/key exists")
```

更让人困惑的是，去生产库执行 `SHOW CREATE TABLE`，这个名字明明还在：

```sql
CONSTRAINT `shop_orderitem_order_id_3f2a9c1b_fk_shop_order_id` FOREIGN KEY (`order_id`) REFERENCES `shop_order` (`id`)
```

仔细一看，还在的是**外键约束**，不是索引。外键约束和它的索引同名，很容易看混。报错说的是：同名的那个**索引**已经不存在了。

## 先分清两个概念

InnoDB 要求外键列上必须有索引，而且外键列得是这个索引的**最左前缀**（在最前面，顺序一致）。这个索引可以有两种来历：

- **显式索引**：自己建的。可以是 `CREATE INDEX`、`ALTER TABLE ... ADD INDEX`，也可以是写在 `CREATE TABLE` 里的 `KEY ...`
- **隐式索引**：加外键时，如果外键列上还没有能用的索引，InnoDB 会自动建一个。名字取外键约束名（有的话），所以和约束同名

| | 显式索引 | 隐式索引 |
|:--:|:--:|:--:|
| 怎么来的 | 自己建 | 加外键时 InnoDB 自动补 |
| 名字 | 自己起 | 和外键约束同名 |
| 有了别的能支撑外键的索引后 | 保留 | **会被自动删掉** |
| 它是外键唯一能用的索引时，手动删 | 报错 1553 | 报错 1553 |

:::note
MySQL 8.0 还有一个 **不可见索引**（`INVISIBLE`），是让优化器暂时不用某个索引，和本文说的"隐式"无关。
:::

## 关键规则：隐式索引会被悄悄删掉

MySQL 官方文档 [FOREIGN KEY Constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html) 里有这么一句：

> Such an index is created on the referencing table automatically if it does not exist. This index might be **silently dropped** later if you create another index that can be used to enforce the foreign key constraint.

也就是说，外键自动补的索引，在你建了另一个能支撑这个外键的索引之后，会被**静默删除**，没有任何提示。

下面在 MySQL 8.4.9 上复现一下。

### 场景 A：隐式索引

```sql
CREATE TABLE orders (id INT PRIMARY KEY) ENGINE=InnoDB;
CREATE TABLE order_items (
  id INT PRIMARY KEY,
  order_id INT NOT NULL,
  line_no INT NOT NULL
) ENGINE=InnoDB;

-- 加外键前 order_id 上没有索引，InnoDB 会自动补一个
ALTER TABLE order_items
  ADD CONSTRAINT order_items_order_id_fk FOREIGN KEY (order_id) REFERENCES orders (id);
SHOW INDEX FROM order_items;
```

```text
+-------------+------------+-------------------------+--------------+-------------+
| Table       | Non_unique | Key_name                | Seq_in_index | Column_name |
+-------------+------------+-------------------------+--------------+-------------+
| order_items |          0 | PRIMARY                 |            1 | id          |
| order_items |          1 | order_items_order_id_fk |            1 | order_id    |
+-------------+------------+-------------------------+--------------+-------------+
```

自动补的索引和外键约束同名。接着加复合索引：

```sql
CREATE INDEX order_items_order_line ON order_items (order_id, line_no);
SHOW INDEX FROM order_items;
```

```text
+-------------+------------+------------------------+--------------+-------------+
| Table       | Non_unique | Key_name               | Seq_in_index | Column_name |
+-------------+------------+------------------------+--------------+-------------+
| order_items |          0 | PRIMARY                |            1 | id          |
| order_items |          1 | order_items_order_line |            1 | order_id    |
| order_items |          1 | order_items_order_line |            2 | line_no     |
+-------------+------------+------------------------+--------------+-------------+
```

`order_items_order_id_fk` 这个索引没了。这时再去删它，就是生产库上那个报错：

```sql
DROP INDEX order_items_order_id_fk ON order_items;
-- ERROR 1091 (42000): Can't DROP 'order_items_order_id_fk'; check that column/key exists
```

而外键约束还好好地在，现在由复合索引支撑：

```sql
SHOW CREATE TABLE order_items;
--   PRIMARY KEY (`id`),
--   KEY `order_items_order_line` (`order_id`,`line_no`),
--   CONSTRAINT `order_items_order_id_fk` FOREIGN KEY (`order_id`) REFERENCES `orders` (`id`)
```

### 场景 B：显式索引

同样的表，只是先自己建好单列索引，再加外键：

```sql
CREATE INDEX order_items_b_order_id_fk ON order_items_b (order_id);
ALTER TABLE order_items_b
  ADD CONSTRAINT order_items_b_order_id_fk FOREIGN KEY (order_id) REFERENCES orders_b (id);

-- 这时它是外键唯一能用的索引，删不掉
DROP INDEX order_items_b_order_id_fk ON order_items_b;
-- ERROR 1553 (HY000): Cannot drop index 'order_items_b_order_id_fk': needed in a foreign key constraint
```

加上复合索引后再看：

```sql
CREATE INDEX order_items_b_order_line ON order_items_b (order_id, line_no);
SHOW INDEX FROM order_items_b;
```

```text
+---------------+------------+---------------------------+--------------+-------------+
| Table         | Non_unique | Key_name                  | Seq_in_index | Column_name |
+---------------+------------+---------------------------+--------------+-------------+
| order_items_b |          0 | PRIMARY                   |            1 | id          |
| order_items_b |          1 | order_items_b_order_id_fk |            1 | order_id    |
| order_items_b |          1 | order_items_b_order_line  |            1 | order_id    |
| order_items_b |          1 | order_items_b_order_line  |            2 | line_no     |
+---------------+------------+---------------------------+--------------+-------------+
```

单列索引**还在**，需要自己删，`DROP INDEX` 也能成功。这正是测试库上的情况。

## 为什么两个库不一样

### 生产库：Django 不建，InnoDB 来补

在 MySQL 上，Django 建外键时**不会**给外键列单独建索引。Django 3.2 的 `django/db/backends/mysql/schema.py`：

```python
def _field_should_be_indexed(self, model, field):
    create_index = super()._field_should_be_indexed(model, field)
    storage = self.connection.introspection.get_storage_engine(
        self.connection.cursor(), model._meta.db_table
    )
    # No need to create an index for ForeignKey fields except if
    # db_constraint=False because the index from that constraint won't be
    # created.
    if (storage == "InnoDB" and
            create_index and
            field.get_internal_type() == 'ForeignKey' and
            field.db_constraint):
        return False
    return not self._is_limited_data_type(field) and create_index
```

Django 只执行 `ADD CONSTRAINT ... FOREIGN KEY`，索引交给 InnoDB 去补。所以用 `migrate` 一路建出来的生产库，外键列上的单列索引都是**隐式**的。

Django 自己也知道这个"会被悄悄删掉"的行为。同一个文件里的 `_delete_composed_index`，删 `index_together` / `unique_together` 之前会先检查：外键列还有没有别的索引，没有的话先补一个，防止外键没有索引可用。注释里引用的是 [MySQL bug #37910](https://bugs.mysql.com/bug.php?id=37910) 和 Django ticket #24757。

### 测试库：索引是显式建的

测试库要灌入和生产库差不多量的数据，这张表是按旧版本的表结构**手写 DDL** 建出来的，单列索引直接写在了 `CREATE TABLE` 里。这样建的就是显式索引，加复合索引后不会被删，0008 自己去删也能成功。

用 `mysqldump` 导出再导入，也会有同样的效果。导出的 DDL 是这样的：

```sql
CREATE TABLE `order_items_c` (
  `id` int NOT NULL,
  `order_id` int NOT NULL,
  `line_no` int NOT NULL,
  PRIMARY KEY (`id`),
  KEY `order_items_c_order_id_fk` (`order_id`),
  CONSTRAINT `order_items_c_order_id_fk` FOREIGN KEY (`order_id`) REFERENCES `orders_c` (`id`)
) ENGINE=InnoDB;
```

原来的隐式索引被写成了 `KEY ...`，导入后就变成了显式索引。实测导入后再加复合索引，单列索引还在。

还有一个更隐蔽的坑：迁移的 `reverse_sql` 是 `CREATE INDEX`。在测试库上做一次"正向 → 回滚"演练，回滚补回来的索引也是显式的。所以就算测试库一开始和生产库一样，演练过一次之后，两边也不一样了。

### 从外面看不出区别

最麻烦的是，两种索引用常规手段看起来完全一样：

- `SHOW INDEX`、`SHOW CREATE TABLE`：都是普通的 `KEY`
- `information_schema.STATISTICS`、`information_schema.INNODB_INDEXES`：字段也都一样

MySQL 内部的数据字典记录了一个索引是不是自动生成的，但没有通过公开的 `information_schema` 视图暴露出来。所以不能指望事先查出来，只能在写迁移时假设两种情况都会遇到。

## 排查与修复

### 确认现状

先看生产库现在是什么样：

```sql
SHOW INDEX FROM shop_orderitem;
SELECT name FROM django_migrations WHERE app = 'shop' ORDER BY id DESC LIMIT 3;
```

结果是：

- 复合索引 `orderitem_order_line (order_id, line_no)` 已经建好了
- `order_id` 的单列索引已经没了
- 迁移记录最新一条还是 0007

0008 的两个操作是分开执行的。MySQL 不支持在事务里回滚 DDL（Django 的 MySQL 后端 `can_rollback_ddl = False`），第一步 `AddIndex` 成功后就已经生效了；第二步 `DROP INDEX` 失败，迁移记录也就没有写入。但第一步把隐式索引"顺手"删掉了，所以表结构其实已经是 0008 想要的样子，只是迁移记录里少了 0008。

### 补记录，继续迁移

```bash
python manage.py migrate shop 0008 --fake   # 只记录 0008 已执行，不跑 SQL
python manage.py showmigrations shop        # 确认 0008 已打勾
python manage.py migrate                    # 继续后面的迁移
```

`--fake` 之前一定要先确认表结构真的到了 0008 的状态，不然迁移记录和实际结构就对不上了。

:::tip[外键还在，是不是说明 0008 没跑完？]
不是。0008 本来就只删索引、保留外键。外键约束的名字和那个被删掉的索引一样，所以 `SHOW CREATE TABLE` 里还能看到这个名字。在这个项目里，删外键是下一个迁移 0009（`db_constraint=False`）的事。
:::

## 怎么写更稳的迁移

问题出在 `RunSQL` 里写死了一个**可能已经不存在**的索引名。改成"存在才删"，两种情况就都能处理：

```python
FK_INDEX = 'shop_orderitem_order_id_3f2a9c1b_fk_shop_order_id'
TABLE = 'shop_orderitem'


def _index_exists(cursor, table, index):
    cursor.execute(
        "SELECT 1 FROM information_schema.STATISTICS "
        "WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = %s AND INDEX_NAME = %s LIMIT 1",
        [table, index],
    )
    return cursor.fetchone() is not None


def drop_fk_index(apps, schema_editor):
    with schema_editor.connection.cursor() as cursor:
        # 隐式索引在 AddIndex 时已经被 MySQL 删掉了，这里只处理显式索引
        if _index_exists(cursor, TABLE, FK_INDEX):
            schema_editor.execute(f'DROP INDEX `{FK_INDEX}` ON `{TABLE}`')


def restore_fk_index(apps, schema_editor):
    with schema_editor.connection.cursor() as cursor:
        if not _index_exists(cursor, TABLE, FK_INDEX):
            schema_editor.execute(f'CREATE INDEX `{FK_INDEX}` ON `{TABLE}` (`order_id`)')


class Migration(migrations.Migration):
    dependencies = [('shop', '0007_xxx')]

    operations = [
        migrations.AddIndex(
            model_name='orderitem',
            index=models.Index(fields=['order', 'line_no'], name='orderitem_order_line'),
        ),
        migrations.SeparateDatabaseAndState(
            state_operations=[
                migrations.AlterField(
                    model_name='orderitem',
                    name='order',
                    field=models.ForeignKey(db_index=False, on_delete=models.CASCADE, to='shop.order'),
                ),
            ],
            database_operations=[
                migrations.RunPython(drop_fk_index, restore_fk_index),
            ],
        ),
    ]
```

不管单列索引原来是显式还是隐式，跑完后的结果都一样：只剩复合索引在支撑外键。

另外几点：

- **不要在 `RunSQL` 里写死自动生成的名字**：外键名、自动补的索引名都是框架或数据库生成的，不同库可能不一样，甚至可能已经不存在
- **测试库最好用 `migrate` 从头建表**：手写 DDL、`mysqldump` 导入、做过回滚演练，都可能把隐式索引变成显式索引，测试就测不到生产库的情况
- **DDL 迁移要能"从半路继续"**：MySQL 的 DDL 不能回滚，一个迁移里有多个 DDL 时，中途失败会留下一半的状态。每一步最好都能重复执行

## 小结

- InnoDB 外键列必须有索引，没有的话会自动补一个和约束同名的**隐式索引**
- 隐式索引在出现另一个能支撑外键的索引后，会被 MySQL **悄悄删掉**；显式索引不会
- Django 在 InnoDB 上不给外键单独建索引，所以 `migrate` 建出来的库里，外键索引都是隐式的
- 手写 DDL、`mysqldump` 导入、`reverse_sql` 回滚，都会把它变成显式的，测试库和生产库就这样不一样了
- 迁移里删索引，要先查一下"存在才删"
