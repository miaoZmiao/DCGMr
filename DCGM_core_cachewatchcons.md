缓存限制，**按每个“实体 + 字段 Watch”单独保留时序数据**。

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