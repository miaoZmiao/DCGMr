
`DcgmAccountingManager m_accountingManager` 专门处理 **GPU Process Accounting**，即进程级的 GPU 统计和 PID 相关数据。它不是普通字段采集器，而是挂在 `DcgmCacheManager` 内部的辅助管理组件。

## 它负责什么

主要包括：

- 读取并整理 NVML 的进程 Accounting 数据
- 防止同一个进程的重复 Accounting 记录
- 查询某个 PID 最近的 GPU 使用统计
- 从时序缓存中提取唯一的 PID
- 提取 PID 的 GPU/显存利用率
- 支持按时间范围过滤 PID 数据
- 在清空缓存时清理 Accounting 数据

调用关系：

```text
DcgmCacheManager
    │
    └─ m_accountingManager
           ├─ PID 去重缓存
           ├─ Accounting 数据格式转换
           ├─ 查询最新进程数据
           ├─ 查询唯一 PID
           └─ 查询 PID 利用率
```

## 核心例子

NVML 返回原始 `nvmlAccountingStats_t` 后，由它转换为 DCGM 格式：

```cpp
std::optional<dcgmDevicePidAccountingStats_t>
PrepareAccountingStats(
    pid,
    nvmlAccountingStats,
    mutex);
```

转换结果包括：

- PID
- GPU 利用率
- 显存利用率
- 最大显存使用量
- 进程启动时间
- 累计活跃时间

## PID 去重缓存

`m_pidsSeen` 保存已经处理过的：

```text
PID + startTimestamp
```

如果收到重复数据，会被直接忽略：

```cpp
HasAccountingPidBeenSeen(pid, startTimestamp)
```

这样可以避免：

- Sampling 周期重复追加同一次进程运行
- 相同 PID 被重复统计
- 同一个进程在多个采样周期内被重复识别

注意判断依据不是只有 PID，还包含进程启动时间。因此，如果 PID 被复用且是一个新进程，它仍会被视为不同记录。

## 查询最新进程信息

`GetLatestProcessInfo()` 会从对应字段的时序数据中查找：

```cpp
dcgmDevicePidAccountingStats_t
```

例如查询：

```cpp
GetLatestProcessInfo(gpuId, pid, &pidInfo)
```

即寻找：

- 指定 GPU 上
- 指定 PID
- 时序中最近的一条 Accounting 数据

## 查询唯一 PID

实现了两个重载：

```cpp
GetUniquePidLists(..., dcgmProcessUtilInfo_t *pidInfo, ...);
GetUniquePidLists(..., unsigned int *pids, ...);
```

分别用于：

- 返回 PID 和利用率
- 只返回唯一 PID 值

字段通常来自：

- `DCGM_FI_DEV_COMPUTE_PIDS`
- `DCGM_FI_DEV_GRAPHICS_PIDS`

`excludePid` 可以排除指定进程，`startTime/endTime` 可以限定时间区间。

## 查询 PID 利用率

```cpp
GetUniquePidUtilLists()
```

用于处理：

- `DCGM_FI_DEV_GPU_UTIL_SAMPLES`
- `DCGM_FI_DEV_MEM_COPY_UTIL_SAMPLES`

它会：

1. 从 Blob 或 Double 时序中读取数据
2. 按 PID 分组
3. 对匹配 PID 的样本求平均利用率
4. 可用 `includePid` 只查询某一个 PID
5. 可用时间范围过滤采样

## 它与字段 Watch 的关系

Accounting 字段可以先经过普通 Watch 时序缓存：

```text
NVML Accounting API
    → m_accountingManager 预处理和去重
    → DcgmCacheManager 的 watch timeSeries
    → 后续 PID 查询和汇总
```

例如相关调用链：

```text
Cache Manager 更新字段
    ↓
NvmlPostWatch / NvmlPreWatch
    ↓
读取 NVML accounting stats
    ↓
m_accountingManager.PrepareAccountingStats()
    ↓
Append 到 watchInfo->timeSeries
    ↓
GetLatestProcessInfo()
或 GetUniquePidLists()
```

## 清空缓存

`DcgmCacheManager::EmptyCache()` 会调用：

```cpp
m_accountingManager.EmptyPidCache();
```

作用是清空：

- 已记录过的 PID
- 已记录过的 PID 启动时间

不会影响代码对象本身，只清除进程去重状态。

一句话：`m_accountingManager` 是 `DcgmCacheManager` 内部的进程 Accounting 专用模块，负责把 NVML 原始进程统计转换、去重、缓存并按 PID 查询。