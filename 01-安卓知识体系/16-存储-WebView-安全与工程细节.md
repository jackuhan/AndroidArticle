# 16 | 本地存储、数据库、WebView、安全与工程细节专题

> 面向资深 Android 工程师的深度干货。覆盖「高频但易被忽略」的八大工程细节专题：本地存储体系、数据库、WebView 与 Hybrid、安全与加固、权限体系、屏幕适配、序列化、注解与反射。
> 源文档：`AndroidArticle/安卓文章汇总/08-Framework源码/常用类/SharedPreference剥皮抽筋.md`、`04-Database/**`、`07-源码/DsBridge原理分析.md`、`07-源码/权限分享材料.md`、`07-源码/apt实现.md`、`09-性能优化/01-Optimization/11-ProGuard.md`、`09-Security.md`、`03-Android-UI/SystemUI/屏幕适配.md`、`notes/Java/**`。
> 文中 `[补充]` 标记为源文档未覆盖、但工程上确定正确的内容。

---

## 一、本地存储体系：SharedPreferences 到 DataStore / MMKV

### 1.1 存储方案全景对比

| 方案 | 数据结构 | 写入方式 | 线程安全 | 进程安全 | 类型安全 | ANR 风险 | 适用场景 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SharedPreferences | XML 全量 Map | 全量覆盖写 + fsync | 是（synchronized） | 否（MODE_MULTI_PROCESS 已废弃） | 否 | 高（apply 挂在 QueuedWork） | 极小配置、历史遗留 |
| Preferences DataStore | protobuf（key 为字符串） | 全量写，协程 IO 线程 | 是（互斥 + 协程） | 否（多进程需 MultiProcessDataStore） | 否 | 无 | SP 的直接替代品 |
| Proto DataStore | protobuf（有 schema） | 全量写 | 是 | 否（同样需多进程扩展） | 是 | 无 | 需要类型安全的配置/小数据 |
| MMKV | mmap + protobuf 增量 append | 增量写，OS 回写 | 是（文件锁） | 是（flock + 写指针） | 否 | 无 | 高频写、跨进程、性能敏感 |
| 普通文件 | 自定义 | 自定义 | 否 | 否 | 否 | 取决于实现 | 日志、大块二进制 |
| SQLite / Room | 关系表 | 事务 + WAL | 需单例 + 连接池 | 是（文件锁） | 是 | 取决于线程 | 结构化、大数据量、查询 |

### 1.2 SharedPreferences 的加载与写回时序（ASCII）

```
 [主线程]                       [SharedPreferencesImpl-load 线程]        [queued-work-looper 线程]
    |                                        |                                     |
    |-- getSharedPreferences(name)           |                                     |
    |     ContextImpl 缓存命中? --否--> new SharedPreferencesImpl                  |
    |                                        |                                     |
    |                                   startLoadFromDisk() -----------------> loadFromDisk()
    |                                        |                            1) .bak 存在 -> 删除 mFile, bak 改名
    |                                        |                            2) XmlUtils.readMapXml(str)
    |                                        |                            3) mMap = map; mLoaded = true
    |                                        |                            4) mLock.notifyAll()
    |-- getString(key) --> awaitLoadedLocked()                                     |
    |      | 若 mLoaded == false则 mLock.wait()  <<===== 阻塞主线程直到加载完成 =====|
    |      | 加载完成 -> 从 mMap 取（纯内存，后续无 IO）
    |
    |-- edit() --> awaitLoadedLocked() 同样可能阻塞 --> new EditorImpl
    |      putXxx 只写 mModified（不碰 mMap）
    |
    |-- apply()
    |     1) commitToMemory(): 若 mDiskWritesInFlight>0 则 copy mMap
    |                          合并 mModified 到 mMap（remove 的 value 是 EditorImpl.this 这个 magic value）
    |                          mDiskWritesInFlight++；生成 MemoryCommitResult
    |     2) awaitCommit = Runnable{ mcr.writtenToDiskLatch.await() }
    |        QueuedWork.addFinisher(awaitCommit)   <<<<< ANR 的种子
    |     3) enqueueDiskWrite(mcr, postWriteRunnable)
    |            QueuedWork.queue(writeToDiskRunnable, shouldDelay=true)
    |                 -> Handler.sendEmptyMessageDelayed(MSG_RUN, 100ms)
    |                                                                     -> processPendingWork()
    |                                                                          writeToFile():
    |                                                                            mFile -> mFile.bak（先备份）
    |                                                                            XmlUtils.writeMapXml(全量)
    |                                                                            FileUtils.sync(fsync!)
    |                                                                            删除 .bak
    |                                                                            mcr.setDiskWriteResult -> latch.countDown()
    |                                                                          postWriteRunnable:
    |                                                                            awaitCommit.run() -> latch 已开，立即返回
    |                                                                            QueuedWork.removeFinisher()
    |
    |  ... 之后某个时刻 Activity stop/pause ...
    |-- ActivityThread.handleStopActivity / handlePauseActivity
    |        -> QueuedWork.waitToFinish()
    |              -> processPendingWork()（部分版本直接在主线程跑完未执行的写盘）
    |              -> 遍历 sFinishers: awaitCommit.run() -> writtenToDiskLatch.await()
    |                 <<<<< 若 fsync 还没完成，主线程在这里阻塞 -> ANR
```

### 1.3 关键源码：加载阻塞

```java
// SharedPreferencesImpl.java
private void startLoadFromDisk() {
    synchronized (mLock) { mLoaded = false; }
    new Thread("SharedPreferencesImpl-load") {
        public void run() { loadFromDisk(); }
    }.start();                       // 异步，但下面的 getXxx 会等它
}

private void awaitLoadedLocked() {
    if (!mLoaded) {
        BlockGuard.getThreadPolicy().onReadFromDisk();   // 触发 StrictMode 的磁盘读检测
    }
    while (!mLoaded) {
        try {
            mLock.wait();            // 主线程在这里被挂起
        } catch (InterruptedException unused) { }
    }
}

public String getString(String key, @Nullable String defValue) {
    synchronized (mLock) {
        awaitLoadedLocked();         // 冷启动时这里是卡顿元凶
        String v = (String) mMap.get(key);
        return v != null ? v : defValue;
    }
}
```

**结论**：加载本身在子线程，但 `getXxx` / `edit()` 都会 `awaitLoadedLocked()` 阻塞等待。如果在 Application 或首个 Activity 的 `onCreate` 里同步读 SP，就是一次**主线程等待磁盘 IO**。文件越大（XmlUtils 逐标签解析）越慢。

### 1.4 关键源码：commit 与 apply 的分叉点

```java
// EditorImpl.commit()
public boolean commit() {
    MemoryCommitResult mcr = commitToMemory();
    SharedPreferencesImpl.this.enqueueDiskWrite(mcr, null /* sync write on this thread okay */);
    mcr.writtenToDiskLatch.await();        // 阻塞当前线程直到落盘
    notifyListeners(mcr);
    return mcr.writeToDiskResult;          // 有返回值：是否写成功
}

// EditorImpl.apply()
public void apply() {
    final MemoryCommitResult mcr = commitToMemory();     // 内存同步是同步的
    final Runnable awaitCommit = new Runnable() {
        public void run() {
            try { mcr.writtenToDiskLatch.await(); } catch (InterruptedException ignored) { }
        }
    };
    QueuedWork.addFinisher(awaitCommit);                 // 关键差异！
    Runnable postWriteRunnable = new Runnable() {
        public void run() { awaitCommit.run(); QueuedWork.removeFinisher(awaitCommit); }
    };
    SharedPreferencesImpl.this.enqueueDiskWrite(mcr, postWriteRunnable);
    notifyListeners(mcr);                                // 无返回值
}

private void enqueueDiskWrite(final MemoryCommitResult mcr, final Runnable postWriteRunnable) {
    final boolean isFromSyncCommit = (postWriteRunnable == null);
    final Runnable writeToDiskRunnable = new Runnable() {
        public void run() {
            synchronized (mWritingToDiskLock) { writeToFile(mcr, isFromSyncCommit); }
            synchronized (mLock) { mDiskWritesInFlight--; }
            if (postWriteRunnable != null) { postWriteRunnable.run(); }
        }
    };
    if (isFromSyncCommit) {
        boolean wasEmpty = false;
        synchronized (mLock) { wasEmpty = mDiskWritesInFlight == 1; }
        if (wasEmpty) {
            writeToDiskRunnable.run();       // 无并发时，commit 直接在调用线程写盘
            return;
        }
    }
    QueuedWork.queue(writeToDiskRunnable, !isFromSyncCommit);  // apply: shouldDelay=true -> 延迟 100ms
}
```

**commit vs apply 对比**

| 维度 | `commit()` | `apply()` |
| --- | --- | --- |
| 内存更新 | 同步（`commitToMemory`） | 同步（`commitToMemory`） |
| 磁盘写入 | 同步，通常在**调用线程**直接写 | 异步，HandlerThread `queued-work-looper`，且延迟 100ms 合并 |
| 返回值 | `boolean` 写入结果 | 无 |
| 阻塞 | 阻塞调用线程（`CountDownLatch.await`） | 不阻塞，但注册 finisher |
| ANR 风险 | 若在 UI 线程调用，直接因 IO 阻塞 | 在 `handleStopActivity/pause` 时 `waitToFinish()` 等 finisher，间接 ANR |
| listener 时机 | 内存与磁盘都完成 | 内存完成即可，磁盘不保证 |
| 数据丢失 | 基本不丢 | 进程被杀/崩溃时可能丢（延迟窗口未落盘） |

### 1.5 关键源码：writeToFile 的备份与全量写

```java
private void writeToFile(MemoryCommitResult mcr, boolean isFromSyncCommit) {
    boolean fileExists = mFile.exists();
    if (fileExists) {
        boolean needsWrite = false;
        if (mDiskStateGeneration < mcr.memoryStateGeneration) {
            if (isFromSyncCommit) {
                needsWrite = true;
            } else {
                synchronized (mLock) {
                    // apply 只持久化最新状态，跳过中间态
                    if (mCurrentMemoryStateGeneration == mcr.memoryStateGeneration) needsWrite = true;
                }
            }
        }
        if (!needsWrite) { mcr.setDiskWriteResult(false, true); return; }

        if (!mBackupFile.exists()) {
            if (!mFile.renameTo(mBackupFile)) {        // 原文件 -> .bak
                mcr.setDiskWriteResult(false, false); return;
            }
        } else {
            mFile.delete();                            // .bak 已存在说明上次写入失败，直接丢弃半成品
        }
    }
    try {
        FileOutputStream str = createFileOutputStream(mFile);
        XmlUtils.writeMapXml(mcr.mapToWriteToDisk, str);   // 全量！一万个 key 也全写一遍
        FileUtils.sync(str);                               // fsync，真正落盘
        str.close();
        ContextImpl.setFilePermissionsFromMode(mFile.getPath(), mMode, 0);
        mBackupFile.delete();                              // 写成功，删备份
        mDiskStateGeneration = mcr.memoryStateGeneration;
        mcr.setDiskWriteResult(true, true);                // countDown，唤醒等待者
        return;
    } catch (XmlPullParserException | IOException e) { /* ... */ }
    if (mFile.exists() && !mFile.delete()) {               // 写失败 -> 删半成品，下次从 .bak 恢复
        Log.e(TAG, "Couldn't clean up partially-written file " + mFile);
    }
    mcr.setDiskWriteResult(false, false);
}
```

**为什么 SP 不能存大数据**：
1. 初始化**全量加载**进 `HashMap<String,Object>`，常驻内存；文件越大解析越慢，且 `getXxx` 的等待时间越长。
2. 任意一次改动触发**全量写 + fsync**，写放大严重。
3. XML 格式冗余，value 里存 JSON/HTML 还要转义，二次膨胀。
4. `commitToMemory` 在 `mDiskWritesInFlight > 0` 时会 `new HashMap<>(mMap)` **拷贝一份全量 Map**，高频提交造成 GC 压力。

### 1.6 MODE_MULTI_PROCESS 为什么失效

```java
// ContextImpl.getSharedPreferences(File, int)
if ((mode & Context.MODE_MULTI_PROCESS) != 0 ||
        getApplicationInfo().targetSdkVersion < android.os.Build.VERSION_CODES.HONEYCOMB) {
    sp.startReloadIfChangedUnexpectedly();   // 只在"获取实例"这一刻检查一次
}
```

| 问题 | 说明 |
| --- | --- |
| 检查时机单一 | 只在 `getSharedPreferences()` 被调用时比对 `mStatTimestamp` / `mStatSize`，**不是**每次读写前检查 |
| 没有跨进程同步机制 | 没有文件锁、没有通知，A 进程写完后 B 进程缓存的 `mMap` 仍然是旧的 |
| 写冲突 | 两个进程同时 `writeToFile`，都基于各自内存的全量 `mMap` 覆盖写，后写者直接覆盖前者 → **数据丢失** |
| 备份文件竞争 | 都去 rename `.bak`，极端情况导致文件被删除 |
| 官方态度 | 已 `@Deprecated`：「does not work reliably...does not provide any mechanism for reconciling concurrent modifications across processes」，建议改用 `ContentProvider` |

> 多进程正确做法：`ContentProvider` / `BroadcastReceiver` + 主进程代理；或直接用 MMKV（跨进程模式）；或 `MultiProcessDataStore`（Android 9+ 的文件锁实现，仍有局限）。

### 1.7 Android 各版本对 SP 的收紧

| 版本 | 变化 |
| --- | --- |
| Android N (7.0) | `checkMode`：指定 `MODE_WORLD_READABLE` / `MODE_WORLD_WRITEABLE` 直接抛 `SecurityException` |
| Android O (8.0) | 若处于 **Credential Encrypted Storage**（`isCredentialProtectedStorage()`）且用户尚未解锁（Direct Boot 阶段），访问 SP 抛 `IllegalStateException: SharedPreferences in credential encrypted storage are not available until after user is unlocked` |
| Android O (8.0) | 源码中新增 `isBuggy()` 版本旁路，规避特定 ROM 的 bug |
| Android N+ | `getPreferencesDir()` 路径固定为 `/data/data/<pkg>/shared_prefs`；`targetSdk >= N` 时 `MODE_MULTI_PROCESS` 也不再默认触发 reload |

`getSharedPreferences` / `getPreferences` / `getDefaultSharedPreferences` 区别：

| API | 归属 | 文件名 | 说明 |
| --- | --- | --- | --- |
| `Context.getSharedPreferences(name, mode)` | ContextImpl | `<name>.xml` | 最通用，支持多文件 |
| `Activity.getPreferences(mode)` | Activity | `<当前 Activity 类名>.xml` | 内部就是 `getSharedPreferences(getLocalClassName(), mode)`，只属于该 Activity |
| `PreferenceManager.getDefaultSharedPreferences(ctx)` | 已废弃 | `<packageName>_preferences.xml` | 全局默认文件；AndroidX 已标记 deprecated，官方建议改为带名字的 `getSharedPreferences` |

### 1.8 MMKV 为什么快：mmap + protobuf + 增量写

**核心机制（ASCII）**

```
 传统 SP 写入                              MMKV 写入
 -------------                            -----------
 用户态 buffer                             用户空间虚拟地址
     | write() 系统调用                        |  直接 memcpy 到映射区（无系统调用）
     v                                        v
 内核 page cache                          mmap 映射区  <--->  内核 page cache
     | fsync()                                 |  由内核线程/缺页回写，进程崩溃不丢
     v                                        v
 磁盘                                      磁盘文件（append-only）
 每次全量序列化 + fsync                   只 append 一条 protobuf KV，无 fsync
```

**MMKV 要点**
- **mmap**：`mmap(fd, size, PROT_READ|PROT_WRITE, MAP_SHARED)` 把文件映射到进程虚拟内存，写内存即写文件，**省去 write 系统调用与用户态/内核态拷贝**。
- **崩溃不丢数据**：`MAP_SHARED` 的脏页属于内核 page cache，进程被杀内核仍会回写（除非整机掉电）。这是它相对「内存 buffer + 定时落盘」方案的核心优势。
- **增量写**：新 key 直接 append 到文件尾；重复 key 再写一条新的，读取时**后写的覆盖先写的**（protobuf 里同 key 重复字段取最后一个）。避免全量重写。
- **protobuf 编码**：比 XML 体积小得多，编解码快，天然支持向后兼容（未知字段号直接跳过）。
- **文件扩容**：按 4KB 页的倍数 `mremap`/重新 mmap 扩容，空间换时间；长时间运行后文件只增不减，需要 `MMKV.trim()` 或 `MMKV.fullWriteBack()`（重整，去掉重复 key）控制体积。
- **跨进程**：`MMKV.MULTI_PROCESS_MODE` 用文件锁（`flock`）+ 文件头写指针/校验，实现读写同步；同时提供了 `Ashmem` 模式（共享内存，Android 专用）提升性能。
- **完整性风险**：mmap 本身抗进程崩溃，但**若在 append 一条记录写到一半时被杀**，会留下 protobuf 半包。MMKV 通过 CRC 校验 + 头部标记检测，损坏时丢弃最后一条记录回退；极端情况下（整机断电、文件系统损坏）仍可能丢最后若干字节。因此**不要用 MMKV 存金融级/不可丢失的关键数据**。
- **其他代价**：需要 `MMKV.initialize()`；不支持 `getAll()` 类型安全；key 数量极多时内存占用上升；不支持类型自动迁移（int 存成 string 会取不到）。
- **迁移**：`MMKV.importFromSharedPreferences(sp)` 一行迁移，迁移后可选 `sp.edit().clear().commit()`。

### 1.9 DataStore：官方替代方案

```kotlin
// 1) Preferences DataStore（无 schema，直接替代 SP）
private val Context.dataStore by preferencesDataStore(name = "settings")

// 读：Flow，主线程安全（内部切 Dispatchers.IO）
val tokenFlow: Flow<String> = context.dataStore.data.map { it[stringPreferencesKey("token")] ?: "" }

// 写：事务性 read-modify-write
suspend fun saveToken(token: String) {
    context.dataStore.edit { prefs ->            // 原子：函数在互斥锁内执行
        prefs[stringPreferencesKey("token")] = token
    }
}

// 2) Proto DataStore（有 schema，类型安全）
object UserSerializer : Serializer<UserPreferences> {
    override val defaultValue: UserPreferences = UserPreferences.getDefaultInstance()
    override suspend fun readFrom(input: InputStream) = UserPreferences.parseFrom(input)
    override suspend fun writeTo(t: UserPreferences, output: OutputStream) = t.writeTo(output)
}
private val Context.userStore by dataStore("user.pb", UserSerializer)

// 3) 从 SP 迁移（一次性）
private val Context.dataStore by preferencesDataStore(
    name = "settings",
    produceMigrations = { ctx -> listOf(SharedPreferencesMigration(ctx, "old_settings")) }
)
```

**为什么 DataStore 没有 ANR 风险**
- 读写全部在 `Dispatchers.IO`，用 `SingleThreadContext`/互斥串行化。
- 不注册 `QueuedWork.finisher`，因此 `ActivityThread.handleStopActivity → QueuedWork.waitToFinish()` 不会等待它。
- 用 `FileOutputStream` + 临时文件 rename 保证原子写（写失败不会破坏旧文件），并提供 `IOException` 的协程异常传播。
- 代价：**仍然是一次全量重写**（protobuf 全量序列化），所以同样不适合大数据量。
- 注意：不要在 `dataStore.data.first()` 上做同步阻塞等待；不要在 Flow 的 `map` 里做重活；`edit` 的 lambda 可能被重试，内部不能有副作用。

### 1.10 存储优化的三条路线

| 策略 | 不丢数据 | 性能 | 说明 |
| --- | --- | --- | --- |
| 每次写盘 | 是 | 差（频繁 IO + fsync） | `commit` 即此模型 |
| 内存 buffer + 定时/定量刷盘 | 否（崩溃丢 buffer） | 好 | 日志类可用 |
| mmap | 是（进程崩溃不丢） | 最好 | XLog / Logan / MMKV 采用 |

### 1.11 SP 使用 checklist

- 不在 Application/Activity 主线程 `onCreate` 里同步 `getXxx` 大文件；必要时提前在子线程 `getSharedPreferences` 预热。
- 不存大 value（JSON/HTML/序列化对象）；不相关配置拆文件。
- 批量改一次提交，不要循环 `apply`。
- 高频写、跨进程场景换 MMKV；新项目直接 DataStore。
- `apply` 只保证内存一致，关键数据（如支付标记）用 `commit` 或换成事务性存储。
- 用 `registerOnSharedPreferenceChangeListener` 时注意：listener 通过 `SharedPreferencesImpl` 的 `mListeners` 持有，且回调在主线程。

---

## 二、数据库：SQLite 原理与 Android 工程实践

### 2.1 SQLite 架构（ASCII）

```
   SQL 语句
      |
      v
 +--------------------------------------------------------------+
 |  前端（Frontend）                                              |
 |   Tokenizer（词法） -> Parser（语法） -> Code Generator          |
 |                              |                                |
 |                              v  生成 SQLite 字节码（VDBE op）    |
 +--------------------------------------------------------------+
      |
      v
 +--------------------------------------------------------------+
 |  虚拟机 VDBE（Virtual Database Engine）：执行字节码               |
 +--------------------------------------------------------------+
      |
      v
 +--------------------------------------------------------------+
 |  B-Tree（B+Tree 存表 / B-Tree 存索引），page 默认 4096 字节       |
 +--------------------------------------------------------------+
      |
      v
 +--------------------------------------------------------------+
 |  Pager（页面调度）：缓存、事务、回滚日志 / WAL                     |
 +--------------------------------------------------------------+
      |
      v
   OS Interface（文件锁、读写）
```

- 表数据存在 **B+Tree**（叶子节点存 rowid + 记录）；索引存在 **B-Tree**（key = 索引列 + rowid）。
- 每张表/每个索引都是一棵独立的树，存在同一个 db 文件的 page 里。
- `rowid` 是隐藏的 64 位自增主键；`INTEGER PRIMARY KEY` 即 rowid 的别名（这也是 Room/GreenDao 要求主键为 Long 的原因）。

### 2.2 WAL vs Rollback Journal `[补充：源文档只提到 enableWriteAheadLogging 的作用]`

```
 rollback journal（默认，DELETE 模式）             WAL 模式
 -------------------------------                 --------------------------
 写事务开始：                                      写：追加到 xxx.db-wal
   把将被修改的"原始 page"拷进 xxx.db-journal      读：直接读 xxx.db + 回放 wal
   再原地修改 db 文件                              读者不阻塞写者，写者不阻塞读者
 提交：删 journal                                 checkpoint：把 wal 合并回 db
 回滚：用 journal 覆盖回去                         需要 xxx.db-shm（共享内存）索引
 读时被写阻塞（读者/写者互斥）                      并发：1 写 + N 读
```

| 维度 | rollback journal | WAL |
| --- | --- | --- |
| 并发 | 读写互斥 | 一写多读并行 |
| 写放大 | 每次事务 copy 原始页 | 只 append 变更页 |
| fsync 次数 | 典型 2 次 | 可配 `synchronous=NORMAL` 降到更少 |
| 额外文件 | `xxx.db-journal`（事务期间） | `xxx.db-wal` + `xxx.db-shm`（常驻） |
| 文件膨胀 | 无 | wal 会涨，需要 checkpoint；长时间不 checkpoint 读性能下降 |
| 跨进程/网络文件系统 | 可用 | 网络文件系统（NFS/SMB）**不支持** WAL |
| Android 开关 | 默认 | `SQLiteDatabase.enableWriteAheadLogging()` / Room 的 `setJournalMode(TRUNCATE/WAL)` |

**WAL checkpoint 与文件膨胀**：默认 `wal_autocheckpoint = 1000 page`（约 4MB），达到阈值自动 checkpoint；长时间大事务或不关闭数据库会导致 `-wal` 文件持续增大。可用 `PRAGMA wal_checkpoint(TRUNCATE)` 手动截断，或在 `SQLiteDatabase.close()` 时让系统自动 checkpoint。Room 提供 `RoomDatabase.close()` / `JournalMode.AUTOMATIC`（API 16+ 且内存足够时用 WAL）。

### 2.3 事务：为什么显式事务能提速百倍

> 源文档结论：SQLite 默认为**每个 insert/update 创建一个事务并立即提交**。插入 1000 条 = 1000 次「创建事务 → 写 journal → fsync → 提交」。显式开启事务后，1000 次插入只落盘一次。

| 场景 | 事务数 | fsync 次数 | 相对耗时（典型量级） |
| --- | --- | --- | --- |
| 无事务逐条 insert 1000 条 | 1000 | ~2000 | 100x |
| 单事务批量 insert 1000 条 | 1 | ~2 | 1x |
| 单事务 + `SQLiteStatement` 预编译 | 1 | ~2 | 0.5x |

```java
// Android 标准写法
db.beginTransaction();
try {
    SQLiteStatement stmt = db.compileStatement("INSERT INTO user(name,age) VALUES(?,?)");
    for (User u : users) {
        stmt.clearBindings();
        stmt.bindString(1, u.name);
        stmt.bindLong(2, u.age);
        stmt.executeInsert();      // 预编译，省去每次解析 SQL
    }
    db.setTransactionSuccessful();  // 不调用视为回滚
} finally {
    db.endTransaction();
}

// Room：@Transaction 或 runInTransaction
@Transaction
open suspend fun replaceAll(users: List<User>) {
    deleteAll()
    insertAll(users)
}
```

**事务 ACID 在 SQLite 中的实现**
- Atomicity：journal / WAL + undo-redo，失败回滚。
- Consistency：约束（UNIQUE / NOT NULL / FK）+ 触发器。
- Isolation：文件锁分级（UNLOCKED / SHARED / RESERVED / PENDING / EXCLUSIVE）；`SQLiteDatabase.beginTransaction()` 拿到的是 RESERVED 锁；`beginTransactionNonExclusive()`（API 11+，WAL 下）允许并发读。
- Durability：`PRAGMA synchronous`（FULL / NORMAL / OFF）。**不要设 OFF**（源文档明确警告：sync 失败会导致 db 损坏）。

### 2.4 索引原理与最左前缀

```
 复合索引 CREATE INDEX idx_test ON test(a, b, c)
 索引树按 (a, b, c) 字典序排列：
   a=1,b=1,c=1 | a=1,b=1,c=5 | a=1,b=2,c=3 | a=1,b=3,c=7 | a=2,b=1,c=2 ...
```

| SQL（索引 `(a,b,c)`） | 是否走索引 | 原因 |
| --- | --- | --- |
| `where a=1` | 用 a | 最左前缀 |
| `where a=1 and b=2` | 用 a,b | 连续等值 |
| `where a=1 and c=3` | **只用 a** | b 断档，c 不参与索引定位 |
| `where a=1 and b>1 and c=3` | **只用 a,b（且 b 之后失效）** | 出现第一个非等值（>, <, BETWEEN）后，后续列不再用于索引定位 |
| `where b=2` | 不走 | 缺少最左列 |
| `where a like '%x'` | 不走 | 前缀通配符 |
| `order by a,b` | 可用（避免排序） | 索引已有序 |

> 源文档原话：「当查询条件是与索引的字段判等时，数据库则使用索引来加速；如果有多个索引字段，那么出现第一个不是判断等的逻辑之后，后续字段就不会使用索引」。

**索引设计准则（含防坑）**
- 频繁 UPDATE/INSERT 的表少建索引（索引会拖慢写入，且增加磁盘占用）。
- 小表、NULL 极多的列、频繁变动的列不适合建索引。
- 复合索引把**最常用、选择性高**的列作为前导列。
- 用 `EXPLAIN QUERY PLAN SELECT ...` 验证：看到 `SCAN TABLE` 就是全表扫描，目标是 `SEARCH TABLE xxx USING INDEX idx_yyy`。
- SQLite 的 `ANALYZE` 会写 `sqlite_stat1` 表，供查询优化器估算行数，提升索引选择准确性。
- 覆盖索引（索引包含查询所需全部列）可避免回表。

### 2.5 并发与危险操作

| 异常 | 根因 | 解法 |
| --- | --- | --- |
| `SQLiteDatabaseLockedException: database is locked` | 多线程多连接同时写；SQLite 基于**文件锁**，同一时刻只允许一个写 | 全局单例 `SQLiteOpenHelper`；共享一个连接；或开 WAL |
| `IllegalStateException: attempt to re-open an already-closed object` | A 线程 close 了连接，B 还在用 | **引用计数** DatabaseManager（见下） |
| 数据库文件损坏 | 1) 非 DB API 的文件操作取消了协同锁；2) `PRAGMA synchronous=OFF` 后掉电；3) 多进程写同一文件 | 只用 DB API 操作；一个 db 一个 helper；不开 synchronous=OFF |
| 事务嵌套死锁 | 递归 beginTransaction | 使用 `yieldIfContendedSafely()` 或非独占事务 |

```java
// 引用计数式连接管理（源文档 DatabaseManager）
public class DatabaseManager {
    private int mOpenCounter = 0;                 // 引用计数
    private static DBHelper mDatabaseHelper;
    private SQLiteDatabase mDatabase;

    public synchronized SQLiteDatabase openDatabase() {
        if (mOpenCounter == 0) {
            mDatabase = mDatabaseHelper.getWritableDatabase();
        }
        mOpenCounter++;
        return mDatabase;
    }
    public synchronized void closeDatabase() {
        mOpenCounter--;
        if (mOpenCounter == 0) {                  // 最后一个使用者才真正关闭
            mDatabase.close();
        }
    }
}
```

**`enableWriteAheadLogging()`**（API 11+）：开启 WAL 并允许多个线程**各自持有连接**并行查询（内部维护连接池）。代价是**更多内存**。类似 CopyOnWrite：写落在单独的 wal，读读的是写开始前的快照。

### 2.6 其他优化项（可直接落地）

| 手段 | 说明 |
| --- | --- |
| 显式事务批量操作 | 见 2.3 |
| `SQLiteStatement` 预编译 | 省去每次 SQL 解析 |
| 只查询需要的列 | 减少 page 读取与 CursorWindow 拷贝 |
| 提前缓存列索引 | 避免在循环里反复 `cursor.getColumnIndex()`（内部是字符串比对） |
| 评估 `ContentValues` 初始容量 | 避免 HashMap 扩容 |
| 建立合适索引 | 见 2.4 |
| 包装类型 vs 基本类型 | 源文档：包装类可表达 `null` 语义，但 `Long` 的 `==` 是地址比较、`null` 拆箱 NPE、`equals` 在集合里易产生垃圾数据；基本类型计算效率高但缺失 null 语义。**建议**：数据库实体用 `@NonNull` 基本类型 + 明确默认值 |
| 关闭 Cursor | `Cursor` 不是线程安全的，用完必须 `close()` |

### 2.7 数据库升级与迁移

```
 SQLiteOpenHelper.getDatabaseLocked(writable)
   -> 打开 db（失败且 writable=false 则降级为只读打开）
   -> onConfigure(db)               // 配置 WAL / 外键
   -> version = db.getVersion()
   -> version != mNewVersion ?
        |-- db.isReadOnly() -> throw SQLiteException（只读库不能升级）
        |-- version > 0 && version < mMinimumSupportedVersion
        |       -> onBeforeDelete(db) -> db.close() -> deleteDatabase -> 递归重新打开
        |-- else -> beginTransaction()
                      version == 0 ? onCreate(db)
                    : version > new ? onDowngrade(db, old, new)
                    : onUpgrade(db, old, new)
                    db.setVersion(new); setTransactionSuccessful()
                  -> endTransaction()
   -> onOpen(db)
```

**onUpgrade 的实际坑**
1. **不能只写 `switch(newVersion)`**，必须 `switch(oldVersion)` 且每个 case **不 break**，让用户从 v1 一路升到 vN。
2. `ALTER TABLE` 在 SQLite 里**只能 ADD COLUMN / RENAME COLUMN**，不能删列、改类型、加约束 → 需要「建新表 → 拷数据 → drop 旧表 → rename」四步走。
3. 升级耗时可能很长，`getWritableDatabase()` 不应在主线程调用。
4. 升级失败会抛异常，且**处在事务里**，需要保证 `onUpgrade` 内部不自己开事务/不自己 commit。
5. 降级 `onDowngrade` 默认抛异常，需要显式重写。

**Room 的迁移**
```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE user ADD COLUMN avatar TEXT")
    }
}
Room.databaseBuilder(ctx, AppDatabase::class.java, "app.db")
    .addMigrations(MIGRATION_1_2)
    .fallbackToDestructiveMigrationOnDowngrade()   // 只在降级时清库，避免丢数据
    // .fallbackToDestructiveMigration()           // 危险：找不到 Migration 就清库
    .build()
```
- Room 会在启动时校验 schema hash（`room_master_table` 里的 identity hash），不匹配且无 Migration 就抛 `IllegalStateException`。
- 导出 schema：`exportSchema = true` + `room.schemaLocation`，用 schema JSON 做版本 diff 与自动 Migration 测试（`MigrationTestHelper`）。
- Room 的编译期校验：`@Query` 里的 SQL 在**编译期**被解析，表名/列名/返回类型不匹配直接编译报错；`@Entity` 字段名与列名不一致也会报错。这是它相对裸 SQLite 的核心价值。
- Room 的 APT：注解处理器生成 `AppDatabase_Impl`、`UserDao_Impl` 等，DAO 方法体内是标准的 `SQLiteStatement` 调用 + `Cursor` 映射；返回 `LiveData`/`Flow` 时通过 `InvalidationTracker` 监听表变更自动重新查询。

### 2.8 ORM 选型：GreenDao / Room / ObjectBox / SQLCipher

| 框架 | 原理 | 优点 | 缺点 | 适用 |
| --- | --- | --- | --- | --- |
| GreenDao | 注解 + APT 生成 `DaoMaster` / `DaoSession` / `XxxDao` | 体积小、性能高（官方称领先 ORM）、支持 SQLCipher 加密、API 简洁 | 官方主推已转向 ObjectBox；`DaoMaster` 默认注册全部 Dao（需自建 `BaseDBHelper` 控制）；转义/复杂查询不如 Room | 老项目维护、追求极致写入性能 |
| Room | 官方，APT 生成，编译期 SQL 校验 | 与 Jetpack 深度整合（LiveData/Flow/Paging）、编译期校验、迁移工具完善 | 生成的 SQL 偏保守，复杂查询仍需 `@RawQuery`；编译稍慢 | **新项目首选** |
| ObjectBox | NoSQL（不是 SQLite），自研存储引擎 | 极快（无 SQL 解析）、响应式、支持数据浏览器 | 引入大体积 so；脱离 SQL 生态；社区小 | 高频读写、图结构数据 |
| SQLCipher / SQLCipher for Android | 透明加密 SQLite（每 page AES 加密） | 对上层透明 | 打开时需要密码（Key 管理是难点）、性能损失约 5~15%、体积增加 | 有本地敏感数据合规要求 |
| 裸 SQLite + 自建封装 | - | 完全可控 | 工作量大 | 特殊场景 |

**GreenDao 关键注解**：`@Entity`（`nameInDb` / `indexes` / `createInDb` / `active`）、`@Id(autoincrement = true)`（必须 Long）、`@Property(nameInDb=)`、`@NotNull`、`@Transient`、`@Index(unique)`、`@Unique`、`@ToOne` / `@ToMany`。
**GreenDao 扩展点**：默认 `DaoMaster` 会注册所有 Dao 并创建所有表，业务上希望按需注册 → 自建 `BaseDBHelper`（重写 `createAllTables` / `onUpgrade`）+ `CommonDaoMaster`（按 `DaoConfig` 注册），每个业务库一个 `XxxDBManager` 单例。

---

## 三、WebView 与 Hybrid 通信

### 3.1 WebView 内核演进 `[补充]`

| 版本 | 变化 | 影响 |
| --- | --- | --- |
| Android 4.4 (API 19) | WebView 底层从 WebKit 换成 **Chromium**；新增 `evaluateJavascript()` | 性能与标准支持大幅提升；远程调试（chrome://inspect） |
| Android 5.0 (API 21) | WebView 拆成独立 APK（Android System WebView），可经 Play Store 独立更新 | 内核版本与系统解耦，厂商 ROM 差异开始变大 |
| Android 7.0 (API 24) | 可在开发者选项里**选择 WebView 实现**（Chrome / System WebView）；引入多进程渲染选项 | 国内需考虑内核不可控问题，很多 App 接入 X5/自研内核 |
| Android 8.0 (API 26) | **多进程 WebView 默认开启**（渲染跑在独立沙箱进程）；集成 Google Safe Browsing | 内存隔离、崩溃不影响主进程；子进程无法共享主进程内存数据 |
| Android 9/10 (API 28/29) | 渲染进程隔离强化；`WebView.setDataDirectorySuffix()`（多进程必须调用） | 多进程 WebView 必须后缀化数据目录，否则崩溃 |
| Android 12+ | 对 WebView 的 `SameSite` Cookie、现代存储分区等更严格 | 需要检查 Cookie/存储兼容 |

### 3.2 WebView 与 Native 通信架构（ASCII）

```
  ┌────────────────────────────────────────────────────────────────┐
  │                      JS 侧 (Web Page)                            │
  │   dsBridge.call("ns.api", args, cb)  /  window.NativeBridge.xxx  │
  └───────────────────────────┬────────────────────────────────────┘
                              │  四种通道
  ┌───────────────────────────┴────────────────────────────────────┐
  │ 1) addJavascriptInterface(obj, "name")  ->  JS 直接调 Java 方法    │
  │ 2) evaluateJavascript(script, callback) ->  Native 主动调 JS      │
  │ 3) shouldOverrideUrlLoading() / shouldInterceptRequest()          │
  │       -> 拦截 "jsbridge://method?params&callbackId=xxx"           │
  │ 4) WebChromeClient.onJsPrompt/onJsAlert/onJsConfirm               │
  │       -> 用 prompt 通道同步拿返回值（老牌 JsBridge 常用）           │
  └───────────────────────────┬────────────────────────────────────┘
                              │
  ┌───────────────────────────┴────────────────────────────────────┐
  │   Native 侧                                                       │
  │   注册表 Map<namespace, Object>  ->  反射找 Method                │
  │   参数 JSON 反序列化；回调通过 callbackId 回传                      │
  └────────────────────────────────────────────────────────────────┘
```

**三种互调方式对比**

| 方式 | 引入版本 | 返回值 | 优点 | 缺点 / 风险 |
| --- | --- | --- | --- | --- |
| `addJavascriptInterface` | API 1 | 有（同步返回值） | 最简单、可同步返回 | **Android 4.2 前有严重漏洞**（见下）；4.2+ 必须 `@JavascriptInterface`；只在 UI 线程之外被调用（方法运行在 WebView 的"JavaBridge"线程，不能直接操作 View） |
| `evaluateJavascript(script, cb)` | API 19 | 有（异步回调） | 官方推荐、可取返回值、不阻塞 | 4.4 以下只能用 `loadUrl("javascript:...")`；返回值是 JSON 字符串需自己解析 |
| URL scheme 拦截 | API 1 | 无（需二次回调） | 无版本限制、无安全漏洞 | **URL 长度限制**（约 2KB 量级，超长丢消息）；连续调用会丢消息；需要消息队列缓冲 |
| `onJsPrompt` 通道 | API 1 | 有（可同步返回） | 能同步返回大字符串 | 拦截 prompt 有语义污染；部分内核行为不一致 |

**`addJavascriptInterface` 的历史漏洞（Android ≤ 4.1，CVE-2012-6636）**
- 注入的 Java 对象在 JS 里可以通过反射拿到 `java.lang.Runtime` 并 `exec` 执行任意命令（WebView 通过 WebKit 的 JS 绑定把 Java 对象暴露给了 JS，JS 能枚举其 `getClass()` → `forName` → `getMethod`）。
- Android 4.2 (API 17) 起：只有标注了 `@JavascriptInterface` 的 public 方法才会被暴露。
- 另外存在一个历史遗留注入对象 `searchBoxJavaBridge_`（部分 ROM 上会被自动注入），需要在 4.2~4.4 上主动 `removeJavascriptInterface("searchBoxJavaBridge_")` 等三个接口。
- 现代做法：用 DsBridge / 自研 JsBridge，且**所有暴露方法必须带 `@JavascriptInterface` 并做白名单校验**。

### 3.3 JsBridge 原理：URL scheme + 消息队列 + callbackId `[补充：DsBridge 之外的通用 JsBridge 机制]`

```
 JS 端                                              Native 端
 ------                                             ---------
 1. 生成 callbackId = "cb_" + (seq++) + "_" + Date.now()
 2. 把 {handlerName, data, callbackId} 放入
    本地 responseCallbacks[callbackId] = fn
 3. 组装 URL:
    "yy://__QUEUE_MESSAGE__/?" + encodeURIComponent(JSON.stringify(msg))
 4. 放入 sendMessageQueue，
    通过 iframe.src = url 触发导航
                        --->  shouldOverrideUrlLoading()
                              5. 解析 scheme/host 判断是否 bridge
                              6. fetchQueue() -> javascript:
                                 JsBridge._fetchQueue()
                                 取出全部消息 JSON
                              7. 反序列化，按 handlerName 找注册的 Handler
                              8. 执行业务（可能异步）
                              9. 生成 response:{responseId: callbackId,
                                                responseData: result}
                             10. javascript:
                                 JsBridge._handleMessageFromNative(json)
                        <---
 11. 按 responseId 找到回调并执行；
     若 responseId 为空则不回调
```

关键点：
- **消息队列**解决「URL 同时只发一个，连续调用会丢」的问题：JS 把消息压入队列，Native 一次性 `_fetchQueue()` 取走整批。
- **callbackId** 解决「URL 通道无返回值」的问题：Native 处理完用 `responseId` 回调 JS。
- **_doSend 用 iframe 而不是 location.href**：避免覆盖页面导航、避免连续 href 赋值被合并。
- 大参数要放在消息队列里（而非 URL query）才不受 URL 长度限制。

### 3.4 DsBridge 源码剖析（真实实现）

```java
// DWebView 构造中：只向 WebView 注册"一个"对象，作为统一入口
addJavascriptInterface(this.innerJavascriptInterface, "_dsbridge");

// 业务侧按命名空间注册，而不是直接 addJavascriptInterface
private Map<String, Object> javaScriptNamespaceInterfaces = new HashMap<>();
public void addJavascriptObject(Object object, String namespace) {
    if (namespace == null) namespace = "";
    if (object != null) javaScriptNamespaceInterfaces.put(namespace, object);
}

// 统一入口：JS -> Native
@JavascriptInterface
public String call(String methodName, String argStr) {
    String[] nameStr = parseNamespace(methodName.trim());   // "ns.testSyn" -> ["ns","testSyn"]
    methodName = nameStr[1];
    Object jsb = javaScriptNamespaceInterfaces.get(nameStr[0]);
    JSONObject args = new JSONObject(argStr);
    String callback = args.has("_dscbstub") ? args.getString("_dscbstub") : null;
    Object arg = args.has("data") ? args.get("data") : null;

    Method method;
    boolean asyn;
    try {
        method = cls.getMethod(methodName, Object.class, CompletionHandler.class);
        asyn = true;                    // 带 CompletionHandler 参数 = 异步 API
    } catch (Exception e) {
        method = cls.getMethod(methodName, Object.class);   // 否则同步 API
        asyn = false;
    }
    // 安全校验：必须带 @JavascriptInterface
    if (method.getAnnotation(JavascriptInterface.class) == null) {
        PrintDebugInfo(error); return ret.toString();
    }
    method.invoke(jsb, arg, new CompletionHandler() {
        private void complete(Object retValue, boolean complete) {
            // 回调 JS：拼接 _dscbstub 对应的回调脚本
            DWebView.this.evaluateJavascript(script);
        }
    });
}
```

**DsBridge 设计要点**
- 只对 WebView 暴露**一个** `innerJavascriptInterface`，避免多对象注入带来的安全面与被混淆风险。
- **命名空间**机制：`bridge.call("namespace.api", ...)`，便于模块化拆分（源文档建议用命名空间区分使用）。
- 同步/异步靠**方法签名**区分（是否有 `CompletionHandler` 参数），反射探测。
- Native 调 JS：`dwebView.callHandler("addValue", new Object[]{3,4}, new OnReturnValue<Integer>(){...})`，内部 `evaluateJavascript`。
- JS 注册供 Native 调用：`dsBridge.register('addValue', function(l,r){ return l+r; })`。
- **不建议用同步调用**（会阻塞 JS 线程），除非逻辑极其简单。

**混淆时必须保护**（源文档 11-ProGuard.md）：
```
-keepclassmembers class * extends android.webkit.WebViewClient {
    public void *(android.webkit.WebView, java.lang.String, android.graphics.Bitmap);
    public boolean *(android.webkit.WebView, java.lang.String);
}
-keepclassmembers class * extends android.webkit.WebChromeClient { public *; }
# 所有 @JavascriptInterface 标注的方法
-keepclassmembers class * {
    @android.webkit.JavascriptInterface <methods>;
}
```

### 3.5 WebViewClient vs WebChromeClient

| 职责 | `WebViewClient` | `WebChromeClient` |
| --- | --- | --- |
| 定位 | 页面**内容/导航**相关回调 | 页面**UI/浏览器外壳**相关回调 |
| 典型回调 | `shouldOverrideUrlLoading`、`onPageStarted/Finished`、`onReceivedError`、`onReceivedSslError`、`shouldInterceptRequest`、`onPageCommitVisible` | `onProgressChanged`、`onReceivedTitle`、`onJsAlert/Prompt/Confirm`、`onShowFileChooser`、`onPermissionRequest`、`onConsoleMessage`、`onCreateWindow` |
| 资源拦截 | `shouldInterceptRequest`（可自实现缓存/离线包） | 无 |
| 弹窗 | 无 | JS 的三个弹窗 |
| 文件上传 | 无 | `onShowFileChooser`（Android 5+） |

### 3.6 内存泄漏根因与治理

**根因链**：
```
 Activity
   └─ WebView (构造时传入 Activity 作为 Context，内部是 ContextWrapper)
        ├─ mProvider / WebViewCore 持有 Context -> Activity
        ├─ addJavascriptInterface 注入的 Java 对象被 JS 引擎（native 层）持有
        │     若该对象持有 Activity/回调 -> 链路上溯到 Activity
        ├─ WebView 内部的线程（如 Chromium 的 IO 线程）持有引用
        └─ 若注册了 BroadcastReceiver / 监听了 DownloadListener，未反注册
```
**治理 checklist**
1. **不要在 XML 里直接写 `<WebView>`**，用代码 `new WebView(context.getApplicationContext())` 或 `MutableContextWrapper` 动态创建。
   - 注意坑：用 ApplicationContext 创建后，部分依赖 Activity 主题/弹窗（`onShowFileChooser`、`<input>` 上传、部分 JS 弹窗）会失效 → 推荐用 `MutableContextWrapper` 复用池，在 attach 时切换 BaseContext。
2. `onDestroy` 里：
   ```java
   if (webView != null) {
       ((ViewGroup) webView.getParent()).removeAllViews();  // 先摘出视图树
       webView.setWebViewClient(null);
       webView.setWebChromeClient(null);
       webView.removeJavascriptInterface("_dsbridge");       // 4.2+ 主动移除
       webView.destroy();
       webView = null;
   }
   ```
3. 独立进程：`<service android:process=":webview">` / Activity 指定 `:web`，用完 `System.exit(0)` 或直接杀进程，彻底释放。
4. 不要在 `addJavascriptInterface` 的对象里持有 Activity / View / 匿名内部类回调；只保留 Application 级引用或用 WeakReference。
5. 多进程 WebView 必须调用 `WebView.setDataDirectorySuffix(processName)`，否则 Android 9+ 抛异常。

### 3.7 性能：预加载、复用池与缓存

| 手段 | 说明 | 收益/代价 |
| --- | --- | --- |
| 提前初始化内核 | 在 Application/空闲时 `new WebView(ctx)` 触发内核加载 | 首屏省去 ~100~300ms |
| WebView 复用池 | 维护 1~2 个预建 WebView（配合 `MutableContextWrapper`），打开页面时复用 | 首屏快；需处理状态清理（`loadUrl("about:blank")`、清除历史） |
| 离线包 / 拦截 | `shouldInterceptRequest` 返回本地资源的 `WebResourceResponse` | 首屏大幅提速；需处理版本与差量更新 |
| VasSonic | 腾讯方案：并行加载 + 缓存复用 + 模板拆分 | 首屏接近原生；接入成本高 |
| 缓存策略 | `WebSettings.setCacheMode(...)`：`LOAD_DEFAULT`（按 Cache-Control）、`LOAD_CACHE_ELSE_NETWORK`、`LOAD_NO_CACHE`、`LOAD_CACHE_ONLY` | 需配合 `setDomStorageEnabled(true)`、`setDatabaseEnabled(true)` |
| 图片/滚动 | `setLoadsImagesAutomatically`、`setBlockNetworkImage`（弱网）、硬件加速 | 谨慎关闭硬件加速（滚动性能下降） |
| 白屏监控 | 打开一段时间后 WebView 全白 → 判定异常；可截屏取像素判断，或用 `onPageCommitVisible` + 计时 | 源文档提到用 VasSonic 与白屏检测兜底 |

### 3.8 WebView 安全配置

```java
WebSettings s = webView.getSettings();
s.setJavaScriptEnabled(true);                  // 按需开启，非必要不开
s.setAllowFileAccess(false);                   // 关闭 file:// 访问（防 file 跨域读私有文件）
s.setAllowContentAccess(false);
s.setAllowFileAccessFromFileURLs(false);       // API 16+
s.setAllowUniversalAccessFromFileURLs(false);  // API 16+，必须关，否则 file:// 可跨域读任意文件
s.setGeolocationEnabled(false);
s.setSavePassword(false);
webView.setSafeBrowsingEnabled(true);          // API 26+，Google Safe Browsing
// 历史 ROM 遗留注入对象
webView.removeJavascriptInterface("searchBoxJavaBridge_");
webView.removeJavascriptInterface("accessibility");
webView.removeJavascriptInterface("accessibilityTraversal");
// SSL 错误不要无条件 proceed
@Override public void onReceivedSslError(WebView v, SslErrorHandler h, SslError e) {
    h.cancel();   // 绝不 handler.proceed()
}
```
- **不要对不可信页面开启 `setJavaScriptEnabled` + `addJavascriptInterface` 组合**。
- 加载的 URL 做域名白名单校验，尤其是 `shouldOverrideUrlLoading` 里要拦截 `intent://`、非 http(s) scheme，防止被页面拉起任意组件。
- Android 12+ 需要在 Manifest 里给 `android.intent.category.BROWSABLE` 的 Activity 显式声明 `android:exported`。

### 3.9 JSBridge 演进：`addJavascriptInterface` → `prompt`/scheme → `WebMessage`

#### 3.9.1 为什么历史上选 `onJsPrompt` 而不是 `onJsAlert`/`onJsConfirm`

WebChromeClient 提供了三个可拦截的 JS 对话框入口，取舍逻辑（工程判断力，面试加分）：

| 钩子 | 业务使用频率 | 是否适合做桥 |
| --- | --- | --- |
| `onJsAlert` | **极高**（错误提示、调试） | 否，占用后正常业务受影响 |
| `onJsConfirm` | **高**（下载确认、删除确认） | 否，业务语义冲突 |
| `onJsPrompt` | **极低**（前端输入都自建 UI） | **是**：语义天然是「JS 传字符串 → Native 回字符串」，正好一次 RPC |

#### 3.9.2 为什么需要 `port`/`callbackId`

`onJsPrompt` 的返回值是**同步阻塞**的（JS 调 `window.prompt` 后 JS 线程挂起，等 `result.confirm(...)`）。但 Native 的业务（网络、数据库）往往是异步的，同步通道拿不到结果。

解法：JS 调用前把 callback 按一个**唯一 port** 存到 `window` 上，port 随 URI 传给 Native；Native 处理完后用 `loadUrl("javascript:JSBridge.onFinish(port, json)")` 把 port+结果回传，JS 按 port 取出 callback 执行。这就把同步通道改造成了异步 RPC。

#### 3.9.3 生产级必须有「消息队列」

两个硬约束：
1. **URL 长度限制**：`shouldOverrideUrlLoading` 方案下 URL 一般只能几 KB；
2. **连续调用丢消息**：`window.prompt` 同步阻塞，短时间连续调用会互相覆盖。

`WebViewJavascriptBridge` 的经典解法：JS 把消息 push 进 `sendMessageQueue`，然后**只发一个固定信号**（iframe 加载 `wvjbscheme://__WVJB_QUEUE_MESSAGE__`）；Native 收到信号后调用 `_fetchQueue()` 一次性取走整个队列，逐个处理后再把所有响应拼成一个 JSON 通过 `_handleMessageFromNative()` 一次性回传。把「N 次跨语言调用」压缩成「1 次信号 + 1 次取 + 1 次回」。

#### 3.9.4 被暴露方法的签名规范与线程模型

```java
public static void methodName(WebView webView, JSONObject jsonObj, Callback callback) { }
```

- **`public`**：反射要能访问；
- **`static`**：免建实例，直接按 Class 反射调用；
- **`void`**：结果走回调，因为可能异步；
- **`WebView`**：回调 JS 需要它；
- **`JSONObject`**：跨语言序列化成本最低；
- **`Callback`**：内部**弱引用 WebView**（异步任务未完成时 Activity 可能已销毁，强引用会泄漏 Activity），且 `apply()` 内部**必须切回主线程**（`loadUrl` 只能在主线程调用）。

空接口 `IBridge` 的一箭双雕：编译期类型约束 + ProGuard keep 规则的锚点（`-keepclassmembers class * implements ...IBridge { public static *** *(WebView, JSONObject, Callback); }`）。

#### 3.9.5 现代首选：AndroidX WebKit 的 `WebMessage` / `postWebMessage`

2026 年新项目**首选**，官方维护、原生支持 origin 白名单：

```kotlin
// 依赖：implementation "androidx.webkit:webkit:1.8.0"
// JS -> Native：注册监听器，并声明只允许哪些 origin 调用（安全核心）
val rule = WebViewCompat.WebMessageListener.OriginRule.create("https://m.example.com")
WebViewCompat.addWebMessageListener(webView, "nativeBridge", setOf(rule)) { view, message, sourceOrigin, isMainFrame, replyProxy ->
    val payload = JSONObject(message.data)
    // ... 执行业务
    replyProxy.postMessage("""{"code":0,"result":"ok"}""")   // 直接回传，无需 loadUrl
}
// Native -> JS：不刷新页面、不进历史栈
WebViewCompat.postWebMessage(webView, WebMessage("""{"event":"refresh"}"""), Uri.parse("https://m.example.com"))
```

```javascript
window.nativeBridge.postMessage(JSON.stringify({ method: 'getLocation' }));
```

**优势**：① 官方维护不依赖 hack；② **origin 白名单是一等公民**，非白名单页面的消息被框架直接忽略；③ `replyProxy` 异步回调一等公民，不用自己设计 port；④ 无 URL 长度限制、不阻塞 JS；⑤ `postWebMessage` 不刷新页面。

#### 3.9.6 加载本地 HTML 的正确姿势：`WebViewAssetLoader`

若业务必须加载 assets/ 里的 HTML，**不要开** `setAllowFileAccessFromFileURLs(true)` / `setAllowUniversalAccessFromFileURLs(true)`（API 16+ 默认 false，开了等于关同源策略）。正确做法：

```kotlin
val assetLoader = WebViewAssetLoader.Builder()
    .addPathHandler("/assets/", AssetsPathHandler(this))   // 映射到虚拟 https 域
    .build()
webView.webViewClient = object : WebViewClient() {
    override fun shouldInterceptRequest(view: WebView, req: WebResourceRequest): WebResourceResponse? {
        return assetLoader.shouldInterceptRequest(req.url)
    }
}
// 页面用 https://appassets.androidplatform.net/assets/index.html 加载
```

把 `assets/` 映射到虚拟的 `https://appassets.androidplatform.net/`，既保留同源策略又彻底避免 `file://` 的全部风险。

---

## 四、安全与加固：混淆、签名、HTTPS

### 4.1 ProGuard / R8

**四步流水线（ASCII）**

```
  输入 (.class + 依赖库)
      |
      v
  [1] Shrink    从 EntryPoint 出发做可达性分析，删除未使用的类/字段/方法
      |
      v
  [2] Optimize  非 EntryPoint 的类/方法改为 private/static/final；移除无用参数；方法内联
      |
      v
  [3] Obfuscate 非 EntryPoint 的类/方法/字段重命名为 a、b、c
      |
      v
  [4] Preverify 预校验（Android 的 Dalvik/ART 不需要，用 -dontpreverify 跳过）
      |
      v
  输出 (混淆后的 .class -> dex)
```

**EntryPoint**：ProGuard 从 `-keep` 指定的入口出发做可达性分析，入口及其可达成员不被移除/重命名。这就是「反射调用的类必须 keep」的原因——反射在字节码层面不可达。

**必须 keep 的四类（源文档）**
1. 泛型信息：`-keepattributes Signature`
2. 反射、序列化相关的类（Gson 的 Model、Serializable/Parcelable）
3. JNI 中调用的类（native 方法名依赖类名+方法名）
4. `AndroidManifest.xml` 中配置的类（四大组件由 Framework 反射创建）

**ProGuard vs R8**  `[补充]`

| 维度 | ProGuard | R8 |
| --- | --- | --- |
| 位置 | 独立的 `.class -> .class` 步骤，再由 D8 转 dex | 直接 `.class -> dex`，一步到位 |
| 引入 | 传统 | AGP 3.4+ 默认启用 |
| 速度 | 慢（多一遍 IO） | 快（与 D8 合并） |
| 规则 | proguard 规则 | **兼容 ProGuard 规则**，可直接复用 |
| Kotlin 支持 | 需额外注意（`@Metadata`、协程的 `SUSPEND` 等） | 内置 Kotlin 优化（处理 `@NotNull` 断言、`kotlinx` 元数据保留） |
| 输出 | mapping.txt / seeds.txt / usage.txt | 同样输出 `mapping.txt`，可用 `retrace` 或 R8 的 `ReTrace` 回溯 |

**常用规则（可直接复用）**
```proguard
# 通用
-keepattributes Signature                       # 泛型
-keepattributes *Annotation*
-keepattributes SourceFile,LineNumberTable      # 崩溃栈能看到行号
-dontpreverify
-dontoptimize                                   # AGP 默认 R8 配置里已优化，谨慎开启
-dontusemixedcaseclassnames                     # Windows 大小写不敏感，必须开

# 四大组件与 Manifest 引用类
-keep public class * extends android.app.Activity
-keep public class * extends android.app.Service
-keep public class * extends android.content.BroadcastReceiver
-keep public class * extends android.content.ContentProvider
-keep public class * extends android.app.Application

# XML 中使用的自定义 View（含两个/三个参数的构造）
-keepclasseswithmembers class * {
    public <init>(android.content.Context, android.util.AttributeSet);
    public <init>(android.content.Context, android.util.AttributeSet, int);
}
# View 的 setter/getter 供属性动画使用
-keepclassmembers public class * extends android.view.View {
    void set*(***);
    *** get*();
}

# 序列化
-keep class * implements android.os.Parcelable { public static final android.os.Parcelable$Creator *; }
-keepclassmembers class * implements java.io.Serializable {
    static final long serialVersionUID;
    private static final java.io.ObjectStreamField[] serialPersistentFields;
    private void writeObject(java.io.ObjectOutputStream);
    private void readObject(java.io.ObjectInputStream);
    java.lang.Object writeReplace();
    java.lang.Object readResolve();
}

# JNI
-keepclasseswithmembernames class * { native <methods>; }

# 枚举
-keepclassmembers enum * { public static **[] values(); public static ** valueOf(java.lang.String); }

# 内部类
-keepnames class com.xxx.ClassName$* { public <fields>; public <methods>; }

# 移除日志（注意：只在 release 且配合 -dontoptimize 失效风险；R8 下 assumenosideeffects 需开启 optimize）
-assumenosideeffects class android.util.Log {
    public static int v(...); public static int d(...); public static int i(...);
    public static int w(...); public static int e(...);
}
```
**通配符语义**：`?` 匹配单个字符（不含包分隔符）；`*` 匹配除包分隔符/目录分隔符以外的任意字符；`**` 匹配任意字符（含分隔符）；`!` 取反；`<init>` 构造函数、`<fields>` 所有字段、`<methods>` 所有方法；`%` 基本类型、`***` 任意类型、`...` 任意个数任意类型参数。

**mapping 回溯**：`retrace.sh -verbose mapping.txt obfuscated_stacktrace.txt`；每个 release 版本必须**归档 mapping.txt**（Google Play 会自动上传 `mapping.txt` 做后台栈还原）。

**资源混淆**：AndResGuard 把 `res/drawable/icon.png` 改成 `res/drawable/a.png` 并缩短资源名，减小 APK 且增加逆向难度；需要注意 `getIdentifier()` 这类动态资源访问会失效。

### 4.2 APK 签名方案：V1 / V2 / V3 / V4 `[补充]`

**APK 结构（ASCII）**

```
 +-------------------------------------------+
 | Contents of ZIP entries (from offset 0)    |  <-- V1 逐个校验这里的文件
 +-------------------------------------------+
 | APK Signing Block                          |  <-- V2/V3 签名在此（ID-value 对）
 |   +-------------------------------------+  |
 |   |  V2 Block (APK Signature Scheme v2) |  |
 |   |  V3 Block (+ key rotation)          |  |
 |   |  渠道信息（自定义 ID-value，如 Walle）|  |
 |   +-------------------------------------+  |
 +-------------------------------------------+
 | ZIP Central Directory                      |  <-- 校验其 offset/size
 +-------------------------------------------+
 | ZIP End of Central Directory (EOCD)        |  <-- 从这里反查 Signing Block
 +-------------------------------------------+
```

**校验流程（ASCII）**

```
 PackageParser / PackageManagerService 安装时
   |
   |-- 1. 读 EOCD -> 定位 Central Directory -> 反查 APK Signing Block
   |
   |-- 2. Block 存在?
   |      是 -> 3. 找 V3 Block（minSdk <= target 的那组）
   |              |-- 校验成功 -> 通过（V3）
   |              |-- 失败 -> 4. 找 V2 Block
   |                          |-- 校验成功 -> 通过（V2）
   |                          |-- 失败 -> 5. 回退 V1（META-INF）
   |      否 -> 5. 直接走 V1（JAR 签名）
   |
   |-- 6. V1 校验：解压每个文件算 SHA1-Digest -> 比对 MANIFEST.MF
   |             -> 对 MANIFEST.MF 整体/逐段算摘要 -> 比对 CERT.SF
   |             -> 用 CERT.RSA 里的公钥验 CERT.SF 的签名
   |
   |-- 7. 与已安装版本比对签名（升级校验）
   |
   |-- 8. V4（Android 11+）：用于 ADB 增量安装的 .idsig，基于 fs-verity Merkle 树，
          由内核在读取时逐块校验，不参与 PackageManager 的常规安装校验
```

**四代签名对比**

| 方案 | 引入 | 签名对象 | 存放位置 | 关键能力 | 缺点 |
| --- | --- | --- | --- | --- | --- |
| V1 (JAR) | API 1 | 逐文件摘要 | `META-INF/MANIFEST.MF`、`CERT.SF`、`CERT.RSA` | 兼容性最好 | 校验慢（需解压全量）；**不保护 ZIP 元数据**，可被「APK 注释通道 / 伪加密」利用；可被篡改后重签名 |
| V2 (APK Signature Scheme v2) | Android 7.0 (N) | 对「ZIP entries + Central Directory + EOCD」按 1MB 分块做摘要树再签名 | APK Signing Block | 校验快（无需解压）、完整性更强（保护整个文件）、**可在 Signing Block 里塞自定义 ID-value（渠道包）** | 7.0 以下不识别（需同时签 V1） |
| V3 | Android 9.0 (P) | 同 V2，增加签名历史链 | APK Signing Block | **密钥轮转（key rotation）**：可更换签名密钥且保留历史，升级仍被视为同一签名 | 9.0 以下不识别（仍需 V1/V2） |
| V4 | Android 11 (R) | fs-verity Merkle 树 | 独立 `.idsig` 文件（不在 APK 内） | 支持 **ADB 增量安装**（`adb install --incremental`），内核级逐块校验 | 依赖 V2/V3 存在；仅用于安装通道，不替代 V2/V3 |

**签名校验绕过与 V2 通道的黑产**
- 「V2 通道」指：V2 签名不校验 `APK Signing Block` 自身之外的某些区域，早期有工具往 EOCD 的注释字段、或在 Signing Block 里塞自定义 ID-value 写入渠道信息。正规做法是美团 Walle /  VasDolly 利用这个机制做**极速渠道包**（不改核心内容、不用重签名，只改 Signing Block 里的渠道 ID）。
- 反向风险：如果只签 V1，攻击者可以在 `META-INF/` 下加文件（该目录不参与 V1 校验），做成「伪装包 / 二次打包」。因此**至少同时签 V1 + V2**；`minSdk >= 24` 时可只签 V2/V3。
- 校验绕过的正经防御：运行时校验签名 fingerprint（见 4.3）+ `PackageManager.getPackageInfo(..., GET_SIGNING_CERTIFICATES)`；不要依赖 `GET_SIGNATURES`（已被多个签名来源污染）。

### 4.3 反编译与加固：攻防与代价

**攻方工具链**：`apktool`（资源+smali 反编译）、`dex2jar` + `jd-gui`（smali → Java）、`jadx`（直接 dex → Java）、`IDA Pro`/`Ghidra`（so 逆向）、`Frida`/`Xposed`（动态 hook）、`objection`。

**防方手段与代价**

| 手段 | 原理 | 防护强度 | 性能代价 |
| --- | --- | --- | --- |
| 代码混淆（R8） | 重命名 + 无用代码删除 | 中（仅增加阅读成本） | 几乎无 |
| 资源混淆（AndResGuard） | 缩短资源路径 | 低-中 | 无 |
| Dex 加壳（落地加载） | 原 dex 加密，启动时解密写到私有目录再 `DexClassLoader` 加载 | 中 | 启动 +100~500ms；解密 dex 落盘有被 dump 的风险 |
| Dex 加壳（不落地加载） | 直接 `DexClassLoader` 加载内存中的 dex（`InMemoryDexClassLoader`，API 26+） | 中-高 | 内存占用翻倍；需处理 ODEX |
| 指令抽取 / 函数级解密 | 方法体置空，运行时按需回填 | 高 | 每次首次执行有回填开销；兼容性风险 |
| VMP（虚拟机保护） | 把 dex 指令翻译成自定义字节码，由内置解释器执行 | 很高 | 执行效率下降数倍，只保护关键方法 |
| java2c | 关键 Java 方法翻译成 JNI | 高 | JNI 调用开销；调试困难 |
| so 加固 | UPX 加壳 / 自定义 linker / section 加密 / 反调试与反 Frida | 高 | 影响 so 加载时间 |
| 签名校验 + 双向校验 | so 层用反射拿 `PackageManager` 的签名，与 so 内预埋签名比对；不匹配就抛异常 | 中（防二次打包） | 极小 |

> 源文档的「双向加密」设计：so 层反射获取 App 签名 → 与 so 中预埋的正式签名比对 → 一致才允许加载 → 加密 Key/敏感数据放在 so 里，通过校验后才能取。

**加固的真实代价（必须权衡）**
1. **启动耗时**：解密 dex 通常在 Application 的 `attachBaseContext` 阶段，直接加在冷启动 T0 上。
2. **兼容性**：Android 版本升级（尤其是 ART 的 dex 加载路径、隐藏 API 限制）常导致加固壳崩溃；厂商 ROM、64 位、模拟器都有差异。
3. **崩溃栈失真**：加固后的栈需要厂商的回溯工具，与 R8 mapping 回溯链路叠加，排查成本高。
4. **体积**：壳 + 解密代码 + 对齐填充，通常增加几百 KB 到几 MB。
5. **合规**：Google Play 对某些壳行为（动态代码加载）有政策约束；国内应用市场对加固是默认要求。
6. **不要迷信加固**：加固只是抬高门槛，任何客户端防护都可被攻破；真正敏感的必须放服务端。

### 4.4 HTTPS 与证书校验（客户端视角） `[补充]`

> 完整的 TLS 握手/密码学另有专篇，本节只讲 Android 客户端相关的校验与风险点。

**常见漏洞写法（必须避免）**
```java
// 漏洞 1：TrustManager 空实现 -> 信任所有证书 -> 完全可被中间人
TrustManager[] tm = new TrustManager[]{ new X509TrustManager() {
    public void checkClientTrusted(X509Certificate[] c, String a) { }   // 空！
    public void checkServerTrusted(X509Certificate[] c, String a) { }   // 空！
    public X509Certificate[] getAcceptedIssuers() { return new X509Certificate[0]; }
}};
// 漏洞 2：不校验主机名 -> 任意域名的合法证书都能通过
HttpsURLConnection.setDefaultHostnameVerifier((hostname, session) -> true);
// 漏洞 3：onReceivedSslError 里 handler.proceed() -> WebView 放弃校验
```

**证书锁定（Certificate Pinning）**
```kotlin
// OkHttp 的 CertificatePinner：锁"证书公钥的 SHA-256 摘要"（SPKI pin）
val pinner = CertificatePinner.Builder()
    .add("api.example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")
    .add("api.example.com", "sha256/BBBB...")   // 备份 pin，用于证书轮换
    .build()
val client = OkHttpClient.Builder().certificatePinner(pinner).build()
```
- **SPKI pin（推荐）**：锁的是公钥，而不是整张证书；换证书只要密钥对不变，pin 依然有效。
- **Certificate pin（锁整张证书）**：证书一换（哪怕续期）就失效，运维风险极高。
- 必须**配置备份 pin**（至少一个备用密钥），否则密钥轮转时老客户端全部挂掉，只能强制升级。
- 抓包：`CertificatePinner` 会让 Charles/Fiddler 抓包失败，需要在 debug 变体里关闭或用 `-donotverify` 的 debug pin。
- 失败会抛 `SSLPeerUnverifiedException`。

**networkSecurityConfig（Android 7.0+）**
```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <!-- 正式包：只信任系统 CA，且锁定证书 -->
    <domain-config cleartextTrafficPermitted="false">
        <domain includeSubdomains="true">api.example.com</domain>
        <pin-set expiration="2027-01-01">
            <pin digest="SHA-256">AAAA...=</pin>
            <pin digest="SHA-256">BBBB...=</pin>  <!-- 备份 -->
        </pin-set>
    </domain-config>
    <!-- 仅 debug：允许安装用户 CA（用于抓包） -->
    <debug-overrides>
        <trust-anchors>
            <certificates src="system" />
            <certificates src="user" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```
```xml
<application android:networkSecurityConfig="@xml/network_security_config" ... />
```

| 版本 | 行为变化 |
| --- | --- |
| Android 6.0 及以下 | 默认信任**系统 CA + 用户 CA**（用户手动安装的 Charles 证书可直接抓包） |
| Android 7.0 (N) | 默认**只信任系统 CA**（除非 App 显式配置 `trust-anchors` 含 `user`）；引入 `networkSecurityConfig` |
| Android 9.0 (P) | 默认**禁止明文 HTTP**（`cleartextTrafficPermitted` 默认 false）；需要明文必须显式声明域或 `android:usesCleartextTraffic="true"` |
| Android 10 (Q) | 进一步收紧对非 SDK 接口、`/proc/net` 等信息的访问 |

### 4.5 敏感信息存储

| 方案 | 算法 | 适用场景 |
| --- | --- | --- |
| AndroidKeyStore | 密钥由 TEE/StrongBox 硬件保护，私钥永不出安全区 | 根密钥、签名密钥、 biometric 绑定密钥 |
| `EncryptedSharedPreferences`（Jetpack Security） | 值用 AES-256-GCM，key 用 AES-256-SIV（确定性加密才能做 key 查询）；主密钥存 AndroidKeyStore | 替代 SP 存 token/敏感配置 |
| `EncryptedFile` | AES-256-GCM 流式加密 | 敏感文件 |
| SQLCipher | 整库 AES 加密 | 本地敏感结构化数据 |
| so + 签名双向校验 | 见 4.3 | 加密 Key、API secret（仍是"抬高门槛"而非绝对安全） |

```kotlin
val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()
val sp = EncryptedSharedPreferences.create(
    context, "secret_prefs", masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
)
sp.edit().putString("token", token).apply()
```

### 4.6 组件导出风险

- Android 12 (API 31) 起：Manifest 中带 `<intent-filter>` 的 `Activity`/`Service`/`Receiver` **必须显式声明 `android:exported`**，否则安装时报错（`INSTALL_FAILED_VERIFICATION_FAILURE` / 编译期 Lint 报错）。
- 不对外暴露的组件一律 `android:exported="false"`。
- `ContentProvider` 注意 `android:grantUriPermissions` 与 `FLAG_GRANT_READ_URI_PERMISSION` 的临时授权范围。
- 导出组件必须校验调用方：`Binder.getCallingUid()`、`checkCallingPermission()`、对传入 URI/路径做白名单与 `../` 过滤（防目录穿越）、对传入 Class 名做白名单（防反序列化/反射加载）。
- `WebView` 的 `addJavascriptInterface` 本身就是一种"导出"，见 3.8。

---

## 五、权限体系

### 5.1 权限分类与申请流程（ASCII）

```
 权限分类
 --------
 [Normal]         安装即授予，不涉及隐私（INTERNET、ACCESS_NETWORK_STATE、VIBRATE...）
 [Dangerous]      涉及隐私/用户数据，需运行时申请（按"权限组"授予）
 [Signature]      只有与定义方同签名的 App 才能获得（系统级）
 [Special]        特殊权限，需跳系统设置页（悬浮窗、修改系统设置、安装未知来源、无障碍...）

 运行时申请流程
 --------------
 1) ContextCompat.checkSelfPermission(ctx, perm)
      |-- PERMISSION_GRANTED -> 直接执行
      |-- PERMISSION_DENIED
            |
 2) ActivityCompat.shouldShowRequestPermissionRationale(activity, perm)
      |-- true  -> 之前拒绝过（但没勾"不再询问"）-> 弹"为什么要这个权限"的解释 UI
      |-- false -> 首次询问，或已永久拒绝，或 targetSdk<23，或厂商 ROM 魔改
      |
 3) requestPermissions(new String[]{perm}, REQ_CODE)   // 系统弹窗（Android 6~12 风格各异）
      |-- 用户选择
 4) onRequestPermissionsResult(REQ_CODE, perms, grantResults)
      |-- GRANTED -> 执行
      |-- DENIED  -> 再问一次 shouldShowRequestPermissionRationale
                       |-- false -> 已被永久拒绝 -> 引导去设置页
                       |-- true  -> 可再解释后再申请
 5) 永久拒绝引导：
      Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS,
             Uri.parse("package:" + ctx.getPackageName()))
```

### 5.2 shouldShowRequestPermissionRationale 的三态语义

| 场景 | 返回值 | 正确处理 |
| --- | --- | --- |
| 从未申请过（首次） | `false` | 直接申请，不要弹解释 |
| 拒绝过一次（未勾"不再询问"） | `true` | 弹解释 UI，再申请 |
| 拒绝并勾选"不再询问" / 被策略永久拒绝 | `false` | 引导到设置页；不要再弹系统框（不会弹出且直接回调 DENIED） |
| `targetSdkVersion < 23` | 恒 `false` | 需要用 AppOps 或其他手段判断 |
| 部分国产 ROM（Oppo/Vivo 旧版本） | 行为不一致 | 源文档建议用 AndPermission 这类做了 `OppoVivoCompat` 的库 |

**`targetSdk < 23` 的兼容困境（源文档实测）**
- `ContextCompat.checkSelfPermission` 在 API < 23 内部走 `PackageManager.checkPermission`，只要 Manifest 里声明过就返回 `PERMISSION_GRANTED` → **失效**。
- `PermissionChecker` 内部走 `AppOpsManagerCompat.permissionToOp()`，而该方法在 API < 23 直接返回 `null` → 也返回 granted → **同样失效**。
- `AppOpsManager.checkOp` 是隐藏 API，需要反射，且国产 ROM 返回值不一致。
- 结论：低 targetSdk 下无法可靠判断"用户在设置里关掉了权限"，只能 try-catch 兜底 + 引导设置页。这也是各大市场强制 `targetSdk >= 26`（现已更高）的动因之一。

### 5.3 Android 6 → 14 权限变化时间线 `[补充：源文档只覆盖到 Android Q，后续版本为补充]`

| 版本 | 变化 |
| --- | --- |
| Android 6.0 (23) | **运行时权限**引入；危险权限按组授予；`requestPermissions` / `onRequestPermissionsResult` |
| Android 8.0 (26) | 安装未知应用需 `REQUEST_INSTALL_PACKAGES`（特殊权限，跳设置页）；`android.permission.SYSTEM_ALERT_WINDOW` 收紧 |
| Android 9.0 (28) | 限制后台访问传感器/麦克风/摄像头；`READ_PHONE_STATE` 受限；引入 `FOREGROUND_SERVICE` 权限 |
| Android 10 (29) | **分区存储（Scoped Storage）**；`ACCESS_BACKGROUND_LOCATION` 独立出来，必须单独申请；后台启动 Activity 受限 |
| Android 11 (30) | **单次授权**（"仅在使用期间允许"，进程下次启动失效）；**权限自动重置**（长期未使用的 App 权限被系统自动撤销，`AndroidManifest` 可声明豁免）；连续多次拒绝视为永久拒绝；分区存储强制执行 |
| Android 12 (31) | **近似位置** `ACCESS_COARSE_LOCATION`（用户可选择"大致位置"）；蓝牙权限拆分 `BLUETOOTH_SCAN` / `BLUETOOTH_ADVERTISE` / `BLUETOOTH_CONNECT`（不需要位置权限）；`android:exported` 强制声明 |
| Android 13 (33) | **通知权限** `POST_NOTIFICATIONS`（危险权限，需运行时申请）；媒体权限细分 `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` / `READ_MEDIA_AUDIO`（取代 `READ_EXTERNAL_STORAGE`）；`NEARBY_WIFI_DEVICES`（取代 Wi-Fi 需要位置）；`BODY_SENSORS_BACKGROUND` |
| Android 14 (34) | **部分照片访问** `READ_MEDIA_VISUAL_USER_SELECTED`（用户可选择部分照片）；`ACCESS_COARSE_LOCATION` 与精确位置的组合变化；后台启动进一步收紧 |

### 5.4 特殊权限

| 权限 | 获取方式 |
| --- | --- |
| `SYSTEM_ALERT_WINDOW`（悬浮窗） | `Settings.ACTION_MANAGE_OVERLAY_PERMISSION` + `Settings.canDrawOverlays()` |
| `WRITE_SETTINGS`（修改系统设置） | `Settings.ACTION_MANAGE_WRITE_SETTINGS` + `Settings.System.canWrite()` |
| `REQUEST_INSTALL_PACKAGES`（安装未知应用） | `Settings.ACTION_MANAGE_UNKNOWN_APP_SOURCES` + `packageManager.canRequestPackageInstalls()` |
| `MANAGE_EXTERNAL_STORAGE`（所有文件访问） | `Settings.ACTION_MANAGE_APP_ALL_FILES_ACCESS_PERMISSION` + `Environment.isExternalStorageManager()`（Play 政策严格限制） |
| 无障碍服务 | `Settings.ACTION_ACCESSIBILITY_SETTINGS`（不是权限，是服务开关） |
| `PACKAGE_USAGE_STATS` | `Settings.ACTION_USAGE_ACCESS_SETTINGS` |

### 5.5 权限库设计要点（以 AndPermission 为例）

```
 AndPermission.with(activity/fragment/context)
     .runtime()                       // 运行时权限；另有 install()/overlay()/notification()/setting()
     .permission(perms...)            // 内部先校验是否在 Manifest 注册
     .rationale(...)                  // 拦截器：被拒时展示解释
     .onGranted(...) / onDenied(...)
     .start()
         |
         v
   MRequest.start()
     1) getDeniedPermissions() 过滤已授予的
     2) getRationalePermissions() 判断是否需要解释
     3) execute() -> BridgeRequest -> RequestManager（单线程池 + LinkedBlockingQueue）
     4) BridgeActivity.requestPermission()  // 用一个透明 Activity 承载，避免宿主 Activity 被回收
     5) onRequestPermissionsResult -> Messenger（LocalBroadcast）回传 deniedList
     6) 回调前用 DOUBLE_CHECKER 再查一次（防 ROM 异步延迟导致结果不准）
```
- 工厂按 ROM 分派：`OppoVivoRequestFactory` / `MRequestFactory`（API >= 23）/ `LRequestFactory`。
- 用透明 `BridgeActivity` 承载申请：解耦宿主生命周期，也避免 `startActivityForResult` 与权限回调混用。
- 二次校验（DOUBLE_CHECKER）：部分 ROM 的 `grantResults` 不可靠，回调后重新 `checkSelfPermission`。

### 5.6 权限与隐私合规

- **最小必要**：只申请业务真正需要的权限；不与功能无关地预申请。
- **弹窗时机**：在用户触发相关功能时申请（如点"拍照"才申请相机），不要在启动页一次性申请全部权限（既是体验问题，也是合规风险，且显著拉低授权率）。
- **先解释后申请**：`shouldShowRequestPermissionRationale == true` 时用自有 UI 说明用途，再拉系统弹窗。
- **拒绝可降级**：被拒后不能崩溃/退出，应有降级路径。
- **隐私政策**：需在用户可见的隐私政策中列明权限用途；`targetSdk` 升级要同步评估（源文档提到 `targetSdkVersion` 升级的风险点同步到 Wiki）。
- Android 10 起获取手机状态信息（IMEI 等）被禁止，需改用 `ANDROID_ID` / 广告 ID / 自有设备标识。

---

## 六、屏幕适配

### 6.1 基础概念与换算

```
 px  = dp * (dpi / 160)        // density = dpi / 160
 dp  = px / density
 sp  = 字体单位，同样按 density 缩放，且额外受"系统字体缩放"影响（scaledDensity）
 dpi = sqrt(w^2 + h^2) / 屏幕英寸

 例：1920x1080、4.95 英寸
   dpi = sqrt(1920^2 + 1080^2) / 4.95 ≈ 445dpi -> xxhdpi 档
```

| 密度档位 | dpi 范围 | 比例 | 常见分辨率 |
| --- | --- | --- | --- |
| ldpi | 0~120 | 0.75 | 240x320 |
| mdpi | 120~160 | 1 | 320x480 |
| hdpi | 160~240 | 1.5 | 480x800 |
| xhdpi | 240~320 | 2 | 720x1280 |
| xxhdpi | 320~480 | 3 | 1080x1920 |
| xxxhdpi | 480~640 | 4 | 4K |

### 6.2 资源限定符与优先级 `[补充：限定符优先级表为官方顺序，源文档只提到 sw/large]`

Android 按**固定顺序**逐轮淘汰不匹配的目录（下表从上到下优先级由高到低）：

| 顺序 | 限定符 | 示例 |
| --- | --- | --- |
| 1 | MCC / MNC | `mcc310` |
| 2 | 语言与文字 | `zh-rCN`、`b+zh+Hans` |
| 3 | 布局方向 | `ldrtl` / `ldltr` |
| 4 | **smallestWidth** | `sw600dp`（屏幕较短边的最小宽度，与当前方向无关） |
| 5 | 可用宽度 | `w720dp`（随横竖屏变化） |
| 6 | 可用高度 | `h1024dp` |
| 7 | 屏幕尺寸 | `small` / `normal` / `large` / `xlarge`（3.2 后废弃，推荐用 sw） |
| 8 | 屏幕纵横比 | `long` / `notlong` |
| 9 | 圆形屏幕 | `round` / `notround` |
| 10 | 广色域 | `widecg` / `nowidecg` |
| 11 | HDR | `highdr` / `lowdr` |
| 12 | 屏幕方向 | `port` / `land` |
| 13 | UI 模式 | `car` / `desk` / `television` / `watch` / `vrheadset` |
| 14 | 夜间模式 | `night` / `notnight` |
| 15 | 像素密度 | `ldpi` ~ `xxxhdpi`、`nodpi`、`anydpi`、`tvdpi` |
| 16~21 | 触摸屏类型、键盘、输入法、导航键、非触摸导航、API 版本 | - |

**`sw<N>dp` vs `w<N>dp` vs `h<N>dp`**
- `sw<N>dp`：屏幕**较短边**的 dp 值，**不随横竖屏变化**。选平板/选布局分水岭用它（如 `sw600dp`）。
- `w<N>dp`：当前方向下**可用宽度**，横竖屏切换时会变。适合"宽度够就双栏"的响应式布局。
- `h<N>dp`：当前可用高度，较少用（受状态栏/导航栏影响）。

**布局别名**（避免多份 main.xml 重复维护）
```xml
<!-- res/values/layout.xml -->
<resources><item name="main" type="layout">@layout/main_onepane</item></resources>
<!-- res/values-sw600dp/layout.xml -->
<resources><item name="main" type="layout">@layout/main_twopanes</item></resources>
<!-- 代码统一 setContentView(R.layout.main) -->
```

### 6.3 three 主流适配方案对比

| 方案 | 原理 | 优点 | 坑 |
| --- | --- | --- | --- |
| **dp + 限定符 + 自适应布局**（官方） | `wrap_content` / `match_parent` / `weight` / ConstraintLayout；必要时 `sw<N>dp` 出不同布局 | 官方支持、无副作用、兼容多窗口/折叠屏 | 需要设计配合；对"严格还原设计稿 1:1"的场景不够 |
| **smallestWidth 限定符（dimens）** | 生成 `values-sw<N>dp/dimens.xml`，如设计稿 360dp 宽 → `sw360dp` 下 `dp_1 = 1dp`，`sw400dp` 下 `dp_1 = 1.1111dp` | 不改系统行为；只影响引用了 dimen 的地方；可脚本自动生成（ScreenMatch 插件） | 需要生成大量 `values-swXXXdp` 文件（APK 体积 + 维护）；只能覆盖已生成的档位，未覆盖的档位会回退到最近的（可能有细小误差）；字体 dimen 需要单独一套 |
| **今日头条方案（改 DisplayMetrics）** | 把 `density = 屏幕真实宽度px / 设计稿总宽度dp`，从而让 `px = dp * density` 恒等于设计稿比例 | 一套 `dp` 值通吃所有机型；改动极小；UI 直接按设计稿写 | **改的是全局 DisplayMetrics**，系统控件（Toast、Dialog、系统 WebView）、三方库一律受影响；`scaledDensity` 若不一起改会导致字体不跟随；改 `density` 后 **dp 不再代表真实物理尺寸**；多窗口/分屏/折叠屏下屏幕宽度变化时需要重新计算；部分 ROM 上系统服务持有旧 DisplayMetrics 导致不一致 |

**今日头条核心代码（示意）**
```kotlin
fun adapt(context: Context, designWidthDp: Float) {
    val dm = context.resources.displayMetrics
    val targetDensity = dm.widthPixels / designWidthDp           // 关键：让 density 与设计稿对齐
    val targetScaledDensity = targetDensity * (dm.scaledDensity / dm.density)  // 保留用户的字体缩放比例
    val targetDensityDpi = (targetDensity * 160).toInt()
    dm.density = targetDensity
    dm.scaledDensity = targetScaledDensity
    dm.densityDpi = targetDensityDpi
    // 若使用 Application Context 适配，还要同步 Application 的 DisplayMetrics
    (context.applicationContext.resources.displayMetrics).apply {
        density = targetDensity; scaledDensity = targetScaledDensity; densityDpi = targetDensityDpi
    }
}
// 坑：用户改了系统字体大小后需要重新计算 scaledDensity，
// 通常要注册 ComponentCallbacks / onConfigurationChanged 重算
```

**选型建议**
- 新项目、能接受设计侧配合：**官方方案（dp + ConstraintLayout + sw 限定符）** + 关键尺寸用 `sw` 的 dimen 兜底。
- 需要 1:1 还原且设计稿固定宽度：今日头条方案（但要在基类 Activity 里统一做，并充分测试系统控件与三方库）。
- 中大型存量项目：smallestWidth + 脚本生成，改动可控。
- **不要混用**今日头条与 smallestWidth 两套。

### 6.4 刘海屏 / 挖孔屏 / 折叠屏

```java
// Android 9 (API 28) DisplayCutout
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
    View decorView = getWindow().getDecorView();
    WindowInsets insets = decorView.getRootWindowInsets();
    DisplayCutout cutout = insets.getDisplayCutout();
    if (cutout != null) {
        List<Rect> boundingRects = cutout.getBoundingRects();   // 每个缺口的位置
        int safeInsetTop = cutout.getSafeInsetTop();             // 安全区
    }
    WindowManager.LayoutParams lp = getWindow().getAttributes();
    lp.layoutInDisplayCutoutMode =
        WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES;  // 内容延伸到缺口区
    // DEFAULT: 竖屏时避让，横屏可能被裁；NEVER: 永不使用缺口区；ALWAYS(API30+): 总是延伸
    getWindow().setAttributes(lp);
}
```

| 场景 | 适配要点 |
| --- | --- |
| 刘海/挖孔 | `DisplayCutout` + `layoutInDisplayCutoutMode`；状态栏高度不要硬编码，用 `WindowInsets` 拿；不要用 `getSystemWindowInsetTop` 的旧写法 |
| 折叠屏 | Android 10 起 `resizeableActivity`；用 **Jetpack WindowManager** 的 `FoldingFeature`（`isSeparating`、`occlusionType`、`orientation`、`bounds`）判断折叠态/半开态；用 `WindowMetricsCalculator` 拿真实可用尺寸，别用 `Display.getRealSize()`（已废弃） |
| 多窗口/自由窗口 | Android 7 分屏、Android 10 自由窗口、Android 12 起大屏设备可忽略 `resizeableActivity`；用 `android:configChanges="screenSize|smallestScreenSize|screenLayout|orientation"` 或**正确保存/恢复状态**；`onConfigurationChanged` 里重算 density（今日头条方案必须） |
| 深色模式 | `values-night` / `drawable-night`；`AppCompatDelegate.setDefaultNightMode(MODE_NIGHT_FOLLOW_SYSTEM)`；Web 内容可用 `android:forceDarkAllowed` 或 CSS `prefers-color-scheme` |
| App 内语言（Android 13+） | 系统「应用语言偏好」；`androidx.appcompat 1.6+` 用 `AppCompatDelegate.setApplicationLocales()`；Manifest 里加 `LocaleConfig`（`android:localeConfig`） |

---

## 七、序列化

### 7.1 四种序列化对比

| 方案 | 编码 | 速度 | 体积 | 可读性 | 版本兼容 | 典型用途 |
| --- | --- | --- | --- | --- | --- | --- |
| `Serializable` | Java 原生二进制（含类名/字段名/元数据） | 最慢（反射 + 递归对象图 + 大量临时对象） | 大 | 否 | 靠 `serialVersionUID`，兼容性脆弱 | 存磁盘、Intent/Bundle 传（不推荐） |
| `Parcelable` | Android Parcel（共享内存） | 最快（约 Serializable 的 10 倍+） | 小 | 否 | **无**（布局变化即不兼容） | **IPC / Bundle / 状态保存** |
| JSON（Gson/Moshi） | 文本 | 中等（反射或 codegen） | 大（字段名重复） | 是 | 好（字段增删容错） | 网络传输、配置文件 |
| ProtoBuf | 二进制 TLV（tag-length-value + varint） | 快（codegen，无反射） | 最小（约为 JSON 的 1/3~1/10） | 否（需 .proto） | **最好**（字段号 + 未知字段跳过） | 网络、本地存储（MMKV/DataStore） |
| FlatBuffers | 二进制 + 零拷贝 | 访问阶段最快（无需反序列化） | 略大于 protobuf | 否 | 好 | 游戏/高频读取大数据 |

### 7.2 Serializable 的坑（Effective Java 视角）

- **必须显式声明 `serialVersionUID`**：不声明时 JVM 按类名、字段名、方法签名等计算，改动任意一个字段就会导致 UID 变化，反序列化抛 `InvalidClassException`。
- **反序列化是隐藏的构造器**：不调用任何构造函数、不走构造逻辑，`final` 字段也能被写入 → 破坏不变式、破坏单例（需 `readResolve`）。
- **增加 bug 与安全漏洞面**：攻击者可以构造恶意字节流触发 `readObject` 中的逻辑（反序列化 Gadget 链）。防御：`readObject` 中 `defaultReadObject()` 后做**有效性检查 + 保护性拷贝**（`start = new Date(start.getTime())`）。
- **默认序列化会镜像物理表示**：如把链表序列化会逐节点递归，10000 个节点可能**栈溢出**；应自定义 `writeObject`/`readObject` 只写逻辑内容（`size` + 元素）。
- **内部类不应实现 Serializable**（隐式持有外部类引用），静态内部类才可以。
- **序列化代理模式**（`writeReplace` + 私有静态代理类 + `readResolve`）是复杂不可变类的推荐做法；局限是不能用于可被继承的类、不能处理对象图中的环。
- `transient` 字段不被默认序列化；自定义序列化时 `writeObject` 必须先调 `defaultWriteObject()`。

### 7.3 Parcelable

```kotlin
@Parcelize                                 // Kotlin 插件自动生成 CREATOR 与 writeToParcel
data class User(val name: String, val age: Int, val tags: List<String>) : Parcelable
```
```java
// 手写（注意：写入顺序必须与读取顺序完全一致）
@Override public void writeToParcel(Parcel dest, int flags) {
    dest.writeString(name); dest.writeInt(age); dest.writeStringList(tags);
}
protected User(Parcel in) {
    name = in.readString(); age = in.readInt(); tags = in.createStringArrayList();
}
```
- **Parcel 不是持久化格式**：数据只在同一进程/跨进程的 Binder 缓冲区里传递，`Parcel` 在不同 Android 版本的实现可能变化，**不要把它写到磁盘或网络**。持久化请用 ProtoBuf / JSON。
- 读写顺序必须严格一致，否则数据错位（最典型的坑）。
- `@Parcelize` 的局限：需要 `kotlin-parcelize` 插件（老的 `kotlin-android-extensions` 已废弃）；自定义类型需要写 `Parceler`；抽象类/密封类的 Parcelable 支持有限。
- **为什么快**：直接写内存（Binder mmap 的缓冲区），无需反射、无需 IO、无需写类型元数据。

### 7.4 Bundle 的 1MB 限制与 TransactionTooLargeException `[补充]`

```
 进程 A（App）                       Binder 驱动                      进程 B（system_server）
 -----------                        -----------                      --------------------
 Intent/Bundle 序列化进 Parcel
     |
     +---> Binder 事务缓冲区（mmap 出来的、进程级共享、默认 1MB）
     |        |
     |        +-- 该缓冲区是**整个进程所有 Binder 事务共享**的，
     |            不是"单次调用 1MB"！并发多个事务会叠加。
     |
     +--> 超过 -> TransactionTooLargeException
            （logcat 里伴随 "!!! FAILED BINDER TRANSACTION !!!"）
```
- 触发点：`startActivity(intent)` 携带大 Bundle、`onSaveInstanceState` 存大数据、`ActivityResult` 返回大对象、一次性 `putParcelableArrayList` 几千条。
- 常见误判：以为 1MB 是"单个 Intent 的限制"，实际是**进程级的总事务缓冲**，且还要扣除其他并发事务占用。
- 解法：
  1. 只传 **id / key**，接收方自己查库或查内存缓存（单例 Repository / 全局 ViewModel）。
  2. 大对象走文件或数据库，传 URI / 主键（配合 `FLAG_GRANT_READ_URI_PERMISSION`）。
  3. `onSaveInstanceState` 只存轻量状态（滚动位置、输入框内容、当前 tab），大数据走 `ViewModel`（进程内）或持久化存储（进程被杀也能恢复）。
  4. `ActivityResult` 返回时避免返回 Bitmap，改传本地路径或内存缓存 key。
  5. 排查工具：`adb shell dumpsys activity` / 在 `Application` 里 hook `Binder`；或用 `TooLargeTool`（Square）打印 Bundle 各 key 的体积。

### 7.5 ProtoBuf 编码要点 `[补充]`

```
 一条消息 = 若干字段，每个字段 = Tag(varint) + [Length] + Value
 Tag = (field_number << 3) | wire_type
 wire_type: 0=Varint  1=64-bit  2=Length-delimited  3=Start group  4=End group  5=32-bit

 例：age = 150，字段号 2，wire_type 0
   Tag = (2 << 3) | 0 = 0x10
   Varint(150) = 0x96 0x01   （小端 7 位分组，高位为 continuation bit）
   -> 0x10 0x96 0x01  共 3 字节（JSON 里 "age":150 是 9 字节）
```
- **向后兼容**：字段号即契约；新增字段用新号，老版本解析时跳过未知字段；删除字段要 `reserved` 保留号，防止复用导致语义错乱。
- `optional` / `repeated` / `oneof` 语义；proto3 无 `required`（避免兼容灾难）。
- Android 上用 **protobuf-lite**（体积小、无反射），Room/DataStore 默认走 lite。

---

## 八、注解、反射与 APT

### 8.1 注解生命周期

| `@Retention` | 存活到 | 读取方式 | 典型 |
| --- | --- | --- | --- |
| `SOURCE` | 源码阶段，编译成 class 后消失 | 只在编译期（APT / IDE / Lint）可见 | `@Override`、`@Nullable`、`@IntDef`、Lombok |
| `CLASS`（默认） | class 文件中，但 JVM 加载后不可见 | 字节码工具（ASM）可见，**运行时 `getAnnotation()` 拿不到** | 部分 AOP/插桩场景 |
| `RUNTIME` | 运行时可通过反射读取 | `clazz.getAnnotation(...)` | Gson `@SerializedName`、Retrofit `@GET`、Room `@Entity` |

> 易错点：想用反射读注解必须用 `RUNTIME`；很多框架的注解实际是 `CLASS`（如 Dagger 早期用 `CLASS`+APT），运行时读不到。

### 8.2 反射的性能代价与限制

**代价来源（ASCII）**

```
 直接调用: obj.method(arg)
     -> 编译期确定符号，JIT 可内联，一次跳转

 反射调用: method.invoke(obj, arg)
     1) Class.forName / getDeclaredMethod：字符串查表，可能触发类解析
     2) 每次 invoke 都要做可访问性检查（setAccessible(true) 可缓存跳过）
     3) 参数被装箱成 Object[]（产生临时数组 + 基本类型装箱）
     4) Method 对象内部是 MethodAccessor，前若干次走 NativeMethodAccessorImpl
        （JNI 调用），超过阈值（约 15 次）才膨胀为字节码生成的访问器
     5) 调用点多态，**JIT 无法内联**，也无法做逃逸分析等优化
```

| 维度 | 说明 |
| --- | --- |
| 单次调用耗时 | 反射比直接调用慢**数倍到十几倍**（随 JDK/ART 版本与调用次数变化） |
| JIT | 反射调用点无法内联，影响方法内联与后续优化 |
| 内存 | `Class`/`Method`/`Field` 对象本身占内存，且 ART 上 `setAccessible` 可能触发 `Class` 的 dex 缓存解析 |
| **Android 9+ 隐藏 API 限制** | 反射调用**非 SDK 接口**（`@hide`）：浅灰名单警告 → 深灰名单（targetSdk 限制）→ 黑名单直接抛 `NoSuchMethodError` / `ClassNotFoundException`。插件化里的 `ActivityThread`、`LoadedApk` hook 都受影响 |
| Android 12+ | 部分非 SDK 接口被彻底移除；`VMRuntime.setHiddenApiExemptions` 的绕过在高版本失效 |
| ART 的 `.class` 解析 | 反射非 SDK 类会触发 dex 中该类的完整解析，有额外开销 |

**缓存策略**：`Class`、`Method`、`Field` 对象要缓存（静态 Map），`setAccessible(true)` 只调一次；但缓存本身会持有 ClassLoader 引用，注意泄漏。

### 8.3 APT：编译期注解处理

**编译流程（ASCII）**

```
 javac 启动
    |
    v
 [1] 解析所有源文件 -> 生成 AST -> 把外部可见定义填入符号表
    |
    v
 [2] 调用所有注册的 AbstractProcessor（JSR-269）
    |     round 1: 处理源码上的注解
    |              |-- 通过 Filer 生成了新的 .java 文件？
    |              |      是 -> round 2：新文件也被送进注解处理器
    |              |            （如此循环，直到不再产生新文件）
    |              |      否 -> 结束
    v
 [3] 语义分析 + 字节码生成（类型检查、控制流分析、泛型擦除、去语法糖）
```
- **核心限制**：APT **不能修改已有的类**（只能新增 `.java`/`.class` 文件）。要修改已有类必须上 ASM / Transform / AST 修改（javac 内部 API `com.sun.tools.javac.*`，非标准 API）。
- 每执行一次 `process()` 是一个 **round**；`process()` 返回 `true` 表示"这些注解我已处理，其他 Processor 别管了"。

**标准实现骨架**
```java
@AutoService(Processor.class)                        // Google AutoService 自动生成
                                                     // META-INF/services/javax.annotation.processing.Processor
@SupportedAnnotationTypes({"com.example.BindData"})
@SupportedSourceVersion(SourceVersion.RELEASE_8)
public class BindDataProcessor extends AbstractProcessor {

    private Filer mFiler; private Types types; private Elements elements; private Messager mMessager;

    @Override public synchronized void init(ProcessingEnvironment env) {
        super.init(env);
        mFiler = env.getFiler();                     // 生成文件
        types = env.getTypeUtils();                  // 类型工具
        elements = env.getElementUtils();            // 元素工具
        mMessager = env.getMessager();               // 报错（会中断编译，比 println 靠谱）
    }

    @Override public boolean process(Set<? extends TypeElement> annotations, RoundEnvironment roundEnv) {
        for (Element e : roundEnv.getElementsAnnotatedWith(BindData.class)) {
            if (e.getKind() != ElementKind.FIELD) {
                mMessager.printMessage(Diagnostic.Kind.ERROR, "只能标注字段", e);
                return true;
            }
            // ...用 javapoet 生成代码
        }
        return true;
    }
}
```
**生成代码（javapoet）**
```java
JavaFile.builder(packageName, classBuilder.build()).build().writeTo(filer);
// 产物示例（源文档 apt实现.md 的真实输出）：
public class TeacherParseHelper {
  public static void bindData(JSONObject data, Teacher bean) {
    bean.name = (java.lang.String) data.optString("name");
    bean.age = (int) data.optInt("age");
  }
}
```
**关键 API**：`AbstractProcessor`、`ProcessingEnvironment`（`Filer` / `Types` / `Elements` / `Messager`）、`RoundEnvironment`（`getElementsAnnotatedWith` / `processingOver`）、`Element`（`TypeElement` / `ExecutableElement` / `VariableElement` / `PackageElement`）、`TypeMirror` + `TypeKind`。
**Gradle**：`annotationProcessor project(':compiler')`（Kotlin 用 `kapt`）；`annotationProcessor` 的依赖**不会打进 APK**。APT 插件还负责把生成目录加入 IDE 源码路径。

**APT 解决反射慢的真实案例**（源文档实测）：Gson/Jackson 用反射解析 JSON 太慢 → 用 APT 在编译期生成 `bindData(JSONObject, Bean)` 的直接赋值代码 → 10000 次解析从 ~130ms 降到 ~190ms（含两段不同测试，结论是**自生成代码明显快于反射方案**）。

### 8.4 APT vs ASM/Transform vs AST 修改

| 方案 | 时机 | 能做什么 | 不能做什么 | 典型 |
| --- | --- | --- | --- | --- |
| 运行时注解 + 反射 | 运行时 | 动态、灵活 | 慢；无法混淆友好；无编译期校验 | 早期 ButterKnife、早期 xUtils |
| **APT** | javac 的注解处理阶段 | 扫描注解、生成新源文件、编译期报错 | **不能修改已有类**；只能生成源码级代码 | Room、Dagger2、ARouter、Glide、DataBinding、ViewBinding |
| **ASM / Transform（AGP Instrumentation）** | `.class` → `.dex` 之间 | **可以修改任意已有类的字节码**（插桩、方法替换、加字段） | 不感知源码语义；写 opcode 门槛高；AGP 7+ 用 `AsmClassVisitorFactory` 替代旧 `Transform` | 全埋点、线程/IO 监控、隐私合规 API 拦截、热修复插桩 |
| **AST 修改**（`com.sun.tools.javac.*`） | javac 解析后、字节码生成前 | 在 AST 层增删节点（比字节码更接近源码语义） | 依赖 javac 内部 API，非标准、易随 JDK 版本破裂 | Lombok（Java）；Android 上较少用 |

### 8.5 ButterKnife 为什么被弃用 `[补充]`

```
 阶段 1：运行时注解 + 反射
     @InjectView(R.id.tv) -> 运行时 ButterKnife.inject(this) 反射找字段
     问题：反射慢、每次都要遍历 Class 的 Field、混淆易踩坑

 阶段 2：编译期 APT 生成 *_ViewBinding
     编译期生成 findViewById 的直接调用，零反射
     残留问题：
       - Library 模块中 R.id 不是 final（非传递性），不能用注解常量
         -> 需要 R2 + 插件，复杂度高
       - 空安全：findViewById 可能返回 null，只能在运行时崩
       - 与模块化、增量编译、Kotlin 的互操作摩擦

 阶段 3：ViewBinding（AGP 生成，官方）
     - 由 AGP 在编译时为每个 layout 生成一个 XxxBinding 类，
       内部是标准 findViewById + 类型信息，**零反射、零注解**
     - 编译期校验：布局里没有的 id 会编译报错
     - 空安全（@Nullable/@NonNull 由 binding class 明确声明）
     - 不需要注解处理器、不需要 R2
     -> Jake Wharton 宣布 ButterKnife 不再开发，推荐 ViewBinding
```

**ViewBinding vs DataBinding vs Kotlin Synthetics**

| 方案 | 原理 | 反射 | 编译期校验 | 状态 |
| --- | --- | --- | --- | --- |
| findViewById | 手写 | 无 | 无 | 基础 |
| ButterKnife | APT | 无（生成后） | 弱 | **已停止维护** |
| Kotlin Synthetics（`kotlin-android-extensions`） | 编译期生成 + 缓存 | 无 | 无（id 拼错编译过、运行崩） | **已废弃**（Kotlin 1.8 移除） |
| ViewBinding | AGP 生成 | 无 | 有 | **推荐** |
| DataBinding | AGP 生成 + 布局表达式 + 双向绑定 | 无 | 有 | 需要表达式/双向绑定时用；编译更慢 |
| Compose | 无 View 树 | - | - | 新项目方向 |

### 8.6 反射在 Android Framework 与插件化中的使用

- **Framework 自身**：`ActivityThread` 通过 `Instrumentation.newActivity()` 反射创建 Activity；`LayoutInflater` 反射创建自定义 View（这也是自定义 View 必须 keep 的原因）；`Fragment` 的恢复；`Class.forName` 加载 ContentProvider。
- **插件化**：Hook `ActivityThread.mH`（替换 `Callback` 拦截 `LAUNCH_ACTIVITY`）、Hook `Instrumentation`、Hook `LoadedApk.mClassLoader`（`DexClassLoader` 插入宿主路径）、黑科技式的 `PackageParser` 反射解析插件 APK。这些都高度依赖非 SDK 接口，**Android 9+ 的隐藏 API 限制是大杀器**，也是插件化方案逐渐被「编译期 AOP + 独立进程 + 组件化路由」替代的原因之一。
- 业务代码中：**除非团队评审通过，否则不要用反射**（源文档观点），优先 APT / codegen。
- Kotlin 反射（`kotlin-reflect`）比 Java 反射更重（需引入 ~2MB 的 `kotlin-reflect`），Android 上尽量避免，用 `KClass` 的 Java 视角即可。

---

## 九、Java Security 与 JCA 体系

### 9.1 JCA 分层：门面 + SPI + Provider
应用层     KeyStore.getInstance("PKCS12")  Signature.getInstance("SHA256withRSA")
              |
JCA 引擎层  MessageDigest / Signature / Cipher / Mac / KeyGenerator / KeyPairGenerator
            / KeyFactory / KeyStore / CertificateFactory   （只定义 API，不含实现）
              |  SPI 委派
SPI 层      MessageDigestSpi / SignatureSpi / CipherSpi ...
              |  按优先级遍历已注册 Provider
Provider 层 [1] OpenSSLProvider (com.android.org.conscrypt)  ← 算法主力
            [2] DRLCertFactory
            [3] BouncyCastleProvider
            [4] CryptoProvider (SecureRandom / SHA1PRNG)
            [5] JSSEProvider (SSL/TLS)
            + AndroidKeyStoreProvider  ← 在 ActivityThread.main() 里 Security.addProvider()
              |
              v
Android 实现  libcore(OpenSSL JNI) ←→ keystore daemon ←→ keymaster/KeyMint HAL ←→ TEE / StrongBox
```

**要点**：
- 引擎类只是 **Facade**，算法由 `Provider`（本质是 `Map<String,String>`）提供的 SPI 实现。`getInstance("AES")` 不指定 Provider 时按注册顺序遍历，第一个匹配者胜出。
- `AndroidKeyStoreProvider` 不走 `security.provider.N` 静态配置，而是在 `ActivityThread.main()` 显式注册——因为它依赖 `Context` 与 binder 到 keystore daemon。
- 同一算法名在不同 Provider 上行为不同：例如 `AndroidKeyStore` 的 `KeyPairGenerator` 生成的私钥**无法导出**。

### 9.2 四大件：MessageDigest / Mac / Signature / Cipher

| 组件 | 解决问题 | 典型算法 | 是否带密钥 |
| --- | --- | --- | --- |
| `MessageDigest` | 完整性（防篡改），不可逆 | MD5、SHA-1、**SHA-256+** | 否 |
| `Mac` | 完整性 + 身份认证（共享密钥） | HmacSHA1、HmacSHA256 | 是（共享） |
| `Signature` | 不可否认性（私钥签、公钥验） | MD5withRSA、**SHA256withRSA** | 是（非对称） |
| `Cipher` | 机密性（可逆加密） | DES、**AES**、RSA | 对称/非对称 |

**选型判断**：要不要密钥？要不要不可否认？
- 只校验文件完整性 → `MessageDigest`；
- 接口签名/防重放 → `Mac`（双方共享密钥）或 `Signature`（私钥独有，不可否认）；
- MD5/SHA-1 已被证明可碰撞，新系统一律 SHA-256 及以上。

**Cipher 三段式**：`Cipher.getInstance("AES/CBC/PKCS5Padding")` = 算法/模式/填充。
- **ECB 不要用**：相同明文块出相同密文块。
- **CBC**：需要 IV，`encryptor.getIV()` 取出后用 `IvParameterSpec` 传给解密方；**IV 不必保密但必须不可预测**。
- **GCM**：AEAD 同时加密与认证，推荐 `AES/GCM/NoPadding`，`GCMParameterSpec(128, iv)`。

**混合加密（现实做法）**：随机生成 AES `SecretKey` 加密数据，用 RSA 公钥加密这个 `SecretKey`，把「密文 + 加密后的密钥 + IV」一起发送。非对称慢 2~3 个数量级，只用来交换对称密钥。

### 9.3 KeyStore vs TrustStore

| | KeyStore | TrustStore |
| --- | --- | --- |
| 装什么 | **自己的私钥+证书**（证明"我是我"） | **信任的 CA/服务端证书**（决定"我信任谁"） |
| 喂给 | `KeyManagerFactory` | `TrustManagerFactory` |
| 客户端是否需要 | 仅 mTLS 双向认证 | **始终需要** |

### 9.4 KeyChain vs AndroidKeyStore（别混用）

| | `android.security.KeyChain` | `AndroidKeyStore`（JCA Provider） |
| --- | --- | --- |
| 引入 | API 14 | API 18 |
| 用途 | **系统级**凭据（Wi-Fi EAP、VPN、设备证书） | App 私有的、可硬件保护的密钥 |
| 交互 | 需用户授权 UI（`createInstallIntent()` / `choosePrivateKeyAlias()`） | 无需 UI |
| 存储后端 | system keystore | keystore2 / KeyMint（TEE/StrongBox） |

**重要坑**：`KeyChain.getPrivateKey()` 返回 engine-based 的 `OpenSSLRSAPrivateKey`，**`getEncoded()` 返回 `null`**——私钥材料根本不在进程内存，而在 daemon / TEE 中，App 只持有句柄。所有签名运算通过 binder 发给 daemon 执行。**这是"密钥不可导出"的设计，不是 bug。**

```kotlin
// 在 AndroidKeyStore 中生成 AES-GCM 密钥
val ks = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }
val spec = KeyGenParameterSpec.Builder("my_aes",
        KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT)
    .setKeySize(256)
    .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
    .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
    .setRandomizedEncryptionRequired(true)
    .build()
KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
    .apply { init(spec) }.generateKey()
// 查询密钥安全等级
val info = KeyFactory.getInstance(key.algorithm, "AndroidKeyStore")
    .getKeySpec(key, KeyInfo::class.java) as KeyInfo
val level = info.securityLevel   // SOFTWARE / TRUSTED_ENVIRONMENT / STRONGBOX
```

KeyMint 演进：API 18 AndroidKeyStore → API 23 `KeyGenParameterSpec` → API 28 **StrongBox Keymaster** → Android 12+ KeyMint 1.0/2.0 + `keystore2_key_contexts`。

### 9.5 Android 权限模型与 Java 沙箱的关系（高频误区）

- **Android 没有启用 `SecurityManager`**。JDK 的 `SecurityManager` + `AccessController.doPrivileged` + `ProtectionDomain` 这套在 Android 上**不存在**。JDK 17 JEP 411 已将其 `deprecated for removal`，JEP 486 永久禁用。
- Android 的沙箱是**三层叠加**：
  1. **Linux UID 进程隔离**（每个 App 一个 UID，文件权限天然隔离）；
  2. **框架层权限检查**（安装期授权 + 运行期 `checkPermission`）；
  3. **SELinux MAC**（见 §十，即便 root 也受策略约束）。
- **`Signature` 级权限**：`android:protectionLevel="signature"`，只有与声明方**同签名证书**的 App 才能获得，常用于系统 App 与自家 SDK 之间能力开放。
- **`sharedUserId`**：同签名 App 声明相同 `sharedUserId` 会被装进同一 Linux UID，共享进程与数据。**API 29 起已废弃**，替代是 `ContentProvider`/`Service` 显式暴露 + `signature` 权限。
- **Binder 权限检查**：服务端在 `onTransact` 里调用 `enforceCallingPermission(perm, msg)` / `checkCallingUid()`，框架在 AMS/PMS/telephony 等核心服务里大量使用。

### 9.6 生物识别与密钥绑定

不要把生物识别当"加密"，正确做法是**把生物识别与密钥绑定**：
1. `KeyGenParameterSpec.Builder.setUserAuthenticationRequired(true)` 生成密钥；
2. 用该密钥初始化 `Cipher`；
3. `BiometricPrompt.CryptoObject(cipher)` → 用户认证通过后才允许用这个 Cipher。

这样即便生物识别被绕过，攻击者也无法取出密钥做离线使用。

---

## 十、SELinux / SEAndroid 强制访问控制（MAC）

### 10.1 DAC vs MAC：为什么需要 SELinux

| 维度 | DAC（Linux 传统权限） | MAC（SELinux） |
| --- | --- | --- |
| 依据 | 文件 owner/group/mode + 进程 UID | 安全上下文（scontext/tcontext）+ 策略规则 |
| 谁能改 | **资源所有者自己**可以 `chmod 777` | 只有策略作者（系统厂商）能改，App 无权 |
| 对 root | **root 无视一切 DAC 检查** | **root(uid 0) 也受策略约束** |
| 默认策略 | 默认允许 | **默认拒绝**（白名单） |
| 粒度 | 用户级 | **进程(domain)级** |

**核心原则：SELinux 是白名单——没有 `allow` 就一律拒绝。**

### 10.2 安全上下文格式

`user:role:type[:mls_range]`，例如：

| 示例 | 含义 |
| --- | --- |
| `u:r:init:s0` | user=`u`、role=`r`、type=`init`；**进程**上下文（domain） |
| `u:object_r:rootfs:s0` | role=`object_r`；**文件/对象**上下文 |
| `u:r:untrusted_app:s0:c512,c768` | 三方 App 进程，MLS category 由 uid 派生 |

**Android 上 `user` 恒为 `u`，role 进程恒为 `r`、对象恒为 `object_r`**——真正起作用的是 **type**，所以这套机制叫 **Type Enforcement（TE）**。进程上下文也叫 **domain**。

查看命令：`ps -Z`（进程 domain）、`ls -Z`（文件 type）、`id`（当前 shell 上下文）、`getenforce`（当前模式）。

### 10.3 TE 规则语法（最核心）
rule_name  source_type  target_type : object_class  permission_set;
```

```text
allow       netd  proc:file  write;                       # 唯一放行规则
neverallow  netd  dev_type:blk_file  { read write };      # 编译期断言
dontaudit   untrusted_app kernel:security read;           # 拒绝但不打日志
auditallow  ...                                           # 允许且强制打日志
| rule | 作用 |
| --- | --- |
| `allow` | 白名单放行 |
| `auditallow` | 允许但强制记录（默认允许不记日志） |
| `dontaudit` | 拒绝但不记录（降噪；**滥用会掩盖攻击**） |
| `neverallow` | **编译期断言**，命中则 `checkpolicy` 编译失败；运行时不产生判定行为 |

常用 object class 与 perm：`file`（read/write/open/getattr/create/unlink）、`dir`（search/add_name/remove_name）、`process`（transition/fork/execmem/signal/ptrace）、`binder`（call/transfer/set_context_mgr）、`property_service`（set）、`zygote`（specifyids/specifyseinfo）。

**attribute 用于批量规则**：`type shell, domain;` 把 type 关联到 attribute `domain`，之后 `allow domain tmpfs:file read;` 一条顶几百条。集合运算 `{ domain -shell }` 表示"所有 domain 但排除 shell"。

### 10.4 Domain Transition 四要素

`init` 启动 shell 并希望 shell 落到 `init_shell` domain，需要：

```text
type_transition init shell_exec:process init_shell;   # 1) 声明转换
allow init shell_exec:file execute;                   # 2) 允许执行该文件
allow init init_shell:process transition;             # 3) 允许域切换
allow init_shell shell_exec:file entrypoint;          # 4) 文件是新域入口
实践中用宏 `domain_auto_trans(init, shell_exec, init_shell)` 一把搞定。文件 type 转换对应 `file_type_auto_trans(...)`。

### 10.5 App 从签名到 domain 的两级映射（Android 原创）
APK 签名证书
   │  mac_permissions.xml  (签名 -> seinfo)
   │    <signer signature="@PLATFORM"><seinfo value="platform"/></signer>
   │    <default><seinfo value="default"/></default>
   ▼
seinfo（中间表示：platform / media / release / default）
   │  seapp_contexts  (seinfo + uid + isSystemServer -> domain/type/level)
   │    isSystemServer=true                            domain=system_server_startup
   │    user=_app seinfo=platform domain=system_app   type=system_app_data_file
   │    user=_app seinfo=media    domain=platform_app  type=platform_app_data_file
   │    user=_app                 domain=untrusted_app type=app_data_file  levelFromUid=true
   │    user=_isolated            domain=isolated_app  levelFromUid=true
   ▼
进程 domain（u:r:untrusted_app:s0:c512,c768）
```

`levelFromUid=true` 是关键：每个 App 的 MLS category 由 uid 派生（如 `c512,c768`），再叠加 MLS 的 no-read-up/no-write-down，使得**同处 `untrusted_app` domain 的两个不同 App 也互相隔离**。TE 区分"类"，MLS 区分"个体"。

### 10.6 Labeling：各类对象的打标签文件

| 文件 | 作用 |
| --- | --- |
| `file_contexts` | 持久化文件系统路径 → type 的正则表（`/system(/.*)?  u:object_r:system_file:s0`） |
| `genfs_contexts` | 不支持 xattr 的 fs（proc/sysfs/vfat），用 `genfscon proc / u:object_r:proc:s0` 静态声明 |
| `seapp_contexts` | App 进程与数据目录 → domain/type |
| `property_contexts` | Android 系统属性 → type |
| `service_contexts` | Binder 服务名 → type（service manager 的 MAC） |
| `keystore2_key_contexts` | Android 12+ keystore2 密钥命名空间 |
| `initial_sids` | 内核启动早期、文件系统未打标签前的默认上下文 |
| `portcon` | 网络端口 → type |

文件标签存在 **inode 的 xattr**（`security.selinux`）里，`restorecon` = `lsetxattr(XATTR_NAME_SELINUX, ...)`。所以 fat32/vfat 无法用 SELinux，只能靠 `genfscon`。

### 10.7 模式与调试

| | Enforcing | Permissive |
| --- | --- | --- |
| 行为 | 违规**拒绝**并审计 | 违规**放行**但审计 |
| 用途 | 生产 | 调试收集 avc 日志 |
| 切换 | `setenforce 1` | `setenforce 0`（重启失效） |

**avc: denied 日志解读口诀**：scontext 是"谁"，tcontext 是"对谁"，tclass 是"什么对象"，大括号里是"想干什么"。

```text
avc: denied { write } for pid=1234 comm="netd"
  scontext=u:r:netd:s0 tcontext=u:object_r:system_file:s0 tclass=file permissive=0
```
→ 翻译成规则：`allow netd system_file:file write;`

**正确调试姿势**：
1. `getenforce` 确认模式；
2. `setenforce 0` 切 Permissive 收集全量（Enforcing 下第一个拒绝就中断流程，后续拒绝不再触发）；
3. `dmesg | grep "avc: " > avc.txt`；
4. `audit2allow -i avc.txt -p sepolicy` 生成候选规则（host 需装 `policycoreutils-python-utils`）；
5. **人工审查**：先判断是不是标签错了（改 `file_contexts`）或该换 domain，最后才加 `allow`；绝不照抄 `audit2allow`（常给 `*` 通配）；
6. `setenforce 1` 回 Enforcing 完整回归。

**规则该放哪的优先级**：改标签（file_contexts）> 改进程 domain > 加 `allow`。

### 10.8 Android 各版本 SELinux 演进

| 版本 | 变化 |
| --- | --- |
| 4.3 | 首次引入，**Permissive**（只记录不拒绝） |
| 4.4 | 转 **Enforcing**，为 untrusted_app/system_app/platform_app 建独立 domain |
| 5.x | 全面 Enforcing，几乎每个系统服务一个 domain |
| 6.x | 收紧 `untrusted_app` 的 `execmem`（打击 JIT 型漏洞利用） |
| 7.x | 按 targetSdk 分级（`untrusted_app_25` 等） |
| 8.0 (Treble) | **sepolicy 拆 `plat_sepolicy` 与 `vendor_sepolicy`**，public/private/vendor/odm/product 分区独立 |
| 9 | 加入 `odm_sepolicy`；StrongBox keystore 策略细化 |
| 10+ | APEX 化，每个 APEX 模块自带 sepolicy 片段，构建期合并 |
| 11+ | 更细的 `untrusted_app_27/29/30`；`execmem` 全面禁止 |
| 12+ | keystore2 + `keystore2_key_contexts` |

**Treble 后的关键约束**：`system/sepolicy/public` 是稳定 ABI（vendor 可引用，平台升级不能删改）；vendor 类型需带 `vendor_` 前缀或关联 `vendor_file_type`；产物从单块 `/sepolicy` 变成 `plat_sepolicy.cil` / `vendor_sepolicy.cil` 等多份 CIL 文件，由 init 依次加载合并。

### 10.9 SELinux 防不住什么

SELinux 防的是**"合法进程做非法的事"**（横向移动）。它防不住：
- **内核漏洞**：攻破内核后 LSM 钩子形同虚设；
- **策略本身的漏洞**：过宽的 `allow`、错误标签、滥用 `dontaudit`；
- **未接入 LSM 的内核路径**：某些 ioctl、第三方驱动。

完整 Android 安全模型是多层叠加：**DAC（UID 隔离）+ MAC（SELinux）+ 内核加固（KASLR/PAN/CFI）+ 验证启动 AVB + 磁盘加密**。

---

## 面试宝典

**Q1：SharedPreferences 的 `apply()` 是异步的，为什么还会导致 ANR？**
`apply()` 做了两件事：`commitToMemory()` 同步更新内存，然后通过 `QueuedWork.addFinisher(awaitCommit)` 注册一个"等待写盘完成"的 Runnable（内部 `mcr.writtenToDiskLatch.await()`），同时把写盘任务交给 `queued-work-looper` 这个 HandlerThread，并且是 `sendEmptyMessageDelayed(MSG_RUN, 100ms)` 延迟执行。
当 Activity 进入 stop/pause、`Service` 执行完命令、或收到广播时，`ActivityThread` 会调用 `QueuedWork.waitToFinish()`，它会（1）把尚未执行的写盘任务跑完（部分 Android 版本是**直接在主线程执行** `processPendingWork()`），（2）逐个执行 finisher，即 `awaitCommit.run()` → `writtenToDiskLatch.await()`。若此时 fsync 还没完成，主线程就被阻塞直到超时（前台广播 10s / Activity 5s）→ ANR。
另外 SP 文件越大、改动越频繁、磁盘越忙，这个窗口越长。解法：分批提交、减小文件、换 MMKV / DataStore。

**Q2：`commit()` 和 `apply()` 除了同步异步还有什么区别？**
（1）返回值：`commit()` 返回 `boolean` 表示是否写盘成功；`apply()` 无返回值。
（2）listener 时机：`commit()` 回调 listener 时内存与磁盘都已同步；`apply()` 回调时只保证内存同步（源码注释：*"Okay to notify the listeners before it's hit disk"*）。
（3）写盘路径：`commit()` 在 `mDiskWritesInFlight == 1`（无并发写）时**直接在调用线程**执行 `writeToFile`，否则入队并 `await`；`apply()` 永远入队，且 `shouldDelay=true` 会延迟 100ms 合并。
（4）中间态：`commit()` 的 `isFromSyncCommit=true`，无条件写；`apply()` 只在 `mCurrentMemoryStateGeneration == mcr.memoryStateGeneration` 时才写，即**跳过中间状态，只落盘最新值**。
（5）ANR 风险不同，见 Q1。

**Q3：SP 为什么不适合存大数据？会给哪些指标带来影响？**
① 冷启动时 `loadFromDisk` 全量 `XmlUtils.readMapXml` 解析进 `HashMap`，`getXxx`/`edit()` 会 `awaitLoadedLocked()` 阻塞主线程等它 → 启动耗时、卡顿。
② 任意一次改动触发**全量序列化 + fsync** → 写放大、IO 抖动、主线程在 `waitToFinish` 时被拖住 → ANR。
③ `commitToMemory` 在 `mDiskWritesInFlight > 0` 时会 `new HashMap<>(mMap)` 拷贝全量 Map → 频繁 GC、内存占用。
④ 全量 Map 常驻内存 → 内存占用；XML 冗余 + value 内嵌 JSON 会二次膨胀。
⑤ 崩溃时可能丢数据（apply 的延迟窗口）。
量化上，业界经验是单文件控制在几十 KB 以内、key 数量在百级别。

**Q4：SP 是线程安全的吗？进程安全的吗？MODE_MULTI_PROCESS 为什么不行？**
线程安全：`SharedPreferencesImpl` 内部大量 `synchronized (mLock)`；`EditorImpl` 有自己的 `mEditorLock`；`writeToFile` 有 `mWritingToDiskLock`；`QueuedWork` 有 `sLock` 和 `sProcessingWork`。所以多线程读写是安全的（但 `commitToMemory` 的 Map 拷贝说明并发提交有成本）。
进程安全：**不安全**。`MODE_MULTI_PROCESS` 只在 `getSharedPreferences()` 获取实例的那一刻比对 `mStatTimestamp`/`mStatSize` 决定是否 reload，**没有文件锁、没有变更通知、没有冲突合并**。两个进程同时写，各自基于自己内存的全量 `mMap` 覆盖写，后写者覆盖前者；`.bak` 的 rename 还会互相踩。官方已 `@Deprecated`，建议 `ContentProvider`。可靠替代：MMKV（跨进程模式 + flock）、`ContentProvider`、或单进程代理。

**Q5：MMKV 为什么快？它真的不会丢数据吗？**
快在三处：① **mmap** 把文件映射到用户空间，写内存即写文件，省去 `write()` 系统调用与用户态/内核态拷贝，也不需要每次 fsync；② **protobuf** 编码比 XML 小且编解码快；③ **增量 append**，重复 key 后写覆盖先写，避免 SP 的全量重写。
不丢数据的边界：`MAP_SHARED` 的脏页属于内核 page cache，**进程崩溃/被杀不会丢**（内核会继续回写）；但（a）整机掉电、（b）文件系统损坏、（c）一条记录 append 到一半被杀导致 protobuf 半包——前两者无法避免，后者 MMKV 用 CRC 校验检测并丢弃最后一条。**金融级/绝对不能丢的数据不要用 MMKV**。另外文件只增不减，需要 `trim()` / `fullWriteBack()` 重整。

**Q6：DataStore 相比 SP 解决了什么问题？有什么新的代价？**
解决：① 基于协程 + `Dispatchers.IO`，**不在主线程做 IO**；② 不注册 `QueuedWork.finisher`，**彻底消除 apply 的 ANR 路径**；③ `edit {}` 提供**事务性**的 read-modify-write（SP 的 `put` + `apply` 不是原子的）；④ 原子写（写临时文件再 rename），损坏不会破坏旧数据；⑤ `Flow` 形式响应变更，避免 listener 忘记反注册泄漏；⑥ Proto DataStore 提供**类型安全**；⑦ 提供 `SharedPreferencesMigration` 平滑迁移。
代价：① 仍是**全量重写**（protobuf 全量序列化），大数据量同样不合适；② API 是异步的，同步读需要 `runBlocking { data.first() }`（不推荐）；③ `edit` lambda 可能被重试，里面不能有副作用；④ 多进程需要 `MultiProcessDataStore`（基于文件锁，仍有局限）；⑤ 需要处理 `IOException`（如磁盘满）。

**Q7：SQLite 显式事务为什么能把批量插入提速百倍？**
SQLite **默认为每个 insert/update 自动开启并立即提交一个事务**。1000 条插入 = 1000 次「BEGIN → 写 journal → fsync → COMMIT」。显式 `beginTransaction()` 后，1000 次操作都在内存中进行，只有一次落盘：fsync 次数从约 2000 降到约 2，而 **fsync 是毫秒级的磁盘操作**，是绝对耗时大头。再叠加 `SQLiteStatement` 预编译（省去每次 SQL 词法/语法解析与执行计划生成），还能再快一倍。实测从几十秒降到几百毫秒是常见量级。

**Q8：WAL 相比 rollback journal 好在什么地方？有什么副作用？**
优点：读不阻塞写、写不阻塞读（"一写多读"），只把变更页 append 到 `-wal`，避免每次事务拷贝原始页到 journal，fsync 次数更少（`synchronous=NORMAL` 下尤其），并发吞吐明显更高。
副作用：① 多出 `xxx.db-wal` 与 `xxx.db-shm` 两个文件，wal 会持续膨胀，需要 checkpoint（默认 1000 页自动触发，或 `PRAGMA wal_checkpoint(TRUNCATE)`），不 checkpoint 会导致读性能下降（要回放越来越长的 wal）；② 需要共享内存（`-shm`），**网络文件系统（NFS/SMB）不支持 WAL**；③ 内存占用更高（`enableWriteAheadLogging` 会开多连接）；④ 数据库必须正常 `close()` 才会 checkpoint，长期不关库会让 wal 越来越大。

**Q9：复合索引 (a,b,c) 下，`where a=1 and b>1 and c=3` 用了几列索引？为什么？**
只用到 **a 和 b**（且 c 完全没用于索引定位）。原因：B-Tree 索引按 (a,b,c) 字典序排列，定位时先按 a 等值定位，再在 a=1 的连续区间内按 b 定位；但 `b>1` 是**范围条件**，匹配到的是一段区间，在这段区间里 c 不再是有序的（只有 (a,b) 都固定时 c 才有序），所以 c 无法用于索引定位，只能在回表后逐行过滤。
同理 `where a=1 and c=3`（缺 b）只有 a 生效。**最左前缀原则**：从最左列开始，遇到第一个"非等值"条件或断档，后面的列就不再参与索引定位。所以复合索引要把**最常用、等值查询、选择性高**的列放前面。用 `EXPLAIN QUERY PLAN` 验证目标是 `SEARCH TABLE ... USING INDEX` 而不是 `SCAN TABLE`。

**Q10：Android 上数据库并发有哪些典型崩溃？怎么治？**
① `SQLiteDatabaseLockedException: database is locked`——多线程各开一个连接同时写，SQLite 基于文件锁同一时刻只允许一个写。治法：全局单例 `SQLiteOpenHelper`、共享一个连接，或 `enableWriteAheadLogging()` 开 WAL（允许多连接并行读）。
② `IllegalStateException: attempt to re-open an already-closed object`——A 线程 close 后 B 还在用。治法：引用计数 `DatabaseManager`（`mOpenCounter` 为 0 才真正 `close()`）。
③ 数据库文件损坏——非 DB API 直接操作 db 文件会取消协同锁；`PRAGMA synchronous=OFF` 后掉电。治法：只用 DB API 操作；一个 db 一个 helper；不开 synchronous=OFF。
④ `SQLiteException: Can't upgrade read-only database`——只读库不能升级。

**Q11：Room 相比裸 SQLite/GreenDao 的核心价值是什么？**
① **编译期 SQL 校验**：`@Query` 里的 SQL 在编译期被解析，表名/列名错误、返回类型不匹配直接编译失败（裸 SQL 只能运行时崩）。
② **编译期 schema 校验 + 迁移工具**：`exportSchema` 导出 JSON，`MigrationTestHelper` 做迁移测试，防止漏写 Migration 导致线上崩溃。
③ 与 Jetpack 深度整合：DAO 可直接返回 `LiveData` / `Flow` / `PagingSource`，`InvalidationTracker` 自动在表变更时重新查询；支持 `suspend` 与协程事务。
④ APT 生成实现，零反射。
⑤ 内置 `JournalMode`、主线程池、`TypeConverter`、`@Transaction` 等工程化能力。
代价：生成的 SQL 偏保守，复杂/动态查询仍需 `@RawQuery` 或 `SupportSQLiteQuery`；编译时间变长；多模块共享数据库需要额外设计。GreenDao 的优势是体积小、写入性能高、支持 SQLCipher，适合老项目；新项目首选 Room。

**Q12：`addJavascriptInterface` 有什么历史漏洞？现在怎么做才安全？**
Android ≤ 4.1（API 16）时，通过 `addJavascriptInterface` 注入的 Java 对象在 JS 里可以反射拿到 `java.lang.Runtime`，进而 `exec()` 执行任意 shell 命令（CVE-2012-6636 系列），恶意页面可远程控制 App。
Android 4.2（API 17）起，**只有标注 `@JavascriptInterface` 的 public 方法才会暴露**，堵住了这个口子。但仍有残留风险：部分 ROM 会自动注入 `searchBoxJavaBridge_`、`accessibility`、`accessibilityTraversal` 三个对象，需要在 4.2~4.4 上主动 `removeJavascriptInterface()`。
现代安全做法：① 只对**可信域名**开启 JS；② 用统一入口（如 DsBridge 只注册一个 `innerJavascriptInterface`），业务对象按命名空间管理；③ 所有暴露方法强制 `@JavascriptInterface` 并校验；④ `setAllowUniversalAccessFromFileURLs(false)`、`setAllowFileAccess(false)`；⑤ 混合开发页面加载前做 URL 白名单；⑥ 混淆时 keep 掉 `@JavascriptInterface` 方法与 `WebViewClient`/`WebChromeClient` 成员；⑦ `onReceivedSslError` 绝不 `proceed()`；⑧ 注意注入方法运行在 "JavaBridge" 线程，**不能直接操作 View**，要切回主线程。

**Q13：JsBridge 为什么需要"消息队列 + callbackId"？**
因为 URL scheme 通道有两个硬伤：① **没有返回值**（`iframe.src = url` 只是触发一次导航，Native 拦截后无法直接回传结果）；② **URL 长度有限**（约 2KB 量级），超长参数会丢失，且快速连续赋值 `location.href` 时后面的会覆盖前面的（丢消息）。
解法：JS 端把 `{handlerName, data, callbackId}` 压入 `sendMessageQueue`，只用一个短 URL（`jsbridge://__QUEUE_MESSAGE__/`）作为**触发信号**通知 Native；Native 收到后通过 `evaluateJavascript("JsBridge._fetchQueue()")` 一次性取走整批消息（参数不再受 URL 长度限制，且不会丢）。处理完成后，Native 用 `responseId = callbackId` 把结果回传，JS 端在 `responseCallbacks[callbackId]` 找到对应函数执行。这就是「消息队列解决丢消息+长度限制，callbackId 解决无返回值」。

**Q14：WebView 内存泄漏的根因是什么？怎么彻底解决？**
根因：① `WebView` 构造时传入的是 Activity，`ContextWrapper` 一路持有 Activity；② Chromium 内核的线程/native 对象持有 WebView 引用；③ `addJavascriptInterface` 注入的 Java 对象被 JS 引擎（native 层）持有，若该对象持有 Activity/View/回调，链路上溯到 Activity；④ 未反注册的 `DownloadListener`、广播、`WebChromeClient` 里的 Activity 引用。
治理：① 不在 XML 里写 WebView，改用代码创建（配合 `MutableContextWrapper` 做复用池，attach 时切换 BaseContext，避免 ApplicationContext 导致的文件选择器/弹窗失效）；② `onDestroy` 中先 `removeAllViews()` 摘出视图树，再 `setWebViewClient(null)`、`setWebChromeClient(null)`、`removeJavascriptInterface(...)`、`destroy()`、置 null；③ 注入对象只持有 Application 级引用或用弱引用；④ 最彻底：WebView 放独立进程（`:web`），用完杀进程。

**Q15：V1/V2/V3/V4 签名的区别？为什么只签 V1 有风险？**
V1（JAR 签名）：对 ZIP 内**每个文件**算摘要写进 `META-INF/MANIFEST.MF`，再对 MF 签名生成 `CERT.SF` / `CERT.RSA`。校验时要解压全量文件（慢），且**不保护 ZIP 元数据与 `META-INF/` 目录本身**——攻击者可以往 `META-INF/` 加文件、改 EOCD 注释而不触发校验，因此可被二次打包/植入（"V1 通道"）。
V2（Android 7.0+）：把「ZIP entries + Central Directory + EOCD」按 1MB 分块做**摘要树**再整体签名，签名存于 **APK Signing Block**。校验快（不解压）、完整性覆盖整个文件；副作用是 Signing Block 允许塞自定义 ID-value，被 Walle/VasDolly 用来做极速渠道包。
V3（Android 9.0+）：在 V2 基础上加**密钥轮转**（签名历史链 + minSdk/maxSdk 分段），允许更换签名密钥后仍能升级。
V4（Android 11+）：基于 **fs-verity Merkle 树**的签名，存在独立的 `.idsig` 文件（不在 APK 内），用于 ADB **增量安装**，由内核逐块校验；依赖 V2/V3，不替代它们。
实践：`minSdk < 24` 必须 V1+V2 都签；`minSdk >= 24` 可只签 V2/V3；发布时对 V2/V3 校验是推荐配置。

**Q16：`TrustManager` 空实现有什么后果？怎么做证书锁定？**
后果：`checkServerTrusted()` 空实现意味着**信任任何证书**，攻击者用自签证书做中间人即可解密全部 HTTPS 流量。配套的 `HostnameVerifier` 恒返回 true 则连域名都不校验。这是合规扫描（如金融行业 App 检测）必查的高危项。
证书锁定做法：① OkHttp `CertificatePinner.Builder().add(host, "sha256/<SPKI 的 base64>")`；② 或在 `res/xml/network_security_config.xml` 里配置 `<pin-set>`。原则是**锁公钥（SPKI）而不是整张证书**（换证书时只要密钥对不变 pin 仍有效），且**必须配至少一个备份 pin**，否则密钥轮转时老客户端全部失效（只能强制升级）。调试时通过 `<debug-overrides>` 信任用户 CA，或用 debug 变体关闭 pin。

**Q17：Android 7 / 9 在网络安全上分别改了什么默认行为？**
Android 7.0：① 默认**只信任系统 CA**，用户手动安装的 CA（如 Charles）不再被 App 信任，除非在 `networkSecurityConfig` 里显式 `<certificates src="user" />`（且只能放在 `<debug-overrides>`）；② 引入 `networkSecurityConfig`。
Android 9.0：① 默认**禁止明文 HTTP**（`cleartextTrafficPermitted` 默认 false），用 HTTP 必须显式声明域或 `android:usesCleartextTraffic="true"`；② 默认启用 TLS（SSLSocket 相关默认行为收紧）。

**Q18：`shouldShowRequestPermissionRationale` 的三个返回值分别代表什么？怎么用它判断"永久拒绝"？**
- 首次申请前：`false`（从未拒绝过，不需要解释）。
- 拒绝过一次但未勾"不再询问"：`true`（应弹解释 UI 再申请）。
- 已拒绝并勾选"不再询问"，或被设备策略/系统永久拒绝：`false`（此时再调 `requestPermissions` 会**直接回调 DENIED 且不弹框**）。
所以单靠它无法区分"首次"和"永久拒绝"，需要一个**本地标记位**（记录是否申请过）配合使用：`if (!rationale && hasRequestedBefore) -> 永久拒绝 -> 引导设置页`。
另外 `targetSdk < 23` 时恒返回 `false`；部分国产 ROM（Oppo/Vivo 旧版本）行为不一致——这也是源文档最终选择 AndPermission（内置 `OppoVivoCompat`）的原因。

**Q19：Android 6 到 14 权限上有哪些必须知道的变化？**
6.0 运行时权限；8.0 安装未知来源 `REQUEST_INSTALL_PACKAGES`；9.0 后台传感器/摄像头受限、`FOREGROUND_SERVICE`；10 分区存储 + `ACCESS_BACKGROUND_LOCATION` 独立申请；11 **单次授权** + **权限自动重置**（长期未使用自动撤销）+ 多次拒绝视为永久拒绝；12 **近似位置** + 蓝牙三权限拆分（`BLUETOOTH_SCAN/ADVERTISE/CONNECT`）+ `android:exported` 强制声明；13 **通知权限 `POST_NOTIFICATIONS`** + 媒体权限细分为 `READ_MEDIA_IMAGES/VIDEO/AUDIO` + `NEARBY_WIFI_DEVICES`；14 **部分照片访问 `READ_MEDIA_VISUAL_USER_SELECTED`**。
工程要点：每次升 `targetSdk` 都要做权限影响评估，绝不能"一次性全申请"。

**Q20：屏幕适配的今日头条方案和 smallestWidth 方案各有什么坑？**
今日头条方案（改 `DisplayMetrics.density`）：坑在它是**全局生效**的——系统控件（Toast、Dialog、系统 WebView）与三方库都会按改后的 density 计算，可能出现尺寸异常；`scaledDensity` 必须同步计算（保留用户字体缩放比例），否则字体错乱；用户改系统字体后要重新计算（需监听 `onConfigurationChanged`）；**dp 不再等于物理尺寸**，多窗口/分屏/折叠屏下真实宽度变化时若不重算就整体走形。
smallestWidth 方案（生成 `values-sw<N>dp/dimens.xml`）：坑在只覆盖已生成的档位，未覆盖的档位回退到最近的档位会有误差；需要生成几十套 `values-swXXXdp`，增加 APK 体积与维护成本；字体需要单独一套 dimen；布局里必须**全部改用 dimen 引用**才生效，直接写 `dp` 的地方不受影响。
选型：新项目优先官方方案（dp + ConstraintLayout + `sw` 限定符）；需要 1:1 还原用今日头条方案但必须充分测试系统控件；存量项目用 smallestWidth 脚本生成。两者**不要混用**。

**Q21：Bundle 传递数据为什么会抛 TransactionTooLargeException？1MB 是谁的限制？**
Binder 事务缓冲区是**进程级、mmap 出来的一块共享内存，默认 1MB**，而且它是**该进程所有并发 Binder 事务共享**的，不是"单个 Intent 1MB"。`startActivity` 时 Intent/Bundle 会被序列化进 Parcel 送进这个缓冲区；`onSaveInstanceState` 也是走 Binder 送给 `system_server`（`ActivityClientRecord.state`）。一旦超限（还要扣掉其他并发事务的占用）就抛 `TransactionTooLargeException`，logcat 伴随 `!!! FAILED BINDER TRANSACTION !!!`。
解法：只传 id/主键，接收方自己查库或查内存缓存（Repository / 全局 ViewModel）；大对象走文件 + `content://` URI（配合 `FLAG_GRANT_READ_URI_PERMISSION`）或直接传内存缓存 key；`onSaveInstanceState` 只存轻量状态；排查用 `TooLargeTool` 打印 Bundle 各 key 体积。

**Q22：Serializable 和 Parcelable 怎么选？各自的关键坑？**
进程内/跨进程传数据（Intent、Bundle、`onSaveInstanceState`）用 **Parcelable**：直接写 Binder 的共享内存，无反射、无 IO、不写类型元数据，速度快 10 倍+。坑：读写顺序必须严格一致；**Parcel 不是持久化格式**，不同 Android 版本实现可能变，**绝不能写磁盘或走网络**；`@Parcelize` 需要 `kotlin-parcelize` 插件。
存磁盘/网络用 Serializable（不推荐）或 ProtoBuf/JSON。Serializable 的坑：必须显式声明 `serialVersionUID`（否则改字段就 `InvalidClassException`）；反序列化是**隐藏构造器**不走构造函数、能写 `final` 字段、破坏单例（需 `readResolve`）；默认序列化镜像物理表示（链表会递归导致**栈溢出**）；有反序列化 Gadget 安全风险，需在 `readObject` 里做保护性拷贝 + 有效性检查；内部类不要实现 Serializable。

**Q23：APT 能修改已有的类吗？如果想在编译期改字节码，该用什么？**
APT **不能**修改已有类，只能通过 `Filer` **生成新的** `.java`/class 文件（JSR-269 明确限制）。`process()` 每执行一次是一个 round，如果本轮生成了新文件，javac 会再调用一轮注解处理器处理新文件，直到不再产生新文件。
要**修改已有的类**必须走字节码层：Android Gradle Plugin 用 **ASM**（AGP 7+ 推荐 `AsmClassVisitorFactory` + `Instrumentation`，旧的 `Transform` API 已废弃）在 `.class → .dex` 之间插桩，可以改任意类的任意方法（全埋点、隐私合规 API 拦截、线程/IO 监控）。另外还有 javac 内部 API（`com.sun.tools.javac.*`）做 **AST 修改**，比字节码更贴近源码语义，但依赖非标准 API、易随 JDK 版本破裂，Android 上少用。

**Q24：运行时注解 + 反射到底慢在哪？Android 上还有什么额外限制？**
慢在：① `getDeclaredMethod`/`getDeclaredFields` 是字符串查表，可能触发类解析；② `Method.invoke` 每次要做可访问性检查（`setAccessible(true)` 只调一次可缓存）；③ 参数要装箱成 `Object[]`，产生临时数组与装箱对象；④ `MethodAccessor` 前约 15 次走 `NativeMethodAccessorImpl`（JNI 调用），之后才膨胀为生成的访问器；⑤ **调用点多态，JIT 无法内联**，进而阻断逃逸分析等一系列优化。综合下来单次调用比直接调用慢数倍到十几倍。
Android 额外的硬限制：**Android 9（API 28）起的隐藏 API 限制**——反射调用 `@hide` 的非 SDK 接口按灰名单/黑名单分级，深灰名单在 `targetSdk` 达标时受限、黑名单直接抛 `NoSuchMethodError`/`ClassNotFoundException`；Android 12+ 部分接口彻底移除，`setHiddenApiExemptions` 绕过在高版本失效。这直接冲击了依赖 Hook `ActivityThread`/`LoadedApk` 的插件化方案。

**Q25：混淆时哪些类必须 keep？漏了会怎样？**
四类：① 泛型信息（`-keepattributes Signature`，漏了会出现 `ClassCastException`）；② 反射/序列化相关类（Gson 的 Model、`Serializable`、`Parcelable` 的 `CREATOR`）；③ JNI 调用的类（native 方法名绑定依赖类名+方法名）；④ `AndroidManifest.xml` 中配置的四大组件与 XML 中使用的自定义 View（由 Framework 反射创建）。
此外还要 keep：枚举的 `values()`/`valueOf()`、View 的 setter/getter（属性动画）、`-keepclasseswithmembernames class * { native <methods>; }`、内部类的字段方法、`@JavascriptInterface` 标注的方法、`WebViewClient`/`WebChromeClient` 成员、R 文件字段。
漏了的后果：-release 包崩溃（ClassNotFoundException / NoSuchMethodError / ClassCastException）、序列化失败、JNI 找不到方法、XML inflate 失败。ProGuard 从 `-keep` 的 EntryPoint 出发做可达性分析，反射在字节码层面不可达，所以必须靠 keep 规则显式声明。release 一定要归档 `mapping.txt` 用于栈回溯。

**Q26：APK 加固有哪些手段？代价是什么？**
手段：代码混淆（R8）、资源混淆（AndResGuard）、**Dex 加壳**（原 dex 加密，启动时解密后 `DexClassLoader` 落地或 `InMemoryDexClassLoader` 不落地加载）、**指令抽取/函数级解密**（方法体置空、运行时回填）、**VMP**（dex 指令翻译为自定义字节码，内置解释器执行）、**java2c**（关键方法翻译为 JNI）、**so 加固**（UPX、自定义 linker、section 加密、反调试/反 Frida）、**签名双向校验**（so 层反射读 App 签名与预埋值比对，不匹配就抛异常）。
代价：① **启动耗时**（解密在 `attachBaseContext` 阶段，直接加在冷启动上，通常 +100~500ms）；② **兼容性风险**（Android 版本升级、ART 加载路径变化、厂商 ROM、64 位、模拟器都会踩坑，历史上多次出现加固壳导致的大面积崩溃）；③ **崩溃栈失真**（需要厂商回溯工具，与 R8 mapping 链路叠加）；④ 体积增加几百 KB 到数 MB；⑤ 部分动态代码加载行为违反 Google Play 政策；⑥ 指令抽取/VMP 有运行时执行开销。
核心认知：加固只是**抬高逆向门槛**，任何客户端防护都可被攻破；真正敏感的逻辑与数据必须在服务端。

**Q27：存储方案怎么选？给一个决策路径。**
```
 有没有结构化查询需求（条件筛选/排序/聚合/关联）？
   有 -> SQLite / Room（大数据量）/ ObjectBox（高频读写、图结构）
   无 -> 数据量多大？
          大（> 几百 KB、二进制、日志）-> 文件（日志用 mmap：XLog/Logan）
          小 -> 是否需要跨进程？
                  是 -> MMKV（跨进程模式）或 ContentProvider
                  否 -> 写入频率高吗？
                          高 -> MMKV
                          低 -> 需要类型安全吗？
                                  是 -> Proto DataStore
                                  否 -> Preferences DataStore（SP 已不推荐新代码使用）
 需要加密吗？ -> EncryptedSharedPreferences / SQLCipher / EncryptedFile
```
无论哪种，**不要**用 SP 存大数据、不要指望 SP 跨进程、关键数据不要用 `apply()` 后就认为落盘。

---

## 面试追问补充：16-存储-WebView-安全与工程细节

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：16-存储-WebView-安全与工程细节 的核心抽象是什么，边界在哪里？**  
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

