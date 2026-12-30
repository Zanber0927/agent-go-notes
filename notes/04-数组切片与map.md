# 第 04 课：Go 三兄弟 —— 数组、切片与 Map

> 课堂日期：2026-12-23/24 ｜ 讲师：实训课讲师
> 来源：AI 录音笔笔记《Go 三兄弟：数组、切片与 Map》，已核对纠错。

## 本课要点

- 数组 `[N]T` 长度固定、是值类型；切片 `[]T` 是「指向底层数组的窗口」，由 **指针 + len + cap** 三个字段描述。
- 切片截取 `s[a:b]` 左闭右开；三索引切片 `s[a:b:c]` 用来限制新切片的 cap。
- `append` 超出 cap 才会分配新数组；扩容规则 Go 1.18 后更平滑。
- map 必须 `make` 之后才能写；读 nil map 返回零值不报错；用 `v, ok := m[k]` 区分「不存在」和「存了零值」。
- map 底层 Go 1.24 起换成 **Swiss Table**（哈希表），O(1) 平均查找。
- 面试爱考切片共享底层数组、append 后是否互相影响。

## 一、数组

```go
var a [3]int          // [0 0 0]
b := [3]int{1, 2, 3}  // [1 2 3]
c := [...]int{1, 2}   // 长度由编译器数，c 的类型是 [2]int
```

- 长度是类型的一部分：`[3]int` 和 `[2]int` 是不同类型，不能互相赋值。
- 值类型：数组赋值是**整体拷贝**，传进函数也是拷贝。
- 随机访问 O(1)：`a[i]` 的地址 = 起始地址 + i × 元素大小。
- 越界会 panic（编译期能确定的常量越界直接编译报错）。

> 关于「玛雅没有零」：原笔记说错了，玛雅数字**有零**（贝壳形符号），见 E15。

### 复杂度小抄（纠正常见误记）

| 结构 | 查找 | 插入 / 删除 |
|---|---|---|
| 数组 | O(1) 按下标 | O(n) |
| 二叉搜索树 | 平均 O(log n)，最坏 O(n) | 平均 O(log n) |
| 红黑树 | O(log n) | O(log n) |
| 哈希表 | 平均 O(1)，最坏 O(n) | 平均 O(1) |
| 堆 | 取最值 O(1)，插删 O(log n) | O(log n) |

原笔记「红黑树、二叉搜索树多在 O(log n)～O(n log n)」不准确（E16）：**没有 O(n log n)** 这一档，那是排序算法的复杂度。

### 课堂插曲：GTA5 加载慢

玩家 **t0st** 发现 GTA Online 启动时有个解析 10MB JSON 的 O(n²) 逻辑，把加载拖到 6 分钟；他给出修复思路后，Rockstar 官方采纳并奖励 **1 万美元**。不是「实习生背锅」（E17）。

## 二、切片（slice）

切片本身是一个结构体（slice header）：

```
type slice struct {
    array unsafe.Pointer // 指向底层数组
    len   int            // 长度：能访问的元素个数
    cap   int            // 容量：底层数组从起点开始还剩多少
}
```

```go
s := []int{1, 2, 3, 4, 5}  // len=5 cap=5
s2 := s[1:3]               // [2 3]，len=2 cap=4
s3 := s[1:3:3]             // [2 3]，len=2 cap=2（三索引切片，限制 cap）
```

- `s[a:b]`：包含下标 a，不包含 b；`a` 省略默认 0，`b` 省略默认 len。
- 截取出来的切片**和原切片共享底层数组**，改一个另一个也变。
- 三索引 `s[a:b:c]`：把新切片的 cap 限制为 `c-a`，防止 `append` 时覆盖原数组后面的元素——这是库函数返回子切片时的常用防御写法。

### append 与扩容

```go
s := make([]int, 0, 5) // len=0 cap=5，最常用写法
s = append(s, 1)
```

扩容三步：

1. 判断 `len + 追加个数 > cap`，不够就扩容；
2. 按规则算新容量 `newcap`；
3. 分配新数组、拷贝旧数据、返回新切片。

Go 1.18 之后的 `newcap` 规则（runtime/slice.go 的 `nextslicecap`）：

- 旧 cap **小于 256**：基本翻倍（`newcap = 2 * oldcap`）；
- 旧 cap **大于等于 256**：按 `newcap += (newcap + 3*256) / 4` 循环增长（约 1.25 倍起，逐渐过渡到 1.25 倍）；
- 最后按元素大小向上取整到 Go 的内存规格（size class）。

> 面试答法：不用背精确公式，答出「小切片翻倍、大切片约 1.25 倍、翻倍会一次性拷贝」即可。

### 切片面试三问

1. **两个切片共享底层数组吗？** —— `s[1:3]` 这种截取共享；`append` 没超 cap 也共享；超了 cap 就各自独立。
2. **函数里改切片元素，外面会变吗？** —— 会（共享底层数组）；但函数里 `append` 导致扩容，外面的切片看不到新元素。
3. **`var s []int` 和 `s := []int{}` 一样吗？** —— 都是 len=0 cap=0，但前者是 nil，后者是非 nil 空切片；`json.Marshal` 分别得到 `null` 和 `[]`。

## 三、map

```go
var m map[string]int          // nil map：能读不能写
m = make(map[string]int)      // 可写
m["a"] = 1
delete(m, "a")

v := m["b"]        // 不存在时返回零值 0
v, ok := m["b"]    // ok=false 表示不存在
```

- 声明后必须 `make` 或字面量初始化才能写，否则 panic：`assignment to entry in nil map`。
- 零值 ≠ 不存在：用 `v, ok :=` 区分。
- 遍历 `for k, v := range m` 的顺序是**随机的**（Go 故意打乱，防止依赖顺序）。
- map 不可比较（只能和 nil 比）；slice 也不可比较。
- 格式化：`%v` 打印值，`%+v` 会带上字段名（对 struct 更有用）。
- map 不是并发安全的：并发读写会直接 `fatal error: concurrent map read and map write`（第 7 课细讲）。

### map 的底层实现（课上提到的「7 个 → 8 个」）

- Go 1.23 及以前是 **哈希表 + 桶（bucket）** 的开放链接法：每个桶 8 个槽位，溢出桶挂链表。
- Go 1.24 起换成 **Swiss Table**：开放寻址 + 分组元数据（control word），查找和内存利用率更好。
- 设计来自 Google 2017 年关于 Swiss Table 的论文、2018 年 Abseil 的开源实现，**不是字节跳动做的**（E18）。

## 四、课堂上的软技能

- **答题三技巧**：① 审题（先确认边界和输入规模）；② 表达（先说思路再说代码）；③ 预判（主动说出复杂度、边界情况）。
- **电梯 30 秒案例**：用 30 秒讲清一个方案——问题是什么、方案是什么、收益是什么。
- **刷题量参考**（讲师口径）：大厂 1200 题左右、普通公司 600、小公司 200～400，重在覆盖类型不是数量。
- **费曼学习法**：能用大白话给外行讲明白，才算真懂。

## 五、课后作业

1. 手写**冒泡排序**（下一节课引出选择、快排、堆排）。
2. 用 `append` 观察切片 `len/cap` 的变化，打印扩容前后是否共享底层数组。

## 本课勘误

| 编号 | 原笔记说法 | 纠正 |
|---|---|---|
| E15 | 玛雅没有零 | 玛雅有零（贝壳形符号） |
| E16 | 红黑树 / BST 是 O(log n)～O(n log n) | BST 平均 O(log n) 最坏 O(n)；红黑树 O(log n) |
| E17 | GTA5 官方修复、实习生背锅 | 玩家 t0st 找到问题并给出修复，Rockstar 采纳并奖励 1 万美元 |
| E18 | 字节跳动给 Go map 加了新实现 | Go 1.24 Swiss Table，来自 Google Abseil |

## 参考

- [Go Blog: Swiss Tables and the new map](https://go.dev/blog/swisstable)
- [Go 1.24 Release Notes](https://tip.golang.org/doc/go1.24)
- [runtime/slice.go](https://go.dev/src/runtime/slice.go)
- [Go Spec: Slice types](https://go.dev/ref/spec#Slice_types)
- [Go Spec: Map types](https://go.dev/ref/spec#Map_types)
- [GameSpot: GTA Online 加载修复](https://www.gamespot.com/articles/gta-online-update-coming-to-fix-load-times-modder-collects-10000-bounty/1100-6488833/)
- [Wikipedia: Maya numerals](https://en.wikipedia.org/wiki/Maya_numerals)