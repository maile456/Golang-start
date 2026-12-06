# Go 语言语法基础

> 适合零基础入门。每节都附有示例代码，建议边看边敲。

## 目录

1. [环境与第一个程序](#1-环境与第一个程序)
2. [变量与常量](#2-变量与常量)
3. [基本数据类型](#3-基本数据类型)
4. [运算符](#4-运算符)
5. [流程控制](#5-流程控制)
6. [函数](#6-函数)
7. [数组与切片](#7-数组与切片)
8. [Map](#8-map)
9. [字符串](#9-字符串)
10. [指针](#10-指针)
11. [结构体与方法](#11-结构体与方法)
12. [接口](#12-接口)
13. [错误处理](#13-错误处理)
14. [defer、panic、recover](#14-deferpanicrecover)
15. [包与模块](#15-包与模块)
16. [并发：goroutine 与 channel](#16-并发goroutine-与-channel)
17. [泛型](#17-泛型)
18. [常用命令速查](#18-常用命令速查)

---

## 1. 环境与第一个程序

安装：从 https://go.dev/dl/ 下载安装包，安装后执行 `go version` 验证。

初始化项目：

```bash
mkdir hello && cd hello
go mod init hello
```

创建 `main.go`：

```go
package main // 可执行程序必须是 main 包

import "fmt" // 导入标准库 fmt

func main() { // 程序入口
    fmt.Println("Hello, Go!")
}
```

运行：

```bash
go run main.go     # 直接运行
go build           # 编译成可执行文件
```

> 要点：
> - 语句末尾**不需要分号**。
> - 左花括号 `{` **不能换行**。
> - 导入了但未使用的包、声明了但未使用的局部变量，都会**编译报错**。

---

## 2. 变量与常量

### 2.1 变量声明

```go
// 方式一：完整声明
var name string = "Tom"

// 方式二：类型推断
var age = 18

// 方式三：短变量声明（只能在函数内部使用）
city := "Beijing"

// 批量声明
var (
    a int
    b bool
    c string
)

// 多变量同时赋值
x, y := 1, 2
x, y = y, x // 交换
```

### 2.2 零值

未初始化的变量会被赋予"零值"：

| 类型 | 零值 |
|------|------|
| 数值类型 | `0` |
| `bool` | `false` |
| `string` | `""` |
| 指针、切片、map、channel、函数、接口 | `nil` |

### 2.3 匿名变量

```go
_, b := getTwoValues() // _ 用于忽略不需要的值
```

### 2.4 常量与 iota

```go
const Pi = 3.14159

const (
    StatusOK    = 200
    StatusError = 500
)

// iota：常量计数器，从 0 开始，每行 +1
const (
    Sunday = iota // 0
    Monday        // 1
    Tuesday       // 2
)

const (
    _  = iota
    KB = 1 << (10 * iota) // 1024
    MB                    // 1048576
)
```

---

## 3. 基本数据类型

| 分类 | 类型 |
|------|------|
| 布尔 | `bool` |
| 整型 | `int` `int8` `int16` `int32` `int64` |
| 无符号整型 | `uint` `uint8` `uint16` `uint32` `uint64` `uintptr` |
| 浮点 | `float32` `float64` |
| 复数 | `complex64` `complex128` |
| 字符串 | `string` |
| 字符 | `byte`（= `uint8`），`rune`（= `int32`，表示一个 Unicode 字符） |

### 类型转换

Go **没有隐式类型转换**，必须显式转换：

```go
var i int = 10
var f float64 = float64(i)
var u uint = uint(f)

// 字符串与数字转换使用 strconv 包
import "strconv"

s := strconv.Itoa(123)          // int -> string
n, err := strconv.Atoi("456")   // string -> int
fv, _ := strconv.ParseFloat("3.14", 64)
```

---

## 4. 运算符

```go
// 算术：+ - * / %
// 自增自减：i++ i--（是语句，不是表达式，不能写 a = i++，也没有 ++i）
// 比较：== != > < >= <=
// 逻辑：&& || !
// 位运算：& | ^ &^ << >>
// 赋值：= += -= *= /= %= <<= >>= &= |= ^=
```

---

## 5. 流程控制

### 5.1 if

```go
if x > 10 {
    fmt.Println("大")
} else if x > 5 {
    fmt.Println("中")
} else {
    fmt.Println("小")
}

// if 可以带初始化语句，变量作用域仅在 if 块内
if n, err := strconv.Atoi("12"); err == nil {
    fmt.Println(n)
}
```

### 5.2 for（Go 中唯一的循环）

```go
// 经典三段式
for i := 0; i < 5; i++ {
    fmt.Println(i)
}

// 类似 while
n := 0
for n < 5 {
    n++
}

// 无限循环
for {
    break
}

// range 遍历
nums := []int{10, 20, 30}
for index, value := range nums {
    fmt.Println(index, value)
}

// Go 1.22+ 可以直接 range 整数
for i := range 3 {
    fmt.Println(i) // 0 1 2
}
```

`break` 跳出循环，`continue` 跳过本次。可配合标签跳出多层循环：

```go
outer:
for i := 0; i < 3; i++ {
    for j := 0; j < 3; j++ {
        if j == 1 {
            continue outer
        }
        if i == 2 {
            break outer
        }
    }
}
```

### 5.3 switch

```go
switch day {
case "Sat", "Sun":
    fmt.Println("周末")
case "Mon":
    fmt.Println("周一")
    fallthrough // 强制执行下一个 case（少用）
default:
    fmt.Println("工作日")
}

// 默认自带 break，不需要手动写

// 无条件 switch，替代长 if-else
switch {
case score >= 90:
    fmt.Println("A")
case score >= 60:
    fmt.Println("及格")
default:
    fmt.Println("不及格")
}
```

---

## 6. 函数

### 6.1 基本定义

```go
func add(a int, b int) int {
    return a + b
}

// 参数类型相同时可简写
func add2(a, b int) int {
    return a + b
}
```

### 6.2 多返回值

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("除数不能为 0")
    }
    return a / b, nil
}

result, err := divide(10, 2)
```

### 6.3 命名返回值

```go
func calc(a, b int) (sum, diff int) {
    sum = a + b
    diff = a - b
    return // 自动返回 sum, diff
}
```

### 6.4 可变参数

```go
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

sum(1, 2, 3)
s := []int{4, 5, 6}
sum(s...) // 展开切片
```

### 6.5 函数是一等公民 & 闭包

```go
// 函数作为变量
f := func(x int) int { return x * x }
fmt.Println(f(3))

// 函数作为参数
func apply(x int, fn func(int) int) int {
    return fn(x)
}

// 闭包：引用外部变量
func counter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

c := counter()
c() // 1
c() // 2
```

---

## 7. 数组与切片

### 7.1 数组（长度固定，是值类型）

```go
var arr [3]int              // [0 0 0]
arr2 := [3]int{1, 2, 3}
arr3 := [...]int{1, 2, 3, 4} // 编译器推断长度
fmt.Println(len(arr3))       // 4
```

### 7.2 切片（长度可变，最常用）

```go
s := []int{1, 2, 3}
s = append(s, 4, 5)       // 追加

s2 := make([]int, 3, 10)  // 长度 3，容量 10
fmt.Println(len(s2), cap(s2))

// 切片截取 [start:end) 左闭右开
a := []int{0, 1, 2, 3, 4}
fmt.Println(a[1:3]) // [1 2]
fmt.Println(a[:2])  // [0 1]
fmt.Println(a[2:])  // [2 3 4]

// 复制
dst := make([]int, len(a))
copy(dst, a)

// 删除索引为 i 的元素
i := 2
a = append(a[:i], a[i+1:]...)
```

> ⚠️ 切片底层共享数组，截取得到的子切片修改会影响原切片。

### 7.3 二维切片

```go
matrix := [][]int{
    {1, 2, 3},
    {4, 5, 6},
}
fmt.Println(matrix[1][2]) // 6
```

---

## 8. Map

```go
// 创建
m := make(map[string]int)
m["apple"] = 5
m["banana"] = 3

// 字面量
ages := map[string]int{
    "Tom":  18,
    "Jack": 20,
}

// 读取 & 判断是否存在
v, ok := ages["Tom"]
if ok {
    fmt.Println(v)
}

// 删除
delete(ages, "Jack")

// 遍历（顺序是随机的！）
for k, v := range ages {
    fmt.Println(k, v)
}

fmt.Println(len(ages))
```

> ⚠️ 对 `nil` map 写入会 panic，必须先 `make`。

---

## 9. 字符串

```go
s := "Hello, 世界"

len(s)               // 字节长度：13（中文 UTF-8 占 3 字节）
len([]rune(s))       // 字符个数：9

// 遍历字符（按 rune）
for i, ch := range s {
    fmt.Printf("%d: %c\n", i, ch)
}

// 原始字符串（不转义，可多行）
raw := `C:\path\file
第二行`

// 字符串不可修改，需要先转换
b := []byte("hello")
b[0] = 'H'
s2 := string(b)
```

常用 `strings` 包：

```go
import "strings"

strings.Contains("golang", "go")      // true
strings.Split("a,b,c", ",")           // [a b c]
strings.Join([]string{"a", "b"}, "-") // a-b
strings.ToUpper("go")                 // GO
strings.TrimSpace("  go  ")           // go
strings.Replace("aaa", "a", "b", 2)   // bba
strings.HasPrefix("golang", "go")     // true
strings.Index("golang", "lang")       // 2

// 高效拼接
var sb strings.Builder
sb.WriteString("Hello")
sb.WriteString(" Go")
fmt.Println(sb.String())
```

格式化输出 `fmt`：

```go
name, age := "Tom", 18
fmt.Printf("姓名:%s 年龄:%d\n", name, age)
str := fmt.Sprintf("%v %+v %T", age, struct{ A int }{1}, age)
// %v 默认格式  %+v 带字段名  %#v Go 语法表示  %T 类型
// %d 整数  %f 浮点  %.2f 保留两位  %s 字符串  %q 带引号  %t 布尔  %p 指针
```

---

## 10. 指针

```go
x := 10
p := &x          // & 取地址
fmt.Println(*p)  // * 取值：10
*p = 20
fmt.Println(x)   // 20

func change(n *int) {
    *n = 100
}
change(&x)

// new 分配内存并返回指针
ptr := new(int) // *ptr == 0
```

> Go 指针**不能做运算**（如 `p++`），比 C 更安全。

---

## 11. 结构体与方法

### 11.1 定义与使用

```go
type Person struct {
    Name string
    Age  int
}

p1 := Person{Name: "Tom", Age: 18}
p2 := Person{"Jack", 20}
p3 := &Person{Name: "Lucy"} // 结构体指针

fmt.Println(p1.Name)
p3.Age = 22 // 指针也直接用 . 访问，自动解引用

// 匿名结构体
point := struct{ X, Y int }{1, 2}
```

### 11.2 方法

```go
// 值接收者：操作的是副本
func (p Person) SayHi() {
    fmt.Println("Hi, I'm", p.Name)
}

// 指针接收者：可以修改原对象
func (p *Person) Grow() {
    p.Age++
}

p := Person{Name: "Tom", Age: 18}
p.SayHi()
p.Grow()
fmt.Println(p.Age) // 19
```

> 经验：需要修改接收者、或结构体较大时，用**指针接收者**。

### 11.3 构造函数（约定俗成）

```go
func NewPerson(name string, age int) *Person {
    return &Person{Name: name, Age: age}
}
```

### 11.4 嵌入（组合代替继承）

```go
type Animal struct {
    Name string
}

func (a Animal) Eat() {
    fmt.Println(a.Name, "is eating")
}

type Dog struct {
    Animal // 嵌入
    Breed string
}

d := Dog{Animal: Animal{Name: "旺财"}, Breed: "柴犬"}
d.Eat()              // 直接调用嵌入类型的方法
fmt.Println(d.Name)  // 直接访问嵌入字段
```

### 11.5 结构体标签（Tag）

```go
type User struct {
    ID   int    `json:"id"`
    Name string `json:"name,omitempty"`
}
```

### 11.6 可见性

**首字母大写** = 公开（包外可访问）；**首字母小写** = 私有（仅包内可见）。适用于变量、函数、类型、字段、方法。

---

## 12. 接口

### 12.1 定义与隐式实现

```go
type Shape interface {
    Area() float64
}

type Rect struct{ W, H float64 }
type Circle struct{ R float64 }

func (r Rect) Area() float64   { return r.W * r.H }
func (c Circle) Area() float64 { return 3.14 * c.R * c.R }

// 无需 implements 关键字，实现了全部方法即自动实现接口
func printArea(s Shape) {
    fmt.Println(s.Area())
}

printArea(Rect{2, 3})
printArea(Circle{1})
```

### 12.2 空接口 any

```go
// any 等价于 interface{}，可存储任意类型
var v any = 42
v = "hello"
```

### 12.3 类型断言与类型 switch

```go
var i any = "hello"

s, ok := i.(string) // 安全断言
if ok {
    fmt.Println(s)
}

switch val := i.(type) {
case int:
    fmt.Println("int", val)
case string:
    fmt.Println("string", val)
default:
    fmt.Println("unknown")
}
```

### 12.4 常用内置接口

```go
// fmt.Stringer：自定义打印格式
func (p Person) String() string {
    return fmt.Sprintf("%s(%d)", p.Name, p.Age)
}

// error 接口
type error interface {
    Error() string
}
```

---

## 13. 错误处理

Go 不用 try/catch，而是把错误当作**返回值**：

```go
import (
    "errors"
    "fmt"
)

f, err := os.Open("file.txt")
if err != nil {
    fmt.Println("打开失败:", err)
    return
}
defer f.Close()
```

### 自定义错误

```go
var ErrNotFound = errors.New("not found")

type MyError struct {
    Code int
    Msg  string
}

func (e *MyError) Error() string {
    return fmt.Sprintf("code=%d msg=%s", e.Code, e.Msg)
}
```

### 错误包装与判断

```go
err := fmt.Errorf("查询用户失败: %w", ErrNotFound) // %w 包装

errors.Is(err, ErrNotFound) // true，判断错误链中是否包含某个错误

var me *MyError
if errors.As(err, &me) {    // 提取特定类型的错误
    fmt.Println(me.Code)
}
```

---

## 14. defer、panic、recover

```go
// defer：函数返回前执行，多个 defer 按"后进先出"顺序执行
func demo() {
    defer fmt.Println("1")
    defer fmt.Println("2")
    fmt.Println("main")
}
// 输出：main 2 1

// panic：程序崩溃；recover：在 defer 中捕获 panic
func safeDivide(a, b int) (result int) {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("捕获到错误:", r)
            result = 0
        }
    }()
    return a / b
}

safeDivide(1, 0) // 不会崩溃
```

> `defer` 常用于关闭文件、释放锁、关闭连接等资源清理。
> `panic` 只用于真正不可恢复的错误，常规错误请返回 `error`。

---

## 15. 包与模块

目录结构示例：

```
hello/
├── go.mod
├── main.go
└── utils/
    └── math.go
```

`utils/math.go`：

```go
package utils

func Add(a, b int) int { // 大写开头才能被外部调用
    return a + b
}
```

`main.go`：

```go
package main

import (
    "fmt"
    "hello/utils" // 模块名/目录
)

func main() {
    fmt.Println(utils.Add(1, 2))
}
```

其他要点：

```go
import (
    f "fmt"          // 别名
    _ "image/png"    // 只执行包的 init()，不使用
)

// init 函数：包被导入时自动执行，在 main 之前
func init() {
    fmt.Println("初始化")
}
```

第三方依赖：

```bash
go get github.com/gin-gonic/gin
go mod tidy   # 整理依赖
```

---

## 16. 并发：goroutine 与 channel

### 16.1 goroutine

```go
func say(s string) {
    fmt.Println(s)
}

go say("hello") // go 关键字启动一个轻量级协程
```

### 16.2 WaitGroup 等待协程结束

```go
import "sync"

var wg sync.WaitGroup
for i := 0; i < 3; i++ {
    wg.Add(1)
    go func(n int) {
        defer wg.Done()
        fmt.Println(n)
    }(i)
}
wg.Wait()
```

### 16.3 channel

```go
ch := make(chan int)      // 无缓冲：发送和接收必须同时就绪
bch := make(chan int, 3)  // 有缓冲

go func() {
    ch <- 42 // 发送
}()
v := <-ch    // 接收

// 关闭并遍历
go func() {
    for i := 0; i < 3; i++ {
        bch <- i
    }
    close(bch)
}()
for v := range bch {
    fmt.Println(v)
}

// 单向 channel
func producer(out chan<- int) {}
func consumer(in <-chan int) {}
```

### 16.4 select 多路复用

```go
select {
case v := <-ch1:
    fmt.Println("ch1:", v)
case v := <-ch2:
    fmt.Println("ch2:", v)
case <-time.After(time.Second):
    fmt.Println("超时")
default:
    fmt.Println("都没就绪")
}
```

### 16.5 互斥锁

```go
var (
    mu    sync.Mutex
    count int
)

func inc() {
    mu.Lock()
    defer mu.Unlock()
    count++
}
```

> Go 并发哲学：**不要通过共享内存来通信，而要通过通信来共享内存。**

---

## 17. 泛型

Go 1.18+ 支持泛型：

```go
// 泛型函数
func Max[T int | float64 | string](a, b T) T {
    if a > b {
        return a
    }
    return b
}

Max(1, 2)
Max("a", "b")

// 使用约束
import "cmp"

func Min[T cmp.Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}

// 泛型类型
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(v T) {
    s.items = append(s.items, v)
}

func (s *Stack[T]) Pop() (T, bool) {
    var zero T
    if len(s.items) == 0 {
        return zero, false
    }
    v := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return v, true
}

st := &Stack[int]{}
st.Push(1)
```

---

## 18. 常用命令速查

| 命令 | 作用 |
|------|------|
| `go run main.go` | 编译并运行 |
| `go build` | 编译生成可执行文件 |
| `go mod init <名称>` | 初始化模块 |
| `go mod tidy` | 整理依赖 |
| `go get <包>` | 下载依赖 |
| `go fmt ./...` | 格式化代码 |
| `go vet ./...` | 静态检查 |
| `go test ./...` | 运行测试 |
| `go doc fmt.Println` | 查看文档 |
| `go env` | 查看环境变量 |

国内加速（设置代理）：

```bash
go env -w GOPROXY=https://goproxy.cn,direct
```

---

## 附：单元测试示例

`math.go`：

```go
package mathx

func Add(a, b int) int { return a + b }
```

`math_test.go`（文件名必须以 `_test.go` 结尾）：

```go
package mathx

import "testing"

func TestAdd(t *testing.T) {
    if got := Add(1, 2); got != 3 {
        t.Errorf("Add(1,2) = %d, want 3", got)
    }
}
```

运行：`go test -v`

---

## 学习路线建议

1. 先把本文档 1~10 节的示例全部手敲一遍
2. 重点理解：**切片、map、结构体、接口、错误处理**
3. 再学习并发（goroutine / channel）
4. 官方交互式教程：https://go.dev/tour/ （有中文版）
5. 练手小项目：命令行计算器 → TODO 列表 → 简单 HTTP 服务（`net/http`）

祝学习愉快！🚀
