# 第 01 课：Go 第一课 —— 跑通 Hello World

> 课堂日期：2026-12-23 ｜ 讲师：实训课讲师
> 来源：微信输入法 AI 录音笔笔记《Go 第一课》＋课堂转写，已核对纠错（见文末「本课勘误」）。

## 本课要点

- 装 Go 只要六步，Windows 下直接下 `.msi` 一路 Next，装完 `go version` 能出版本号就算成功。
- 第一个程序永远是 `package main` + `func main()` + `fmt.Print`。
- Go 的开发体验：**装完就能跑**，不需要像 Java 那样先配 JDK/JRE 再配环境变量（但部署优势另说，见勘误）。
- 课上演示了「AI 并发推进」：同时开七八个窗口、四五个项目在推进（原逐字稿口径），人做编排和验收。

## 一、装环境（六步）

| 步骤 | 做什么 | 备注 |
|---|---|---|
| 1 | 打开 [go.dev/dl](https://go.dev/dl/) | 国内访问慢可用镜像 `golang.google.cn/dl` |
| 2 | 选 Windows → `goX.Y.Z.windows-amd64.msi` | 版本号取当前稳定版；msi 约 60MB（见勘误 E11） |
| 3 | 双击安装，默认路径 `C:\Program Files\Go` | 也可以改到 D 盘 |
| 4 | 新开终端执行 `go version` | 输出版本号即成功（msi 会自动配 PATH） |
| 5 | `go env` 看一下 `GOPATH`、`GOMODCACHE`、`GOPROXY` | 国内建议 `go env -w GOPROXY=https://goproxy.cn,direct` |
| 6 | 装编辑器：VS Code + Go 插件，或 GoLand | 保存时自动 `gofmt` |

> 验证安装只认一条：`go version` 有输出。环境变量没生效时，先关掉旧终端重开一个。

## 二、第一个程序

```go
package main

import "fmt"

func main() {
    fmt.Print("hello world\n")
}
```

逐行拆：

- `package main`：声明这是主包。Go 规定**可执行程序必须有且只有一个 `main` 包**。
- `import "fmt"`：导入标准库里的格式化 I/O 包。
- `func main()`：程序入口，无参数、无返回值。
- `fmt.Print`：输出到标准输出，不自动换行（换行用 `fmt.Println`）。

运行：

```bash
go run main.go        # 编译并运行，不留下产物
go build -o hello .   # 编译出可执行文件
./hello               # 运行产物
```

## 三、课堂演示：AI 并发写项目

老师现场同时开七八个窗口、四五个项目在推进，让不同 AI 会话各自干活，人只做三件事：

1. 把需求讲清楚（上下文、目标、约束）；
2. 验收结果（跑测试、看代码）；
3. 把卡住的地方准确描述出来再丢回去。

这套做法后面第 03、09 课还会反复出现，核心是：**AI 会写不等于你会写，你得会判断对错**。

## 四、Go 和 Java 的部署差异（易错点）

- 开发阶段：两者都要装工具链，谁也不是「不用装环境」。
- 部署阶段：Go 默认编译成**静态链接的单个二进制**，拷到服务器就能跑；Java 要目标机有 JRE，或打成 fat jar。

## 五、课后作业

1. 自行安装 Go 环境，`go version` 截图。
2. 跑通 `hello world`，改一改 `fmt.Print` 与 `fmt.Println` 的差别。

## 本课勘误

| 编号 | 原笔记说法 | 纠正 |
|---|---|---|
| E11 | 安装包约 20MB | go1.22.0 Windows amd64：`.msi` 60MB、`.zip` 73MB，以 [go.dev/dl](https://go.dev/dl/) 为准 |
| E12 | Java 没装环境跑不起来，Go 不用 | 开发 Go 同样要装工具链；Go 的优势在**部署**时不需要额外运行时 |

## 参考

- [Go 下载页](https://go.dev/dl/)
- [Go FAQ](https://go.dev/doc/faq)
- [How Go Was Made（Rob Pike, 2015）](https://go.dev/talks/2015/how-go-was-made.slide)