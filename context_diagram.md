# Context 工作原理动态演示

## 1. 上下文树创建与结构

```mermaid
flowchart TD
    subgraph ContextTree
        A[Background\nemptyCtx] --> B[WithCancel\ncancelCtx]
        B --> C[WithValue\nvalueCtx\nkey=user, val=john]
        B --> D[WithTimeout\ntimerCtx\n10s]
        D --> E[WithValue\nvalueCtx\nkey=requestID, val=123]
        D --> F[WithCancel\ncancelCtx]
    end
```

## 2. 取消传播机制

```mermaid
sequenceDiagram
    participant Parent as 父上下文(cancelCtx)
    participant Child1 as 子上下文1(cancelCtx)
    participant Child2 as 子上下文2(timerCtx)
    participant Child3 as 子上下文3(valueCtx)
    
    Parent->>Parent: 调用 cancel()
    Parent->>Parent: 关闭 Done 通道
    Parent->>Parent: 设置 err 和 cause
    Parent->>Child1: 递归调用 cancel()
    Child1->>Child1: 关闭 Done 通道
    Child1->>Child1: 设置 err 和 cause
    Parent->>Child2: 递归调用 cancel()
    Child2->>Child2: 关闭 Done 通道
    Child2->>Child2: 停止定时器
    Child2->>Child2: 设置 err 和 cause
    Parent->>Parent: 清空 children 列表
    Parent->>Parent: 从父上下文移除自己
```

## 3. 值查找过程

```mermaid
flowchart TD
    A[调用 Value\n(key=user)] --> B{检查当前上下文\n(valueCtx)}
    B -->|key 匹配| C[返回对应值\n(val=john)]
    B -->|key 不匹配| D{检查父上下文\n(cancelCtx)}
    D -->|key 不匹配| E{检查父上下文\n(backgroundCtx)}
    E -->|无匹配| F[返回 nil]
```

## 4. 超时处理机制

```mermaid
sequenceDiagram
    participant User as 用户
    participant TimerCtx as timerCtx
    participant Timer as time.Timer
    
    User->>TimerCtx: 创建 WithTimeout(10s)
    TimerCtx->>Timer: time.AfterFunc(10s, 取消回调)
    Note over Timer: 等待 10 秒
    Timer->>TimerCtx: 触发超时回调
    TimerCtx->>TimerCtx: 调用 cancel(DeadlineExceeded)
    TimerCtx->>TimerCtx: 关闭 Done 通道
    TimerCtx->>TimerCtx: 停止定时器
    TimerCtx->>TimerCtx: 取消所有子上下文
```

## 5. 完整工作流程

```mermaid
flowchart TD
    subgraph 创建阶段
        A[创建 Background] --> B[创建 WithCancel]
        B --> C[创建 WithTimeout]
        C --> D[创建 WithValue]
    end
    
    subgraph 运行阶段
        D --> E[执行任务]
        E --> F[检查 Done 通道]
    end
    
    subgraph 取消阶段
        G[调用 cancel 函数] --> H[关闭 Done 通道]
        H --> I[递归取消子上下文]
        I --> J[清理资源]
    end
    
    F -->|通道关闭| K[任务终止]
    J --> K
```

## 6. 内存管理与防止泄漏

```mermaid
flowchart TD
    A[创建可取消上下文] --> B[添加到父上下文的 children 列表]
    C[调用取消函数] --> D[从父上下文的 children 列表移除]
    C --> E[停止关联的定时器]
    C --> F[关闭 Done 通道]
    D --> G[释放资源]
    E --> G
    F --> G
```

## 7. 并发安全机制

```mermaid
flowchart TD
    subgraph 并发访问
        A[Goroutine 1] --> B[访问 Context.Done]
        C[Goroutine 2] --> D[调用 cancel 函数]
        E[Goroutine 3] --> F[访问 Context.Value]
    end
    
    subgraph 内部实现
        B --> G[atomic.Load 检查 done 通道]
        D --> H[sync.Mutex 保护共享状态]
        F --> I[无锁链式查找]
    end
```