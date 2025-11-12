# SQLite 设计与实现分析

## 目录

1. [架构概述](#架构概述)
2. [核心模块详解](#核心模块详解)
3. [关键数据结构](#关键数据结构)
4. [SQL执行流程](#sql执行流程)
5. [存储引擎](#存储引擎)
6. [事务与并发控制](#事务与并发控制)
7. [查询优化器](#查询优化器)
8. [虚拟机VDBE](#虚拟机vdbe)
9. [操作系统接口VFS](#操作系统接口vfs)
10. [内存管理](#内存管理)
11. [文件格式](#文件格式)
12. [扩展机制](#扩展机制)

---

## 架构概述

### 整体架构

SQLite 采用分层模块化架构设计，从上到下分为以下几层：

```
┌─────────────────────────────────────────────────┐
│          SQL Interface (公共API)                │
│         sqlite3_open, exec, prepare等           │
├─────────────────────────────────────────────────┤
│            Tokenizer & Parser                   │
│        词法分析 → 语法分析 (Lemon LALR)         │
├─────────────────────────────────────────────────┤
│          Code Generator (查询优化)              │
│         WHERE优化、索引选择、VDBE代码生成       │
├─────────────────────────────────────────────────┤
│      Virtual Machine (VDBE字节码解释器)         │
│           执行预编译的字节码程序                 │
├─────────────────────────────────────────────────┤
│         B-Tree (存储引擎/页面管理)              │
│        表和索引的B+树结构、游标操作             │
├─────────────────────────────────────────────────┤
│      Pager (页缓存、事务、锁管理)               │
│         ACID保证、WAL、回滚日志                 │
├─────────────────────────────────────────────────┤
│        OS Interface (VFS虚拟文件系统)           │
│        平台抽象层：Unix、Windows、自定义         │
└─────────────────────────────────────────────────┘
```

### 代码组织

**源代码目录**: `/home/user/sqlite/src/`

核心代码文件超过160个，总计约12.2万行代码。主要模块：

| 模块 | 文件数 | 代码行数 | 主要文件 |
|------|--------|----------|----------|
| 解析器 | 7 | 16,976 | parse.y, tokenize.c, build.c |
| VDBE | 8 | 23,534 | vdbe.c, vdbeaux.c, vdbeapi.c |
| 查询优化 | 8 | 22,336 | where.c, select.c, expr.c |
| B-Tree | 3 | 12,113 | btree.c, btreeInt.h |
| Pager | 4 | 10,269 | pager.c, wal.c |
| OS接口 | 6 | 16,906 | os_unix.c, os_win.c, os.c |
| API层 | 7 | 6,759 | main.c, prepare.c, legacy.c |

---

## 核心模块详解

### 1. 词法和语法分析 (Tokenizer & Parser)

#### 词法分析器 (Tokenizer)

**文件**: `src/tokenize.c` (约1,936行)

**功能**:
- 将SQL文本分解为token流
- 识别关键字、标识符、运算符、字面量
- 处理注释和空白字符
- 支持UTF-8编码

**核心函数**:
```c
// 位置: src/tokenize.c
int sqlite3GetToken(const unsigned char *z, int *tokenType);
int sqlite3RunParser(Parse *pParse, const char *zSql);
```

**Token类型** (部分):
```c
#define TK_SEMI      1    // ;
#define TK_EXPLAIN   2    // EXPLAIN
#define TK_QUERY     3    // QUERY
#define TK_PLAN      4    // PLAN
#define TK_SELECT    22   // SELECT
#define TK_FROM      23   // FROM
#define TK_WHERE     24   // WHERE
// ... 更多token定义在parse.h中
```

#### 语法分析器 (Parser)

**文件**: `src/parse.y` (约4,155行) → 生成 `parse.c`

**解析器生成器**: Lemon LALR(1)
- **工具源码**: `tool/lemon.c`
- **模板**: `tool/lempar.c`

**特点**:
- 相比Yacc/Bison更快、线程安全
- 更好的错误恢复
- 生成可重入的解析器

**语法规则示例**:
```yacc
// 位置: src/parse.y

cmd ::= SELECT distinct(D) selcollist(W) from(X) where_opt(Y)
        groupby_opt(P) having_opt(Q) orderby_opt(Z) limit_opt(L). {
  /* 构建Select结构体 */
  Select *pSelect = sqlite3SelectNew(pParse,W,X,Y,P,Q,Z,D,L);
  sqlite3Select(pParse, pSelect, &dest);
  sqlite3SelectDelete(pParse->db, pSelect);
}

expr(A) ::= expr(X) PLUS expr(Y).  {A = sqlite3ExprNew(TK_PLUS,X,Y);}
expr(A) ::= expr(X) MINUS expr(Y). {A = sqlite3ExprNew(TK_MINUS,X,Y);}
```

**AST构建**:

解析器构建抽象语法树，主要节点类型：
- `Select`: SELECT语句
- `Expr`: 表达式
- `Table`: 表定义
- `Index`: 索引定义
- `Trigger`: 触发器
- `SrcList`: FROM子句的表列表

---

### 2. 代码生成器 (Code Generator)

**主要文件**:
- `src/select.c` (9,060行) - SELECT语句
- `src/insert.c` (2,166行) - INSERT语句
- `src/update.c` (2,120行) - UPDATE语句
- `src/delete.c` (1,324行) - DELETE语句
- `src/where.c` (7,721行) - WHERE子句优化

**核心结构**: `Parse`

```c
// 位置: src/sqliteInt.h
struct Parse {
  sqlite3 *db;           // 数据库连接
  char *zErrMsg;         // 错误消息
  Vdbe *pVdbe;          // 正在生成的虚拟机
  int rc;                // 返回码
  u8 colNamesSet;        // 列名是否已设置
  u8 explain;            // EXPLAIN标志
  int nMem;              // 内存单元数
  int nTab;              // 表游标数
  Token sLastToken;      // 最后一个token
  Table *pNewTable;      // CREATE TABLE时的表
  Trigger *pNewTrigger;  // CREATE TRIGGER时的触发器
  const char *zTail;     // SQL文本剩余部分
  TriggerPrg *pTriggerPrg; // 触发器程序
  With *pWith;           // WITH子句
  // ... 更多字段
};
```

**代码生成流程**:

1. **语义分析**: 检查表、列是否存在，类型是否匹配
2. **查询优化**: WHERE子句优化，索引选择
3. **代码生成**: 生成VDBE字节码指令

**示例** - SELECT生成:

```c
// 位置: src/select.c
int sqlite3Select(
  Parse *pParse,         // 解析上下文
  Select *p,             // SELECT语句AST
  SelectDest *pDest      // 结果输出目标
)
```

---

### 3. 虚拟数据库引擎 (VDBE)

**Virtual Database Engine** - SQLite的核心执行引擎

#### 架构设计

VDBE是一个基于寄存器的虚拟机，执行编译后的字节码程序。

**主要文件**:
- `src/vdbe.c` (9,321行) - 主解释器
- `src/vdbeaux.c` (4,810行) - 辅助函数
- `src/vdbeapi.c` (2,038行) - API接口
- `src/vdbemem.c` (1,879行) - 内存值操作
- `src/vdbeInt.h` (713行) - 内部数据结构

#### 核心数据结构

**Vdbe结构**:
```c
// 位置: src/vdbeInt.h
struct Vdbe {
  sqlite3 *db;            // 数据库连接
  Vdbe *pPrev, *pNext;   // 链表
  Parse *pParse;          // 解析上下文
  int nMem;               // 内存单元数
  int nCursor;            // 游标数
  u32 magic;              // 魔数
  int pc;                 // 程序计数器
  int rc;                 // 返回码
  i16 nResColumn;         // 结果列数
  u16 nOp;                // 指令数
  Mem *aMem;              // 内存单元数组
  Mem *apArg[5];          // 参数数组
  Mem *aColName;          // 列名
  VdbeCursor **apCsr;     // 游标数组
  Op *aOp;                // 指令数组
  // ... 更多字段
};
```

**内存单元 (Mem)**:
```c
// 位置: src/vdbeInt.h
struct Mem {
  union MemValue {
    double r;           // REAL值
    i64 i;              // INTEGER值
    int nZero;          // 额外的零字节数
    FuncDef *pDef;      // 函数定义
    RowSet *pRowSet;    // 行集
  } u;
  char *z;              // 字符串/BLOB指针
  int n;                // 字符串/BLOB长度
  u16 flags;            // 类型标志
  u8 enc;               // 编码
  u8 eSubtype;          // 子类型
  // ... 更多字段
};
```

**标志位**:
```c
#define MEM_Null      0x0001   // NULL值
#define MEM_Str       0x0002   // 字符串
#define MEM_Int       0x0004   // 整数
#define MEM_Real      0x0008   // 浮点数
#define MEM_Blob      0x0010   // BLOB
#define MEM_RowSet    0x0020   // 行集
#define MEM_Frame     0x0040   // VdbeFrame对象
#define MEM_Static    0x1000   // 静态数据
#define MEM_Ephem     0x2000   // 临时数据
```

#### 指令集

**指令结构**:
```c
// 位置: src/vdbeInt.h
struct Op {
  u8 opcode;           // 操作码
  signed char p4type;  // P4参数类型
  u16 p5;              // 第5个参数
  int p1;              // 第1个参数
  int p2;              // 第2个参数
  int p3;              // 第3个参数
  union p4union {      // 第4个参数（联合体）
    int i;
    void *p;
    char *z;
    i64 *pI64;
    double *pReal;
    FuncDef *pFunc;
    CollSeq *pColl;
    Mem *pMem;
    VdbeFunc *pVdbeFunc;
    KeyInfo *pKeyInfo;
  } p4;
  char *zComment;      // 注释（仅调试模式）
};
```

**常用操作码** (部分，位置: src/vdbe.c):

| 操作码 | 说明 | 参数 |
|--------|------|------|
| **Init** | 初始化程序 | P2=跳转地址 |
| **Goto** | 无条件跳转 | P2=目标地址 |
| **If** | 条件跳转 | P1=寄存器, P2=地址 |
| **Integer** | 加载整数 | P1=值, P2=目标寄存器 |
| **String8** | 加载字符串 | P2=目标寄存器, P4=字符串 |
| **Null** | 加载NULL | P2=目标寄存器 |
| **OpenRead** | 打开读游标 | P1=游标号, P2=根页号 |
| **OpenWrite** | 打开写游标 | P1=游标号, P2=根页号 |
| **SeekGE** | 查找>=键的行 | P1=游标, P2=跳转地址, P3=键寄存器 |
| **SeekRowid** | 查找ROWID | P1=游标, P2=跳转地址, P3=ROWID寄存器 |
| **Column** | 读取列值 | P1=游标, P2=列号, P3=目标寄存器 |
| **Rowid** | 读取ROWID | P1=游标, P2=目标寄存器 |
| **Insert** | 插入行 | P1=游标, P2=键寄存器, P3=数据寄存器 |
| **Delete** | 删除行 | P1=游标 |
| **ResultRow** | 输出结果行 | P1=起始寄存器, P2=列数 |
| **Halt** | 停止执行 | P1=错误码 |
| **Transaction** | 开始事务 | P1=数据库号, P2=写标志 |
| **Add** | 加法 | P1=寄存器1, P2=寄存器2, P3=结果寄存器 |
| **Multiply** | 乘法 | 同上 |
| **Function** | 调用函数 | P1=参数数, P2=起始寄存器, P3=结果寄存器, P4=函数定义 |

**示例程序** - `SELECT x FROM t WHERE x > 10`:

```
addr  opcode         p1    p2    p3    p4             p5  comment
----  -------------  ----  ----  ----  -------------  --  -------------
0     Init           0     12    0                    00
1     OpenRead       0     2     0     1              00
2     Rewind         0     10    0                    00
3     Column         0     0     1                    00
4     Integer        10    2     0                    00
5     Gt             2     9     1                    6e
6     Column         0     0     3                    00
7     ResultRow      3     1     0                    00
8     Goto           0     3     0                    00
9     Next           0     3     0                    01
10    Halt           0     0     0                    00
11    Transaction    0     0     1     0              01
12    Goto           0     1     0                    00
```

**执行流程**:
```c
// 位置: src/vdbe.c
int sqlite3VdbeExec(Vdbe *p) {
  Op *aOp = p->aOp;        // 指令数组
  Op *pOp;                 // 当前指令
  int rc = SQLITE_OK;
  Mem *aMem = p->aMem;     // 内存单元数组

  for(pOp=&aOp[p->pc]; 1; pOp++) {
    switch(pOp->opcode) {
      case OP_Goto: {
        p->pc = pOp->p2 - 1;
        break;
      }
      case OP_Integer: {
        aMem[pOp->p2].flags = MEM_Int;
        aMem[pOp->p2].u.i = pOp->p1;
        break;
      }
      // ... 处理每个操作码
      case OP_Halt: {
        p->rc = pOp->p1;
        return SQLITE_ROW;
      }
    }
  }
}
```

---

### 4. B-Tree存储引擎

#### 概述

SQLite使用B+树作为底层存储结构，所有表和索引都是B+树。

**文件**: `src/btree.c` (11,544行) - 核心实现

#### 页面结构

SQLite数据库文件被分为固定大小的页面（通常512-65536字节，默认4096）。

**页面类型**:
1. **锁定字节页** (Lock-byte page, 页1)
2. **模式页** (Schema page) - 包含数据库头
3. **自由列表页** (Freelist pages)
4. **B-树页**:
   - 表B-树内部页
   - 表B-树叶子页
   - 索引B-树内部页
   - 索引B-树叶子页
5. **溢出页** (Payload overflow pages)
6. **指针映射页** (Pointer map pages, 仅自动VACUUM)

**数据库文件头** (位置: 页1的前100字节):

```c
// 位置: src/btree.c
// 偏移  大小  说明
//   0    16   头字符串: "SQLite format 3\000"
//  16     2   页大小（字节）
//  18     1   文件格式写版本
//  19     1   文件格式读版本
//  20     1   页末保留字节数
//  21     1   最大嵌入payload分数
//  22     1   最小嵌入payload分数
//  23     1   叶子payload分数
//  24     4   文件更改计数器
//  28     4   数据库大小（页数）
//  32     4   第一个自由列表页
//  36     4   自由列表页总数
//  40     4   模式cookie
//  44     4   模式格式号
//  48     4   默认页缓存大小
//  52     4   最大B-树页号（自动VACUUM/增量VACUUM）
//  56     4   数据库文本编码
//  60     4   用户版本
//  64     4   增量VACUUM模式
//  68     4   应用程序ID
//  72    20   保留
//  92     4   版本有效号
//  96     4   SQLite版本号
```

#### B-Tree数据结构

**BtShared** - 共享B-树信息:
```c
// 位置: src/btreeInt.h
struct BtShared {
  Pager *pPager;        // 页面缓存
  sqlite3 *db;          // 数据库连接
  BtCursor *pCursor;    // 游标链表
  MemPage *pPage1;      // 第一页（模式页）
  u8 openFlags;         // 打开标志
  u8 autoVacuum;        // 自动VACUUM模式
  u8 incrVacuum;        // 增量VACUUM模式
  u16 maxLocal;         // 最大本地payload
  u16 minLocal;         // 最小本地payload
  u16 maxLeaf;          // 最大叶子payload
  u16 minLeaf;          // 最小叶子payload
  u32 pageSize;         // 页大小
  u32 usableSize;       // 可用页大小
  int nTransaction;     // 事务深度
  u32 nPage;            // 页数
  // ... 更多字段
};
```

**BtCursor** - B-树游标:
```c
// 位置: src/btreeInt.h
struct BtCursor {
  Btree *pBtree;           // B-树
  BtShared *pBt;           // 共享信息
  BtCursor *pNext;         // 下一个游标
  Pgno *aOverflow;         // 溢出页数组
  CellInfo info;           // 当前单元信息
  i64 nKey;                // 键值
  u8 curFlags;             // 标志
  u8 eState;               // 状态
  u8 hints;                // 提示
  i8 iPage;                // 页栈索引
  u8 curPagerFlags;        // Pager标志
  struct KeyInfo *pKeyInfo; // 键信息（索引）
  Pgno pgnoRoot;           // 根页号
  i16 aiIdx[BTCURSOR_MAX_DEPTH]; // 每层的索引
  MemPage *apPage[BTCURSOR_MAX_DEPTH]; // 页栈
};
```

**MemPage** - 内存中的页:
```c
// 位置: src/btreeInt.h
struct MemPage {
  u8 isInit;           // 是否已初始化
  u8 nOverflow;        // 溢出单元数
  u16 intKey;          // 是否使用整数键
  u16 intKeyLeaf;      // 是否是整数键叶子页
  Pgno pgno;           // 页号
  u8 leaf;             // 是否是叶子页
  u8 hdrOffset;        // 页头偏移
  u8 childPtrSize;     // 子指针大小
  u16 maxLocal;        // 最大本地payload
  u16 minLocal;        // 最小本地payload
  u16 cellOffset;      // 单元内容区偏移
  u16 nFree;           // 未分配字节数
  u16 nCell;           // 单元数
  u16 maskPage;        // 页掩码
  BtShared *pBt;       // B-树
  u8 *aData;           // 页数据指针
  DbPage *pDbPage;     // Pager页
};
```

#### 核心操作

**打开游标**:
```c
// 位置: src/btree.c
int sqlite3BtreeCursor(
  Btree *p,              // B-树
  int iTable,            // 表号（根页号）
  int wrFlag,            // 写标志
  struct KeyInfo *pKeyInfo, // 键信息（索引）
  BtCursor *pCur         // 游标
);
```

**移动游标**:
```c
int sqlite3BtreeFirst(BtCursor*, int *pRes);      // 移到第一行
int sqlite3BtreeLast(BtCursor*, int *pRes);       // 移到最后一行
int sqlite3BtreeNext(BtCursor*, int flags);       // 移到下一行
int sqlite3BtreePrevious(BtCursor*, int flags);   // 移到上一行
int sqlite3BtreeMovetoUnpacked(BtCursor*, UnpackedRecord *pIdxKey,
                               i64 intKey, int bias, int *pRes);
```

**读写数据**:
```c
int sqlite3BtreeKey(BtCursor*, u32 offset, u32 amt, void *pBuf);
int sqlite3BtreeData(BtCursor*, u32 offset, u32 amt, void *pBuf);
const void *sqlite3BtreePayloadFetch(BtCursor*, u32 *pAmt);
int sqlite3BtreeInsert(BtCursor*, const BtreePayload *pPayload,
                       int flags, int seekResult);
int sqlite3BtreeDelete(BtCursor*, u8 flags);
```

**B+树特性**:

1. **所有数据在叶子节点**: 内部节点只存储键和指针
2. **叶子节点链接**: 支持范围扫描
3. **自平衡**: 保证O(log n)复杂度
4. **可变长记录**: 支持溢出页

---

### 5. Pager - 页面缓存和事务管理

#### 概述

Pager模块负责：
- 页面缓存管理
- 事务ACID保证
- 并发控制（锁）
- 崩溃恢复

**文件**:
- `src/pager.c` (7,834行) - 主实现
- `src/wal.c` (4,621行) - WAL实现

#### 核心数据结构

**Pager**:
```c
// 位置: src/pager.c
struct Pager {
  sqlite3_vfs *pVfs;      // OS接口
  u8 exclusiveMode;       // 排他模式标志
  u8 journalMode;         // 日志模式
  u8 useJournal;          // 是否使用日志
  u8 noSync;              // 不同步标志
  u8 fullSync;            // 完全同步标志
  u8 syncFlags;           // 同步标志
  u8 walSyncFlags;        // WAL同步标志
  u8 tempFile;            // 是否是临时文件
  u8 readOnly;            // 只读标志
  u8 memDb;               // 内存数据库标志
  u8 eState;              // 当前状态
  u32 dbSize;             // 数据库大小（页数）
  u32 dbOrigSize;         // 原始大小
  u32 dbFileSize;         // 文件大小
  i64 journalOff;         // 日志偏移
  i64 journalHdr;         // 日志头偏移
  sqlite3_file *fd;       // 数据库文件
  sqlite3_file *jfd;      // 日志文件
  sqlite3_file *sjfd;     // 子日志文件
  Wal *pWal;              // WAL对象
  char *zJournal;         // 日志文件名
  PCache *pPCache;        // 页面缓存
  // ... 更多字段
};
```

#### 事务状态机

```
PAGER_OPEN (0)
  ↓ 开始读
PAGER_READER (1)
  ↓ 开始写
PAGER_WRITER_LOCKED (2)
  ↓ 修改页面
PAGER_WRITER_CACHEMOD (3)
  ↓ 准备提交
PAGER_WRITER_DBMOD (4)
  ↓ 完成
PAGER_WRITER_FINISHED (5)
  ↓ 提交/回滚
PAGER_OPEN (0)
```

#### 日志模式

**1. Rollback Journal** (回滚日志):

```
开始写事务:
1. 创建日志文件
2. 写入日志头
3. 修改页面前，先写入原始页到日志
4. 修改数据库页面

提交:
1. 刷新所有脏页到磁盘
2. 删除日志文件

回滚:
1. 从日志恢复原始页面
2. 删除日志文件
```

**2. Write-Ahead Log (WAL)**:

WAL模式性能更好，支持并发读写。

**文件**: `src/wal.c`

**WAL结构**:
```c
struct Wal {
  sqlite3_vfs *pVfs;         // VFS
  sqlite3_file *pDbFd;       // 数据库文件
  sqlite3_file *pWalFd;      // WAL文件
  u32 iCallback;             // 回调阈值
  i64 mxWalSize;             // WAL最大大小
  int nWiData;               // WAL索引数据大小
  u32 szPage;                // 数据库页大小
  i16 readLock;              // 读锁索引
  u8 syncFlags;              // 同步标志
  u8 exclusiveMode;          // 锁模式
  volatile WalCkptInfo *pInfo; // 检查点信息
  WalIndexHdr hdr;           // WAL索引头
  // ... 更多字段
};
```

**WAL优势**:
- 写操作只追加，不覆盖
- 多个读者可以并发读
- 一个写者可以与读者并发
- 更好的性能

**检查点** (Checkpoint):
```c
// 将WAL内容合并回主数据库
int sqlite3WalCheckpoint(
  Wal *pWal,
  int eMode,
  int (*xBusy)(void*),
  void *pBusyArg,
  int sync_flags,
  u8 *zBuf
);
```

#### 锁机制

SQLite使用5级锁：

```
UNLOCKED (0)     无锁
  ↓
SHARED (1)       共享读锁，多个连接可以同时持有
  ↓
RESERVED (2)     意图写锁，只有一个连接可以持有
  ↓
PENDING (3)      准备排他锁，阻止新的共享锁
  ↓
EXCLUSIVE (4)    排他写锁，独占访问
```

**锁字节** (位置: src/os_unix.c, src/os_win.c):

```
字节偏移         锁类型
1073741824      PENDING
1073741825      RESERVED
1073741826      SHARED (第一个)
...
1073742335      SHARED (最后一个，共510个)
```

---

## 查询优化器

### WHERE子句优化

**文件**: `src/where.c` (7,721行)

查询优化器是SQLite最复杂的部分之一。

#### 核心结构

**WhereInfo**:
```c
// 位置: src/whereInt.h
struct WhereInfo {
  Parse *pParse;            // 解析上下文
  SrcList *pTabList;        // FROM子句表列表
  ExprList *pOrderBy;       // ORDER BY子句
  ExprList *pResultSet;     // 结果集列
  Expr *pWhere;             // WHERE子句
  int aiCurOnePass[2];      // 一次性扫描游标
  int iContinue;            // 继续地址
  int iBreak;               // 中断地址
  int savedNQueryLoop;      // 保存的查询循环数
  u16 wctrlFlags;           // 标志
  u8 nLevel;                // 嵌套循环层数
  i8 nOBSat;                // ORDER BY满足层数
  u8 eOnePass;              // 一次性扫描类型
  u8 eDistinct;             // DISTINCT处理
  WhereLevel a[1];          // 各层信息
};
```

**WhereLevel**:
```c
struct WhereLevel {
  int iLeftJoin;        // 左连接标志
  int iTabCur;          // 表游标
  int iIdxCur;          // 索引游标
  int addrBrk;          // 中断地址
  int addrNxt;          // 继续地址
  int addrSkip;         // 跳过地址
  Expr *pWhere;         // WHERE子句
  WhereTerm **aExpr;    // 约束表达式
  struct WherePlan {
    u32 wsFlags;        // WHERE_* 标志
    u16 nEq;            // 相等约束数
    union {
      int *aiAddrVisited; // 访问地址
    } u;
  } plan;
  // ... 更多字段
};
```

#### 优化策略

**1. 索引选择**:

```c
// 位置: src/where.c
static int whereLoopAddBtree(
  WhereLoopBuilder *pBuilder,  // 构建器
  Bitmask mPrereq              // 前置条件
)
```

评分系统选择最优索引：
- 评估每个可用索引的成本
- 考虑覆盖索引
- 考虑排序避免
- 选择成本最低的方案

**2. 连接顺序优化**:

```c
// 使用动态规划或贪心算法确定最优连接顺序
static int wherePathSolver(WhereInfo *pWInfo, LogEst nRowEst);
```

**3. 表达式优化**:

- 常量折叠
- 公共子表达式消除
- 代数简化
- 短路求值

**4. 查询重写**:

- 子查询扁平化
- OR → IN 转换
- BETWEEN 展开

**示例**:

```sql
SELECT * FROM t1, t2
WHERE t1.a = t2.b
  AND t1.c > 10
  AND t2.d = 'foo'
ORDER BY t1.e;
```

优化器考虑：
1. 使用哪个索引？
   - t1(c), t1(a), t1(e)
   - t2(b), t2(d)
2. 连接顺序？
   - t1 → t2
   - t2 → t1
3. 是否可以用索引满足ORDER BY？
4. 是否可以用覆盖索引避免回表？

---

## 操作系统接口 (VFS)

### 虚拟文件系统

SQLite通过VFS层抽象操作系统功能，实现跨平台。

**文件**:
- `src/os.c` (287行) - VFS注册和管理
- `src/os_unix.c` (8,588行) - Unix实现
- `src/os_win.c` (6,801行) - Windows实现

#### VFS结构

```c
// 位置: src/sqlite.h.in
struct sqlite3_vfs {
  int iVersion;            // 结构版本
  int szOsFile;            // sqlite3_file大小
  int mxPathname;          // 最大路径长度
  sqlite3_vfs *pNext;      // 下一个VFS
  const char *zName;       // VFS名称
  void *pAppData;          // 应用数据

  // 方法指针
  int (*xOpen)(sqlite3_vfs*, const char *zName, sqlite3_file*,
               int flags, int *pOutFlags);
  int (*xDelete)(sqlite3_vfs*, const char *zName, int syncDir);
  int (*xAccess)(sqlite3_vfs*, const char *zName, int flags, int *pResOut);
  int (*xFullPathname)(sqlite3_vfs*, const char *zName, int nOut, char *zOut);
  void *(*xDlOpen)(sqlite3_vfs*, const char *zFilename);
  void (*xDlError)(sqlite3_vfs*, int nByte, char *zErrMsg);
  void (*(*xDlSym)(sqlite3_vfs*,void*, const char *zSymbol))(void);
  void (*xDlClose)(sqlite3_vfs*, void*);
  int (*xRandomness)(sqlite3_vfs*, int nByte, char *zOut);
  int (*xSleep)(sqlite3_vfs*, int microseconds);
  int (*xCurrentTime)(sqlite3_vfs*, double*);
  int (*xGetLastError)(sqlite3_vfs*, int, char *);
  // ... 更多方法（v2, v3）
};
```

#### 文件对象

```c
// 位置: src/sqlite.h.in
struct sqlite3_file {
  const struct sqlite3_io_methods *pMethods;  // 方法表
};

struct sqlite3_io_methods {
  int iVersion;
  int (*xClose)(sqlite3_file*);
  int (*xRead)(sqlite3_file*, void*, int iAmt, sqlite3_int64 iOfst);
  int (*xWrite)(sqlite3_file*, const void*, int iAmt, sqlite3_int64 iOfst);
  int (*xTruncate)(sqlite3_file*, sqlite3_int64 size);
  int (*xSync)(sqlite3_file*, int flags);
  int (*xFileSize)(sqlite3_file*, sqlite3_int64 *pSize);
  int (*xLock)(sqlite3_file*, int);
  int (*xUnlock)(sqlite3_file*, int);
  int (*xCheckReservedLock)(sqlite3_file*, int *pResOut);
  int (*xFileControl)(sqlite3_file*, int op, void *pArg);
  int (*xSectorSize)(sqlite3_file*);
  int (*xDeviceCharacteristics)(sqlite3_file*);
  // ... 更多方法
};
```

#### Unix实现

**关键函数** (位置: src/os_unix.c):

```c
// Unix文件结构
typedef struct unixFile unixFile;
struct unixFile {
  sqlite3_io_methods const *pMethod;  // 方法表
  sqlite3_vfs *pVfs;                  // VFS
  unixInodeInfo *pInode;              // Inode信息
  int h;                              // 文件描述符
  unsigned char eFileLock;            // 锁状态
  unsigned short int ctrlFlags;       // 控制标志
  int lastErrno;                      // 最后错误码
  // ... 更多字段
};

// 打开文件
static int unixOpen(
  sqlite3_vfs *pVfs,
  const char *zPath,
  sqlite3_file *pFile,
  int flags,
  int *pOutFlags
);

// 读文件
static int unixRead(
  sqlite3_file *id,
  void *pBuf,
  int amt,
  sqlite3_int64 offset
);

// 写文件
static int unixWrite(
  sqlite3_file *id,
  const void *pBuf,
  int amt,
  sqlite3_int64 offset
);

// 文件锁
static int unixLock(sqlite3_file *id, int eFileLock);
```

#### 自定义VFS

可以注册自定义VFS实现特殊需求：

```c
sqlite3_vfs *pVfs = sqlite3_vfs_find(NULL);  // 获取默认VFS
sqlite3_vfs myVfs = *pVfs;                    // 复制
myVfs.zName = "my-vfs";
myVfs.xOpen = my_open;  // 自定义打开

sqlite3_vfs_register(&myVfs, 0);

// 使用自定义VFS
sqlite3_open_v2("test.db", &db,
                SQLITE_OPEN_READWRITE, "my-vfs");
```

---

## 内存管理

### 内存分配器

SQLite支持5种内存分配器：

**文件**: `src/malloc.c`, `src/mem*.c`

#### 默认分配器

```c
// 位置: src/malloc.c
void *sqlite3Malloc(u64 n);
void *sqlite3MallocZero(u64 n);
void *sqlite3Realloc(void *pOld, u64 n);
void sqlite3Free(void *p);
u64 sqlite3MallocSize(void *p);
```

#### 内存统计

```c
sqlite3_int64 sqlite3_memory_used(void);
sqlite3_int64 sqlite3_memory_highwater(int resetFlag);
```

#### 自定义分配器

```c
typedef struct sqlite3_mem_methods {
  void *(*xMalloc)(int);
  void (*xFree)(void*);
  void *(*xRealloc)(void*,int);
  int (*xSize)(void*);
  int (*xRoundup)(int);
  int (*xInit)(void*);
  void (*xShutdown)(void*);
  void *pAppData;
} sqlite3_mem_methods;

int sqlite3_config(SQLITE_CONFIG_MALLOC, &my_mem_methods);
```

#### 临时内存

```c
// 位置: src/vdbemem.c
void *sqlite3DbMallocRaw(sqlite3 *db, u64 n);
void *sqlite3DbMallocZero(sqlite3 *db, u64 n);
void *sqlite3DbRealloc(sqlite3 *db, void *p, u64 n);
void sqlite3DbFree(sqlite3 *db, void *p);
```

---

## 文件格式

### 数据库文件结构

```
┌────────────────────────────────────┐
│  Database Header (100 bytes)      │  页1
├────────────────────────────────────┤
│  Schema B-Tree (sqlite_master)    │
└────────────────────────────────────┘
┌────────────────────────────────────┐
│  Table B-Tree Pages                │  页2-N
├────────────────────────────────────┤
│  Index B-Tree Pages                │
├────────────────────────────────────┤
│  Overflow Pages                    │
├────────────────────────────────────┤
│  Freelist Pages                    │
└────────────────────────────────────┘
```

### B-树页格式

**内部节点页**:
```
┌────────────────────┐
│  Page Header (8)   │  页类型、第一个自由块、单元数等
├────────────────────┤
│  Cell Pointer Array│  指向各单元的指针数组
├────────────────────┤
│  Unallocated Space │  未分配空间
├────────────────────┤
│  Cell Content Area │  单元内容（从页末向前增长）
└────────────────────┘
```

**叶子节点页** (类似，但无子指针):
```
┌────────────────────┐
│  Page Header (8)   │
├────────────────────┤
│  Cell Pointer Array│
├────────────────────┤
│  Unallocated Space │
├────────────────────┤
│  Cell Content Area │
└────────────────────┘
```

### Record格式

表行存储为record格式：

```
┌──────────────────┐
│ Header Size      │  变长整数
├──────────────────┤
│ Serial Type 1    │  列1的类型
│ Serial Type 2    │  列2的类型
│ ...              │
├──────────────────┤
│ Column 1 Data    │
│ Column 2 Data    │
│ ...              │
└──────────────────┘
```

**Serial Types**:
- 0: NULL
- 1-6: 整数（1-6字节）
- 7: 浮点数（8字节）
- 8: 整数0
- 9: 整数1
- 10,11: 内部使用
- N≥12且偶数: BLOB，长度(N-12)/2
- N≥13且奇数: 字符串，长度(N-13)/2

---

## 扩展机制

### 扩展模块

**位置**: `ext/` 目录

主要扩展：

1. **FTS5** - 全文搜索 (ext/fts5/)
2. **RTREE** - R树空间索引 (ext/rtree/)
3. **JSON1** - JSON函数 (ext/misc/json1.c)
4. **Session** - 变更跟踪 (ext/session/)
5. **ICU** - 国际化支持 (ext/icu/)

### 可加载扩展

```c
int sqlite3_load_extension(
  sqlite3 *db,
  const char *zFile,
  const char *zProc,
  char **pzErrMsg
);

int sqlite3_enable_load_extension(sqlite3 *db, int onoff);
```

**扩展入口**:
```c
#ifdef _WIN32
__declspec(dllexport)
#endif
int sqlite3_extension_init(
  sqlite3 *db,
  char **pzErrMsg,
  const sqlite3_api_routines *pApi
)
{
  SQLITE_EXTENSION_INIT2(pApi);

  // 注册函数、虚拟表等
  sqlite3_create_function(db, "my_func", 1, SQLITE_UTF8, 0,
                          my_func_impl, 0, 0);

  return SQLITE_OK;
}
```

---

## 总结

### 设计亮点

1. **无服务器架构**: 简化部署和管理
2. **单文件数据库**: 便于备份和分发
3. **零配置**: 开箱即用
4. **跨平台**: 统一的C代码库
5. **自包含**: 最少外部依赖
6. **可靠性**: 广泛的测试覆盖
7. **公共域**: 无许可证限制

### 性能优化技术

1. **B+树索引**: O(log n)查找
2. **页面缓存**: 减少磁盘I/O
3. **WAL模式**: 提高并发和性能
4. **查询优化器**: 智能执行计划
5. **预编译语句**: 重用执行计划
6. **内存映射I/O**: 减少系统调用
7. **批量事务**: 减少同步开销

### 可靠性保证

1. **ACID事务**: 原子性、一致性、隔离性、持久性
2. **崩溃恢复**: 回滚日志/WAL
3. **完整性检查**: PRAGMA integrity_check
4. **锁机制**: 防止并发冲突
5. **页面校验**: 检测损坏

### 代码质量

1. **测试覆盖**: 100% MC/DC覆盖
2. **静态分析**: 无警告编译
3. **模糊测试**: 发现边界情况
4. **文档完善**: 详细的API文档
5. **向后兼容**: 稳定的文件格式

---

## 参考资料

### 源代码文件映射

| 功能 | 主要文件 | 行数 |
|------|----------|------|
| 公共API | src/main.c, src/legacy.c | ~2,000 |
| 词法分析 | src/tokenize.c | ~1,900 |
| 语法分析 | src/parse.y → parse.c | ~4,200 |
| 代码生成 | src/select.c, where.c | ~16,800 |
| VDBE | src/vdbe.c, vdbeaux.c | ~14,100 |
| B-Tree | src/btree.c | ~11,500 |
| Pager | src/pager.c | ~7,800 |
| WAL | src/wal.c | ~4,600 |
| VFS | src/os_unix.c, os_win.c | ~15,400 |

### 官方资源

- **架构文档**: https://sqlite.org/arch.html
- **文件格式**: https://sqlite.org/fileformat2.html
- **VDBE操作码**: https://sqlite.org/opcode.html
- **查询规划器**: https://sqlite.org/optoverview.html
- **原子提交**: https://sqlite.org/atomiccommit.html

### 编译构建

```bash
# 配置
./configure --enable-all --enable-debug

# 编译amalgamation
make sqlite3.c

# 编译命令行工具
make sqlite3

# 运行测试
make test
```

---

**文档版本**: 1.0
**基于源代码**: /home/user/sqlite
**最后更新**: 2025
**作者**: SQLite源码深度分析
