---
slug: mysql-case-sensitivity
title: MySQL 的两种大小写
authors: Achinoise
tags: [mysql, database, backend]
---

# MySQL 的两种大小写

常听人说"MySQL 不区分大小写"，其实这句话混了两件事：表里的数据比较时分不分大小写，看 collation；库名、表名分不分大小写，看 `lower_case_table_names`。本篇用实例把两者分开讲清楚。

<!--truncate-->

## 缘起

两个常见现象：

- `WHERE name = 'alice'`，把 `Alice`、`ALICE` 也查出来了
- 在 Windows 上跑得好好的 SQL，到了 Linux 上报 `Table 'xxx' doesn't exist`

都是"大小写"问题，背后却是两个毫不相关的设置。

## 一句话区分

**一个管"表里的数据"，一个管"表/库的名字"。**

| | collation | `lower_case_table_names` |
| :-- | :-- | :-- |
| 管什么 | 数据怎么比较 | 库名、表名怎么识别 |
| 例子 | `'A'` 和 `'a'` 是否相等 | `Users` 和 `users` 是否同一张表 |
| 取值 | `_ci` 不区分，`_bin` 区分 | `0` 区分，`1` / `2` 不区分 |
| 不管 | 表名 | 数据 |

## Collation：管数据怎么比

### 名字怎么读

collation 的名字由三段组成，以 `utf8mb4_0900_ai_ci` 为例：

- `utf8mb4`：**字符集**，决定能存哪些字符
- `0900`：**规则**，决定按什么标准比较、排序
- `ai_ci`：**后缀**，决定重音、大小写区不区分

#### 字符集

MySQL 8.4 有 41 个字符集，常见的：

| 字符集 | 每字符最多 | 默认 collation | 说明 |
| :-- | :--: | :-- | :-- |
| `utf8mb4` | 4 字节 | `utf8mb4_0900_ai_ci` | 完整 UTF-8，8.0 起默认 |
| `utf8mb3` | 3 字节 | `utf8mb3_general_ci` | 存不了 emoji，已废弃 |
| `latin1` | 1 字节 | `latin1_swedish_ci` | 西欧字符，5.7 及以前默认 |
| `gbk` | 2 字节 | `gbk_chinese_ci` | 简体中文 |
| `gb18030` | 4 字节 | `gb18030_chinese_ci` | 中文国家标准 |

老库里常见的 `utf8` 其实是 `utf8mb3` 的别名，存 emoji 会报错：

```sql
CREATE TABLE m3 (s VARCHAR(10)) CHARACTER SET utf8mb3;
INSERT INTO m3 VALUES ('寿司🍣');
-- ERROR 1366: Incorrect string value: '\xF0\x9F\x8D\xA3' for column 's'
```

#### 规则

同一个字符集下有多套规则，光 `utf8mb4` 就有 89 个 collation。规则这一段常见的：

| 规则 | 依据 | 末尾空格 |
| :-- | :-- | :-- |
| `general` | MySQL 自己的简化规则 | 忽略 |
| `unicode` | Unicode 排序算法 4.0.0 | 忽略 |
| `unicode_520` | Unicode 排序算法 5.2.0 | 忽略 |
| `0900` | Unicode 排序算法 9.0.0，8.0 起默认 | 不忽略 |
| 语言名 | 按某种语言的习惯，如 `swedish`、`chinese` | — |

规则不同，比较结果就不同：

```sql
SELECT 'a' = 'a '  COLLATE utf8mb4_general_ci;  -- 1，末尾空格被忽略
SELECT 'a' = 'a '  COLLATE utf8mb4_0900_ai_ci;  -- 0
SELECT '🍣' = '🍺' COLLATE utf8mb4_general_ci;  -- 1，emoji 都算相等（unicode 也是）
SELECT '🍣' = '🍺' COLLATE utf8mb4_0900_ai_ci;  -- 0
SELECT 'ß' = 'ss'  COLLATE utf8mb4_general_ci;  -- 0
SELECT 'ß' = 'ss'  COLLATE utf8mb4_0900_ai_ci;  -- 1，德语里 ß 就是 ss
```

新项目用默认的 `0900` 就好；老项目常见 `general`，换规则前要留意上面这些差异。

#### 后缀

| 后缀 | 含义 |
| :--: | :-- |
| `_ci` | case insensitive，不区分大小写 |
| `_cs` | case sensitive，区分大小写 |
| `_bin` | 按二进制比较，什么都区分 |
| `_ai` / `_as` | 不区分 / 区分重音（8.0 新增，和 `_ci` / `_cs` 连用） |

```sql
SELECT 'cafe' = 'café' COLLATE utf8mb4_0900_ai_ci;  -- 1，重音不区分
SELECT 'cafe' = 'café' COLLATE utf8mb4_0900_as_cs;  -- 0
SELECT 'Cafe' = 'cafe' COLLATE utf8mb4_0900_as_cs;  -- 0，大小写也区分
```

默认的 `utf8mb4_0900_ai_ci` 和老版本常见的 `utf8mb4_general_ci` 都是 `_ci`，所以 MySQL 默认查数据不区分大小写。

### `_ci` 和 `_bin` 对比

同一张表，两列存一样的数据，只有 collation 不同：

```sql
CREATE TABLE users (
  name_ci  VARCHAR(20) COLLATE utf8mb4_general_ci,
  name_bin VARCHAR(20) COLLATE utf8mb4_bin
);
INSERT INTO users VALUES ('Alice','Alice'), ('alice','alice'), ('ALICE','ALICE');
```

查询：

```sql
SELECT name_ci  FROM users WHERE name_ci  = 'alice';  -- Alice / alice / ALICE（3 行）
SELECT name_bin FROM users WHERE name_bin = 'alice';  -- alice（1 行）
```

去重：

```sql
SELECT DISTINCT name_ci  FROM users;  -- Alice（1 行）
SELECT DISTINCT name_bin FROM users;  -- Alice / alice / ALICE（3 行）
```

### 唯一索引：`Alice` 和 `alice` 算重复

```sql
CREATE TABLE accounts (
  username VARCHAR(20) COLLATE utf8mb4_general_ci UNIQUE
);
INSERT INTO accounts VALUES ('Alice');
INSERT INTO accounts VALUES ('alice');
-- ERROR 1062: Duplicate entry 'alice' for key 'accounts.username'
```

想让用户名不能"只差大小写"，`_ci` 正合适；如果要求 `Alice` 和 `alice` 是两个不同的值，就得用 `_bin`。

### 真正起作用的是列的 collation

collation 可以在四个层级设置，下一级没指定就继承上一级：

```text
服务器 collation_server → 库 collation_database → 表 → 列
```

比较数据时看的是**列**的 collation。`collation_database` 只是在这个库里新建表时的默认值，改了它，已有的表不会跟着变：

```sql
CREATE DATABASE shop COLLATE utf8mb4_bin;
USE shop;
CREATE TABLE t1 (name VARCHAR(20));

ALTER DATABASE shop COLLATE utf8mb4_general_ci;
CREATE TABLE t2 (name VARCHAR(20));

SELECT TABLE_NAME, COLLATION_NAME FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'shop';
```

```text
TABLE_NAME  COLLATION_NAME
t1          utf8mb4_bin          <- 没跟着变
t2          utf8mb4_general_ci
```

已有的表要改，得单独执行 `ALTER TABLE`。

### 临时区分大小写

不想改表结构，可以在查询里指定 collation：

```sql
SELECT name_ci FROM users WHERE name_ci = 'alice' COLLATE utf8mb4_bin;
-- alice（1 行）
```

:::note
网上常见的 `WHERE BINARY name = 'alice'` 也有效，但 8.0 起会给出警告 `'BINARY expr' is deprecated`，建议改用 `COLLATE`。
:::

## lower_case_table_names：管名字怎么认

### 三个取值

| 值 | 名字怎么存 | 怎么比较 | 默认平台 |
| :--: | :--: | :--: | :--: |
| `0` | 原样 | 区分大小写 | Linux |
| `1` | 转小写 | 不区分 | Windows |
| `2` | 原样 | 转小写后比较，不区分 | macOS |

Linux 默认区分，是因为库对应磁盘上的目录，表对应文件，而 Linux 文件系统区分大小写。`0` 时 `Users` 和 `users` 就是两个文件：

```text
/var/lib/mysql/Shop/
├── Users.ibd
└── users.ibd
```

### 同一段 SQL，两种结果

`lower_case_table_names = 0`（Linux）：

```sql
CREATE DATABASE Shop;
USE Shop;
CREATE TABLE Users (id INT, Name VARCHAR(20));
CREATE TABLE users (id INT);              -- 成功，又建了一张表
SHOW TABLES;                              -- Users、users 两张
SELECT * FROM USERS;                      -- ERROR 1146: Table 'Shop.USERS' doesn't exist
SELECT u.id FROM Users u WHERE U.id = 1;  -- ERROR 1054: Unknown column 'U.id'
```

`lower_case_table_names = 1`（Windows）：

```sql
CREATE DATABASE Shop;                     -- 存成 shop
USE Shop;
CREATE TABLE Users (id INT, Name VARCHAR(20));
CREATE TABLE users (id INT);              -- ERROR 1050: Table 'users' already exists
SHOW TABLES;                              -- 只有 users，存成了小写
SELECT * FROM USERS;                      -- 正常
SELECT u.id FROM Users u WHERE U.id = 1;  -- 正常
```

`0` 时 `Shop` 和 `shop` 也是两个不同的库。

### 它不管的名字

列名、索引名在任何设置下都不区分大小写：

```sql
SELECT NAME, name, nAmE FROM Users;     -- 两边都正常
CREATE INDEX idx_name ON Users (Name);
CREATE INDEX IDX_NAME ON Users (Name);  -- 两边都报 ERROR 1061: Duplicate key name
```

所以它管的只有库名、表名和表别名。

### 装好之后就改不了

MySQL 8.0 起，`lower_case_table_names` 只能在初始化数据目录时设定。拿一个按 `0` 初始化的数据目录，改成 `1` 启动：

```text
[ERROR] [MY-011087] [Server] Different lower_case_table_names settings for server ('1') and data dictionary ('0').
[ERROR] [MY-010020] [Server] Data Dictionary initialization failed.
[ERROR] [MY-010119] [Server] Aborting
```

服务直接起不来。想改只能重新初始化，再把数据导回去，所以装库时就要定好。

## 两者互不干涉

交叉组合一下就能看出来。

**表名不区分，数据区分**（`lower_case_table_names=1`，列用 `utf8mb4_bin`）：

```sql
CREATE TABLE UserInfo (id INT, name VARCHAR(20) COLLATE utf8mb4_bin);
INSERT INTO UserInfo VALUES (1, 'Alice'), (2, 'alice');

SELECT * FROM USERINFO WHERE name = 'alice';
-- 2 | alice（1 行）：表名随便写，数据却分大小写
```

**表名区分，数据不区分**（`lower_case_table_names=0`，用前面的 `users` 表）：

```sql
SELECT name_ci FROM USERS WHERE name_ci = 'ALICE';
-- ERROR 1146: Table 'demo.USERS' doesn't exist

SELECT name_ci FROM users WHERE name_ci = 'ALICE';
-- Alice / alice / ALICE（3 行）：表名必须写对，数据却不分大小写
```

## 常见的坑

### 从 Windows 迁到 Linux，表找不到

Windows 上（`1`）建表写的是 `UserInfo`，实际存成了 `userinfo`，代码里写 `UserInfo` 照样能用。`mysqldump` 导出时，表名已经是小写：

```sql
CREATE TABLE `userinfo` (
INSERT INTO `userinfo` VALUES (1,'Alice'),(2,'alice');
```

导入 Linux（`0`）后，代码一跑：

```sql
SELECT * FROM UserInfo;
-- ERROR 1146: Table 'app.UserInfo' doesn't exist
```

最省事的办法是库名、表名一律用小写加下划线，比如 `user_info`，放在哪个平台都不会出问题。

### 其他两个

- **唯一约束把大小写不同的值当成重复**：见上文 `accounts` 的例子。需要区分大小写的列，建表时直接指定 `utf8mb4_bin`
- **改了库的 collation，以为老表也变了**：`ALTER DATABASE ... COLLATE` 只影响之后新建的表

## 小结

- "MySQL 不区分大小写"要分开看：数据看 collation，名字看 `lower_case_table_names`
- collation 名 = 字符集 + 规则 + 后缀，新项目用默认的 `utf8mb4_0900_ai_ci` 即可
- 数据比较看的是**列**的 collation，`collation_database` 只是建表时的默认值
- `_ci` 下 `=`、`DISTINCT`、唯一索引都不区分大小写；要区分就用 `_bin`，或在查询里加 `COLLATE`
- `lower_case_table_names` 管库名、表名、表别名；列名、索引名在任何设置下都不区分
- 8.0 起 `lower_case_table_names` 装好就不能改，库名表名统一用小写最省心
