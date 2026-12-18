
`m_eventThread` 是一个独立的后台线程对象，类型为 `DcgmCacheManagerEventThread`。它继承自 `DcgmThread`，专门异步读取 NVML 和内核日志中的 GPU 异常事件。

## 线程启动流程

构造时保存 Cache Manager 指针：

```cpp
DcgmCacheManagerEventThread::DcgmCacheManagerEventThread(
    DcgmCacheManager *cacheManager)
    : DcgmThread("cache_mgr_event")
{
    m_cacheManager = cacheManager;
}
```

线程真正运行的是：

```cpp
void DcgmCacheManagerEventThread::run()
{
    while (!ShouldStop())
    {
        m_cacheManager->EventThreadMain(this);
    }
}
```

初始化时在这里启动：

```cpp
m_eventThread->Start();
```

Shutdown 时停止：

```cpp
StopThread(m_eventThread);
m_eventThread = nullptr;
```

## 线程在做什么

核心逻辑位于 `EventThreadMain()`，主要有两条事件来源：

### 1. 内核日志中的 XID

每次循环读取：

```cpp
m_kmsgThread->GetParsedKmsgXids()
```

如果 `/dev/kmsg` 中发现 XID：

```text
解析 PCI BDF
  ↓
映射到 DCGM GPU ID
  ↓
RecordXidForGpu()
  ↓
写入字段缓存或发送实时通知
```

如果 XID 在致命 XID 配置中：

```cpp
m_skipDriverCalls = true;
```

会停止后续 NVML 调用，防止进一步访问可能异常的驱动。

### 2. NVML 事件集合

线程调用：

```cpp
NvmlEventSetWait_v2(
    m_nvmlEventSet,
    &eventData,
    timeoutMs);
```

当前 `timeoutMs` 是 `0`，因此主要依赖自身约 `1 秒` 的 `Sleep()` 周期，实际更像轮询等待。

当前主要处理两类 NVML 事件：

- `nvmlEventTypeXidCriticalError`
- `nvmlEventMigConfigChange`

## XID 处理

收到 XID 后，根据 MIG 状态把事件记录到不同实体：

```text
非 MIG GPU
  ↓
RecordXidForGpu()

MIG GPU 实例
  ↓
RecordXidForGpuInstance()

MIG Compute Instance
  ↓
RecordXidForComputeInstance()
```

它最终会更新字段时序、缓存和实时订阅者。

## MIG 重配置处理

收到 `nvmlEventMigConfigChange` 后：

```text
通知 GPU 发生 MIG 重配置
  ↓
清空旧 MIG 缓存
  ↓
重新初始化 GPU、GPU Instance、Compute Instance
  ↓
通知 MIG 订阅者
```

源码中还会延迟处理某些 MIG 重配置，避免短时间内重复初始化。

## 两种事件通知方式

处理完事件后，线程会：

- 更新字段值：

```cpp
UpdateFvSubscribers(threadCtx);
```

- 通知 MIG 配置变更：

```cpp
NotifyMigUpdateSubscribers(updatedMigGpuId);
```

订阅者通常是：

```text
NvHostEngineFvCallback
NvHostEngineMigCallback
```

再由 Host Engine 把事件分发给相应模块或策略。

## 完整调用链

```text
NVML / /dev/kmsg
       ↓
DcgmCacheManagerEventThread
       ↓
EventThreadMain()
       ├─ 读取 NVML EventSet
       ├─ 读取 /dev/kmsg XID
       ├─ UpdateLostGpus()
       ├─ 记录 XID
       ├─ 处理 MIG 重配置
       ├─ UpdateFvSubscribers()
       └─ NotifyMigUpdateSubscribers()
```

简单来说：

> `m_eventThread` 是 Cache Manager 的异步事件监听线程，负责捕获 XID、MIG 重配置等不适合周期采样的实时异常事件，并把它们写入 Cache Manager 或通知其他模块。