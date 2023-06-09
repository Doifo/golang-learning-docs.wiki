## for循环
下面是一个基本的for循环，for后面跟了三个表达式
```go
for a := 1; a <= 5; a++ {
	fmt.Println(a)
}
```

根据这个基本的for可以通过省略表达式变形为一些其他形式
```go
// 省略一三
for ; i < 5; {
	xxx
}

for i < 5 {
xxx
}

// 全部省略，只能通过break跳出
for {
xxx
}
```

## 延迟调用
1. defer是延迟调用的关键词，后面可以跟函数或表达式。它可以将后面的函数延迟到当前函数执行完成后再执行。
```go
package main

import "fmt"

func myfunc() {
    fmt.Println("B")
}

// 先A后B
func main() {
    defer myfunc()
    fmt.Println("A")
}

```

2. 并且defer只是延迟调用，并不受后续程序的影响
```go
func main() {
    name := "go"
    defer fmt.Println(name) // 输出: go

    name = "python"
    fmt.Println(name)      // 输出: python
}
```
结果是先输出python后输出go

3. defer匿名函数，这种情况下，defer情况会有所不同，会取到最后的变量值
```go
func main() {
    name := "go"
    defer func(){
        fmt.Println(name) // 输出: python
    }()
    name = "python"
    fmt.Println(name)      // 输出: python
}
```

4. 多个defer倒序执行
```go
func main() {
    name := "go"
    defer fmt.Println(name) // 输出: go

    name = "python"
    defer fmt.Println(name) // 输出: python

    name = "java"
    fmt.Println(name)
}
// 输出 java python go
```

5. defer与return

defer在return后执行，意思就是先return再执行defer方法