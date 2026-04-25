# Go 语言 sync 包核心机制教学文档

> 基于 Go 官方源码深度分析

## 目录

1. [sync 包概述](#1-sync-包概述)
2. [核心组件详解](#2-核心组件详解)
   - [2.1 Mutex（互斥锁）](#21-mutex互斥锁)
   - [2.2 RWMutex（读写锁）](#22-rwmutex读写锁)
   - [2.3 WaitGroup（等待组）](#23-waitgroup等待组)
   - [2.4 Once（单次执行）](#24-once单次执行)
   - [2.5 Cond（条件变量）](#25-cond条件变量)
   - [2.6 Pool（对象池）](#26-pool对象池)
   - [2.7 sync.Map](#27-syncmap)
3. [共同设计模式](#3-共同设计模式)
4. [使用建议与最佳实践](#4-使用建议与最佳实践)

---

## 1. sync 包概述

### 1.1 包的定位

**文件位置**：[sync 包](file:///workspace/src/sync)

sync 包提供了基础的同步原语，用于解决并发编程中的竞态条件问题。根据源码注释：

> 除了 Once 和 WaitGroup 类型，大多数原语适用于底层库；高级同步最好通过 channel 和通信来实现。

### 1.2 核心技术栈

sync 包的实现基于三大支柱：

| 技术 | 用途 |
|------|------|
| **原子操作** (`sync/atomic`) | 无锁的硬件级状态读写 |
| **信号量** (runtime 提供) | goroutine 的阻塞与唤醒 |
| **调度器交互** | 与 Go 运行时深度集成 |

---

## 2. 核心组件详解

### 2.1 Mutex（互斥锁）

**文件位置**：[mutex.go](file:///workspace/src/sync/mutex.go)

#### 2.1.1 基本概念

Mutex 是一个互斥锁，保证同时只有一个 goroutine 能持有锁。

```go
type Mutex struct {
    _ noCopy
    mu isync.Mutex  // 实际实现在 internal/sync 包
}
```

#### 2.1.2 核心特性

1. **零值可用**：`var mu sync.Mutex` 直接就是未加锁状态
2. **无所有者**：不与特定 goroutine 绑定，一个 goroutine 加锁，另一个可以解锁
3. **禁止复制**：使用 `noCopy` 机制，`go vet` 可检测

#### 2.1.3 基本用法

```go
var mu sync.Mutex
var shared int

func increment() {
    mu.Lock()
    defer mu.Unlock()
    shared++
}
```

#### 2.1.4 注意事项

❌ **错误用法**：
```go
// 递归加锁会导致死锁
func f() {
    mu.Lock()
    defer mu.Unlock()
    g()  // 再次调用 Lock()
}

func g() {
    mu.Lock()
    // ...
}
```

---

### 2.2 RWMutex（读写锁）

**文件位置**：[rwmutex.go](file:///workspace/src/sync/rwmutex.go)

#### 2.2.1 设计思想

RWMutex 是一个读者-写者锁，允许多个读者同时持有锁，但写者是互斥的。

```go
type RWMutex struct {
    w           Mutex        // 写者之间互斥
    writerSem   uint32       // 写者等待信号量
    readerSem   uint32       // 读者等待信号量
    readerCount atomic.Int32 // 读者数量 + 写者标记
    readerWait  atomic.Int32 // 等待离开的读者数量
}

const rwmutexMaxReaders = 1 << 30  // 核心常量！
```

#### 2.2.2 精妙的状态设计

`readerCount` 有两种状态：

| 状态 | readerCount 值 | 含义 |
|------|----------------|------|
| 无写者 | > 0 | 当前读者数量 |
| 有写者 | < 0 | `实际读者数量 - rwmutexMaxReaders` |

这种设计用单个变量同时表示两个信息！

#### 2.2.3 RLock 流程

**文件位置**：[rwmutex.go#L67-L80](file:///workspace/src/sync/rwmutex.go#L67-L80)

```go
func (rw *RWMutex) RLock() {
    if rw.readerCount.Add(1) < 0 {
        // 有写者等待，阻塞当前读者
        runtime_SemacquireRWMutexR(&rw.readerSem, false, 0)
    }
}
```

#### 2.2.4 Lock 流程

**文件位置**：[rwmutex.go#L141-L162](file:///workspace/src/sync/rwmutex.go#L141-L162)

```go
func (rw *RWMutex) Lock() {
    rw.w.Lock()  // 先与其他写者互斥
    
    // 标记：有写者来了！
    r := rw.readerCount.Add(-rwmutexMaxReaders) + rwmutexMaxReaders
    
    // 等待所有读者离开
    if r != 0 && rw.readerWait.Add(r) != 0 {
        runtime_SemacquireRWMutex(&rw.writerSem, false, 0)
    }
}
```

#### 2.2.5 写者优先机制

当有写者在等待时，新的读者会被阻塞，避免写者饥饿。

```go
// RLock 中的判断
if rw.readerCount.Add(1) < 0 {
    // readerCount 是负数，说明有写者，阻塞！
    runtime_SemacquireRWMutexR(&rw.readerSem, false, 0)
}
```

#### 2.2.6 基本用法

```go
var rw sync.RWMutex
var data map[string]string

func read(key string) string {
    rw.RLock()
    defer rw.RUnlock()
    return data[key]
}

func write(key, value string) {
    rw.Lock()
    defer rw.Unlock()
    data[key] = value
}
```

---

### 2.3 WaitGroup（等待组）

**文件位置**：[waitgroup.go](file:///workspace/src/sync/waitgroup.go)

#### 2.3.1 基本概念

WaitGroup 用于等待一组 goroutine 完成，类似计数信号量。

```go
type WaitGroup struct {
    noCopy noCopy
    state  atomic.Uint64  // 位压缩设计
    sema   uint32         // 信号量
}
```

#### 2.3.2 位压缩设计

`state` 单个变量存储两个信息：
- **高 32 位**：任务计数器
- **低 32 位**：等待者数量

#### 2.3.3 核心方法

**Add** - 增加/减少计数器：
**文件位置**：[waitgroup.go#L66-L144](file:///workspace/src/sync/waitgroup.go#L66-L144)

**Done** - 任务完成（Add(-1)）：
**文件位置**：[waitgroup.go#L146-L158](file:///workspace/src/sync/waitgroup.go#L146-L158)

**Wait** - 阻塞直到计数器归零：
**文件位置**：[waitgroup.go#L159-L218](file:///workspace/src/sync/waitgroup.go#L159-L218)

**Go** - 新方法！简化使用：
**文件位置**：[waitgroup.go#L220-L260](file:///workspace/src/sync/waitgroup.go#L220-L260)

#### 2.3.4 基本用法

**使用 Go()（推荐）**：
```go
var wg sync.WaitGroup
wg.Go(func() {
    // 任务 1
})
wg.Go(func() {
    // 任务 2
})
wg.Wait()
```

**传统方式**：
```go
var wg sync.WaitGroup
wg.Add(2)

go func() {
    defer wg.Done()
    // 任务 1
}()

go func() {
    defer wg.Done()
    // 任务 2
}()

wg.Wait()
```

#### 2.3.5 注意事项

- ❌ 计数器不能为负数
- ❌ 重用时必须等前一次 Wait 返回
- ✅ 正 delta 必须在 Wait 之前调用

---

### 2.4 Once（单次执行）

**文件位置**：[once.go](file:///workspace/src/sync/once.go)

#### 2.4.1 基本概念

Once 保证某个函数只执行一次，常用于单例初始化。

```go
type Once struct {
    _    noCopy
    done atomic.Bool  // 是否已执行标记
    m    Mutex        // 保护执行过程
}
```

#### 2.4.2 核心实现

**Do** - 单次执行函数：
**文件位置**：[once.go#L52-L71](file:///workspace/src/sync/once.go#L52-L71)

```go
func (o *Once) Do(f func()) {
    if !o.done.Load() {
        o.doSlow(f)
    }
}

func (o *Once) doSlow(f func()) {
    o.m.Lock()
    defer o.m.Unlock()
    if !o.done.Load() {  // 双重检查！
        defer o.done.Store(true)
        f()
    }
}
```

#### 2.4.3 为什么需要双重检查？

源码注释指出了一个错误实现：

```go
// ❌ 错误实现！！
if o.done.CompareAndSwap(false, true) {
    f()
}
```

**问题**：第二个 goroutine 不会等待 f() 完成就立即返回！

正确实现的关键是：只有在 f() 返回后才设置 `done`。

#### 2.4.4 基本用法

```go
var once sync.Once
var config *Config

func getConfig() *Config {
    once.Do(func() {
        // 只执行一次
        config = loadConfig()
    })
    return config
}
```

#### 2.4.5 注意事项

- ❌ f() 中不能再调用 Do()，会死锁
- ✅ 如果 f() panic，也认为执行完成

---

### 2.5 Cond（条件变量）

**文件位置**：[cond.go](file:///workspace/src/sync/cond.go)

#### 2.5.1 基本概念

Cond 实现条件变量，是 goroutine 等待/通知事件发生的汇合点。

```go
type Cond struct {
    noCopy  noCopy
    L       Locker     // 关联的锁
    notify  notifyList // 等待队列
    checker copyChecker
}
```

#### 2.5.2 核心方法

| 方法 | 作用 |
|------|------|
| **Wait()** | 原子解锁 + 阻塞等待 + 重新加锁 |
| **Signal()** | 唤醒一个等待者 |
| **Broadcast()** | 唤醒所有等待者 |

#### 2.5.3 Wait 的正确流程

**文件位置**：[cond.go#L67-L73](file:///workspace/src/sync/cond.go#L67-L73)

```go
func (c *Cond) Wait() {
    t := runtime_notifyListAdd(&c.notify)
    c.L.Unlock()           // 解锁
    runtime_notifyListWait(&c.notify, t)  // 阻塞
    c.L.Lock()             // 重新加锁
}
```

#### 2.5.4 经典模式：循环检查条件

```go
c.L.Lock()
for !condition() {  // 必须在循环中检查！
    c.Wait()
}
// 使用条件
c.L.Unlock()
```

**为什么循环检查？**
- 可能有多个 goroutine 被唤醒
- 条件可能在唤醒后又改变

#### 2.5.5 基本用法

```go
var (
    mu      sync.Mutex
    cond    = sync.NewCond(&mu)
    items   []int
)

func produce(item int) {
    mu.Lock()
    items = append(items, item)
    cond.Signal()  // 通知一个消费者
    mu.Unlock()
}

func consume() int {
    mu.Lock()
    for len(items) == 0 {  // 循环等待
        cond.Wait()
    }
    item := items[0]
    items = items[1:]
    mu.Unlock()
    return item
}
```

---

### 2.6 Pool（对象池）

**文件位置**：[pool.go](file:///workspace/src/sync/pool.go)

#### 2.6.1 基本概念

Pool 是一个临时对象的集合，用于缓存分配但未使用的对象，减轻 GC 压力。

```go
type Pool struct {
    noCopy     noCopy
    local      unsafe.Pointer // 每个 P 的本地池
    localSize  uintptr
    victim     unsafe.Pointer // 上一轮的对象池
    victimSize uintptr
    New        func() any     // 对象生成函数
}

type poolLocal struct {
    private any       // 只有本 P 能访问
    shared  poolChain // 可被其他 P 偷取
    pad     [128 - ...]byte  // 伪共享优化
}
```

#### 2.6.2 精巧的设计

1. **分 P 存储**：每个 P 有自己的本地池，无锁访问
2. **两级缓存**：local（本轮）+ victim（上一轮）
3. **伪共享优化**：padding 避免缓存行冲突

#### 2.6.3 Get 的获取路径

**文件位置**：[pool.go#L132-L159](file:///workspace/src/sync/pool.go#L132-L159)

获取对象的优先级：
1. 本 P 的 `private`
2. 本 P 的 `shared`（队头）
3. 偷取其他 P 的 `shared`（队尾）
4. 查看上一轮的 `victim`
5. 调用 `New()` 创建新对象

#### 2.6.4 GC 清理机制

**文件位置**：[pool.go#L258-L282](file:///workspace/src/sync/pool.go#L258-L282)

每次 GC 时：
1. 旧 victim 清空
2. 当前 local 移到 victim
3. local 清空

对象至少在池中存活一次 GC。

#### 2.6.5 基本用法

```go
var bufPool = sync.Pool{
    New: func() any {
        return new(bytes.Buffer)
    },
}

func process(data []byte) {
    buf := bufPool.Get().(*bytes.Buffer)
    buf.Reset()
    defer bufPool.Put(buf)
    
    // 使用 buf...
}
```

#### 2.6.6 注意事项

- ❌ 不要存储带状态的对象
- ❌ 对象可能被随时回收
- ✅ Put 前重置对象状态
- ✅ 适合 fmt 包的 buffer 这种场景

---

### 2.7 sync.Map

**文件位置**：[map.go](file:///workspace/src/sync/map.go)

#### 2.7.1 基本概念

sync.Map 是一个并发安全的 map，无需额外加锁。

```go
type Map struct {
    _ noCopy
    m isync.HashTrieMap[any, any]  // 实际实现在 internal/sync
}
```

#### 2.7.2 优化场景

sync.Map 专门优化两种场景：
1. **一次写，多次读**：如缓存
2. **多 goroutine 读写不相交的 key**

在这两种场景下，性能优于 `map+RWMutex`。

#### 2.7.3 核心方法

| 方法 | 作用 |
|------|------|
| **Load(key)** | 读取值 |
| **Store(key, value)** | 存储值 |
| **LoadOrStore(key, value)** | 读或存 |
| **Delete(key)** | 删除 |
| **Range(f)** | 遍历 |

#### 2.7.4 基本用法

```go
var m sync.Map

// 存储
m.Store("key", "value")

// 读取
v, ok := m.Load("key")

// 遍历
m.Range(func(k, v any) bool {
    // 处理
    return true  // 继续遍历
})
```

#### 2.7.5 注意事项

- 大多数场景优先用普通 map + 锁
- sync.Map 牺牲类型安全换取性能

---

## 3. 共同设计模式

### 3.1 原子操作 + 信号量

所有原语都使用相同的模式：
- **原子操作**：维护状态，无锁
- **信号量**：阻塞/唤醒 goroutine

### 3.2 快速路径 + 慢速路径分离

```go
// 快速路径（常内联）
if o.done.Load() {
    return
}
// 慢速路径（函数调用）
o.doSlow(f)
```

### 3.3 noCopy 机制

**文件位置**：[cond.go#L111-L122](file:///workspace/src/sync/cond.go#L111-L122)

```go
type noCopy struct{}
func (*noCopy) Lock() {}
func (*noCopy) Unlock() {}
```

通过嵌入 `noCopy`，`go vet` 可以检测到值拷贝。

### 3.4 内存模型保证

所有原语都通过注释明确说明 `synchronizes before` 关系，符合 Go 内存模型。

---

## 4. 使用建议与最佳实践

### 4.1 选择指南

| 场景 | 推荐方案 |
|------|----------|
| 简单互斥 | Mutex |
| 读多写少 | RWMutex |
| 等待一组任务 | WaitGroup |
| 只初始化一次 | Once |
| 事件通知 | Cond **或** Channel |
| 减轻 GC 压力 | Pool |
| 特殊并发 map | sync.Map |
| 其他高级同步 | Channel（优先） |

### 4.2 代码规范

1. **defer Unlock**：Lock 后立即 defer Unlock
2. **保持锁粒度小**：只保护必要的代码
3. **不要在锁内做耗时操作**：IO、系统调用等
4. **不要递归加锁**：Mutex 不支持递归
5. **WaitGroup 重用要小心**：等前一次 Wait 返回

### 4.3 性能考量

| 优化方向 | 说明 |
|----------|------|
| 减少锁竞争 | 用 RWMutex、分段锁、atomic |
| 减少加锁时间 | 锁粒度细 |
| 避免伪共享 | 如 Pool 的 padding |
| 优先用 Channel | Go 的哲学是通过通信共享内存 |

---

## 附录

### A. 相关源码文件汇总

| 文件 | 说明 |
|------|------|
| [mutex.go](file:///workspace/src/sync/mutex.go) | 互斥锁 |
| [rwmutex.go](file:///workspace/src/sync/rwmutex.go) | 读写锁 |
| [waitgroup.go](file:///workspace/src/sync/waitgroup.go) | 等待组 |
| [once.go](file:///workspace/src/sync/once.go) | 单次执行 |
| [cond.go](file:///workspace/src/sync/cond.go) | 条件变量 |
| [pool.go](file:///workspace/src/sync/pool.go) | 对象池 |
| [map.go](file:///workspace/src/sync/map.go) | 并发 Map |
| [runtime.go](file:///workspace/src/sync/runtime.go) | 底层函数声明 |

### B. 学习路径建议

1. 先理解 Mutex 和 RWMutex
2. 再学习 WaitGroup 和 Once
3. 了解 Cond（知道有这个东西，用 Channel 更多）
4. 学习 Pool（性能优化场景）
5. sync.Map（特殊场景）

### C. 延伸阅读

- Go 内存模型
- runtime 调度器
- channel 实现原理
- atomic 包详解

---

**文档版本**：1.0  
**基于**：Go 源码（2026-04-25 版本）  
**作者**：AI 教学文档生成
