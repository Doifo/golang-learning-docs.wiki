## 函数
函数的声明包括以下几部分
```go
func 函数名(形式参数列表) (返回值列表) {
    函数体
}
```

### 多个形参
...int标识该函数可以接收多个int参数
```go
func sum(args ...int) {
	xxx
}
```

### 返回值
函数可以有多个返回值，并且可以返回带有变量名的值，return不需要直接返回变量
```go
func double(a int) (b int) {
    b = a * 2
    return
}
```