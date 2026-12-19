# 22 | SQLite 与本地存储进阶


## 相关文档

- [[13-音视频与NDK-JNI]]
- [[14-跨平台与Flutter]]
- [[15-计算机基础-网络OS算法设计模式]]
- [[16-存储-WebView-安全与工程细节]]
- [[21-音视频与图像进阶]]

---

> 面向 3~5 年经验、大厂 Android 高级岗的深度专题。本文基于「八股文 安卓」资料库 `安卓文章汇总/04-Database/` 下 18 篇 SQLite 系列文章、`08-Framework源码/常用类/SharedPreference剥皮抽筋.md`、`07-源码/GreenDao*.md`、`07-源码/apk瘦身.md` 提炼，补齐 [[16-存储-WebView-安全与工程细节]] 未覆盖的 SQLite **实操体系**（索引 / 视图 / 触发器 / 事务 / 连接 / 优化）与 **SharedPreferences 源码级分析**。
>
> 文中 `[补充]` 标记 = 源文档未覆盖、但工程上确定正确的结论；`[源]` 标记 = 直接出自源文档的可验证结论。
> 源文档中的配图（`index_files/*.png`，共 20 张）承载的都是 sqlite3 命令行截图，其结论已全部用文字在正文中复述，见每节末尾的「原图结论」说明。

---

## 一、SQLite 内核与 Android 分层架构

### 1.1 SQLite 的本质：嵌入式引擎，不是 C/S 服务

SQLite 是遵守 ACID 的关系型数据库系统，由 **C 语言实现**，使用**动态、弱类型**的 SQL 语法。它与 MySQL / PostgreSQL 最大的区别在于：[源] SQLite **不是一个独立进程**，引擎直接链接进用户程序，数据库就是一个普通的磁盘文件。

- 零配置：无须安装、无须起服务、无须账号密码
- 一个完整的数据库就是一个磁盘文件，可跨字节序机器共享
- 官方标称支持最大 2TB，核心代码约 3 万行 C、250KB
- Android 与 iOS 的内置数据库都是 SQLite

[源] SQLite 程序的八大模块构成三个子系统，具体分层见 1.2。同时 SQLite 也有明确的**能力边界**：

| 能力 | SQLite 的实际情况 |
| --- | --- |
| 触发器 | 仅部分支持 |
| `ALTER TABLE` | 受限：只能重命名表、添加列（后来版本加 `RENAME COLUMN` / `ADD COLUMN`），**不能删列、改列类型、加约束** |
| 类型检查 | **不做**，字符串可以塞进 INTEGER 列 |
| 右外连接 / 全外连接 | [源] SQLite 支持除 RIGHT JOIN / FULL JOIN 之外的所有关系操作 |
| 写并发 | 同一时刻只允许一个写者（文件锁） |

### 1.2 SQLite 内核模块化架构（ASCII 分层图）

```
   +==================================================================+
   |                      SQL 文本  "select * from t where a=1"          |
   +==================================================================+
                                  |
                                  v
   +------------------------------------------------------------------+
   |  子系统 A：前端解析器（Frontend）                                    |
   |                                                                   |
   |   +--------------+     +-------------+     +-----------------+    |
   |   | Tokenizer    |---->|   Parser    |---->|  Code Generator |    |
   |   | 词法分析     |     |  语法分析   |     | 代码生成器       |    |
   |   | "select" 拆词|     | 建 AST/语法树|    | 产出 VDBE 字节码 |    |
   |   +--------------+     +-------------+     +-----------------+    |
   +------------------------------------------------------------------+
                                  |  VDBE 操作码（Opcodes）
                                  v
   +------------------------------------------------------------------+
   |  子系统 B：后端引擎（Backend）                                      |
   |                                                                   |
   |  +--------------------+   +----------------+   +--------------+   |
   |  |  VDBE 虚拟机        |-->|  B / B+ 树     |-->|  Pager       |   |
   |  | 执行字节码、栈机    |   | 表 + 索引存储  |   | 页面缓存/事务|   |
   |  +--------------------+   +----------------+   | 回滚日志/WAL |   |
   |                                                +--------------+   |
   +------------------------------------------------------------------+
                                  |
                                  v
   +------------------------------------------------------------------+
   |  子系统 C：OS Interface（unixVFS / winVFS）                        |
   |  fcntl 文件锁、mmap、read/write/fsync、临时文件                    |
   +------------------------------------------------------------------+
                                  |
                                  v
                         磁盘上的 xxx.db / xxx.db-wal / xxx.db-shm
```

**关键点**：SQLite 把「SQL 语义」和「磁盘布局」彻底解耦。前端负责"说什么"，VDBE 负责"怎么做"，B-Tree 负责"放哪"，Pager 负责"怎么保证不损坏"。面试时能把这个四层讲清楚，就超过了 80% 的候选人对 SQLite 的理解深度。

### 1.3 Android 侧调用链：App → Framework → libsqlite

```
  Kotlin/Java 业务代码
        |
        |  db.insert() / db.rawQuery() / db.execSQL()
        v
  android.database.sqlite.SQLiteDatabase      <-- Framework Java 封装层
        |  (内部持有一个 long mConnectionPtr，指向 native 层对象)
        v
  android.database.sqlite.SQLiteOpenHelper    <-- 建库/建表/升级的抽象基类
        |
        v
  libsqlite.so (Android 系统的系统库，C 实现)
        |
        v
  POSIX 文件锁 / mmap / fsync
```

Framework 层提供的核心类：[源] `SQLiteOpenHelper`、`SQLiteDatabase`、`Cursor`、`ContentObserver`、`SQLiteStatement`。

> **面试加分点**：`SQLiteDatabase` 内部所有 SQL（包括 `insert()` / `delete()` / `update()` / `query()` 封装 API）最终都会落到 `SQLiteStatement` 上执行。[源]「通过源码可以发现，SQLite 执行的 SQL 语句最后都是创建为 SQLiteStatement 对象去执行」——所以 `SQLiteStatement` 是 SQLite 性能栈的最底层，也是预编译优化的落点。

### 1.4 Android 数据库 CRUD API 全景表

| API | 底层 SQL | 返回值 | 冲突策略默认值 |
| --- | --- | --- | --- |
| `insert(table, nullColumnHack, values)` | `INSERT INTO` | rowid，出错 -1 | `CONFLICT_NONE` |
| `insertOrThrow(...)` | `INSERT INTO` | rowid，出错抛 `SQLException` | `CONFLICT_REPLACE` |
| `insertWithOnConflict(..., algorithm)` | `INSERT OR xxx` | rowid | 由入参指定（共 6 种） |
| `replace(...)` | `INSERT OR REPLACE INTO` | rowid | `CONFLICT_REPLACE` |
| `replaceOrThrow(...)` | `INSERT OR REPLACE INTO` | rowid | `CONFLICT_REPLACE` |
| `update(table, values, where, args)` | `UPDATE` | 影响行数 | `CONFLICT_NONE` |
| `updateWithOnConflict(..., algorithm)` | `UPDATE OR xxx` | 影响行数 | 入参指定 |
| `delete(table, where, args)` | `DELETE FROM` | 影响行数 | — |
| `execSQL(sql)` | 任意 DDL/DML | void | — |
| `query(...)` / `rawQuery(...)` | `SELECT` | `Cursor` | — |

[源] `nullColumnHack` 的作用：SQL 不允许「在没命名至少一个列名的情况下插入完全的空行」。当 `ContentValues` 为空时，框架需要一个列名把 NULL 显式插进去，这个列名就是 `nullColumnHack`。

### 1.5 打开数据库的三种方式

[源] `SQLtie11` 明确列出三种创建/打开数据库的方式：

| 方式 | 调用 | 特点 |
| --- | --- | --- |
| ① 继承 `SQLiteOpenHelper` | `super(context, DB_NAME, null, VERSION)` | 最常用，能在 `onCreate` / `onUpgrade` 里做建表与升级，且自带单例连接缓存 |
| ② `Context.openOrCreateDatabase` | `context.openOrCreateDatabase(name, MODE_PRIVATE, null)` | 直接拿到 `SQLiteDatabase`，**不走 OpenHelper 生命周期**，无法处理版本升级 |
| ③ `SQLiteDatabase.openOrCreateDatabase` | `SQLiteDatabase.openOrCreateDatabase(file, null)` | 可指定任意路径（含外部存储），权限与升级同样要自己管 |

```kotlin
// 方式②：指定操作模式
fun openOrCreateDatabase(context: Context, database: String) {
    val db = context.openOrCreateDatabase(database, MODE_PRIVATE, null)
    showDataBase(db)
}

// 方式③：指定文件路径（外部存储）
fun sQLiteDatabase(fileName: String) {
    val dataBaseFile = File(Environment.getExternalStorageDirectory(), "/sqlite$fileName")
    if (!dataBaseFile.parentFile.exists()) dataBaseFile.mkdirs()
    val db = SQLiteDatabase.openOrCreateDatabase(dataBaseFile, null)
    showDataBase(db)
}

// 查看当前连接绑定的 db 文件路径
fun showDataBase(db: SQLiteDatabase) {
    val ll = db.attachedDbs
    for (i in ll.indices) {
        val p = ll[i]
        Log.d(ORIGIN_TAG, p.first + "=" + p.second)
    }
}
```

> **工程结论**：方式②③ 会直接绕过 `SQLiteOpenHelper` 的版本管理。只要你的库有版本概念，**必须走方式①**，否则升级逻辑（迁移、数据保命）全部要手写，且极易漏掉。放在外部存储的 db 还存在被其他 App 读写、被用户备份/清理工具误删的风险，现在应优先用 `Context.getDatabasePath()` 拿内部路径。

### 1.6 `getReadableDatabase` vs `getWritableDatabase`：同源码不同参数

[源] 两个方法最终都调同一个私有方法 `getDatabaseLocked(boolean writable)`，只是传参不同。其完整调用链可以用一张图说清：

```
  getReadableDatabase() / getWritableDatabase()
                |
                v
  getDatabaseLocked(writable)
        |
        +-- 1. mDatabase 缓存命中且 isOpen？
        |       |-- 未 open --> mDatabase = null（用户自己 close 过）
        |       `-- 已 open 且 (!writable || !isReadOnly) --> 直接复用返回
        |
        +-- 2. mIsInitializing == true？--> throw IllegalStateException("getDatabase called recursively")
        |
        +-- 3. 需要升级为可读写，但现有 db 是只读 --> db.reopenReadWrite()
        |        mName == null（内存库）--> SQLiteDatabase.createInMemory(...)
        |        否则 --> SQLiteDatabase.openDatabase(getDatabasePath(mName), params)
        |                  并 setFilePermissionsForDb(path)      // 权限 660
        |                  打开失败且 writable=false --> 降级 OPEN_READONLY 再开一次
        |
        +-- 4. 模板方法 onConfigure(db)                        // 开 WAL / 开外键
        |
        +-- 5. version = db.getVersion()
        |       version != mNewVersion ?
        |          |-- db.isReadOnly() && 需要升级 --> throw SQLiteException("Can't upgrade read-only database")
        |          |-- version > 0 && version < mMinimumSupportedVersion
        |          |       --> onBeforeDelete(db) -> db.close() -> deleteDatabase -> 递归 getDatabaseLocked()
        |          |-- version == 0        --> onCreate(db)
        |          |-- version > mNewVersion --> onDowngrade(db, version, mNewVersion)
        |          `-- 否则                --> onUpgrade(db, version, mNewVersion)
        |          然后 db.setVersion(mNewVersion); db.setTransactionSuccessful()
        |          全部包在 db.beginTransaction() / endTransaction() 里（自动事务！）
        |
        +-- 6. 模板方法 onOpen(db)
        |
        `-- 7. mDatabase = db;  finally { mIsInitializing = false; 若 db != mDatabase 则 close }

  六个生命周期回调（源文档原文归纳）：
    onConfigure     配置连接时使用，用于开启 WAL 或外键支持
    onBeforeDelete  删除数据库之前调用（版本低于最低支持版本时）
    onCreate       第一次创建数据库时调用，建表 + 初始数据
    onUpgrade       需要升级时调用，删表 / 加表 / 迁移
    onDowngrade     需要降级时调用（默认抛异常，必须显式重写）
    onOpen          数据库已打开时调用（此时做迁移判断太晚，只能改 PRAGMA）
```

| 维度 | `getReadableDatabase()` | `getWritableDatabase()` |
| --- | --- | --- |
| 语义 | 获取只读连接 | 获取读写连接 |
| 实现 | `getDatabaseLocked(false)` | `getDatabaseLocked(true)` |
| 磁盘满等异常 | 失败后**自动降级**为只读打开 | 直接抛 `SQLiteException` |
| 返回同一实例？ | 磁盘满等情况下返回**只读实例** | 通常返回与 readable 同一实例（除非是只读实例） |
| 修复后 | 之后调 `getWritableDatabase()` 会 `reopenReadWrite()` 升级 | — |
| 是否要放子线程 | 升级可能很久，建议子线程 | **必须子线程**（源文档明确：数据库更新可能需要很长时间，不应在主线程调用） |

[源] 的行为差异摘要：`getWritableDatabase` 第一次调用会打开数据库并触发 `onCreate` / `onUpgrade` / `onOpen`；成功后实例被缓存；`close()` 后要用要重新打开；权限不足或磁盘满会导致调用失败抛 `SQLiteException`，问题解除后重试可能成功。`getReadableDatabase` 在磁盘满等问题下会返回一个**只读实例**，问题修复后再调 `getWritableDatabase` 会关闭只读对象并升级成可读写对象。

---

## 二、建表、类型、约束与迁移

### 2.1 五个存储类（Storage Class）与弱类型

[源] SQLite 有 5 个原始数据类型，称为**存储类**（表明值在磁盘上如何存储）：

| 存储类 | 说明 | 备注 |
| --- | --- | --- |
| NULL | 没有值，完全支持 | 类值最低 |
| INTEGER | 全数字（含正负），1/2/3/4/6/8 字节 | 加载进内存统一转 8 字节有符号整型 |
| REAL | 十进制实数，8 字节浮点 | |
| TEXT | 字符数据，UTF-8 / UTF-16BE / UTF-8LE，无大小限制 | 类值高于 INTEGER/REAL |
| BLOB | 任意二进制，无大小限制 | 类值最高，比较用 `memcmp` |

**类型由值决定而非列决定**——这是 SQLite 与 MySQL 最本质的差异，也是「弱类型」的来源。

```sql
-- [源] SQLite 通过值的表示法判断类型
select typeof(3.14)   ; -- real
select typeof('3.14') ; -- text
select typeof(314)    ; -- integer
select typeof(x'3142'); -- blob
select typeof(NULL)   ; -- null
```

[源] 一张无类型声明的表，插入什么就是什么：

```sql
CREATE TABLE foo(x, y, z);
INSERT INTO foo VALUES('1','1','1');   -- TEXT、TEXT、TEXT
INSERT INTO foo VALUES(1, 1.0, x'10'); -- INTEGER、REAL、BLOB
```

而声明了类型的列，只是获得了"类型亲和性"（推荐类型），并非强制：

```sql
-- [源] 声明类型 ≠ 强制类型
CREATETABLE foo(x integer, y text, z real);
INSERT INTO foo VALUES('1','1','1');
-- 存进去的依然是 TEXT、TEXT、TEXT（因为没法无损转）
```

**没有布尔类型**：用 INTEGER 存，0 = false，1 = true。
**没有日期类型**：用 TEXT / REAL / INTEGER 三者之一存，用内置日期函数互转。

- TEXT：ISO8601 字符串 `"YYYY-MM-DD HH:MM:SS.SSS"`
- REAL：格林威治时间 4174 B.C. 11 月 24 日中午以来的天数
- INTEGER：1970-01-01 00:00:00 UTC 以来的**秒数**

### 2.2 类型亲和性（Type Affinity）四种规则

[源] 列的亲和性由声明类型按下述**优先级顺序**推导：

| 顺序 | 规则 | 得到的亲和性 |
| --- | --- | --- |
| 1 | 声明类型包含 `"INT"` 子串 | INTEGER |
| 2 | 声明类型包含 `"CHAR"` / `"CLOB"` / `"TEXT"` 任一子串 | TEXT |
| 3 | 声明类型包含 `"BLOB"` 或**没有声明类型** | NONE |
| 4 | 其他情况 | NUMERIC |

[源] 声明类型到亲和性的映射表：

| 声明的类型 | 亲和性 |
| --- | --- |
| INT / INTEGER / TINYINT / SMALLINT / MEDIUMINT / BIGINT / UNSIGNED BIG INT / INT2 / INT8 | INTEGER |
| CHARACTER(20) / VARCHAR(255) / VARYING CHARACTER(255) / NCHAR(55) / NATIVE CHARACTER(70) / NVARCHAR(100) / TEXT / CLOB | TEXT |
| BLOB / 未声明类型 | NONE |
| REAL / DOUBLE / DOUBLE PRECISION / FLOAT | REAL |
| NUMERIC / DECIMAL(10,5) / BOOLEAN / DATE / DATETIME | NUMERIC |

[源] 两个必须记住的"坑"：

1. 声明类型 `FLOATING POINT` 会被赋予 **INTEGER** 亲和性，而不是 REAL——因为字符串里有 `"INT"` 命中规则 1，规则优先级是自上而下短路的。
2. SQLite 只是**在声明类型字符串里找它认识的子串**：`"XINT"` 会被当成 INTEGER 亲和性。所以不需要写标准的声明类型，只要子串对得上即可。

[源] 由亲和性驱动的转换行为：

- **NUMERIC 亲和性**：优先把 TEXT 转成 INTEGER/REAL，仅当"无损"才转。TEXT 与 REAL 互转时保留前 15 位有效数字即认为无损可反转。有损则继续以 TEXT 存储。NULL 与 BLOB 不做转换。
- 字符串 `'3.0e+5'` 放进 NUMERIC 亲和性的列 → 存成整数 `300000`，而不是浮点 `300000.0`。
- **INTEGER 与 NUMERIC 亲和性行为基本一致**，差别只在转换描述；**REAL 亲和性**会把整数转成浮点形式。
- **NONE 亲和性**：不优先选择任何存储类，也不强制转换。

> **面试点**：正因为这种转换规则，`create table t(score real)` 里你可能读出 `85.0` 也可能读出 `85`（取决于绑定方式），而 `String.format` 出来的差异会传到 UI 上。更稳妥的做法是：金额/分数这类列明确用 INTEGER（分作单位）或固定 µs 单位整数存储，避免浮点比较。

### 2.3 约束体系总览

[源] 常用约束表：

| 约束 | 作用 |
| --- | --- |
| NOT NULL | 非空 |
| UNIQUE | 唯一（**可以为 NULL**，且 NULL 之间不算重复） |
| PRIMARY KEY | 主键 |
| FOREIGN KEY | 外键 |
| CHECK | 条件检查 |
| DEFAULT | 字段默认值 |

[源] `SQLite 3.6.19` 之前不支持外键；Android 2.2 起使用 3.6.22，因此 **Android 2.2 及其以后都支持外键**。但为了兼容性，**Android 默认没有开启外键**，需要在 `onOpen` 里手动打开：

```java
public static final String OPEN_FOREIGN_KEY = "PRAGMA foreign_keys=ON;";

@Override
public void onOpen(SQLiteDatabase db) {
    super.onOpen(db);
    db.execSQL(SqlHolder.OPEN_FOREIGN_KEY);
}
```

[源] 一个完整的建表示例（School.db）：

```sql
create table classes(
   id INTEGER PRIMARY KEY AUTOINCREMENT,
   major TEXT  NOT NULL,
   year INTEGER NOT NULL
);

create table students(
   id INTEGER PRIMARY KEY AUTOINCREMENT,
   name varchar(20) CHECK(length(name) > 3),
   tel_no varchar(11) NOT NULL UNIQUE,
   cls_id INTEGER NOT NULL,
   FOREIGN KEY(cls_id) REFERENCES classes(id)
);

-- 多字段联合唯一：把 unique 写在最后
create table students(
   id INTEGER PRIMARY KEY AUTOINCREMENT,
   name varchar(20) CHECK(length(name) > 3),
   tel_no varchar(11) NOT NULL,
   cls_id INTEGER NOT NULL,
   unique(name, tel_no),
   FOREIGN KEY(cls_id) REFERENCES classes(id)
);
```

注意 `CHECK(length(name) > 3)` 这类约束是**表级**验证，写错会在 insert 时报 `CHECK constraint failed`。

### 2.4 外键级联行为与事件时序

[源] 外键语法：

```sql
FOREIGN KEY (子表中的列) REFERENCES 父表(父表中的字段)
[ON {DELETE|UPDATE} action
 [NOT] DEFERRABLE INITALLY {DEFERRED|IMMEDIATE}]
```

子表可配置的五种行为：

| 行为 | 语义 |
| --- | --- |
| NO ACTION | 父键被改或删时无特别行为，**默认行为** |
| RESTRICT | 存在一个或多个子键对应父键时，禁止删除/修改父键；字段更新时立即生效 |
| SET NULL | 父键被删/改时，子表对应字段置 NULL |
| SET DEFAULT | 父键被删/改时，子表对应字段置默认值 |
| CASCADE | 父键上的删除/更新传播到子键：`ON DELETE CASCADE` 删父则删子；`ON UPDATE CASCADE` 子表关联字段一并更新 |

[源] 父表行被删除 / 父键值被修改时的**事件逻辑顺序**：

```
 1. 执行 BEFORE 触发器程序
 2. 检查本地（非外键）约束
 3. 在父表中更新或删除行
 4. 执行要求的外键行为
 5. 执行 AFTER 触发器程序
```

[源] `ON UPDATE` 与 SQL 触发器的一个重要区别：`ON UPDATE` 行为**只有父键值被修改且修改后的值与原来不一样时**才执行。如果 `UPDATE SET` 改的值跟原值相同，`ON UPDATE` 行为不触发。

级联建表示例：

```sql
create table student (
  id integer primary key autoincrement,
  cls_id integer not null,
  foreign key(cls_id) references classes(id)
  on delete cascade
  on update cascade
);
```

[源] 外键的典型报错（`delete from classes where id = 1` 直接失败）：

```
sqlite> delete FROM classes WHERE id = 1;
Error: foreign key constraint failed
```

> **原图结论**：`index_files/76db7aa8...png` 截图显示，在 students 表（有外键但**未开启** `PRAGMA foreign_keys`）的测试里删除 classes 数据仍然失败报 `foreign key constraint failed`；而 `index_files/2cca6529...png` 显示 stu 表（定义了 `on delete cascade`）删除 classes 中 id=6 后，`stu` 表中 cls_id=6 的行随之消失——这就是级联生效的直观证据。

### 2.5 `ALTER TABLE` 的天花板与"迂回方案"

[源] SQLite 的 `ALTER TABLE` 只实现了标准 SQL 的一个**有限子集**：

```sql
alter table tableName { rename to newName | add column 新的字段 }
```

**不能**做：删一列、改列类型、加/删约束。要把 `students` 表的 `age` 字段删掉，[源] 给出的四步迂回是：

```sql
-- 1. 建临时表（比原表少一列）
create table stu_temp(
   id integer primary key autoincrement,
   name varchar(20) check(length(name) > 3),
   tel_no varchar(11) not null,
   cls_id integer not null
);
-- 2. 只备份需要的列
insert into stu_temp select id, name, tel_no, cls_id from students;
-- 3. 销毁原表
drop table students;
-- 4. 临时表改名
alter table stu_temp rename to students;
```

> ⚠️ **这个方案有两个致命细节**：
> 1. `drop table` 不会自动重建索引、触发器、视图——必须**先手工 `select` 出 `sqlite_master` 里的建表/建索引/触发器 SQL，drop 完再全部重建**，否则升级后功能静默失效。
> 2. 整个迁移要在 `SQLiteOpenHelper` 的 `onUpgrade` 里包一个事务执行，且**必须处理中途崩溃导致表被 drop 但新表未建**的情况——建议顺序改为：`建新表 → 拷数据 → 删旧表 → 改名`（先建后删，任何一步崩了旧表还在），不要"先删后建"。

### 2.6 `onCreate` / `onUpgrade` 的七大陷阱

[源] `SQLtie10` 给出的典型 `DBHelper` 骨架（`switch (oldVersion)` 的写法本身就是第一个坑）：

```java
public class DBHelper extends SQLiteOpenHelper {
    private static final String DB_NAME = "study.db";
    private static final int DB_VERSION = 1;

    public DBHelper(Context context) { super(context, DB_NAME, null, DB_VERSION); }

    @Override
    public void onOpen(SQLiteDatabase db) {
        super.onOpen(db);
        db.execSQL(SqlHolder.OPEN_FOREIGN_KEY);   // 开启外键
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL(SqlHolder.CREATE_CLASSES);
        db.execSQL(SqlHolder.CREATE_STUDENTS);
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        switch (oldVersion) {
            case 1: { /* v1 -> v2 */ break; }
            case 2: { /* v2 -> v3 */ break; }
        }
    }
}
```

| # | 陷阱 | 正确做法 |
| --- | --- | --- |
| 1 | `switch (newVersion)` 只能处理"相邻版本"，用户跳过版本直接装最新版时会漏掉中间所有迁移 | **必须 `switch (oldVersion)`，且 case 之间不要 `break`**，让数据从 v1 一路链式升到 vN |
| 2 | `onUpgrade` 里自己再开事务 / 自己 `setVersion` | 框架已经包了 `beginTransaction` + `setVersion` + `setTransactionSuccessful`，**不要重复** |
| 3 | 用 `create table xxx as select` 迁移后原约束全丢 | 该语法只保留列名与类型（见 2.7），仅适合"纯加列"的备份场景 |
| 4 | 在 `onUpgrade` 里做耗时 IO（网络、加密 zip 解压） | 会长时间持锁，`getWritableDatabase()` 必须在子线程 |
| 5 | 降级直接崩 | 重写 `onDowngrade(db, old, new)`，或至少 `Log.e` + 提示用户卸载重装 |
| 6 | `onOpen` 里建表 | `onOpen` 在版本判断**之后**才调，此时建表无效也不该在这里做 |
| 7 | 忘记 `PRAGMA foreign_keys=ON` | 外键形同虚设，写业务前先 `onConfigure` 里开 |

[源] 「打开数据库时调用，在更新数据库之前，实现应检查 `SQLiteDatabase` 是否是只读的」。

### 2.7 `CREATE TABLE AS SELECT`：方便但有陷阱

[源] `create table stu as select * from students` 可以一行把 students 的数据复制进新表，但它：

- 只保留列名与**粗略的数据类型**（int / text），**不复制任何约束**：`PRIMARY KEY`、`UNIQUE`、`CHECK`、`FOREIGN KEY` 全部丢失
- 不会创建任何索引

[源] 实际建出来的 stu 等价于：

```sql
create table stu(
   id int,
   name text,
   tel_no text,
   cls_id int
);
```

**唯一推荐的用法就是表升级**（源文档原话）：先用它备份原表数据 → 删原表 → 建带新字段的原表 → 把备份数据插回 → 删备份表。但这个流程有 2.5 节列出的副作用，**现在更推荐用 `ALTER TABLE ADD COLUMN` + 显式迁移 SQL**，或者干脆用 Room 的 `Migration`。

### 2.8 adb 实操：真机/模拟器上直接看库

```bash
# 进入目标设备 shell
adb shell

# 定位到应用数据库目录（以包名 com.ztiany.database 为例）
cd /data/data/com.ztiany.database/database

# 直接进 sqlite3（部分设备未预装，用 adb exec out / 或 run-as）
sqlite3 study.db

# 优化输出格式（sqlite3 的"."命令）
sqlite> .header on          # 显示表头
sqlite> .mode column        # 列对齐
sqlite> .timer on           # 显示 CPU 时间
sqlite> .tables             # 列出所有表
sqlite> .schema             # 打印建表语句
sqlite> .schema students    # 只看某张表
sqlite> .show               # 显示当前各项设置
sqlite> .help               # 帮助

# 导出整库为 SQL 文本
sqlite3 testDB.db .dump > testDB.sql
```

> **原图结论**：源文档 20 张 `index_files/*.png` 全是 sqlite3 终端截图，其中承载知识点的结论如下（均已文字化，删图不丢知识）：
> - `475de927`：students 原始 12 行数据，id 8~19，cls_id 分布为 1/8/2/3/1/1/2/2/2/3/3/8
> - `6a91567f`：`SELECT COUNT(*),cls_id FROM students GROUP BY cls_id` → cls_id=1→3 条、2→4 条、3→3 条、8→2 条
> - `3543fbeb`：加 `HAVING cls_id>2` 后只剩 3→3 条、8→2 条
> - `6a56889d`：`ORDER BY cls_id DESC` 结果按 8,8,3,3,3,2,2,2,2,1,1,1 排列
> - `b7f38fa6`：`DISTINCT cls_id` → 1、8、2、3（**注意输出顺序不是 1,2,3,8**，说明 DISTINCT 后不保证有序）
> - `a8f1397b`：多表连接结果集 12 行，包含 students 的 id/name/tel_no/cls_id 与 classes 的 id/major/year 共 8 列
> - `7e657972`：触发器生效证据，`delete_log` 中多出 `stu_id=10 / stu_name=lisijiang / time=2016-07-10 16:06:40`
> - `7603dac2`：`UPDATE students SET id=19 WHERE name='jordan'` 报 `Error: PRIMARY KEY must be unique`
> - `2cca6529` / `76db7aa8` / `ec8a61b4` / 其余为级联删除、外键失败、`create as select` 后的 schema、批量插入对比截图

---

## 三、事务、锁与 WAL

### 3.1 ACID 在 SQLite 里的落地方式

[源] 事务的四标准属性：

| 属性 | 含义 | SQLite 的实现机制 |
| --- | --- | --- |
| 原子性 Atomicity | 要么全做，要么全不做 | rollback journal 的 undo / WAL 的 redo，失败时回滚 |
| 一致性 Consistency | 成功提交后状态正确 | 约束（UNIQUE / NOT NULL / CHECK / FK）+ 触发器 |
| 隔离性 Isolation | 事务之间互相独立 | 文件锁分级（见 3.2）；SQLite 只用**单一锁粒度**，不支持多版本快照隔离的完整隔离级别 |
| 持久性 Durability | 提交后掉电不丢 | `PRAGMA synchronous`（FULL / NORMAL / OFF）+ fsync |

[源] 事务控制命令（`BEGIN TRANSACTION` / `COMMIT` 或 `END TRANSACTION` / `ROLLBACK`）**只与 DML（INSERT / UPDATE / DELETE）配合使用**，不能在建表/删表时使用，因为 DDL 在 SQLite 里是自动提交的（这一点从 SQLite 3.x 起 `DROP TABLE`/`CREATE TABLE` 也支持放进事务，但源文档结论仍以传统语义为准）。

### 3.2 SQLite 锁状态机

```
   UNLOCKED                  SHARED                 RESERVED
   (无锁)     _reader+reader      + writer 拿到"预留"
      |               |                    |                |
      |               |                    |                v
      +---------------+--------------------+------------------> PENDING
                                                                |
                                                                | 排他意图
                                                                v
                                                             EXCLUSIVE
                          (同一时刻只允许一个 EXCLUSIVE，其他全等)

   SHARED   : 多个读事务可以并存（读锁）
   RESERVED : 写者拿到了"要写"的资格，但还不允许别人再拿 RESERVED；
              此时除了它自己，其他人都不能再获得 SHARED 读锁
   PENDING  : 写者想升级为排他，宣布"我要排队"，阻止新的 SHARED 进来
              （这是为了避免写者饿死，也是 SQLITE_BUSY 最容易在此产生）
   EXCLUSIVE: 真正写入（rollback journal 模式下做实际写盘）
```

| 锁状态 | 允许 | 典型持有者 |
| --- | --- | --- |
| UNLOCKED | 任何人 | 空闲连接 |
| SHARED | N 个读并发；**禁止任何写** | `rawQuery` 期间 |
| RESERVED | 1 个写者 + 已有读者继续读（**新读者进不来**） | `beginTransaction()` 后 |
| PENDING | 只等已有读者退出 | 写即将提交 |
| EXCLUSIVE | 独占 | 写落盘（journal 模式） |

> **`beginTransaction()` 拿的是 RESERVED 锁**，这意味着事务开始后别的连接仍然能读，但没法学了。这也是为什么长事务（比如在事务里做网络请求、做图片解码）是性能灾难。

### 3.3 rollback journal 模式 vs WAL 模式

```
  【默认：rollback journal / DELETE 模式】
  ---------------------------------------------------------------
   写事务开始:  把"将被修改的原始 page"逐个拷贝进 xxx.db-journal
                然后原地修改 xxx.db（先改内存页，commit 时才刷）
   读事务:     读 xxx.db（此时与写者互斥！）
   提交:       补上 journal 头 -> fsync(journal) -> 刷 db 页 -> fsync(db) -> 删 journal
   回滚:       用 journal 里的原始页覆盖回 db
   副作用:      每次事务 2 次 fsync；读写互相阻塞；崩溃恢复靠 journal

  【WAL: Write-Ahead Logging】
  ---------------------------------------------------------------
   写事务开始:  不碰 xxx.db，直接把新 page 追加（append）进 xxx.db-wal
   读事务:     读 xxx.db，并按需回放 xxx.db-wal 里还没 checkpoint 的部分
   提交:       在 wal 尾部写一个 commit frame -> fsync(wal) 即可，db 完全不用动
   checkpoint: 后台/自动把 wal 里的页合并回 xxx.db，然后截断/truncate wal
   副作用:      需要常驻 xxx.db-wal + xxx.db-shm（共享内存索引文件）
```

| 维度 | rollback journal（默认） | WAL |
| --- | --- | --- |
| 并发模型 | 读写互斥 | **1 写者 + N 读者并行** |
| 写放大 | 每事务 copy 原始页 | 只 append 变更页，几乎零额外 copy |
| fsync 次数 | 典型 2 次（journal + db） | 1 次（wal） |
| 额外文件 | `xxx.db-journal`（仅事务期间存在） | `xxx.db-wal` + `xxx.db-shm`（常驻） |
| 文件膨胀 | 无 | wal 会涨，需 checkpoint；久不 checkpoint 读性能下降 |
| 崩溃恢复 | 靠 journal 回放 | 靠 wal 回放 |
| 网络文件系统（NFS/SMB） | 可用 | **不支持 WAL**（fcntl 字节锁语义不成立） |
| Android 开关 | 默认 | `enableWriteAheadLogging()`（API 11+）／Room 的 `setJournalMode()` |

### 3.4 WAL 模式下的读写入时序（ASCII）

```
   [读者 Connection-1]   [写者 Connection-2]       磁盘
          |                     |
          |                     |-- BEGIN (IMMEDIATE) 拿 WAL_WRITE_LOCK
          |                     |
          |                     |-- 生成新的 page 内容，append 到 xxx.db-wal
          |                     |     (wal 尾部写 frame: page_no | data | checksum)
          |                     |
   SELECT 读 xxx.db            |
   + 回放 wal 中所有已提交 frame => 得到"写开始前的快照"
          |                     |
          |   <<<< 读者完全不被写者阻塞，写者也不阻塞读者 >>>>  |
          |                     |
          |                     |-- COMMIT: 在 wal 写 commit frame + fsync(wal)
          |                     |     (此时事务已持久，db 文件还没动！)
          |                     |
          |-- 下次查询发现 wal 有新 frame，自动看到最新数据（读是新快照）
          |                     |
          |                     |-- checkpoint 触发（wal_autocheckpoint=1000 page）
          |                     |     把 wal 里的页合并写回 xxx.db，截断 wal
          |                     |
          v                     v
            xxx.db (+ xxx.db-wal / xxx.db-shm)
```

**WAL 的"CopyOnWrite"性质（源文档原话）**：「实现原理是写操作其实是在一个单独的 log 文件，读操作读的是原数据文件，是写操作开始之前的内容，从而互不影响。当写操作结束后读操作将察觉到新数据库的状态。当然这样做的弊端是将消耗更多的内存空间。」

**Android 开启方式**：

```kotlin
// 方式一：SQLiteOpenHelper
override fun onConfigure(db: SQLiteDatabase) {
    super.onConfigure(db)
    db.enableWriteAheadLogging()      // 内部执行 PRAGMA journal_mode=WAL
    db.setForeignKeyConstraintsEnabled(true)   // 等价 PRAGMA foreign_keys=ON
}

// 方式二：Room
Room.databaseBuilder(ctx, AppDatabase::class.java, "app.db")
    .setJournalMode(RoomDatabase.JournalMode.WRITE_AHEAD_LOGGING)
    .build()
```

> **注意 `onConfigure` 而不是 `onOpen`**：[源] 源码注释明确 `onConfigure` 是「在配置数据库连接时调用，以启用预写日志记录或外键支持等功能」。放在 `onOpen` 里，SQLite 内部会因为模式切换再开一次写事务，效果打折。

### 3.5 Android 事务 API 与隔离级别

```java
// [源] 标准写法：begin -> 干活 -> setTransactionSuccessful -> end
database.beginTransaction();
try {
    // ... 这里执行一堆 database.insert/update
    database.setTransactionSuccessful();   // ★ 不调用 = 回滚
} finally {
    database.endTransaction();             // ★ 必须放 finally
}
```

| API | 拿到的锁 | 适用场景 |
| --- | --- | --- |
| `beginTransaction()` | RESERVED（排它写意图） | 纯写入事务 |
| `beginTransactionNonExclusive()`（API 11+，WAL 下） | 允许并发读 | WAL 下既要写又要让别的连接读 |
| `yieldIfContendedSafely()` | 让出锁重试 | 大批量插入时避免长时间持锁触发 ANR |
| `inTransaction()` | — | 判断当前是否已在事务中 |
| `setTransactionSuccessful()` | — | 只在 `endTransaction` 前调用一次有效 |

> **隔离级别**：SQLite 不支持 SQL 标准的 `READ UNCOMMITTED` / `READ COMMITTED` / `REPEATABLE READ` / `SERIALIZABLE` 这四档划分。它的行为是：
> - 在 WAL 模式下，读连接看到的是"快照"（读已提交语义），最长读到"上一个 checkpoint 之前的最新内容"；
> - 在 journal 模式下，读写互相阻塞，天然串行；
> - **脏读不会发生**；**不可重复读**在 WAL 快照下基本不会发生（一次查询期间快照稳定），但长事务跨 statement 读可能不完整。
> 面试如果问「SQLite 支持几种隔离级别」，标准答案是：**只有一种，默认 SERIALIZABLE 等效的序列化执行**，其他都是靠锁状态机近似实现。

### 3.6 事务的性能量级对比

[源] 核心结论原文：「SQLite 默认会为每个插入、更新操作创建一个事务，并且在每次插入、更新后立即提交。如果我们插入 1000 条数据，那么这个过程就会反复执行 1000 次，而如果我们显式地开启事务，那么事务操作只有一次，1000 插入都在内存中进行，最后提交才会进行 I/O 操作，这大大提升了数据库操作性能。」

| 场景 | 事务数 | fsync 次数 | 相对耗时（典型量级） |
| --- | --- | --- | --- |
| 无事务逐条 insert 1000 次 | 1000 | ~2000 | **100x** |
| 单事务批量 insert 1000 次 | 1 | ~2 | **1x** |
| 单事务 + `SQLiteStatement` 预编译 | 1 | ~2 | **0.5x** |

```kotlin
// 批量插入的正确姿势
val db = helper.writableDatabase
db.beginTransaction()
try {
    var stmt: SQLiteStatement? = null
    try {
        stmt = db.compileStatement("INSERT INTO students(name, tel_no, cls_id) VALUES (?,?,?)")
        for (s in students) {
            stmt.bindString(1, s.name)
            stmt.bindString(2, s.telNo)
            stmt.bindLong(3, s.clsId)
            stmt.executeInsert()      // 预编译，省掉 1000 次 SQL 解析
            stmt.clearBindings()
        }
    } finally {
        stmt?.close()
    }
    db.setTransactionSuccessful()
} finally {
    db.endTransaction()              // 异常时自动回滚
}
```

> **事务与 ANR 的关系**：SQLite 的锁是**文件锁**，拿到 RESERVED 的线程如果因为 IO（日志落盘、GC、Binder 调用）卡住几百毫秒，其他线程所有 SQL 都会卡住甚至抛 `SQLITE_BUSY`。所以事务块内**只允许纯 CPU + 纯 DB 操作**，禁止：网络请求、文件读写、图片解码、`SharedPreferences` 写、日志刷盘。

---

## 四、索引原理与工程实践

### 4.1 为什么需要索引

[源] 索引用来排序数据以加快搜索和排序操作，本质是一个「指向表中数据的指针」。引自《SQL 必知必会》的的类比：书按内容分章节，如果**没有按词汇排序的索引**，要找某个词只能从第一页翻到最后一页；有了索引，先查有序的索引表定位页码，再直接翻到那一页。

> 源文档原话：「使索引有用的因素就是恰当的排序……**主键数据总是排序的**，这是 DBMS 的工作，因此按主键检索特定行总是一种快速有效的操作。但是，搜索其他列中的值通常效率不高，例如想搜索住在某个州的患者，因为表数据并未按州排序，DBMS 必须读出表中所有行。」

**代价（必须能背出来）**：[源]「索引有助于加快 SELECT 查询和 WHERE 子句，但它会**减慢使用 UPDATE 和 INSERT 语句时的数据输入**，同时索引还会**增加数据库的磁盘占用量**」。

### 4.2 B-Tree / B+Tree 在 SQLite 里的真实形态（ASCII）

```
  【表数据：B+Tree，按 rowid 排序】
  --------------------------------------------------------------
                      根 page (root)
                   /                \
            [ 目录页 : key 1 ]    [ 目录页 : key 200 ]
                  /      \              /       \
          [叶子页]      [叶子页]     [叶子页]   [叶子页]
        rowid=1..50   rowid=51..100 rowid=101..150 rowid=151..200
        +----------+  +-----------+  +------------+  +------------+
        | rowid | 行内容 |...         |            |  |            |
        +----------+  +-----------+  +------------+  +------------+
          叶子节点之间用"兄弟指针"横向串起 -> 支持全表顺序扫描，几步就能扫到末尾

  【普通索引：B-Tree（注意不是 B+Tree），key = 索引列 + rowid】
  --------------------------------------------------------------
                      根 page
                   /                \
            [目录页]              [目录页]
                  /                  \
          [叶子页]                 [叶子页]
        (name='Ada', rowid=3)    (name='Bob', rowid=7)
        (name='Alex', rowid=5)   (name='Cyd', rowid=11)
        +-------------------+     +-------------------+
        | key(name,rowid)   |     | key(name,rowid)   |
        +-------------------+     +-------------------+
              |            |
              v            v
           回表：按 rowid 到表 B+Tree 里取完整行
```

**关键数据结构事实**：

1. SQLite 的**表**用 B+Tree 存，叶子节点存 `rowid + 整行记录`，叶子之间横向链表串接，因此 `WHERE rowid > 100` 和 `ORDER BY rowid` 都是顺序 I/O。
2. SQLite 的**索引**用 B-Tree（叶子不串链表，因为叶子只有 key），索引项 = `(索引列..., rowid)`。
3. `INTEGER PRIMARY KEY` 是 **rowid 的别名**——不是额外建一棵索引树，而是直接成为表 B+Tree 的主 key。这是 Room/GreenDao 强制主键用 `Long` 的底层原因。
4. 每个 page 默认 4096 字节；索引深度 = `log(page数) / 扇出`，典型 3 层就覆盖上亿行。
5. `WITHOUT ROWID` 表（只有 `PRIMARY KEY` 无其他列时可用）会把整行塞进索引叶子，省一层回表，但牺牲了 `rowid` 访问。

```
  【一次带索引的等值查询的完整执行路径】
  --------------------------------------------------------------
   SQL: SELECT * FROM students WHERE name='lisijiang'
                          |
                          v
   1. 前端解析 -> 代码生成器发现 name 上有索引 idx_name
   2. VDBE: SEARCH TABLE students USING INDEX idx_name(name=?)
   3. B-Tree 自顶向下 3 层定位到叶子 (name='lisijiang', rowid=10)
   4. 索引叶子拿不到全部列 -> 用 rowid=10 回表 B+Tree 取完整行
   5. 输出 -> Cursor
```

### 4.3 索引分类全景表

[源] 三种分类维度：

| 分类维度 | 类型 | 说明 / 建法 |
| --- | --- | --- |
| 创建方式 | 直接创建 | `CREATE INDEX idx ON t(col)` |
| | 间接创建 | 主键与 UNIQUE 约束会自动建索引，**主键默认就是唯一索引** |
| 性质 | 普通索引 | 常规 `CREATE INDEX` |
| | 唯一索引 | 保证索引列全部数据唯一，可有 NULL，`CREATE UNIQUE INDEX idx ON t(col)` |
| 列数 | 单列索引 | `CREATE INDEX ON t(col)` |
| | 复合索引 | `CREATE INDEX index_name ON table_name(first_name, last_name)`，**first_name 是前导列** |
| 存储 | 聚簇索引 | 索引顺序 = 数据物理存放顺序，**一张表只能有一个** |
| | 非聚簇索引 | 索引顺序与物理排列顺序无关（SQLite 的表本来就按 rowid 聚簇） |

> **聚簇 vs 非聚簇**：SQLite 的表本身就是「按 rowid 聚簇」的，所以「主键 = 聚簇索引」这一条天然成立。SQLite 没有像 MySQL InnoDB 那样允许你选 `second column` 做聚簇键，也**没有显式的 CLUSTERED 关键字**（源文档里写的 `CREATE UNIQUE COUSTERED INDEX` 是 MySQL 语法，SQLite 不支持，面试时不要照抄这句话去说 SQLite）。

### 4.4 最左前缀法则（SQLite 版）

[源] 原文结论：「当查询条件是与索引的字段判等时，数据库则使用索引来加速，**如果有多个索引字段，那么出现第一个不是判断等的逻辑之后，后续字段就不会使用索引**。」

```sql
-- 假设 test(a,b,c) 上有 CREATE INDEX indexTest ON test(a,b,c)

-- 实例1：[源] 只有 a 会使用索引，c 不会，因为它们中间的 b 索引断了
SELECT * FROM test WHERE a = 1 AND c = 3;

-- 实例2：[源] 此时也只有 a 会使用索引（b 是 > 不是判等，c 更用不上）
SELECT * FROM test WHERE a = 1 AND b > 1 AND c = 3;
```

完整判定表（索引 `(a, b, c)`）：

| WHERE 条件 | 用到的索引列 | 原因 |
| --- | --- | --- |
| `a = 1` | a | 最左前缀 |
| `b = 2` | **无**（全表扫） | 缺最左列 |
| `a = 1 AND b = 2` | a, b | 连续等值 |
| `a = 1 AND b = 2 AND c = 3` | a, b, c | 完整命中 |
| `a = 1 AND c = 3` | **只用 a** | b 断档，c 不参与索引定位 |
| `a = 1 AND b > 1 AND c = 3` | **只用 a, b（b 之后全部失效）** | 第一个非等值出现后，后续列不再用于定位 |
| `a > 1 AND b = 2` | **只用 a** | 同上 |
| `a = 1 ORDER BY b` | a（且免排序） | 索引已按 (a,b) 有序 |
| `a BETWEEN 1 AND 5 AND c = 3` | **只用 a** | BETWEEN 是非等值谓词 |
| `a = 1 AND b IN (1,2) AND c = 3` | a, b（IN 可视为多个等值） | IN 对优化器是等值列表 |
| `a = 1 AND b IS NULL` | a（b 可参与，IS NULL 等值语义） | |

**工程结论**：[源]「所以对于复合索引，把使用最频繁的列做为前导列（索引中第一个字段）。」

### 4.5 覆盖索引：消灭回表

回表意味着「先查索引 B-Tree，再用 rowid 查表 B+Tree」，多一次随机 I/O。如果索引里**已经包含了 SELECT 需要的全部列**，SQLite/VDBE 就不会回表，这叫 **covering index**（SQLite 文档里叫 "index covering a query"）。

```sql
-- 表 students(id, name, tel_no, cls_id)；索引 (name, cls_id)
-- 这条查询是覆盖索引：索引项 (name, cls_id, rowid) 已经提供了 name 和 cls_id
SELECT name, cls_id FROM students WHERE name = 'lisijiang';
-- EXPLAIN QUERY PLAN 输出:
-- SEARCH TABLE students USING INDEX idx_name_cls (name=? AND cls_id=?)

-- 但 SELECT * 就把回表拉回来了
SELECT * FROM students WHERE name = 'lisijiang';
-- SEARCH TABLE students USING INDEX idx_name_cls (name=?)  + 回表读 row
```

```sql
-- 最经典的覆盖索引红黑榜：
-- 需求：按班级统计人数，只显示 cls_id 和 count
CREATE INDEX idx_cover ON students(cls_id, tel_no);   -- tel_no 只是为了让索引"变胖"到能覆盖
SELECT cls_id, COUNT(*) FROM students WHERE cls_id > 0 GROUP BY cls_id;
-- 只要 SELECT 列表和 WHERE 列都在索引里，就不回表
```

| 场景 | 是否覆盖索引 | I/O |
| --- | --- | --- |
| `SELECT * WHERE name=?` + 索引 `(name)` | 否 | 索引定位 + **回表** |
| `SELECT name WHERE name=?` + 索引 `(name)` | 是（name 已含） | 索引定位，**零回表** |
| `SELECT name,cls_id WHERE cls_id=?` + 索引 `(cls_id)` | 否 | 需回表取 name |
| `SELECT cls_id WHERE cls_id=?` + 索引 `(cls_id)` | 是 | 零回表 |
| 改索引为 `(cls_id, name)` | 是 | 零回表，且最左前缀也满足 |

> **取舍**：加索引字段会让索引变"胖"，一个 page 能塞的索引项变少，B-Tree 变高，写入变慢。所以覆盖索引不是"多加一列没坏处"，而是**针对一个确定的高频查询量身定制**后才加。

### 4.6 索引失效清单（面试高频）

| # | 写法 | 为什么失效 | 改法 |
| --- | --- | --- | --- |
| 1 | `WHERE b=2` 而索引是 `(a,b)` | 违反最左前缀 | 建 `(b)` 或改索引顺序 |
| 2 | `WHERE a+1=5` / `WHERE a=5-1`（对列做运算） | 列被函数/表达式包住 | 改为 `WHERE a=4`，或对列建表达式索引 `(a+1)` |
| 3 | `WHERE name LIKE '%li'` | **前缀通配符**导致无法用有序索引定位 | 全文检索买 FT5，或改需求为前缀匹配 `LIKE 'li%'` |
| 4 | `WHERE name LIKE '%li%'` | 同上，中间通配 | 同上 |
| 5 | `WHERE date(ts)='2024-01-01'` | 列被函数包住 | 改区间：`ts >= '2024-01-01' AND ts < '2024-01-02'` |
| 6 | 隐式类型转换：`WHERE tel_no = 18817013380`（tel_no 是 TEXT，传的是数字） | 类型亲和性让比较走不通索引 | 绑定参数类型要匹配列类型 |
| 7 | `WHERE a=1 OR b=2`（索引 `(a,b)`） | OR 两侧优化器可能放弃走索引 | 拆成两条 SQL `UNION`，或建两个单列索引让 OR 可以走 index OR |
| 8 | 对 NULL 极多的列建索引 | [源]「索引不应该使用在含有大量的 NULL 值的列上」——选择性太差 | 用 NOT NULL + 默认值，或建部分索引 `WHERE col IS NOT NULL` |
| 9 | 在小表上建索引 | [源]「索引不应该使用在数据量较小的表上」——全表扫可能更快 | 不建 |
| 10 | 在频繁批量 UPDATE/INSERT 的表上建很多索引 | [源]「索引不应该使用在频繁的大批量的更新或插入操作的表上」 | 批量导入前 `DROP INDEX`，导入完重建（包在事务里） |
| 11 | 索引列顺序错了 | 见 4.4 | 按"高频 + 高选择性"排前 |
| 12 | 统计信息过期，优化器选错索引 | sqlite_stat1 过时 | `ANALYZE` |

### 4.7 `EXPLAIN QUERY PLAN` 怎么读（SQLite 特有，注意不是 MySQL 的 EXPLAIN）

SQLite 用 `EXPLAIN QUERY PLAN`（EQP），它的输出每一行都有 `id` / `parent` / `notused` / `detail` 四列，`detail` 才是人要看的。

```sql
sqlite> EXPLAIN QUERY PLAN SELECT * FROM students WHERE name = 'lisijiang';
QUERY PLAN
`--SEARCH TABLE students USING INDEX idx_name (name=?)

sqlite> EXPLAIN QUERY PLAN SELECT * FROM students;
QUERY PLAN
`--SCAN TABLE students

sqlite> EXPLAIN QUERY PLAN SELECT * FROM students, classes WHERE students.cls_id = classes.id;
QUERY PLAN
|--SCAN TABLE students
`--SEARCH TABLE classes USING INTEGER PRIMARY KEY (rowid=?)
```

| detail 里的关键串 | 含义 | 危险度 |
| --- | --- | --- |
| `SCAN TABLE xxx` | 全表扫，逐行过 | 🔴 大表上是红线 |
| `SCAN TABLE xxx USING COVERING INDEX` | 全索引扫（不回表） | 🟡 可接受（等价于全表扫但更窄） |
| `SEARCH TABLE xxx USING INDEX idx` | 走索引定位 | 🟢 正常 |
| `SEARCH TABLE xxx USING INTEGER PRIMARY KEY (rowid=?)` | 走 rowid，最快 | 🟢 最优 |
| `SCAN CONSTANT ROW` / `USE TEMP B-TREE FOR ORDER BY` | 排序落临时 B-Tree | 🟡 数据量小没事，大就炸 |
| `USE TEMP B-TREE FOR GROUP BY` | GROUP BY 落临时树 | 🟡 同上 |
| `LIST SUBQUERY` | 子查询物化一次 | 🟢 |
| `CORRELATED SCALAR SUBQUERY` | 相关子查询，逐行执行 | 🔴 大表上是灾难 |

**带 `ANALYZE` 的完整诊断流程**：

```sql
-- 1. 先 ANALYZE 生成/刷新 sqlite_stat1 统计表
sqlite> ANALYZE;
sqlite> SELECT * FROM sqlite_stat1;      -- 表名|索引名|行数估计|选择性

-- 2. 跑 EQP
sqlite> EXPLAIN QUERY PLAN SELECT ...;

-- 3. 开 traced 看实际 row 数
sqlite> EXPLAIN QUERY PLAN + 实际执行对比
-- 也可以在代码里：
```

```kotlin
// Android 上拿 EQP 结果（用于自研慢查询分析工具）
fun explain(db: SQLiteDatabase, sql: String): List<String> {
    val out = mutableListOf<String>()
    val cursor = db.rawQuery("EXPLAIN QUERY PLAN $sql", null)
    try {
        val idx = cursor.getColumnIndex("detail")
        while (cursor.moveToNext()) out.add(cursor.getString(idx))
    } finally {
        cursor.close()
    }
    return out
}
```

### 4.8 索引选型决策表

| 场景 | 建议 |
| --- | --- |
| 查询频繁、过滤/排序的列 | ✅ 建 |
| `JOIN` 的关联列（`ON a.id = b.aid`） | ✅ 必建（否则每次 JOIN 都要全扫） |
| `ORDER BY` / `GROUP BY` 的列 | ✅ 建（索引已有序，免临时 B-Tree） |
| `COUNT(*) WHERE xxx` 的过滤列 | ✅ 建 |
| 选择性低的列（如 `sex` 只有 2 个值） | ⚠️ 单列索引收益极低，考虑**复合索引里当第二列** |
| 大字段（TEXT/BLOB） | ❌ 不建，索引会撑爆 page |
| 写入密集表的很多个索引 | ❌ 每个 INSERT/UPDATE/DELETE 都要维护全部分支 |
| `pragma index_list(t)` | 查看表上有哪些索引 |
| `pragma index_info(idx)` | 查看索引包含哪些列、顺序 |

```sql
-- 查看表上的索引与索引内容
PRAGMA index_list(students);
PRAGMA index_info(idx_name);
PRAGMA index_xinfo(idx_name);   -- 多一列 hidden：0=参与 2,3=行id/部分索引隐藏列
```

### 4.9 索引的创建语法与 `COLLATE`

[源] 通用语法：

```sql
create [unique] index_name on table_name (column_list)
-- index_name 索引名 / table_name 表名 / unique 要求唯一 / column_list 字段列表
```

[源] 实例：为 students 的 name 建索引，并用 `collate nocase` 让排序**忽略大小写**：

```sql
CREATE INDEX stu_name_index ON students (name COLLATE NOCASE);
```

[源] 原理解释：「`collate` 在 sql 中是用来定义排序规则的。排序规则其实就是当比较两个字符串时，根据某种规则来确定哪个比较大、是否相等……`nocase` 则表示排序时忽略大小写。」

> **面试雷点**：`COLLATE NOCASE` 只对 **ASCII** 字母大小写不敏感，中文的大小写（其实不存在）与 Unicode 的非 ASCII 字符它管不了。要做真正的大小写/Locale 无关排序，得用 `COLLATE NOCASE` 之外的方案或写 `ORDER BY` 自定义函数。

---

## 五、视图与触发器

### 5.1 视图（VIEW）：编译好的 SELECT，不是数据

[源] 「视图是动态生成的虚拟表，**它不会被存储到数据库中**」，只不过是通过相关名称存储在数据库中的一个 SQLite 语句。

```sql
CREATE [TEMP | TEMPORARY] VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE [condition];
```

[源] 示例：把这条复杂查询固化成视图

```sql
-- 原始查询
SELECT * FROM students, classes WHERE students.cls_id = classes.id AND cls_id > 2;

-- 变成视图
CREATE VIEW students_view AS
SELECT * FROM students, classes WHERE students.cls_id = classes.id AND cls_id > 2;

-- 后续查询视图（源文档里的拼写错误 "studengs_view" 已修正）
SELECT * FROM students_view;
```

**视图 vs 表 的 8 条区别（源文档原话）**：

| # | 视图 | 表 |
| --- | --- | --- |
| 1 | 是**已经编译好的 SQL 语句** | 不是 |
| 2 | **没有实际的物理记录** | 有 |
| 3 | 「表是内容，视图是窗口」 | — |
| 4 | 不占物理空间，只是逻辑概念；视图只能由创建语句来修改 | 可及时修改内容 |
| 5 | 是查看数据的一种方法，只是 SQL 语句的集合；安全上可不给用户看表结构 | 暴露结构 |
| 6 | 建/删只影响视图本身，**不影响对应基本表** | — |
| 7 | 适合**多表连接浏览** | — |
| 8 | 不适合增、删、改 | 可 CRUD |

**为什么用视图（源文档四条）**：

1. 重用 SQL 语句，简化复杂操作，不必知道基本查询细节
2. 使用表的一部分而不是整个表（权限收敛）
3. 保护数据，只授予特定部分的访问而非整表
4. 更改数据格式和表示，可返回与底层表格式不同的数据

**性能陷阱（源文档原话）**：「因为视图不包含数据，所以每次使用视图时，都必须处理查询执行时需要的所有检索。如果你用多个联结和过滤创建了复杂的视图或者**嵌套了视图**，性能可能会下降得很厉害。」

> **SQLite 特有限制**：[源]「SQLite 视图是**只读的**，因此可能无法在视图上执行 DELETE、INSERT 或 UPDATE 语句。但是可以在视图上创建一个触发器，当尝试 DELETE、INSERT 或 UPDATE 视图时触发。」——注意这个措辞是「可能无法」，因为 SQLite 3.x 支持「INSTEAD OF 触发器」，正是靠它视图才能被写。面试时正确表述是：**裸视图在 SQLite 里直接写会报 `cannot modify a view`；正确做法是建 `INSTEAD OF` 触发器把写操作重定向到基表**。

```sql
-- 让视图可写：INSTEAD OF 触发器
CREATE VIEW v_stu AS SELECT id, name, cls_id FROM students;

CREATE TRIGGER tr_v_stu_insert INSTEAD OF INSERT ON v_stu
BEGIN
    INSERT INTO students(id, name, cls_id) VALUES (new.id, new.name, new.cls_id);
END;

INSERT INTO v_stu(id, name, cls_id) VALUES (100, 'newone', 1);   -- 现在能写了
```

### 5.2 触发器（TRIGGER）：三大要素 + 双向引用

[源] 三大要素：**表名、列名、行为**。

```sql
CREATE [TEMP] TRIGGER trigger_name [BEFORE | AFTER] [INSERT | UPDATE | DELETE | UPDATE OF columns]
ON table_name
BEGIN
   -- Trigger logic goes here....
END;
```

[源] 完整可运行示例（删除学生时写审计日志）：

```sql
-- 1. 日志表
CREATE TABLE delete_log(
    stu_id INT NOT NULL,
    stu_name TEXT NOT NULL,
    time TEXT
);

-- 2. 触发器：AFTER DELETE ON students
CREATE TRIGGER delete_trig AFTER DELETE
ON students
BEGIN
   INSERT INTO delete_log(stu_id, stu_name, time) VALUES (old.id, old.name, datetime('now'));
END;

-- 3. 触发
DELETE FROM students WHERE id = 10;
```

[源] 原图结论（`index_files/7e657972...png`）：执行后 `select * from delete_log` 输出一行
`stu_id=10 | stu_name=lisijiang | time=2016-07-10 16:06:40`，证明触发器生效。

**OLD / NEW 的引用规则（源文档原话）**：

| 操作 | 可用引用 | 含义 |
| --- | --- | --- |
| INSERT | `NEW` | 引用**被插入**的新行 |
| UPDATE | `OLD` + `NEW` | 旧值 + 新值 |
| DELETE | `OLD` | 引用**被删除**的行 |

**触发器四大用途（源文档原话）**：

1. **保证数据一致**——例如 INSERT/UPDATE 时把特定列名转成大写
2. **基于某个表的变动在其他表上执行活动**——例如删除/更新一行时写审计日志（就是上面那个例子）
3. **进行额外的验证并根据需要回退数据**——例如保证顾客可用资金不超限定，超了就阻塞插入
4. **计算列的值或更新时间戳**

**触发器的时机与限制**：

```
  BEFORE INSERT  -> 触发程序先跑，可以改写 NEW 的值（NEW.col = ... 赋值）
  AFTER  INSERT  -> 触发程序后跑，NEW 只读
  BEFORE DELETE / AFTER DELETE
  BEFORE UPDATE OF col / AFTER UPDATE OF col   <- "OF 列"限定只有这些列被改才触发
```

| 限制 | 说明 |
| --- | --- |
| 只与单表关联 | [源]「触发器与单个的表相关联」 |
| SQLite 部分支持 | [源]「Sqlite 仅支部分支持触发器」——比如 `WHEN` 子句可用，但复杂递归行为受限 |
| 递归深度 | `PRAGMA recursive_triggers` 默认 **OFF**（不像 MySQL 默认 ON），所以嵌套触发默认不展开 |
| 无法用 `?` 占位符 | 触发程序里必须字面量或 OLD/NEW 引用 |
| `PRAGMA foreign_keys=ON` 时 | 触发器与外键同处一个事件序列（见 2.4 的 5 步时序） |

> **工程警告（面试加分）**：触发器虽然方便，但在客户端数据库里容易变成"黑盒"。排查问题时（某个字段莫名其妙被改、某行莫名消失）如果不知道有触发器，会浪费大量时间。**建议**：客户端 ORM 优先把审计/派生逻辑写在 Repository 层用事务保证，触发器只用于「硬保证」级别的一致性（比如金额不能为负）。另外 `sqlite_master` 里能查到所有触发器：

```sql
SELECT name, type, sql FROM sqlite_master WHERE type IN ('table','index','trigger','view');
```

---

## 六、函数、聚合、分组与多表连接

### 6.1 SELECT 的完整语法骨架

[源] `SQLite03` 给出的完整语法（注意 `LIMIT` 的位置）：

```sql
SELECT [DISTINCT] column1,...,columnN
FROM table_name
WHERE predicate
GROUP BY columns
HAVING predicate
ORDER BY columns [ASC]
LIMIT count OFFSET offset;

-- 复合查询：一条 SQL 的结果集可以当另一条 SQL 的输入
SELECT name FROM (SELECT name, tel_no FROM (SELECT * FROM students));
```

[源] 关系代数三分类（能背下来就很专业）：

| 类型 | 操作 |
| --- | --- |
| **基本操作** | Restriction 限制（σ）、Projection 投影（π）、Cartesian Product 笛卡儿积、Union 联合、Different 差、Rename 重命名 |
| **附加操作** | Intersection 交叉、Natural Join 自然连接、Assign 赋值 |
| **扩展操作** | Generalized Projection 广义投影、Left Outer Join 左外连接、Right Outer Join 右外连接、Full Outer Join 全外连接 |

> [源]「SQLite 支持除了**右外连接**和**全外连接**之外的所有操作。」
> **[补充]**：现代 SQLite（3.39+，`SQLITE_OMIT_RIGHT_JOIN` 未编译时）已支持 `RIGHT JOIN` / `FULL OUTER JOIN`。面试时严谨表述：老版本不支持，新版本可用；但 Android 上系统自带 SQLite 版本较老，客户端代码一律别用 RIGHT/FULL JOIN，用 `LEFT JOIN` 或等价改写。

**别名语法**（源文档原话：`as` 可以省略）：

```sql
SELECT classes.major, students.name FROM classes, students
WHERE classes.id = 2 AND classes.year > 2008;

SELECT classes.major AS cmj, students.name FROM classes AS cls, students
WHERE cls.id = 2 AND cls.year > 2008;
```

`AS` 还能给表达式和函数结果命名：

```sql
SELECT 9 * 9 AS ADDITION;                         -- 表达式别名
SELECT COUNT(*) AS total FROM students;           -- 函数结果别名
```

### 6.2 WHERE 的运算符全集

[源] 四类运算符的完整清单（面试能全写出就很能打）：

**算术运算符**：`+` `-` `*` `/` `%`

**比较运算符**：`==` `=` `!=` `<>` `>` `<` `>=` `<=` `!<` `!>`

**逻辑运算符**：

| 运算符 | 说明 |
| --- | --- |
| AND | WHERE 中多个条件同时成立 |
| BETWEEN | 给定最小最大值范围内搜索 |
| EXISTS | 在指定表中搜索满足条件的行是否存在 |
| IN | 与一系列指定列表的值比较 |
| NOT IN | IN 的对立面 |
| LIKE | 通配符匹配（**不区分大小写，对 ASCII**%） |
| GLOB | 通配符匹配（**区分大小写**，遵循 UNIX 语法） |
| NOT | 否定（`NOT EXISTS` / `NOT BETWEEN` / `NOT IN` …） |
| OR | 多条件取或 |
| IS NULL | 与 NULL 比较 |
| IS / IS NOT | 与 `=` / `!=` 相似（但能处理 NULL） |
| \|\| | 字符串拼接 |
| UNIQUE | 确保唯一性 |

**LIKE vs GLOB 的通配符差异（源文档原话，容易记混）**：

| 运算符 | 通配符 | 含义 | 大小写 |
| --- | --- | --- | --- |
| LIKE | `%` | 零个、一个或多个字符 | **不敏感**（ASCII） |
| LIKE | `_` | 单个字符 | 不敏感 |
| GLOB | `*` | 零个、或多个字符 | **敏感** |
| GLOB | `?` | 单个字符 | 敏感 |

```sql
SELECT * FROM students WHERE name LIKE 'Ki%';     -- 匹配 Ki 开头（不区分大小写）
SELECT * FROM students WHERE name GLOB 'Ki*';     -- 同义，但区分大小写

SELECT * FROM students WHERE name LIKE '_i%';     -- 第 2 个字符是 i
SELECT * FROM students WHERE name NOT IN ('liming','faff');
SELECT * FROM students WHERE EXISTS (SELECT 1 FROM classes WHERE year = 2008);
SELECT * FROM students WHERE cls_id IS NULL;
```

**位运算符**：`&` `|` `~` `<<` `>>`

> 位运算符在 Android 客户端用得不多（权限位、flags 过滤），但面试偶尔会考「怎么在 SQL 里查某个 flag 的某一位」——答案是 `WHERE (flags & 0x10) != 0`。

### 6.3 聚合、GROUP BY、HAVING

```sql
-- [源] 按班级统计人数
SELECT COUNT(*), cls_id FROM students GROUP BY cls_id;

-- 加 HAVING（源文档原话："分组中有一个类似于 where 子句的条件语句"）
SELECT COUNT(*), cls_id FROM students GROUP BY cls_id HAVING cls_id > 2;
```

[源] 原图结论：

- `index_files/475de927`：students 原始数据 12 行（id 8~19）
- `index_files/6a91567f`：GROUP BY 结果 `COUNT(*)=3,cls_id=1` / `4,2` / `3,3` / `2,8`
- `index_files/3543fbeb`：加 `HAVING cls_id > 2` 后只剩 `3,cls_id=3` 与 `2,cls_id=8`

**WHERE vs HAVING 的本质区别**：

```
   FROM -> WHERE（作用于单行，过滤后才有分组）
            |
            v
          GROUP BY（分组，每组产生一行）
            |
            v
         HAVING（作用于"组"，过滤组）
            |
            v
        SELECT / ORDER BY / LIMIT
```

| 对比 | WHERE | HAVING |
| --- | --- | --- |
| 作用对象 | 行 | 组 |
| 能否用聚合函数 | **不能**（`WHERE COUNT(*)>1` 报错） | 能 |
| 执行顺序 | 分组前 | 分组后 |
| 能否用列别名 | 大部分情况不能 | 可以（SQLite 允许） |

```sql
-- 正确 / 错误对比
SELECT cls_id, COUNT(*) FROM students GROUP BY cls_id HAVING COUNT(*) >= 4;  -- ✅
SELECT cls_id, COUNT(*) FROM students GROUP BY cls_id WHERE COUNT(*) >= 4;   -- ❌ 语法错误
```

### 6.4 LIMIT / OFFSET 与分页

[源] 语法：`limit 返回的数量 offset 偏移量`；`LIMIT 3 OFFSET 2` 等价于 `LIMIT 2, 3`。**「省略了 offset 关键字，则跟着 limit 后面的代表偏移值，逗号之后的表示返回的数量」**——这句话容易读反，务必确认：

```sql
SELECT * FROM students LIMIT 3 OFFSET 2;   -- 跳过前 2 条，取 3 条
SELECT * FROM students LIMIT 2, 3;         -- 等价于上面：跳过 2，取 3（注意是"跳过在前"！）
SELECT * FROM students LIMIT 3;            -- 跳过 0，取 3
SELECT * FROM students LIMIT -1 OFFSET 3;  -- -1 表示"不限制条数"，从第 3 条后全部取
```

### 6.5 多表连接（JOIN）类型与性能

[源] `SQLite05` 的核心示例：`SELECT * FROM students, classes WHERE students.cls_id = classes.id;`（隐式连接的等价 JOIN 写法），原图 `index_files/a8f1397b` 显示结果集共 8 列（students 的 id/name/tel_no/cls_id + classes 的 id/major/year），12 行。

```sql
-- 隐式（旧式）；注意必须有 WHERE 否则是笛卡儿积！
SELECT classes.major, students.name FROM classes, students WHERE classes.id = 2;

-- 显式 INNER JOIN ... ON
SELECT c.major, s.name
FROM students s
JOIN classes c ON s.cls_id = c.id
WHERE c.year = 2008;
```

| JOIN 类型 | 语义 | SQLite 支持情况 | 结果行数 |
| --- | --- | --- | --- |
| CROSS JOIN / `FROM a, b` | 笛卡儿积 | ✅ | \|A\| × \|B\| |
| INNER JOIN（`JOIN` / `,` + WHERE） | 只保留匹配行 | ✅ | ≤ min |
| LEFT OUTER JOIN（`LEFT JOIN`） | 保留左表全部，右表无匹配填 NULL | ✅ | ≥ \|左表\| |
| LEFT OUTER JOIN + `WHERE 右表列 IS NULL` | **反连接（anti-join）**：只留左表没配对上的 | ✅ | 常用技巧 |
| NATURAL JOIN | 自动按同名列连接 | ✅ | 可读性差，少用 |
| RIGHT OUTER JOIN | 保留右表全部 | [源]旧版不支持；[补充]3.39+ 支持 | 用 `LEFT JOIN` 调换表序代替 |
| FULL OUTER JOIN | 两侧全保留 | [源]旧版不支持；[补充]3.39+ 支持 | 用 `UNION ALL` 两条 LEFT JOIN 代替 |

**JOIN 性能的核心：驱动表顺序与索引**

```
   SQLite 的 JOIN 算法（都是嵌套循环变体）
  ------------------------------------------------------------------
  1) nested loop join  （默认；外层表逐行，内层表用索引定位）
        for each row in outer:
            search inner using index on join column
  2) automatic covering index（优化器自动为内层临时建覆盖索引）
  3) "*" cross join + filter（无条件时纯笛卡儿积，先算再过滤）
  4) outer join 走同样的嵌套循环，只是没匹配时补 NULL

  所以 JOIN 列上加索引是绝对的红线要求：
     JOIN classes c ON s.cls_id = c.id
       -> classes.id 是 INTEGER PRIMARY KEY（=rowid，自带索引）✅
       -> students.cls_id 必须建索引 idx_cls_id，否则内层每次全表扫 🔴
```

```sql
-- 一次典型的"反连接"查询（找没有班级的学生）
SELECT s.name FROM students s
LEFT JOIN classes c ON s.cls_id = c.id
WHERE c.id IS NULL;

-- 等价的 NOT EXISTS（大表上通常更快，因为找到第一个就停）
SELECT s.name FROM students s
WHERE NOT EXISTS (SELECT 1 FROM classes c WHERE c.id = s.cls_id);

-- 等价的 NOT IN（⚠️ 右表含 NULL 时结果恒为空，是经典坑）
SELECT s.name FROM students WHERE cls_id NOT IN (SELECT id FROM classes);   -- 有 NULL 就查不出东西
```

> **`NOT IN` + NULL 陷阱**：`NOT IN (1, 2, NULL)` 等价于 `NOT (x=1 OR x=2 OR x=NULL)`，而 `x = NULL` 结果是 NULL，整个 OR 是 NULL，`NOT NULL` 还是 NULL → `WHERE NULL` 恒假 → 返回 0 行。这是面试高频坑，正确写法是 `NOT EXISTS` 或 `LEFT JOIN ... IS NULL`。

### 6.6 子查询 vs JOIN 的选型

| 场景 | 推荐 | 原因 |
| --- | --- | --- |
| 取「A 表中在 B 表有匹配的行」 | `INNER JOIN` | 优化器能把 JOIN 转成 rowid 查找 |
| 取「A 表不在 B 表的行」 | `LEFT JOIN ... IS NULL` 或 `NOT EXISTS` | `NOT IN` 遇 NULL 会全空 |
| 只需 1 个聚合标量 | 相关子查询 | 简洁 |
| 需要整行 + 关联表的字段 | JOIN | 子查询会发两次查询 |
| 子查询层数 > 3 | 拆成临时表 / `WITH` CTE | 可读性 + 性能 |

```sql
-- CTE（WITH），SQLite 3.8.3+ 支持
WITH cls_cnt AS (
    SELECT cls_id, COUNT(*) AS cnt FROM students GROUP BY cls_id
)
SELECT c.major, cls_cnt.cnt
FROM classes c JOIN cls_cnt ON c.id = cls_cnt.cls_id
WHERE cls_cnt.cnt > 2;
```

### 6.7 常用函数清单

| 类别 | 函数 |
| --- | --- |
| 数值 | `abs()` `max()` `min()` `random()` `round()` `ceil()` `floor()` `trunc()` `sqrt()` `mod()` |
| 字符串 | `length()` `lower()` `upper()` `trim()` `ltrim()` `rtrim()` `substr(X,Y,Z)` `replace(X,Y,Z)` `instr()` `glob()` `like()` |
| 日期时间 | `date()` `time()` `datetime()` `julianday()` `unixepoch()` `strftime()` |
| 聚合 | `count()` `sum()` `avg()` `min()` `max()` `total()` |
| 类型转换 | `typeof()` `cast(x AS type)` `unicode()` `char()` |
| 条件 | `ifnull(A,B)` `nullif(A,B)` `iif(A,B,C)` `coalesce()` `case when ... then ... end` |

[源] 时间戳列的 DEFAULT 写法（SQLite 没有 TIMESTAMP 类型，用 `datetime('now','localtime')`）：

```sql
create table test(
  _id integer primary key autoincrement,
  name varchar(100),
  pwd varchar(100),
  time TimeStamp NOT NULL DEFAULT (datetime('now','localtime'))
);
```

> ⚠️ 注意 `DEFAULT` 后必须再套一层括号：`DEFAULT datetime('now')` 会语法错误，`DEFAULT (datetime('now'))` 才对。

```sql
-- 日期函数实战（都是可运行的 SQL）
SELECT date('now');                       -- 2026-10-05（UTC）
SELECT datetime('now', 'localtime');      -- 本地时区
SELECT datetime('now', 'start of month'); -- 月初
SELECT strftime('%Y-%m', 'now');          -- 2026-10
SELECT unixepoch();                       -- 秒级时间戳
SELECT datetime(1700000000, 'unixepoch'); -- 时间戳转字符串
SELECT julianday('now') - julianday('2020-01-01');  -- 两个日期相差天数
SELECT date('2024-02-29', '+1 day');      -- 2024-03-01（闺年正确）
```

<!--PART_END-->

---

## 面试追问补充：22-SQLite与本地存储进阶

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：22-SQLite与本地存储进阶 的核心抽象是什么，边界在哪里？**  
**答：** 先给出职责与数据/线程边界，再说明它与相邻层的契约；工程上关注版本差异、失败模式和可观测性，避免只背 API。

**问 2：如果出现性能或稳定性问题，如何定位？**  
**答：** 建立“现象→指标→调用链→最小复现→修复→回归”闭环，优先用 Perfetto、日志、trace、heap dump 或网络抓包确认证据，并区分平均值与 P95/P99 长尾。

**问 3：有哪些容易被忽略的边界条件？**  
**答：** 重点检查生命周期重建、进程被杀、并发取消、异常传播、低内存/弱网、厂商差异和 API level 兼容；任何缓存、重试或异步回调都必须有上限和清理策略。

**问 4：方案如何做取舍和灰度？**  
**答：** 比较复杂度、包体/功耗、可回滚性、维护成本和安全面；通过 feature flag、分阶段发布、崩溃/ANR/耗时监控验证，异常时能快速关闭或回退。

**问 5：面试官继续追问实现细节时怎么答？**  
**答：** 沿“入口 API→关键数据结构→线程模型→系统调用→失败处理”展开，明确哪些是源码事实、哪些是项目经验，并给出一个可执行的验证实验。

### 针对本章的深入方向
- 结合本章已有内容补充：原理、边界条件、工程实践与可验证性。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

