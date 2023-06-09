## 结构体
### 定义一个Person结构体
```go
type Person struct {
	name, gender string
	age int
	mother *Person
	father *Person
}
```

### 创建结构体变量
注意收尾的大括号如果在单独一行，需要在结尾加逗号
```go
person := Person {
	name: "xxx",
	age: 20,
	gender: "male",
}
```

### 绑定方法
go语言无法直接在结构体中绑定方法，想要给结构体绑定方法可以使用以下方法
```go
func (person Person) printPerson() {
	fmt.Printf(person)
}
```
方法名前的(person Person)表示将该方法绑定到Person，person为Person实例，相当于this/self

### 组合（继承）
go中没有类的概念，只有组合
```go
type Student struct {
    Person
    grade int
}
```
组合后的结构体可以通过以下方式初始化和调用
```go
stud := Student{
    Person: person,
    grade: 20,
}
// 调用
stud.name++
```

## 接口
go语言通过interface关键词定义一个接口，它指定了一个类型应该声明的方法，同样的如果一个类型具有接口指定的方法，那这个类型就是这个接口定义的类型
```go
type Goods interface {
	settleAccount() int
	orderInfo() string
}

type Phone struct {
	name string
}

func (phone Phone) settleAccount() int {
    return 3000
}

func (phone Phone) orderInfo() string {
    return "phone"
}

// 满足两个方法，则Phone为Goods
```

## Tag
tag是在结构体字段中额外添加的属性，用反引号包裹，形式为key：value
```go
type Person struct {
	Name string `json:"name"`
}
```
这样在将Person实例转化为json时，将使用name代替Name字段，需要注意json.Marchal只能转化首字母大写的字段
```go
p1 := Person{
        Name: "Jack",
        Age:  22,
    }

    data1, err := json.Marshal(p1)
    if err != nil {
        panic(err)
    }

    fmt.Printf("%s\n", data1)
```
json还有一个omitempty属性，当该字段为空值时，转化为json时将被忽略

获取tag主要分为三个步骤
1. 获取字段field
2. 获取标签tag
3. 获取对应的键值对

```go
// 三种获取 field
field := reflect.TypeOf(obj).FieldByName("Name")
field := reflect.ValueOf(obj).Type().Field(i)  // i 表示第几个字段
field := reflect.ValueOf(&obj).Elem().Type().Field(i)  // i 表示第几个字段

// 获取 Tag
tag := field.Tag

// 获取键值对
labelValue := tag.Get("label")
labelValue,ok := tag.Lookup("label")
```
