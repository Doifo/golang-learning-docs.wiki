## 泛型
一个泛型的例子，在函数名后标明泛型的范围（可以是any comparable(支持==和!=的类型)），然后可以在函数中使用泛型。

调用时可以声明泛型类型，也可以省略
```go
func getMax[T int | float32](a, b T) T {
    if a > b {
        return a
    }
    return b
}

getMax[int](1, 2) 
```

## 泛型定义类型
```go
泛型切片
type ListT[T any] []T

泛型集合
type MapT[k comparable, v any] map[k]v

泛型通道
type Chan[T any] chan T

泛型接口
type Key[T comparable] interface {
	any
	Get() T
}

泛型结构体
type MyStruct[T interface{*int | *string}] struct {
	Name string
	Data T
}
```