# SQLite API 使用手册

## 目录

1. [概述](#概述)
2. [核心概念](#核心概念)
3. [数据库连接管理](#数据库连接管理)
4. [SQL语句执行](#sql语句执行)
5. [预编译语句](#预编译语句)
6. [数据类型和值处理](#数据类型和值处理)
7. [错误处理](#错误处理)
8. [事务控制](#事务控制)
9. [自定义函数和聚合](#自定义函数和聚合)
10. [虚拟表](#虚拟表)
11. [BLOB操作](#blob操作)
12. [配置和优化](#配置和优化)
13. [线程安全](#线程安全)
14. [完整示例](#完整示例)

---

## 概述

SQLite 是一个轻量级的嵌入式关系数据库引擎，采用C语言编写，具有以下特点：

- **零配置**：无需服务器进程，直接读写磁盘文件
- **完整SQL支持**：支持标准SQL语法
- **ACID事务**：完整的事务支持
- **跨平台**：支持Unix、Windows、macOS等平台
- **公共域**：源代码完全公开，无版权限制

### API 版本信息

```c
// 版本号宏定义
SQLITE_VERSION          // 版本字符串，如 "3.40.0"
SQLITE_VERSION_NUMBER   // 版本整数，如 3040000

// 运行时版本查询
const char *sqlite3_libversion(void);
const char *sqlite3_sourceid(void);
int sqlite3_libversion_number(void);
```

**位置**: src/sqlite.h.in:149-191

---

## 核心概念

### 1. 数据库连接对象 (sqlite3)

`sqlite3` 是一个不透明的结构体指针，代表一个数据库连接。所有数据库操作都基于此对象。

```c
typedef struct sqlite3 sqlite3;
```

**位置**: src/sqlite.h.in:275

### 2. 预编译语句对象 (sqlite3_stmt)

代表一个已编译的SQL语句，可以多次执行。

```c
typedef struct sqlite3_stmt sqlite3_stmt;
```

### 3. 值对象 (sqlite3_value)

代表SQL中的一个值，可能是整数、浮点数、文本或BLOB。

```c
typedef struct sqlite3_value sqlite3_value;
```

### 4. 上下文对象 (sqlite3_context)

用于自定义函数中，提供函数执行环境。

```c
typedef struct sqlite3_context sqlite3_context;
```

---

## 数据库连接管理

### 打开数据库

#### 1. sqlite3_open()

```c
int sqlite3_open(
  const char *filename,   /* 数据库文件名 */
  sqlite3 **ppDb          /* 输出：数据库连接句柄 */
);
```

**功能**: 打开或创建一个SQLite数据库文件。

**参数**:
- `filename`: UTF-8编码的文件路径，特殊值`:memory:`创建内存数据库
- `ppDb`: 返回数据库连接句柄

**返回值**: `SQLITE_OK` (0) 表示成功，其他值表示错误代码

**示例**:
```c
sqlite3 *db;
int rc = sqlite3_open("test.db", &db);
if (rc != SQLITE_OK) {
    fprintf(stderr, "无法打开数据库: %s\n", sqlite3_errmsg(db));
    sqlite3_close(db);
    return 1;
}
```

#### 2. sqlite3_open_v2() (推荐使用)

```c
int sqlite3_open_v2(
  const char *filename,   /* 数据库文件名 */
  sqlite3 **ppDb,         /* 输出：数据库连接句柄 */
  int flags,              /* 打开标志 */
  const char *zVfs        /* VFS模块名称 */
);
```

**标志位**:
- `SQLITE_OPEN_READONLY`: 只读模式
- `SQLITE_OPEN_READWRITE`: 读写模式
- `SQLITE_OPEN_CREATE`: 如果不存在则创建
- `SQLITE_OPEN_URI`: filename作为URI解析
- `SQLITE_OPEN_MEMORY`: 内存数据库
- `SQLITE_OPEN_NOMUTEX`: 多线程模式
- `SQLITE_OPEN_FULLMUTEX`: 序列化模式

**示例**:
```c
sqlite3 *db;
int flags = SQLITE_OPEN_READWRITE | SQLITE_OPEN_CREATE;
int rc = sqlite3_open_v2("test.db", &db, flags, NULL);
```

### 关闭数据库

#### sqlite3_close()

```c
int sqlite3_close(sqlite3*);
```

**注意**: 关闭前必须销毁所有预编译语句和BLOB句柄，否则返回`SQLITE_BUSY`。

**位置**: src/sqlite.h.in:356

#### sqlite3_close_v2() (推荐使用)

```c
int sqlite3_close_v2(sqlite3*);
```

**功能**: 即使有未完成的语句也会关闭，资源会延迟释放。适用于垃圾回收语言。

**位置**: src/sqlite.h.in:357

**示例**:
```c
sqlite3_close_v2(db);
db = NULL;
```

---

## SQL语句执行

### 一步执行 - sqlite3_exec()

```c
int sqlite3_exec(
  sqlite3*,                                  /* 数据库连接 */
  const char *sql,                           /* SQL语句 */
  int (*callback)(void*,int,char**,char**),  /* 回调函数 */
  void *arg,                                 /* 回调函数的第一个参数 */
  char **errmsg                              /* 错误信息 */
);
```

**位置**: src/sqlite.h.in:430-436

**功能**: 一次执行多条SQL语句的便捷接口，是 `sqlite3_prepare_v2()`, `sqlite3_step()`, `sqlite3_finalize()` 的封装。

**回调函数原型**:
```c
int callback(void *arg, int argc, char **argv, char **azColName);
```
- `arg`: 传入的用户数据
- `argc`: 列数
- `argv`: 列值数组
- `azColName`: 列名数组
- 返回非零值会中止执行

**示例**:
```c
static int callback(void *NotUsed, int argc, char **argv, char **azColName) {
    for(int i = 0; i < argc; i++) {
        printf("%s = %s\n", azColName[i], argv[i] ? argv[i] : "NULL");
    }
    printf("\n");
    return 0;
}

char *errMsg = 0;
int rc = sqlite3_exec(db, "SELECT * FROM users", callback, 0, &errMsg);
if (rc != SQLITE_OK) {
    fprintf(stderr, "SQL错误: %s\n", errMsg);
    sqlite3_free(errMsg);
}
```

---

## 预编译语句

预编译语句提供了更高效、更安全的SQL执行方式，特别适合重复执行的语句。

### 执行流程

```
SQL文本 → sqlite3_prepare_v2() → sqlite3_stmt
         ↓
       sqlite3_bind_*() (可选)
         ↓
       sqlite3_step() (执行并获取结果)
         ↓
       sqlite3_column_*() (读取列值)
         ↓
       sqlite3_reset() (重置以重用) 或 sqlite3_finalize() (销毁)
```

### 1. 准备语句 - sqlite3_prepare_v2()

```c
int sqlite3_prepare_v2(
  sqlite3 *db,            /* 数据库连接 */
  const char *zSql,       /* SQL语句 */
  int nByte,              /* SQL字符串长度，-1表示到\0结束 */
  sqlite3_stmt **ppStmt,  /* 输出：预编译语句 */
  const char **pzTail     /* 输出：未处理的SQL文本 */
);
```

**建议**: 始终使用 `_v2` 版本，不要使用已废弃的 `sqlite3_prepare()`。

**示例**:
```c
sqlite3_stmt *stmt;
const char *sql = "SELECT id, name FROM users WHERE age > ?";
int rc = sqlite3_prepare_v2(db, sql, -1, &stmt, NULL);
if (rc != SQLITE_OK) {
    fprintf(stderr, "准备失败: %s\n", sqlite3_errmsg(db));
    return rc;
}
```

### 2. 绑定参数 - sqlite3_bind_*()

SQL语句中的参数用 `?`, `?NNN`, `:AAA`, `@AAA`, `$AAA` 表示。

```c
int sqlite3_bind_int(sqlite3_stmt*, int idx, int value);
int sqlite3_bind_int64(sqlite3_stmt*, int idx, sqlite3_int64 value);
int sqlite3_bind_double(sqlite3_stmt*, int idx, double value);
int sqlite3_bind_text(sqlite3_stmt*, int idx, const char* value, int n, void(*destructor)(void*));
int sqlite3_bind_blob(sqlite3_stmt*, int idx, const void* value, int n, void(*destructor)(void*));
int sqlite3_bind_null(sqlite3_stmt*, int idx);
```

**参数**:
- `idx`: 参数索引（从1开始）
- `n`: 字符串/BLOB长度，-1表示到\0结束
- `destructor`: 析构函数，常用值：
  - `SQLITE_STATIC`: 数据是静态的
  - `SQLITE_TRANSIENT`: SQLite会复制数据

**示例**:
```c
sqlite3_bind_int(stmt, 1, 25);  // 绑定第一个参数为25
sqlite3_bind_text(stmt, 2, "张三", -1, SQLITE_TRANSIENT);
```

**按名称绑定**:
```c
int idx = sqlite3_bind_parameter_index(stmt, ":age");
if (idx > 0) {
    sqlite3_bind_int(stmt, idx, 30);
}
```

### 3. 执行语句 - sqlite3_step()

```c
int sqlite3_step(sqlite3_stmt*);
```

**返回值**:
- `SQLITE_ROW` (100): 有结果行可读取
- `SQLITE_DONE` (101): 执行完成
- `SQLITE_BUSY` (5): 数据库被锁定
- 其他: 错误代码

**示例**:
```c
while ((rc = sqlite3_step(stmt)) == SQLITE_ROW) {
    // 处理结果行
    int id = sqlite3_column_int(stmt, 0);
    const char *name = (const char*)sqlite3_column_text(stmt, 1);
    printf("ID: %d, Name: %s\n", id, name);
}

if (rc != SQLITE_DONE) {
    fprintf(stderr, "执行失败: %s\n", sqlite3_errmsg(db));
}
```

### 4. 读取列值 - sqlite3_column_*()

```c
int sqlite3_column_int(sqlite3_stmt*, int iCol);
sqlite3_int64 sqlite3_column_int64(sqlite3_stmt*, int iCol);
double sqlite3_column_double(sqlite3_stmt*, int iCol);
const unsigned char *sqlite3_column_text(sqlite3_stmt*, int iCol);
const void *sqlite3_column_blob(sqlite3_stmt*, int iCol);
int sqlite3_column_bytes(sqlite3_stmt*, int iCol);
int sqlite3_column_type(sqlite3_stmt*, int iCol);
```

**列信息**:
```c
int sqlite3_column_count(sqlite3_stmt*);           // 列数
const char *sqlite3_column_name(sqlite3_stmt*, int N);  // 列名
```

**类型常量**:
- `SQLITE_INTEGER` (1)
- `SQLITE_FLOAT` (2)
- `SQLITE_TEXT` (3)
- `SQLITE_BLOB` (4)
- `SQLITE_NULL` (5)

**示例**:
```c
int col_count = sqlite3_column_count(stmt);
for (int i = 0; i < col_count; i++) {
    printf("%s: ", sqlite3_column_name(stmt, i));

    int type = sqlite3_column_type(stmt, i);
    switch(type) {
        case SQLITE_INTEGER:
            printf("%lld\n", sqlite3_column_int64(stmt, i));
            break;
        case SQLITE_FLOAT:
            printf("%f\n", sqlite3_column_double(stmt, i));
            break;
        case SQLITE_TEXT:
            printf("%s\n", sqlite3_column_text(stmt, i));
            break;
        case SQLITE_NULL:
            printf("NULL\n");
            break;
    }
}
```

### 5. 重置和销毁

```c
int sqlite3_reset(sqlite3_stmt*);      // 重置语句以便重新执行
int sqlite3_clear_bindings(sqlite3_stmt*);  // 清除所有参数绑定
int sqlite3_finalize(sqlite3_stmt*);   // 销毁预编译语句
```

**示例**:
```c
// 重用语句
for (int age = 20; age < 30; age++) {
    sqlite3_reset(stmt);
    sqlite3_bind_int(stmt, 1, age);

    while (sqlite3_step(stmt) == SQLITE_ROW) {
        // 处理结果
    }
}

sqlite3_finalize(stmt);
```

---

## 数据类型和值处理

### SQLite 数据类型

SQLite 使用动态类型系统，有5种存储类：

1. **NULL**: 空值
2. **INTEGER**: 有符号整数（1, 2, 3, 4, 6, 8字节）
3. **REAL**: 浮点数（8字节IEEE）
4. **TEXT**: UTF-8, UTF-16BE, UTF-16LE文本
5. **BLOB**: 二进制数据

### 类型亲和性 (Type Affinity)

列可以有类型亲和性，影响数据存储方式：
- `TEXT`
- `NUMERIC`
- `INTEGER`
- `REAL`
- `BLOB` (NONE)

### 64位整数类型

```c
typedef sqlite_int64 sqlite3_int64;
typedef sqlite_uint64 sqlite3_uint64;
```

**位置**: src/sqlite.h.in:293-308

---

## 错误处理

### 结果代码

**基本结果码** (位置: src/sqlite.h.in:449-481):

```c
#define SQLITE_OK           0   /* 成功 */
#define SQLITE_ERROR        1   /* 通用错误 */
#define SQLITE_INTERNAL     2   /* 内部逻辑错误 */
#define SQLITE_PERM         3   /* 权限被拒绝 */
#define SQLITE_ABORT        4   /* 回调请求中止 */
#define SQLITE_BUSY         5   /* 数据库文件被锁定 */
#define SQLITE_LOCKED       6   /* 表被锁定 */
#define SQLITE_NOMEM        7   /* malloc()失败 */
#define SQLITE_READONLY     8   /* 尝试写只读数据库 */
#define SQLITE_INTERRUPT    9   /* 被sqlite3_interrupt()终止 */
#define SQLITE_IOERR       10   /* 磁盘I/O错误 */
#define SQLITE_CORRUPT     11   /* 数据库损坏 */
#define SQLITE_NOTFOUND    12   /* 未知操作码 */
#define SQLITE_FULL        13   /* 数据库已满 */
#define SQLITE_CANTOPEN    14   /* 无法打开数据库文件 */
#define SQLITE_PROTOCOL    15   /* 数据库锁协议错误 */
#define SQLITE_SCHEMA      17   /* 数据库模式已更改 */
#define SQLITE_TOOBIG      18   /* 字符串或BLOB超出大小限制 */
#define SQLITE_CONSTRAINT  19   /* 约束冲突 */
#define SQLITE_MISMATCH    20   /* 数据类型不匹配 */
#define SQLITE_MISUSE      21   /* 库使用不当 */
#define SQLITE_ROW         100  /* 有可用的结果行 */
#define SQLITE_DONE        101  /* 执行完成 */
```

### 扩展结果码

启用扩展错误码以获取更详细的错误信息：

```c
int sqlite3_extended_result_codes(sqlite3*, int onoff);
int sqlite3_extended_errcode(sqlite3 *db);
```

**位置**: src/sqlite.h.in:500

### 错误信息

```c
int sqlite3_errcode(sqlite3 *db);
int sqlite3_extended_errcode(sqlite3 *db);
const char *sqlite3_errmsg(sqlite3*);       // UTF-8
const void *sqlite3_errmsg16(sqlite3*);     // UTF-16
const char *sqlite3_errstr(int);            // 错误码转字符串
```

**示例**:
```c
if (rc != SQLITE_OK) {
    fprintf(stderr, "错误 [%d]: %s\n",
            sqlite3_extended_errcode(db),
            sqlite3_errmsg(db));
}
```

---

## 事务控制

### 事务类型

SQLite 支持三种事务类型：

1. **DEFERRED** (默认): 读操作不锁定，写操作时获取写锁
2. **IMMEDIATE**: 立即获取保留锁
3. **EXCLUSIVE**: 立即获取排他锁

### 基本事务操作

```c
// 开始事务
sqlite3_exec(db, "BEGIN TRANSACTION", 0, 0, 0);
sqlite3_exec(db, "BEGIN IMMEDIATE", 0, 0, 0);
sqlite3_exec(db, "BEGIN EXCLUSIVE", 0, 0, 0);

// 提交事务
sqlite3_exec(db, "COMMIT", 0, 0, 0);

// 回滚事务
sqlite3_exec(db, "ROLLBACK", 0, 0, 0);
```

### 保存点 (Savepoint)

```c
sqlite3_exec(db, "SAVEPOINT sp1", 0, 0, 0);
sqlite3_exec(db, "RELEASE sp1", 0, 0, 0);
sqlite3_exec(db, "ROLLBACK TO sp1", 0, 0, 0);
```

### 自动提交模式

```c
int sqlite3_get_autocommit(sqlite3*);  // 返回非零表示自动提交模式
```

### 事务状态

```c
int sqlite3_txn_state(sqlite3*, const char *zSchema);
```

返回值:
- `SQLITE_TXN_NONE` (0): 无事务
- `SQLITE_TXN_READ` (1): 读事务
- `SQLITE_TXN_WRITE` (2): 写事务

**示例**:
```c
int begin_transaction(sqlite3 *db) {
    char *err = NULL;
    int rc = sqlite3_exec(db, "BEGIN IMMEDIATE", NULL, NULL, &err);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "事务开始失败: %s\n", err);
        sqlite3_free(err);
        return rc;
    }
    return SQLITE_OK;
}

int commit_transaction(sqlite3 *db) {
    char *err = NULL;
    int rc = sqlite3_exec(db, "COMMIT", NULL, NULL, &err);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "事务提交失败: %s\n", err);
        sqlite3_free(err);
        sqlite3_exec(db, "ROLLBACK", NULL, NULL, NULL);
        return rc;
    }
    return SQLITE_OK;
}
```

---

## 自定义函数和聚合

### 创建标量函数

```c
int sqlite3_create_function(
  sqlite3 *db,
  const char *zFunctionName,
  int nArg,                      // 参数个数，-1表示任意
  int eTextRep,                  // 文本编码
  void *pApp,                    // 用户数据
  void (*xFunc)(sqlite3_context*,int,sqlite3_value**),  // 函数实现
  void (*xStep)(sqlite3_context*,int,sqlite3_value**),  // 聚合步骤
  void (*xFinal)(sqlite3_context*),                     // 聚合最终
  void (*xDestroy)(void*)        // 析构函数
);
```

**文本编码常量**:
- `SQLITE_UTF8` (1)
- `SQLITE_UTF16LE` (2)
- `SQLITE_UTF16BE` (3)
- `SQLITE_UTF16` (4)

**获取参数值**:
```c
int sqlite3_value_int(sqlite3_value*);
sqlite3_int64 sqlite3_value_int64(sqlite3_value*);
double sqlite3_value_double(sqlite3_value*);
const unsigned char *sqlite3_value_text(sqlite3_value*);
const void *sqlite3_value_blob(sqlite3_value*);
int sqlite3_value_bytes(sqlite3_value*);
int sqlite3_value_type(sqlite3_value*);
```

**返回结果**:
```c
void sqlite3_result_int(sqlite3_context*, int);
void sqlite3_result_int64(sqlite3_context*, sqlite3_int64);
void sqlite3_result_double(sqlite3_context*, double);
void sqlite3_result_text(sqlite3_context*, const char*, int, void(*)(void*));
void sqlite3_result_blob(sqlite3_context*, const void*, int, void(*)(void*));
void sqlite3_result_null(sqlite3_context*);
void sqlite3_result_error(sqlite3_context*, const char*, int);
```

**示例 - 标量函数**:
```c
// 计算字符串反转
void reverse_func(sqlite3_context *context, int argc, sqlite3_value **argv) {
    if (argc != 1) {
        sqlite3_result_error(context, "需要1个参数", -1);
        return;
    }

    const char *text = (const char*)sqlite3_value_text(argv[0]);
    if (text == NULL) {
        sqlite3_result_null(context);
        return;
    }

    int len = strlen(text);
    char *reversed = (char*)malloc(len + 1);
    for (int i = 0; i < len; i++) {
        reversed[i] = text[len - 1 - i];
    }
    reversed[len] = '\0';

    sqlite3_result_text(context, reversed, -1, free);
}

// 注册函数
sqlite3_create_function(db, "reverse", 1, SQLITE_UTF8, NULL,
                        reverse_func, NULL, NULL, NULL);

// 使用: SELECT reverse('hello'); → 'olleh'
```

### 创建聚合函数

**示例 - 求和聚合**:
```c
typedef struct {
    sqlite3_int64 total;
} SumCtx;

void sum_step(sqlite3_context *context, int argc, sqlite3_value **argv) {
    SumCtx *ctx = (SumCtx*)sqlite3_aggregate_context(context, sizeof(SumCtx));
    if (ctx && argc > 0) {
        ctx->total += sqlite3_value_int64(argv[0]);
    }
}

void sum_final(sqlite3_context *context) {
    SumCtx *ctx = (SumCtx*)sqlite3_aggregate_context(context, 0);
    if (ctx) {
        sqlite3_result_int64(context, ctx->total);
    } else {
        sqlite3_result_int64(context, 0);
    }
}

// 注册聚合函数
sqlite3_create_function(db, "my_sum", 1, SQLITE_UTF8, NULL,
                        NULL, sum_step, sum_final, NULL);

// 使用: SELECT my_sum(value) FROM table;
```

---

## 虚拟表

虚拟表允许将非SQLite数据源作为表访问。

### 创建虚拟表模块

```c
int sqlite3_create_module(
  sqlite3 *db,
  const char *zName,
  const sqlite3_module *p,
  void *pClientData
);
```

### sqlite3_module 结构

```c
struct sqlite3_module {
  int iVersion;
  int (*xCreate)(sqlite3*, void *pAux, int argc, char **argv,
                 sqlite3_vtab **ppVTab, char**);
  int (*xConnect)(sqlite3*, void *pAux, int argc, char **argv,
                  sqlite3_vtab **ppVTab, char**);
  int (*xBestIndex)(sqlite3_vtab *pVTab, sqlite3_index_info*);
  int (*xDisconnect)(sqlite3_vtab *pVTab);
  int (*xDestroy)(sqlite3_vtab *pVTab);
  int (*xOpen)(sqlite3_vtab *pVTab, sqlite3_vtab_cursor **ppCursor);
  int (*xClose)(sqlite3_vtab_cursor*);
  int (*xFilter)(sqlite3_vtab_cursor*, int idxNum, const char *idxStr,
                 int argc, sqlite3_value **argv);
  int (*xNext)(sqlite3_vtab_cursor*);
  int (*xEof)(sqlite3_vtab_cursor*);
  int (*xColumn)(sqlite3_vtab_cursor*, sqlite3_context*, int);
  int (*xRowid)(sqlite3_vtab_cursor*, sqlite3_int64 *pRowid);
  // ... 更多方法
};
```

---

## BLOB操作

### 增量BLOB I/O

对于大型BLOB，可以使用增量I/O避免一次性加载到内存。

```c
int sqlite3_blob_open(
  sqlite3*,
  const char *zDb,        // 数据库名 ("main", "temp"等)
  const char *zTable,     // 表名
  const char *zColumn,    // 列名
  sqlite3_int64 iRow,     // ROWID
  int flags,              // 0=只读, 1=读写
  sqlite3_blob **ppBlob
);

int sqlite3_blob_read(sqlite3_blob*, void *Z, int N, int iOffset);
int sqlite3_blob_write(sqlite3_blob*, const void *z, int n, int iOffset);
int sqlite3_blob_bytes(sqlite3_blob*);
int sqlite3_blob_close(sqlite3_blob*);
```

**示例**:
```c
sqlite3_blob *blob;
int rc = sqlite3_blob_open(db, "main", "images", "data", rowid, 0, &blob);
if (rc == SQLITE_OK) {
    int size = sqlite3_blob_bytes(blob);
    char *buffer = malloc(size);

    rc = sqlite3_blob_read(blob, buffer, size, 0);
    if (rc == SQLITE_OK) {
        // 处理数据
    }

    free(buffer);
    sqlite3_blob_close(blob);
}
```

---

## 配置和优化

### 全局配置

```c
int sqlite3_config(int option, ...);
```

**常用选项**:
- `SQLITE_CONFIG_SINGLETHREAD`: 单线程模式
- `SQLITE_CONFIG_MULTITHREAD`: 多线程模式
- `SQLITE_CONFIG_SERIALIZED`: 序列化模式
- `SQLITE_CONFIG_MALLOC`: 自定义内存分配器
- `SQLITE_CONFIG_MEMSTATUS`: 内存统计

**必须在初始化前调用**。

### 数据库配置

```c
int sqlite3_db_config(sqlite3*, int op, ...);
```

### 性能优化 PRAGMA

```sql
-- 日志模式 (WAL模式性能更好)
PRAGMA journal_mode = WAL;

-- 同步模式 (NORMAL平衡性能和安全)
PRAGMA synchronous = NORMAL;

-- 缓存大小 (页数，负数表示KB)
PRAGMA cache_size = -64000;  -- 64MB

-- 临时文件存储
PRAGMA temp_store = MEMORY;

-- 内存映射I/O (字节)
PRAGMA mmap_size = 268435456;  -- 256MB

-- 页大小 (创建数据库时设置)
PRAGMA page_size = 4096;
```

### 限制

```c
int sqlite3_limit(sqlite3*, int id, int newVal);
```

**限制类型**:
- `SQLITE_LIMIT_LENGTH`: 字符串/BLOB最大长度
- `SQLITE_LIMIT_SQL_LENGTH`: SQL语句最大长度
- `SQLITE_LIMIT_COLUMN`: 表或结果集最大列数
- `SQLITE_LIMIT_ATTACHED`: 最大附加数据库数

### 忙处理器

当数据库被锁定时的处理：

```c
int sqlite3_busy_timeout(sqlite3*, int ms);  // 设置超时时间

int sqlite3_busy_handler(sqlite3*,
                         int(*)(void*,int),
                         void*);
```

**示例**:
```c
// 设置5秒超时
sqlite3_busy_timeout(db, 5000);

// 自定义处理器
int busy_callback(void *data, int count) {
    printf("数据库忙，第%d次重试\n", count);
    if (count < 10) {
        usleep(100000);  // 休眠100ms
        return 1;  // 继续重试
    }
    return 0;  // 放弃
}

sqlite3_busy_handler(db, busy_callback, NULL);
```

---

## 线程安全

### 线程模式

SQLite 支持三种线程模式：

1. **单线程** (Single-thread): 无互斥锁，不能跨线程使用
2. **多线程** (Multi-thread): 数据库连接不能在线程间共享
3. **序列化** (Serialized): 完全线程安全，默认模式

### 检查线程安全

```c
int sqlite3_threadsafe(void);  // 非零表示线程安全
```

**位置**: src/sqlite.h.in:259

### 设置线程模式

编译时：
```c
#define SQLITE_THREADSAFE 0  // 单线程
#define SQLITE_THREADSAFE 1  // 序列化（默认）
#define SQLITE_THREADSAFE 2  // 多线程
```

运行时：
```c
sqlite3_config(SQLITE_CONFIG_SINGLETHREAD);
sqlite3_config(SQLITE_CONFIG_MULTITHREAD);
sqlite3_config(SQLITE_CONFIG_SERIALIZED);
```

打开数据库时：
```c
sqlite3_open_v2(filename, &db,
                SQLITE_OPEN_READWRITE | SQLITE_OPEN_NOMUTEX,  // 多线程
                NULL);

sqlite3_open_v2(filename, &db,
                SQLITE_OPEN_READWRITE | SQLITE_OPEN_FULLMUTEX,  // 序列化
                NULL);
```

---

## 完整示例

### 示例1: 基本操作

```c
#include <sqlite3.h>
#include <stdio.h>
#include <stdlib.h>

int main() {
    sqlite3 *db;
    sqlite3_stmt *stmt;
    char *err_msg = NULL;
    int rc;

    // 1. 打开数据库
    rc = sqlite3_open("example.db", &db);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "无法打开数据库: %s\n", sqlite3_errmsg(db));
        sqlite3_close(db);
        return 1;
    }

    // 2. 创建表
    const char *create_sql =
        "CREATE TABLE IF NOT EXISTS users ("
        "  id INTEGER PRIMARY KEY AUTOINCREMENT,"
        "  name TEXT NOT NULL,"
        "  age INTEGER,"
        "  email TEXT"
        ");";

    rc = sqlite3_exec(db, create_sql, 0, 0, &err_msg);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "SQL错误: %s\n", err_msg);
        sqlite3_free(err_msg);
        sqlite3_close(db);
        return 1;
    }

    // 3. 插入数据 (使用预编译语句)
    const char *insert_sql =
        "INSERT INTO users (name, age, email) VALUES (?, ?, ?)";

    rc = sqlite3_prepare_v2(db, insert_sql, -1, &stmt, NULL);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "准备失败: %s\n", sqlite3_errmsg(db));
        sqlite3_close(db);
        return 1;
    }

    // 开始事务
    sqlite3_exec(db, "BEGIN TRANSACTION", 0, 0, 0);

    // 批量插入
    const char *names[] = {"张三", "李四", "王五"};
    int ages[] = {25, 30, 28};
    const char *emails[] = {"zhang@example.com", "li@example.com", "wang@example.com"};

    for (int i = 0; i < 3; i++) {
        sqlite3_reset(stmt);
        sqlite3_bind_text(stmt, 1, names[i], -1, SQLITE_STATIC);
        sqlite3_bind_int(stmt, 2, ages[i]);
        sqlite3_bind_text(stmt, 3, emails[i], -1, SQLITE_STATIC);

        rc = sqlite3_step(stmt);
        if (rc != SQLITE_DONE) {
            fprintf(stderr, "插入失败: %s\n", sqlite3_errmsg(db));
            sqlite3_exec(db, "ROLLBACK", 0, 0, 0);
            sqlite3_finalize(stmt);
            sqlite3_close(db);
            return 1;
        }
    }

    sqlite3_exec(db, "COMMIT", 0, 0, 0);
    sqlite3_finalize(stmt);

    // 4. 查询数据
    const char *select_sql = "SELECT id, name, age, email FROM users WHERE age > ?";

    rc = sqlite3_prepare_v2(db, select_sql, -1, &stmt, NULL);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "准备失败: %s\n", sqlite3_errmsg(db));
        sqlite3_close(db);
        return 1;
    }

    sqlite3_bind_int(stmt, 1, 26);

    printf("\n年龄大于26的用户:\n");
    printf("%-5s %-20s %-5s %-30s\n", "ID", "Name", "Age", "Email");
    printf("--------------------------------------------------------------\n");

    while ((rc = sqlite3_step(stmt)) == SQLITE_ROW) {
        int id = sqlite3_column_int(stmt, 0);
        const char *name = (const char*)sqlite3_column_text(stmt, 1);
        int age = sqlite3_column_int(stmt, 2);
        const char *email = (const char*)sqlite3_column_text(stmt, 3);

        printf("%-5d %-20s %-5d %-30s\n", id, name, age, email);
    }

    if (rc != SQLITE_DONE) {
        fprintf(stderr, "查询失败: %s\n", sqlite3_errmsg(db));
    }

    sqlite3_finalize(stmt);

    // 5. 关闭数据库
    sqlite3_close(db);

    printf("\n操作完成!\n");
    return 0;
}
```

### 示例2: 带错误处理的事务

```c
int safe_transaction(sqlite3 *db, int (*work)(sqlite3*)) {
    char *err = NULL;
    int rc;

    // 开始事务
    rc = sqlite3_exec(db, "BEGIN IMMEDIATE", NULL, NULL, &err);
    if (rc != SQLITE_OK) {
        fprintf(stderr, "开始事务失败: %s\n", err);
        sqlite3_free(err);
        return rc;
    }

    // 执行工作
    rc = work(db);

    if (rc == SQLITE_OK) {
        // 提交
        rc = sqlite3_exec(db, "COMMIT", NULL, NULL, &err);
        if (rc != SQLITE_OK) {
            fprintf(stderr, "提交失败: %s\n", err);
            sqlite3_free(err);
            sqlite3_exec(db, "ROLLBACK", NULL, NULL, NULL);
            return rc;
        }
    } else {
        // 回滚
        fprintf(stderr, "工作失败，回滚事务\n");
        sqlite3_exec(db, "ROLLBACK", NULL, NULL, NULL);
    }

    return rc;
}

// 使用
int do_updates(sqlite3 *db) {
    // 执行多个更新操作
    char *err = NULL;
    int rc = sqlite3_exec(db, "UPDATE users SET age = age + 1", 0, 0, &err);
    if (rc != SQLITE_OK) {
        sqlite3_free(err);
        return rc;
    }
    return SQLITE_OK;
}

// 调用
safe_transaction(db, do_updates);
```

### 示例3: 自定义函数

```c
// 注册多个自定义函数
void register_custom_functions(sqlite3 *db) {
    // 字符串反转
    sqlite3_create_function(db, "reverse", 1, SQLITE_UTF8, NULL,
                            reverse_func, NULL, NULL, NULL);

    // 字符串大写
    sqlite3_create_function(db, "my_upper", 1, SQLITE_UTF8, NULL,
                            upper_func, NULL, NULL, NULL);

    // 数字范围检查
    sqlite3_create_function(db, "in_range", 3, SQLITE_UTF8, NULL,
                            in_range_func, NULL, NULL, NULL);
}

void upper_func(sqlite3_context *ctx, int argc, sqlite3_value **argv) {
    const char *text = (const char*)sqlite3_value_text(argv[0]);
    if (text) {
        int len = strlen(text);
        char *upper = malloc(len + 1);
        for (int i = 0; i < len; i++) {
            upper[i] = toupper(text[i]);
        }
        upper[len] = '\0';
        sqlite3_result_text(ctx, upper, -1, free);
    } else {
        sqlite3_result_null(ctx);
    }
}

void in_range_func(sqlite3_context *ctx, int argc, sqlite3_value **argv) {
    int value = sqlite3_value_int(argv[0]);
    int min = sqlite3_value_int(argv[1]);
    int max = sqlite3_value_int(argv[2]);

    sqlite3_result_int(ctx, (value >= min && value <= max) ? 1 : 0);
}

// 使用:
// SELECT reverse(name) FROM users;
// SELECT my_upper(name) FROM users;
// SELECT * FROM users WHERE in_range(age, 20, 30);
```

---

## 参考资料

### 官方文档
- **官网**: https://sqlite.org/
- **C API文档**: https://sqlite.org/c3ref/intro.html
- **SQL语法**: https://sqlite.org/lang.html

### 源代码位置
- **公共API头文件**: `src/sqlite.h.in`
- **内部头文件**: `src/sqliteInt.h`
- **主要实现文件**:
  - `src/main.c` - API实现
  - `src/prepare.c` - 语句准备
  - `src/vdbeapi.c` - VDBE API
  - `src/legacy.c` - sqlite3_exec实现

### 编译时选项

可通过 `-D` 编译选项定制SQLite：

- `SQLITE_THREADSAFE`: 线程安全级别
- `SQLITE_OMIT_*`: 省略功能
- `SQLITE_ENABLE_*`: 启用功能
- `SQLITE_DEFAULT_*`: 默认值设置

完整列表: https://sqlite.org/compile.html

---

## 附录A: 常用返回码速查

| 代码 | 值 | 含义 |
|------|-----|------|
| SQLITE_OK | 0 | 成功 |
| SQLITE_ERROR | 1 | SQL错误或数据库丢失 |
| SQLITE_BUSY | 5 | 数据库文件被锁定 |
| SQLITE_LOCKED | 6 | 数据库表被锁定 |
| SQLITE_NOMEM | 7 | 内存分配失败 |
| SQLITE_READONLY | 8 | 尝试写只读数据库 |
| SQLITE_IOERR | 10 | I/O错误 |
| SQLITE_CORRUPT | 11 | 数据库磁盘映像损坏 |
| SQLITE_FULL | 13 | 数据库已满 |
| SQLITE_CANTOPEN | 14 | 无法打开数据库文件 |
| SQLITE_CONSTRAINT | 19 | 约束违反 |
| SQLITE_MISMATCH | 20 | 数据类型不匹配 |
| SQLITE_MISUSE | 21 | 库使用不当 |
| SQLITE_ROW | 100 | sqlite3_step()有行可读 |
| SQLITE_DONE | 101 | sqlite3_step()完成 |

## 附录B: 性能优化检查清单

- [ ] 使用WAL模式: `PRAGMA journal_mode=WAL`
- [ ] 设置合适的缓存大小: `PRAGMA cache_size`
- [ ] 使用预编译语句并重用
- [ ] 使用事务包装批量操作
- [ ] 创建合适的索引
- [ ] 使用`PRAGMA optimize`定期优化
- [ ] 考虑使用内存映射I/O
- [ ] 使用`SQLITE_TRANSIENT`避免不必要的复制
- [ ] 定期`VACUUM`清理碎片
- [ ] 使用`ANALYZE`更新统计信息

---

**文档版本**: 1.0
**基于SQLite源代码**: /home/user/sqlite
**最后更新**: 2025
**作者**: SQLite源码分析
