## 协程
goroutine是go语言的多线程方式，只需要在函数前加go就可以开启一个协程执行
```go
func()

go func() 
```
main相当于主线程，在main及其下调代码中才可以使用go func()启动协程

### 线程阻塞
因为创建线程需要时间，而主线程在运行完成后就会结束整个程序，所以我们需要time.Sleep来阻塞主线程
```go
func mytest() {
    fmt.Println("hello, go")
}

func main() {
    go mytest()
    fmt.Println("hello, world")
    time.Sleep(time.Second)
}
```

## 信道
信道是不同协程之间通信的管道，是一种队列式的数据结构，遵循先进先出原则。声明并初始化一个信道
```go
pipline := make(chan 类型, 容量)

// 容量为20的int信道，容量可以省略，默认为0
pipline := make(chan int, 20)
```

信道是一个通道，其中包括发送和接收数据两种操作
```go
// 发送
pipline <- 20

// 接收
data := <- pipline
```

关闭信道与判断信道是否关闭
```go
close(pipline)

// ok的值表示信道是否关闭
value, ok := <- pipline
```

### 缓冲信道与无缓冲信道
缓冲信道：允许信道里存储一个或多个数据，这意味着，设置了缓冲区后，发送端和接收端可以处于异步的状态。

无缓冲信道：在信道里无法存储数据，这意味着，接收端必须先于发送端准备好，以确保你发送完数据后，有人立马接收数据，否则发送端就会造成阻塞，原因很简单，信道中无法存储数据。也就是说发送端和接收端是同步运行的。

### 单向信道与双向信道
默认情况下创建的信道都是双向信道，可以发送和接收数据。但同样我们可以控制这个信道只能接收数据或发送数据
```go
pipline := make(chan int)

// 只读
type Receiver = <- chan int

// 只写
type Sender = chan <- int

receiver Receiver = pipline
sender Sender = pipline
```

### 遍历信道
使用for range遍历信道，注意信道要处于关闭状态
```go
for value := range pipline {
    print(value)
}
```

### select语句
select语句可以对多个信道进行组合使用，select中的信道只要有一个可用就不阻塞，否则阻塞
```go
select {
case i := <-pipeline:
    print(i)
case str := <-chstr:
    print(str)
case <-done:
    return
}

```

## 主协程等待
之前我们通过time.Sleep的方式等待其他协程执行完成，但是通常情况下我们是无法确定需要等待多长时间的，因此我们将介绍其他几种处理协程等待问题的方法

### 信道标记完成
信道可以在协程之间通信，那么同样可以利用信道传递子协程完毕的信息
```go
func main() {
    done := make(chan bool, 5)
    
    go func() {
        for i := 0; i < 5; i++ {
            fmt.Println(i)
        }
        done <- true
    }()
    
    <-done
}
```

### WaitGroup
sync包提供了WaitGroup类型，该类型提供了一些方法来进行协程控制
- Add：初始值为0，通过Add来增加等待的协程数量，计数器加1
- Done：子协程完成后可以调用此方法，会使计数器减1，通常同defer调用
- Wait：阻塞当前协程，指导计数器归零

```go
func worker(x int, wg *sync.WaitGroup) {
    defer wg.Done()
    for i := 0; i < 5; i++ {
        fmt.Printf("worker %d: %d\n", x, i)
    }
}

func main() {
    var wg sync.WaitGroup

    wg.Add(2)
    go worker(1, &wg)
    go worker(2, &wg)

    wg.Wait()
}
```

### 接收系统信号
通过通道来阻塞主线程，指导接收os.Interrupt, os.Kill
```go
ch := make(chan os.Signal, 0)
signal.Notify(ch, os.Interrupt, os.Kill)
<- ch
```