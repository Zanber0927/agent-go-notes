# 第 08 课：协程间通信 —— channel 通道

> 课堂日期：2026-12-25 ｜ 讲师：老秦
> 来源：AI 录音笔笔记《协程间通信：channel 通道》，已核对纠错。

## 本课要点

- Go 的并发哲学：**不要通过共享内存来通信，要通过通信来共享内存**（Go Proverbs 第 1 条）。
- 无缓冲通道：发送和接收必须**同时就绪**，否则阻塞；只有接收没人发送 → `deadlock`。
- 有缓冲通道：缓冲是**环形数组 + FIFO 队列**，缓冲没满发送不阻塞、缓冲非空接收不阻塞。
- 有缓冲通道单 goroutine 也能先发后收；「起了 channel 就必须开协程读」只对无缓冲成立（E26）。
- `close` 三规则：**写已关闭的 panic、重复 close panic、读已关闭的得零值**；用 `v, ok := <-ch` 区分。
- `select` 多路复用：多个就绪分支**随机**选一个；`default` 做非阻塞；`nil` 通道永远阻塞。

## 一、从「并行」到「链式通知」

第 7 课讲了怎么 `go` 起协程，但协程之间怎么配合？靠 channel。

- 进程之间通信靠 IPC，不是「都靠共享内存」（E25）：管道、消息队列、共享内存、信号量、信号、Socket 都是 IPC。
- Go 的思路是「**不共享内存，用通道传所有权**」：数据只在一个 goroutine 手里，传出去就不再碰，天然避开数据竞争。

## 二、基本语法

```go
ch := make(chan int)        // 无缓冲
ch2 := make(chan int, 3)    // 有缓冲，容量 3
ch <- 42                    // 发送
v := <-ch                   // 接收
v, ok := <-ch               // 接收并判断通道是否已关闭（ok=false 表示已关闭）
close(ch)                   // 关闭，只能由发送方关
```

- 方向：`chan<- int` 只写，`<-chan int` 只读，函数参数里常用，用来约束调用方。
- channel 是引用类型，传参传的是同一根通道。
- 元素类型可以是任意类型；`chan struct{}` 只做信号不传数据，最省。

## 三、无缓冲通道：同步的「交接棒」

发送 `ch <- v` 会一直阻塞，直到有另一个 goroutine 执行 `<-ch`；反过来也一样。

| 场景 | 结果 |
|---|---|
| 同一个 goroutine 里先写后读：`ch <- 1; <-ch` | ❌ 死锁：无缓冲发送立刻阻塞，轮不到后面的读 |
| goroutine 里写，main 里读 | ✅ 正常（跨协程同时就绪） |
| 只读不写 | ❌ 阻塞 → `fatal error: all goroutines are asleep - deadlock!` |
| 只写不读 | ❌ 同上 |
| 同一个 goroutine 先读后写 | ❌ 死锁 |

> 记忆口诀：**无缓冲的发送必须有人同时在等接收**。同协程里「先写后读」是不行的。

时序上它是一条「链」：

```
A goroutine:  ch <- 1  ──┐（阻塞，等待）
                          │  交接完成
B goroutine:  <-ch     ──┘  继续往下
```

## 四、有缓冲通道：FIFO 队列

```go
ch := make(chan int, 2)
ch <- 1   // 不阻塞（1/2）
ch <- 2   // 不阻塞（2/2）
ch <- 3   // 阻塞：缓冲满了
fmt.Println(<-ch, <-ch) // 1 2，先进先出
```

- 缓冲是**环形数组**（`hchan.buf`，`sendx`/`recvx` 两个游标追尾），FIFO。
- 等待的 goroutine 挂在 `sendq`/`recvq` 的 `sudog` 链表上（E22）。
- 使用场景：生产者-消费者削峰、限制并发数（`make(chan struct{}, N)` 做信号量）。

## 五、close 与 for range

```go
func producer(ch chan<- int) {
    for i := 0; i < 5; i++ {
        ch <- i
    }
    close(ch) // 发送方负责关
}

func main() {
    ch := make(chan int, 5)
    go producer(ch)
    for v := range ch { // 通道关闭后自动退出循环
        fmt.Println(v)
    }
}
```

三条规则 + 一条补充：

1. **向已关闭的通道发送** → panic。
2. **重复 close** → panic。
3. **从已关闭的通道接收** → 不阻塞，立刻返回零值（int 是 0，string 是 ""，指针是 nil）。
4. 用 `v, ok := <-ch` 判断：`ok == false` 说明通道已关闭。`for range ch` 会在关闭且缓冲读完后自动退出。

> 只有发送方应该 `close`，接收方关通道容易导致别的发送者 panic。

## 六、select：多路复用

```go
select {
case v := <-ch1:
    fmt.Println("来自 ch1", v)
case ch2 <- 1:
    fmt.Println("写进 ch2")
case <-time.After(time.Second):
    fmt.Println("超时")
default:
    fmt.Println("都没就绪，不阻塞")
}
```

高频考点（原笔记缺了 select 这一块，补全，E40）：

| 情况 | 行为 |
|---|---|
| 多个分支同时就绪 | **伪随机**选一个，不保证顺序 |
| 没有分支就绪，无 default | 阻塞，直到有分支就绪 |
| 没有分支就绪，有 default | 立刻执行 default（非阻塞） |
| 某分支是 nil 通道 | 该分支永远不就绪，相当于禁用 |
| 空 `select{}` | 永久阻塞（主协程里会 deadlock） |

常见套路：`for { select { case <-ctx.Done(): return; case job := <-jobs: ... } }`。

## 七、作业：交替打印

### 1. 两个协程交替打印奇数偶数

思路：两个无缓冲通道做令牌，一个打印完把令牌传给另一个。

### 2. 三个协程交替打印 A B C，循环 n 轮

模型：**令牌环**（A → B → C → A 三个通道首尾相连）。

```go
func printABC(n int) {
    aToB := make(chan struct{})
    bToC := make(chan struct{})
    cToA := make(chan struct{})
    done := make(chan struct{})

    // B
    go func() {
        for i := 0; i < n; i++ {
            <-aToB
            fmt.Print("B")
            if i == n-1 {
                close(done) // 最后一轮不再传棒给 C，直接通知结束
                return
            }
            bToC <- struct{}{}
        }
    }()

    // C
    go func() {
        for i := 0; i < n; i++ {
            <-bToC
            fmt.Print("C")
            if i == n-1 {
                return
            }
            cToA <- struct{}{}
        }
    }()

    // A：在主协程里跑，省一个 goroutine
    for i := 0; i < n; i++ {
        fmt.Print("A")
        aToB <- struct{}{}
        if i == n-1 {
            break
        }
        <-cToA
    }
    <-done
}
// printABC(2) → ABCAB
```

要点：

- **最后一轮不能再把令牌传回去**，否则没人接，会死锁；用 `if i == n-1` 收尾。
- 如果用「发令枪」让三个协程同时起跑：无缓冲通道只能唤醒一个接收者 → 要么 `close(start)` 广播，要么带缓冲的令牌逐个发。
- 等待全部结束用 `done` 或 `sync.WaitGroup`。

## 八、面试与闲谈

- channel 两问：① 已关闭通道上「读 / 写 / 再关」分别怎样；② 无缓冲、有缓冲、close、select 的组合行为。
- 讲师见闻（个人经验，D5）：170 多场面试里只有一家国企问到了无缓冲通道；远程面试的切屏检测是真实存在的，别想着开录音监听「感知面试官」——夸大了，而且属作弊。

## 本课勘误

| 编号 | 原笔记说法 | 纠正 |
|---|---|---|
| E25 | 进程通信都靠内存（共享内存） | IPC 有管道、消息队列、共享内存、信号量、信号、Socket 等 |
| E26 | 只要起了通道就一定要用协程读 | 有缓冲通道单 goroutine 可先发后收；无缓冲才必须有人同时接收 |
| E40 | select 只考两种 | 补全为非阻塞 / 随机选择 / nil 通道 / 空 select |
| E46 | close 后读出来是零值（未提 ok） | 补 `v, ok` 与 `for range` |

## 参考

- [Go Proverbs（第 1 条）](https://go-proverbs.github.io/)
- [Go Spec: Channel types](https://go.dev/ref/spec#Channel_types)
- [Go Spec: Receive operator](https://go.dev/ref/spec#Receive_operator)
- [Go Spec: Select statements](https://go.dev/ref/spec#Select_statements)
- [Effective Go: Channels](https://go.dev/doc/effective_go#channels)
- [golang.design：chan 内部实现](https://golang.design/under-the-hood/en/part3concurrency/ch10chan/impl/)
- [JavaGuide：进程间通信](https://javaguide.cn/cs-basics/operating-system/ipc.html)