## 1. `m_cacheManager` 到底是什么？

`DcgmModuleCore` 的成员是：

```cpp
std::optional<DcgmCacheManagerAnyPtr> m_cacheManager;
```

定义位置：`DcgmModuleCore.h:24`。

这里的实际对象不是由 Core 自己创建的。初始化时传入的是一个指向真实 `DcgmCacheManager` 的抽象包装：

```cpp
void DcgmModuleCore::Initialize(DcgmCacheManagerAnyPtr cm)
{
    m_cacheManager = std::move(cm);
}
```

对应位置：`DcgmModuleCore.cpp:484`。

实际关系是：

```text
DcgmHostEngineHandler
    │
    ├─ mpCacheManager
    │   └─ std::unique_ptr<DcgmCacheManager>
    │
    ├─ DcgmCacheManagerAnyPtr cacheManager
    │   └─ 保存 DcgmCacheManager 实例指针
    │
    └─ mModuleCoreObj.Initialize(cacheManager)
            └─ DcgmModuleCore::m_cacheManager
```

因此调用链可以理解为：

```text
DcgmModuleCore
    ↓
DcgmCacheManagerAnyPtr
    ↓ 虚表转发
DcgmCacheManager
    ↓
NVML、时序缓存、事件线程、Watch 信息
```

## 2. `DcgmCacheManagerAnyPtr` 的作用

`DcgmCacheManagerAnyPtr.hpp` 是一种**类型擦除指针包装**，不是缓存管理器的新实现，也不拥有对象。

它保存真实对象指针：

```cpp
class DcgmCacheManagerAnyPtr
{
private:
    struct VTable
    {
        dcgmReturn_t (*Init0)(void *, int, double, bool);
        dcgmReturn_t (*Shutdown0)(void *);
        dcgmReturn_t (*EmptyCache0)(void *);
        // ...
    };

    VTable const *m_pVTable;
    alignas(StorageAlign) std::byte m_storage[StorageSize];
};
```

来源：`DcgmCacheManagerAnyPtr.hpp:38`，`DcgmCacheManagerAnyPtr.hpp:1021`。

构造时保存真实对象地址：

```cpp
template <class T>
DcgmCacheManagerAnyPtr(T *pT)
{
    new (m_storage) void *(pT);
}
```

来源：`DcgmCacheManagerAnyPtr.hpp:45`。

调用方法时，通过虚表找到真实对象并转发：

```cpp
dcgmReturn_t GetMultipleLatestSamples(
    std::vector<dcgmGroupEntityPair_t> &entities,
    std::vector<unsigned short> &fieldIds,
    DcgmFvBuffer *fvBuffer)
{
    return m_pVTable->GetMultipleLatestSamples0(
        m_storage,
        entities,
        fieldIds,
        fvBuffer);
}
```

来源：`DcgmCacheManagerAnyPtr.hpp:703`。

虚表中的转发代码大致是：

```cpp
[](void *pStorage,
   std::vector<dcgmGroupEntityPair_t> &entities,
   std::vector<unsigned short> &fieldIds,
   DcgmFvBuffer *fvBuffer) -> dcgmReturn_t
{
    auto *pT = static_cast<T *>(
        *std::launder(reinterpret_cast<void **>(pStorage)));
    return pT->GetMultipleLatestSamples(entities, fieldIds, fvBuffer);
}
```

因此，外部看起来调用的是 `m_cacheManager->GetMultipleLatestSamples()`，内部实际调用的是：

```text
AnyPtr 的虚表转发
    → 真实 DcgmCacheManager 实例
    → DcgmCacheManager::GetMultipleLatestSamples()
```

`DcgmCacheManagerAnyPtr` 不负责创建或释放真实对象，只保存它的访问方式。

## 3. `DcgmCacheManager` 到底做什么？

`DcgmCacheManager` 是 DCGM 的**字段监控、采集和缓存中心**，继承自 `DcgmTaskRunner`。

声明位于：`DcgmCacheManager.h:843`。

```cpp
class DcgmCacheManager : public DcgmTaskRunner
{
public:
    DcgmCacheManager();
    dcgmReturn_t Init(int pollInLockStep,
                      double maxSampleAge,
                      bool nvmlLoaded);
    dcgmReturn_t Start();
    dcgmReturn_t Shutdown();
};
```

它主要负责：

- 发现和保存 GPU、MIG 实例、NvSwitch 等实体信息
- 管理字段 Watch
- 周期性从 NVML 或其他模块读取字段
- 保存字段时序数据
- 注入测试字段和测试 NVML 返回值
- 查询最新值、历史值、数据摘要
- 维护实体状态和 GPU 状态
- 启动和管理缓存采样线程、NVML Event 线程和 Kmsg 线程
- 支持实时查询现场数据

内部有几个关键数据结构：

```cpp
m_mutex
m_entityWatchHashTable
m_accountingManager
m_gpus
m_nvmlDriver
m_eventThread
m_kmsgThread
```

其中：

- `m_mutex`：保护 Cache Manager 内部共享状态
- `m_entityWatchHashTable`：按实体和字段查询 Watch 信息
- `m_entityWatchHashTable` 中的 Watch 条目保存监控间隔、最大缓存年龄、Watcher 列表和时序数据
- `m_gpus`：保存已发现的 GPU 信息和 NVML handle
- `m_nvmlDriver`：执行 NVML 后台任务
- `m_eventThread`：读取 NVML 事件
- `m_kmsgThread`：读取系统内核消息

Watch 条目的主要结构是：

```cpp
typedef struct dcgmcm_watch_info_t
{
    dcgm_entity_key_t watchKey;
    short isWatched;
    short hasSubscribedWatchers;
    bool pushedByModule;
    nvmlReturn_t lastStatus;
    timelib64_t lastQueriedUsec;
    timelib64_t monitorIntervalUsec;
    timelib64_t maxAgeUsec;
    timeseries_p timeSeries;
    std::vector<dcgm_watch_watcher_info_t> watchers;
} dcgmcm_watch_info_t;
```

来源：`DcgmCacheManager.h:436`。

## 4. Cache Manager 在哪里创建？

Host Engine 在初始化时创建真实对象：

```cpp
mpCacheManager = std::make_unique<DcgmCacheManager>(
    m_usingInjectionNvml);

DcgmCacheManagerAnyPtr cacheManager =
    mpCacheManager.AsAnyPtr();

mModuleCoreObj.Initialize(cacheManager);
```

来源：`DcgmHostEngineHandler.cpp:2592`。

这里的完整关系是：

```text
Host Engine 持有:
    mpCacheManager: std::unique_ptr<DcgmCacheManager>

Core 持有:
    m_cacheManager: std::optional<DcgmCacheManagerAnyPtr>

对象生命周期属于 Host Engine，
Core 只持有类型擦除的指针包装。
```

构造函数还会创建一些关键组件：

```cpp
m_nvmlDriver = std::make_unique<NvmlTaskRunner>();

m_entityWatchHashTable =
    hashtable_create(entityKeyHashCB,
                     entityKeyCmpCB,
                     0,
                     entityValueFreeCB);

m_eventThread = new DcgmCacheManagerEventThread(this);
m_kmsgThread = new DcgmKmsgReaderThread();
```

来源：`DcgmCacheManager.cpp:1640`。

这发生在 Cache Manager 构造阶段：

```text
DcgmCacheManager 构造
    ↓
创建 NVML TaskRunner
    ↓
创建实体 Watch Hash 表
    ↓
创建 NVML Event Thread
    ↓
创建 Kmsg Reader Thread
```

## 5. Cache Manager 什么时候执行 `Init()`？

真实对象创建后，Host Engine 调用：

```cpp
ret = mpCacheManager->Init(
    0,
    86400.0,
    m_nvmlLoaded.load(std::memory_order_acquire));
```

来源：`DcgmHostEngineHandler.cpp:2599`。

注意，源码中当前 `Init()` 参数 `maxSampleAge` 被忽略：

```cpp
dcgmReturn_t DcgmCacheManager::Init(
    int pollInLockStep,
    double /*maxSampleAge*/,
    bool nvmlLoaded)
```

来源：`DcgmCacheManager.cpp:2687`。

`Init()` 做的主要工作是：

```cpp
m_pollInLockStep = pollInLockStep;

AttachGpus(nvmlLoaded);

ManageDeviceEvents(DCGM_GPU_ID_BAD, 0);

if (m_nvmlLoaded)
{
    m_eventThread->Start();
    m_kmsgThread->Start();
}
```

对应代码：

```cpp
dcgmReturn_t DcgmCacheManager::Init(
    int pollInLockStep,
    double /*maxSampleAge*/,
    bool nvmlLoaded)
{
    if (!m_nvmlDriver->HasRun())
    {
        m_nvmlDriver->SetHangDetectMonitor(m_monitor);
        m_nvmlDriver->Start();
    }

    m_pollInLockStep = pollInLockStep;

    dcgmReturn_t ret = AttachGpus(nvmlLoaded);
    if (ret != DCGM_ST_OK)
    {
        return ret;
    }

    ManageDeviceEvents(DCGM_GPU_ID_BAD, 0);

    if (m_nvmlLoaded.load(std::memory_order_acquire))
    {
        m_eventThread->Start();
        m_kmsgThread->Start();
    }

    return DCGM_ST_OK;
}
```

来源：`DcgmCacheManager.cpp:2687`。

## 6. Cache Manager 线程什么时候启动？

Host Engine 先设置内部字段 Watch，再启动 Cache Manager：

```cpp
dcgmRet = WatchHostEngineFields();
```

来源：`DcgmHostEngineHandler.cpp:2670`。

然后调用：

```cpp
ret = mpCacheManager->Start();
ret = mpCacheManager->UpdateAllFields(1);
```

来源：`DcgmHostEngineHandler.cpp:2677`。

`Start()` 启动基类任务线程，并等待线程进入运行状态：

```cpp
dcgmReturn_t DcgmCacheManager::Start()
{
    SetThreadName("cache_mgr_main");

    int st = DcgmThread::Start();
    if (st)
    {
        return DCGM_ST_GENERIC_ERROR;
    }

    while (waitSoFarUsec < timeOutUsec)
    {
        if (HasRun())
        {
            return DCGM_ST_OK;
        }
        usleep(waitFor);
    }

    return DCGM_ST_TIMEOUT;
}
```

来源：`DcgmCacheManager.cpp:3109`。

启动后再执行一次字段更新，确保查询前缓存至少完成一轮采样：

```cpp
ret = mpCacheManager->UpdateAllFields(1);
```

## 7. Core 如何使用 Cache Manager？

### 读取最新缓存值

这是 Core 最典型的调用。

如果请求指定了组，Core 先用 Group Manager 将组转换成实体：

```cpp
ret = m_groupManager->verifyAndUpdateGroupId(&groupId);
ret = m_groupManager->GetGroupEntities(
    groupId,
    DcgmGroupOption::All,
    entities);
```

来源：`DcgmModuleCore.cpp:48`。

然后根据标志选择缓存值还是实时值：

```cpp
if ((msg.ev.flags & DCGM_FV_FLAG_LIVE_DATA) != 0)
{
    ret = m_cacheManager->GetMultipleLatestLiveSamples(
        entities,
        fieldIds,
        &fvBuffer);
}
else
{
    ret = m_cacheManager->GetMultipleLatestSamples(
        entities,
        fieldIds,
        &fvBuffer);
}
```

来源：`DcgmModuleCore.cpp:130`。

区别是：

- `GetMultipleLatestSamples()`：读取 Cache Manager 已保存的最新时序样本。
- `GetMultipleLatestLiveSamples()`：尽量读取当前实时值，不完全依赖缓存的上一次采样。
- 实现使用 `DcgmFvBuffer` 按实体和字段序列化返回值。

`GetMultipleLatestSamples()` 的核心逻辑是：

```cpp
dcgm_mutex_lock(m_mutex);

for (auto &entity : entities)
{
    for (auto fieldId : fieldIds)
    {
        GetLatestSample(
            entity.entityGroupId,
            entity.entityId,
            fieldId,
            0,
            fvBuffer);
    }
}

dcgm_mutex_unlock(m_mutex);
```

来源：`DcgmCacheManager.cpp:5468`。

### 查询多个时间点的历史值

对于范围查询，Core 调用：

```cpp
ret = m_cacheManager->GetSamples(
    entityGroupId,
    entityId,
    fieldId,
    nullptr,
    &NsampleBuffer,
    startTs,
    endTs,
    order,
    &fvBuffer);
```

来源：`DcgmModuleCore.cpp:1200`。

该调用会读取指定时间区间内的时序数据，并把结果写入 `DcgmFvBuffer`。

### 添加 Field Watch

当客户端要求持续监控某个字段时，Core 创建客户端 Watcher：

```cpp
DcgmWatcher dcgmWatcher(
    DcgmWatcherTypeClient,
    connectionId);
```

然后委托 Cache Manager：

```cpp
msg.fv.cmdRet = m_cacheManager->AddFieldWatch(
    (dcgm_field_entity_group_t)msg.fv.entityGroupId,
    msg.fv.entityId,
    msg.fv.fieldId,
    (timelib64_t)msg.fv.updateFreq,
    msg.fv.maxKeepAge,
    msg.fv.maxKeepSamples,
    dcgmWatcher,
    false,
    msg.fv.updateOnFirstWatcher,
    wereFirstWatcher);
```

来源：`DcgmModuleCore.cpp:1414`。

Cache Manager 最终建立或更新 Watch 条目，并决定是否立即采集一次：

```cpp
dcgmReturn_t DcgmCacheManager::AddFieldWatch(
    dcgm_field_entity_group_t entityGroupId,
    dcgm_field_eid_t entityId,
    unsigned short dcgmFieldId,
    timelib64_t monitorIntervalUsec,
    double maxSampleAge,
    int maxKeepSamples,
    DcgmWatcher watcher,
    bool subscribeForUpdates,
    bool updateOnFirstWatch,
    bool &wereFirstWatcher)
```

来源：`DcgmCacheManager.cpp:3812`。

### 移除 Watch

移除一个字段 Watch：

```cpp
msg.uf.cmdRet = m_cacheManager->RemoveFieldWatch(
    (dcgm_field_entity_group_t)msg.uf.entityGroupId,
    msg.uf.gpuId,
    msg.uf.fieldId,
    msg.uf.clearCache,
    dcgmWatcher);
```

来源：`DcgmModuleCore.cpp:1460`。

### 强制更新全部字段

```cpp
msg.uf.cmdRet =
    m_cacheManager->UpdateAllFields(msg.uf.waitForUpdate);
```

源码：`DcgmModuleCore.cpp:1438`。

`UpdateAllFields()` 会把更新任务放入 Cache Manager 的任务队列：

```cpp
dcgmReturn_t DcgmCacheManager::UpdateAllFields(int waitForUpdate)
{
    auto task = Enqueue(
        make_task("DoOneUpdateAllFields",
                  [this] { return DoOneUpdateAllFields(); }));

    if (waitForUpdate)
    {
        (*task).get();
    }
}
```

来源：`DcgmCacheManager.cpp:3284`。

### 注入采样值

Core 可以把外部提供的字段值写入缓存：

```cpp
msg.iv.cmdRet = m_cacheManager->InjectSamples(
    entityGroupId,
    entityId,
    msg.iv.fieldValue.fieldId,
    &sample,
    1);
```

来源：`DcgmModuleCore.cpp:1528`。

Cache Manager 的实现会查找字段元数据，组装时序样本，并插入对应实体的 Watch 时序：

```cpp
dcgmReturn_t DcgmCacheManager::InjectSamples(
    dcgm_field_entity_group_t entityGroupId,
    dcgm_field_eid_t entityId,
    unsigned short dcgmFieldId,
    dcgmcm_sample_p samples,
    int Nsamples)
{
    if (!dcgmFieldId || !samples || Nsamples < 1)
    {
        return DCGM_ST_BADPARAM;
    }

    fieldMeta = DcgmFieldGetById(dcgmFieldId);
    // 插入或追加到相应实体的时序缓存
}
```

来源：`DcgmCacheManager.cpp:6019`。

### 清空缓存

```cpp
msg.ec.cmdRet = m_cacheManager->EmptyCache();
```

来源：`DcgmModuleCore.cpp:1594`。

Cache Manager 实现会清空所有实体的缓存，并清空 PID accounting Cache：

```cpp
dcgm_mutex_lock(m_mutex);
ClearAllEntities(1);
m_accountingManager.EmptyPidCache();
dcgm_mutex_unlock(m_mutex);
```

来源：`DcgmCacheManager.cpp:3069`。

## 8. Core 还有哪些 Cache Manager 调用？

除字段采样外，Core 还直接调用 Cache Manager 完成：

| 业务 | Core 调用 |
|---|---|
| 获取 GPU 状态 | `GetGpuStatus()` |
| 获取 GPU 列表 | `GetGpuIds()` |
| NVLink 状态 | `SetEntityNvLinkLinkState()` |
| P2P 状态 | `CreateAllNvlinksP2PStatus()` |
| MIG 层级 | `PopulateMigHierarchy()` |
| 创建和删除 MIG 实体 | `CreateMigEntity()` / `DeleteMigEntity()` |
| GPU 架构 | `GetGpuArch()` |
| 工作负载功耗 Profile | `GetWorkloadPowerProfilesInfo()` |
| 注入 NVML 返回值 | `InjectNvmlFieldValue()` |
| 暂停或恢复采集 | `Pause()` / `Resume()` |
| 强制更新字段 | `UpdateAllFields()` |
| 清空缓存 | `EmptyCache()` |
| NVML 注入测试对象 | `InjectNvmlGpu()` 等 |

例如暂停与恢复：

```cpp
return msg.pause
    ? m_cacheManager->Pause()
    : m_cacheManager->Resume();
```

来源：`DcgmModuleCore.cpp:2815`。

## 9. 完整调用链

```text
公开 API 或内部请求
    ↓
DcgmModuleCore::ProcessMessage()
    ↓
具体处理函数
例如：
ProcessEntitiesGetLatestValuesImpl
ProcessWatchFieldValueV2
ProcessGetMultipleValuesForFieldV2
ProcessInjectFieldValue
    ↓
可选：DcgmGroupManager 解析 groupId → entities
    ↓
可选：FieldGroupManager 解析 fieldGroupId → fieldIds
    ↓
m_cacheManager（DcgmCacheManagerAnyPtr）
    ↓
类型擦除虚表转发
    ↓
真实 DcgmCacheManager
    ↓
NVML、字段 Watch、时序缓存、事件线程或测试注入
    ↓
DcgmFvBuffer / dcgmReturn_t / 消息体 cmdRet
    ↓
写回 Core 请求响应消息
```

因此，一句话可以概括：`DcgmCacheManager` 是 DCGM 的数据采集和时序缓存核心，`DcgmCacheManagerAnyPtr` 是让 Core 能通过统一抽象访问真实 Cache Manager 的指针包装，而不改变 Host Engine 对真实对象生命周期的所有权。

数据既然要缓存，那么总要有缓存的地方吧，缓存肯定还有限制，不能无限啊，代码里面有体现吗，到底能缓存多少数据呢

有明确限制，但不是全局固定字节数，而是**按每个“实体 + 字段 Watch”单独保留时序数据**。

## 1. 缓存不是无限保存所有字段

只有满足以下情况的字段才会建立并保存时序：

- 字段已经被 Watch
- 或该字段是 Global 字段且允许后台缓存
- 或字段被模块主动 Push 到 Cache Manager

追加数据时有这个判断：`DcgmCacheManager.cpp:8654`

```cpp
bool const shouldCache =
    allowUnwatchedCacheWrite
    || watchInfo->isWatched
    || watchInfo->timeSeries;
```

其中：

```cpp
if (shouldCache && !watchInfo->timeSeries)
{
    dcgmReturn = AllocWatchInfoTimeSeries(
        watchInfo,
        TS_TYPE_DOUBLE);
}
```

对应每个字段只分配一个独立的 `timeseries_t`：

```cpp
watchInfo->timeSeries =
    timeseries_alloc(tsType, &errorSt);
```

实现位置：`DcgmCacheManager.cpp:8697`。

## 2. 默认保留上限是 30 秒

新建一个 `WatchInfo` 时，默认最大年龄是：

```cpp
retInfo->maxAgeUsec =
    DCGM_MAX_AGE_USEC_DEFAULT;
```

对应：`DcgmCacheManager.cpp:2978`。

常量定义为：

```cpp
#define DCGM_MAX_AGE_USEC_DEFAULT 30000000
```

即：

```text
30,000,000 微秒 = 30 秒
```

定义位置：`dcgm_structs.h:253`。

需要注意：

- 这是“新 WatchInfo 初始化时的默认值”，不一定是最终值。
- 添加或更新 Watch 时，会根据请求参数重新计算。
- 不同 Watch 可能有不同保留时间。

## 3. 最大保留量由年龄和采样数共同决定

`dcgmWatchFields()` 提供两个参数：

```cpp
double maxKeepAge;
int maxKeepSamples;
```

其中：

- `maxKeepAge`：最多保留多久，单位秒
- `maxKeepSamples`：希望保留多少条样本
- `0 = no limit` 或使用字段默认值，取决于具体 Watch 路径

接口定义：`DcgmCacheManager.h:1132`

```cpp
dcgmReturn_t UpdateFieldWatch(
    dcgmcm_watch_info_p watchInfo,
    timelib64_t updatedmonitorIntervalUsec,
    double maxSampleAge,
    int maxKeepSamples,
    DcgmWatcher watcher);
```

添加实体字段 Watch 时，代码先把这两个参数转换成最终保留时长：

```cpp
newWatcher.maxAgeUsec =
    ToLegacyTimestamp(
        GetMaxAge(
            FromLegacyTimestamp<milliseconds>(
                monitorIntervalUsec),
            seconds(std::uint64_t(maxSampleAge)),
            maxKeepSamples));
```

对应：`DcgmCacheManager.cpp:4153`。

全局字段 Watch 也执行相同逻辑：

```cpp
newWatcher.maxAgeUsec =
    ToLegacyTimestamp(
        GetMaxAge(
            FromLegacyTimestamp<milliseconds>(
                monitorIntervalUsec),
            seconds(std::uint64_t(maxSampleAge)),
            maxKeepSamples));
```

对应：`DcgmCacheManager.cpp:4474`。

## 4. 最终保留时长公式

公式实现位于 `DcgmUtilities.cpp:123`：

```cpp
auto const samplesDurationWithoutSlack =
    duration_cast<duration<double>>(
        maxKeepSamples * monitorFrequency);

auto const samplesDurationDouble =
    samplesDurationWithoutSlack
    + samplesDurationWithoutSlack * slackMultiplier;

auto const normalizedMaxAge =
    std::max(maxAge, 1000ms);

auto const normalizedDuration =
    std::max(samplesDuration, 1000ms);

return std::max(
    normalizedMaxAge,
    normalizedDuration);
```

因此实际保留时长近似为：

```text
最终保留时长 =
    max(
        maxKeepAge,
        采样间隔 × maxKeepSamples × 1.1,
        1 秒
    )
```

例如：

```text
采样间隔 = 10 秒
maxKeepAge = 60 秒
maxKeepSamples = 100
采样数所需时长 = 10 × 100 × 1.1 = 1100 秒
最终保留时长 = max(60, 1100, 1) = 1100 秒
```

即约 18 分 20 秒。

再例如：

```text
采样间隔 = 1 秒
maxKeepAge = 30 秒
maxKeepSamples = 10
采样数所需时长 = 11 秒
最终保留时长 = max(30, 11, 1) = 30 秒
```

相反，如果只希望保留最近 5 条，采样间隔为 1 秒：

```text
采样数所需时长 = 5.5 秒
maxKeepAge = 0
最终保留时长至少为 1 秒
实际取较大值：约 5.5 秒
```

## 5. 实际删除旧数据时按年龄删除

每次追加数据时，Cache Manager 会计算过期时间：

```cpp
timelib64_t expireTime = now - watchInfo->maxAgeUsec;
```

例如：

```cpp
AppendEntityDouble(
    threadCtx,
    fv->value.dbl,
    0.0,
    fv->timestamp,
    expireTime,
    allowUnwatchedCacheWrite);
```

位置：`DcgmCacheManager.cpp:5928`。

四种值追加时，最终都会调用配额清理：

```cpp
EnforceWatchInfoQuota(
    watchInfo,
    timestamp,
    oldestKeepTimestamp);
```

例如 DOUBLE：

```cpp
timeseries_insert_double_coerce(
    watchInfo->timeSeries,
    timestamp,
    value1,
    value2);

EnforceWatchInfoQuota(
    watchInfo,
    timestamp,
    oldestKeepTimestamp);
```

位置：`DcgmCacheManager.cpp:8655`。

配额实现中明确只按时间清理：

```cpp
/* Passing count quota as 0 since we enforce quota by time alone */
int st =
    timeseries_enforce_quota(
        watchInfo->timeSeries,
        oldestKeepTimestamp,
        0);
```

位置：`DcgmCacheManager.cpp:8714`。

底层时序结构确实同时支持：

- `oldestKeepTimestamp`：按年龄删除
- `maxKeepEntries`：按条数删除

声明：`timeseries.h:176`。

但当前 Cache Manager 调用时传入了：

```cpp
maxKeepEntries = 0
```

因此代码中实际是：

- 按时间删除旧数据
- `maxKeepSamples` 不直接作为当前时序结构的条数上限，而是参与了保留时长计算
- 底层条数配额分支目前没有启用

## 6. 底层按条数删除的逻辑

底层实现支持保留条数：

```cpp
if (!maxKeepEntries)
    return TS_ST_OK;

currentCount =
    keyedvector_size(ts->keyedVector);

if (currentCount <= maxKeepEntries)
    return TS_ST_OK;

NtoDelete =
    currentCount - maxKeepEntries;
```

位置：`timeseries.c:292`。

然后删除最早的多余记录：

```cpp
elem = keyedvector_find_by_index(
    ts->keyedVector,
    NtoDelete - 1,
    &lastDeleteCursor);

keyedvector_remove_range_by_cursor(
    ts->keyedVector,
    &firstElemCursor,
    &lastDeleteCursor);
```

位置：`timeseries.c:292`。

不过在当前 Cache Manager 主路径中，这个参数传的是 `0`，所以不会执行条数删除分支。

## 7. 到底能缓存多少？

从代码看，没有一个“Cache Manager 最大字节数”或“固定最大条数”。

实际限制取决于：

```text
缓存总量
= 所有实体字段的 Watch 数量
× 每个字段的保留时长
× 每个字段的采样频率
× 单条值占用字节数
```

例如：

```text
1000 个实体字段
采样间隔 1 秒
保留 30 秒
约可缓存 1000 × 30 条
约 30000 条时序记录
```

还要注意：

- 不同字段的数值类型不同：DOUBLE、INT64、STRING、BLOB 占用空间不同。
- 只对 Watch 到的字段建立时序。
- Global 字段、模块 Push 字段和注入数据可能有额外规则。
- 没有发现固定的全局最大字节容量。
- 实际内存上限最终仍受主机内存和动态分配限制。
- 缓存清理发生在追加新数据时以及配额执行时，不是全局定时压缩。
- 从硬编码看，一个未再次设置的普通 Watch 默认最长约保留 30 秒；构造函数里的 `m_maxSampleAgeUsec` 是 1 小时，但实际 Watch 参数会通过 `GetMaxAge()` 重算最终年龄。

**结论：**它不是环形固定条数缓存，而是一个按每个“实体-字段”建立的可动态增长时序集合，通过保留时长自动删除过期记录。当前代码的直接限额主要是“保留时长”，不是固定条数和固定字节数。