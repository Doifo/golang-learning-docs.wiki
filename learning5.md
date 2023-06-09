## 空接口
空接口就是没有任何方法的接口，因此所有类型都实现了空接口,空接口在初始化之前值和类型都是nil

那么空接口有什么用呢？如果讲一个变量声明为空接口，那这个变量可以承载任意类型的值

```go
func main() {
    var i interface{}
    i = 1
    i = "string"
    print(i)
}

func print(i interface{}) {
    fmt.Println(i)
}
```
1. 需要注意空接口可以承载任意类型的值，但用空接口给其他变量赋值时会报错
2. 空接口承接数组和切片后，将无法再切片
3. 当你使用空接口来接收任意类型的参数时，它的静态类型是 interface{}，但动态类型（是 int，string 还是其他类型）我们并不知道，因此需要使用类型断言

## 类型断言 
go中的类型断言主要作用是判断**空接口对象**是否为nil和判断值是否为某个类型
```go
var i interface{} = 10
t1 := i.(int)
fmt.Println(t1)
```
若上面的i是nil或者不是int类型，断言处会触发panic。

还有另一种处理方法就是用第二个参数接收断言返回值，这样断言失败时，第二个参数为false，不触发panic
```go
var i interface{} = 10
t1, ok := i.(int)
fmt.Println(t1)
```

### type switch
type switch利用了断言和switch，用来区分多种类型
```go
switch x := i.(type) {
    case int:
        xxx
    case string:
        xxx
    case nil:
        xxx
    default:
        xxx
}
```

## 反射
Go语言提供了一种机制，在不知道具体类型的情况下，可以用反射来更新变量值，查看变量类型
```go
var booknum float32 = 6
fmt.Println(reflect.TypeOf(booknum)) // float32

var booknum float32 = 6
fmt.Println(reflect.ValueOf(booknum)) // 6
```