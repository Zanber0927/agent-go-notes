# 勘误总表（ERRATA）

> 对 9 份 AI 录音笔课堂笔记逐条核对后的纠错记录。编号 `E01`–`E48`，按性质分四类：
>
> - **A 转写 / 口误**：录音转写听错、同音错字，还原即可。
> - **B 事实错误**：说法与事实不符，给出正确说法和出处。
> - **C 表述不严谨**：方向对但过度简化，补上边界条件。
> - **D 无法核实 / 个人经验**：无公开来源，保留但明确标注，不当结论用。
>
> 核对时间：2026-12-25。

## A. 转写 / 口误（10 条）

| 编号 | 出处 | 原笔记说法 | 结论与纠正 | 依据 |
|---|---|---|---|---|
| E01 | 第 3 课 | 反斜杠 `\` 是取商 | 错了。Go 的整除（取商）是正斜杠 `/`，取余是 `%`；`\` 在 Go 里只出现在字符串转义（`\n`）和行继续里，不是运算符 | [Go Spec: Arithmetic operators](https://go.dev/ref/spec#Arithmetic_operators) |
| E02 | 第 2 课 | 存储三大件之外还有「Conda 等基础工具组件」 | 同音转写。讲的是服务发现 / 配置中心 **etcd、Consul**；Conda 是 Python 的包与环境管理器，和这里无关 | [etcd 官网](https://etcd.io/)、[Consul 官网](https://developer.hashicorp.com/consul) |
| E03 | 第 2 课 | 「三元格」 | 应为冯唐的**九字真言**：「不着急，不害怕，不要脸」，出自冯唐《三十六大》 | [豆瓣《三十六大》摘录](https://book.douban.com/subject/20278799/blockquotes?sort=page_num&start=20)、[澎湃新闻](https://m.thepaper.cn/newsDetail_forward_8993580) |
| E04 | 第 7 课 | RAG = 搜索增强生成 | 应为**检索增强生成**（Retrieval-Augmented Generation） | [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents?lang=en-us)（文中即用 retrieval / RAG 的说法） |
| E05 | 第 7 课 | 余弦公式是「向量积 ÷ 模的积」 | 应为**点积（内积）÷ 两向量模的积**：cosθ = (a·b) / (|a|·|b|)。向量积（叉积）得到的是向量，不能拿来做 cos | [Wikipedia: Dot product](https://en.wikipedia.org/wiki/Dot_product)、[Cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity) |
| E06 | 7 课 | 「翻转二分查找」 | 标准叫法是**旋转数组（有序数组旋转）的二分查找**，LeetCode 33 / 81 | [LeetCode 33](https://leetcode.cn/problems/search-in-rotated-sorted-array/)、[LeetCode 81](https://leetcode.cn/problems/search-in-rotated-sorted-array-ii/) |
| E07 | 第 9 课 | 「边框模型」 | 应为**旁路缓存 Cache-Aside**（读：先缓存、未命中回源并回填；写：先更新库、再删缓存） | [Microsoft Learn: Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) |
| E08 | 第 9 课 | 「计算机信息系统损害罪」 | 刑法没有这个罪名。对应的是：第 285 条（非法侵入计算机信息系统罪；非法获取计算机信息系统数据、非法控制计算机信息系统罪；提供侵入、非法控制计算机信息系统程序、工具罪）与第 286 条（破坏计算机信息系统罪） | [四川长安网·刑法第285/286条解读](http://www.sichuanpeace.gov.cn/gcsy/20261130/3000473.html)、[最高法·危害计算机信息系统安全刑案解释](https://www.court.gov.cn/fabu/xiangqing/3085.html) |
| E09 | 第 9 课 | 「路书 Agent / personal Agent / loop Agent」 | 非标准术语，疑为 ReAct 等词的误转，不作为概念学习 | [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents?lang=en-us) |
| E10 | 第 5 课 | 「多态通过重写和覆盖实现」 | Go 没有继承与重写（override）。多态靠**接口**：类型隐式实现接口方法即可，即「鸭子模型」 | [Go FAQ](https://go.dev/doc/faq)、[Go Spec: Interface types](https://go.dev/ref/spec#Interface_types) |

## B. 事实错误（23 条）

| 编号 | 出处 | 原笔记说法 | 结论与纠正 | 依据 |
|---|---|---|---|---|
| E11 | 第 1 课 | Go 安装包约 20MB | 偏小。go1.22.0 Windows amd64 的 `.msi` 为 60MB、`.zip` 为 73MB（版本、平台不同略有差异） | [go.dev/dl 下载页](https://go.dev/dl/) |
| E12 | 第 1 课 | 「Java 没装环境跑不起来，Go 不用」 | 不准确。**开发** Go 同样要装工具链；Go 的优势是默认编译出静态二进制，**部署**时目标机不必再装运行时 | [Go 官方 FAQ: 为什么编译这么快 / 部署](https://go.dev/doc/faq) |
| E13 | 第 3 课 | int32 时间戳约 2049 年耗尽 | 应为 **2038-01-19 03:14:07 UTC**（32 位有符号秒级时间戳溢出，Y2038） | [Year 2038](https://epoch2038.com/year-2038/)、[RFC 6019](https://datatracker.ietf.org/doc/rfc6019/) |
| E14 | 第 3 课 | 「Go 由 C 语言创始人 Ken Thompson 在 Google 创建，目标取代 C」 | 创始人三位：**Robert Griesemer、Rob Pike、Ken Thompson**；C 之父是 **Dennis Ritchie**；Go 的设计目标是让编写大规模并发程序更高效，不是取代 C | [How Go Was Made](https://go.dev/talks/2015/how-go-was-made.slide)、[Go FAQ](https://go.dev/doc/faq) |
| E15 | 第 4 课 | 「玛雅直到灭亡都没有零的概念」 | 玛雅数字**有零**（贝壳形符号，已有零的占位概念），是中美洲文明的突出成就 | [Wikipedia: Maya numerals](https://en.wikipedia.org/wiki/Maya_numerals) |
| E16 | 第 4 课 | 「红黑树、二叉搜索树多在 O(log n)～O(n log n)」 | 二叉搜索树：平均 O(log n)、最坏 O(n)；红黑树：**O(log n)**。没有 O(n log n) 一说 | [Wikipedia: Red–black tree](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree)、[Wikipedia: Binary search tree](https://en.wikipedia.org/wiki/Binary_search_tree) |
| E17 | 第 4 课 | GTA5 加载事故「官方紧急修复 + 实习生背锅」 | 真实情况：玩家 **t0st** 定位到瓶颈并给出修复思路，**Rockstar 官方采纳并奖励其 1 万美元** | [GameSpot](https://www.gamespot.com/articles/gta-online-update-coming-to-fix-load-times-modder-collects-10000-bounty/1100-6488833/)、[GamingBolt](https://gamingbolt.com/rockstar-to-use-fan-made-fix-for-gta-online-pc-loading-times-pays-10000-to-modder-as-thanks/amp) |
| E18 | 第 4 课 | 「map 原本 7 个实现，字节跳动加了新实现后变成 8 个」 | Go 1.24 的 map 换了 **Swiss Table**，设计来自 Google 2017 年论文、2018 年 Abseil 开源实现，**与字节跳动无关** | [Go Blog: Swiss Tables](https://go.dev/blog/swisstable)、[Go 1.24 发行说明](https://tip.golang.org/doc/go1.24) |
| E19 | 第 5 课 | 「字符串按 ASCII 编码比较」 | 应为**按字节（UTF-8 字节序）逐字节比较**（字面上是 lexically byte-wise）；ASCII 只是 UTF-8 的子集 | [Go Spec: Comparison operators](https://go.dev/ref/spec#Comparison_operators)、[go.dev issue 10229](https://go.dev/issue/10229) |
| E20 | 第 5 课 | 「Go 圣经 13 条，2016/2017 年 Go 创始人推广留下的」 | 实际是 **Go Proverbs 共 19 条**，出自 **Rob Pike 2015 年 Gopherfest SV 演讲** | [go-proverbs.github.io](https://go-proverbs.github.io/)、[Go: Under The Hood](https://golang.design/under-the-hood/en/part1overview/ch01intro/go/) |
| E21 | 第 7 课 | 「2017–18 微服务抛弃 Spring MVC，全面走 Spring Boot」 | 不存在「抛弃」。**Spring Boot 1.0 于 2014-04 GA**，它本身就是内嵌 Spring MVC + Tomcat 的自动配置外壳 | [Spring 官方博客](https://spring.io/blog/2014/04/01/spring-boot-1-0-ga-released/)、[Maven 中央仓库](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-web/1.0.0.RELEASE) |
| E22 | 第 7 课 | 「channel 用链表实现」 | 不准确。缓冲通道的缓冲是**环形数组** `hchan.buf`（`sendx`/`recvx` 游标）；用链表 `sudog` 的是等待队列 `recvq`/`sendq` | [golang.design: chan 实现](https://golang.design/under-the-hood/en/part3concurrency/ch10chan/impl/)、[runtime/chan.go](https://go.dev/src/runtime/chan.go) |
| E23 | 第 7 课 | 「M 是机器核心，4 核 = 4 个 M」 | 不准确。**M = OS 线程**，**P = 调度上下文**，P 的数量默认是 `GOMAXPROCS`（默认等于 CPU 核数）；同一时刻真正并行执行的是 P 的个数 | [Go 调度器设计文档](https://go.dev/design/42252-runtime-scheduler)、[Go: Under The Hood](https://golang.design/under-the-hood/en/part1overview/ch01intro/go/) |
| E24 | 第 7 课（原始转写） | 「并发前提是多核，单核只能并行」 | 反了。**并发是结构，并行是执行**：单核可以并发但不能并行；并发让并行成为可能 | [Go Concurrency Patterns](https://go.dev/talks/2012/concurrency.slide)、[Concurrency is not Parallelism](https://go.dev/talks/2012/waza.slide) |
| E25 | 第 8 课 | 「进程通信都靠内存，准确说是共享内存」 | 片面。IPC 有管道、消息队列、共享内存、信号量、信号、Socket 等；共享内存只是其中一种 | [JavaGuide: 进程间通信](https://javaguide.cn/cs-basics/operating-system/ipc.html)、[Linux 编程接口第 43 章](https://fenix.tecnico.ulisboa.pt/downloadFile/1970943312378937/06-the-linux-programming-interface-43.pdf) |
| E26 | 第 8 课 | 「只要起了通道就一定要用协程读」 | 只在**无缓冲**通道、无人接收时会阻塞；**有缓冲**通道单 goroutine 可先发后收（缓冲满了才阻塞） | [Go Spec: Channel types](https://go.dev/ref/spec#Channel_types)、[Go Blog: Channels in Go](https://go.dev/blog/io2010-pike) |
| E27 | 第 7 课 | 「做大顶堆来求直播热度 Top-N」 | 错了。求**最大 Top-N 要用大小为 N 的小顶堆**（堆顶是候选里最小的，新元素大于堆顶才替换）；大顶堆求 Top-N 是 O(n log n)。工业界排行榜更常用 Redis ZSET（跳表 + 哈希） | [LeetCode 215 题解（最小堆）](https://leetcode.cn/problems/kth-largest-element-in-an-array/solutions/19607/partitionfen-er-zhi-zhi-you-xian-dui-lie-java-dai)、[Redis 官方文档 Sorted Set](https://redis.com/docs/latest/develop/data-types/sorted-sets/) |
| E28 | 第 7 课 | 博客园被罚「300 万还是 500 万」 | 罚没合计约 100 万元（两项各 50 万元），另查实违法收入 500 余万元 | [财新](https://china.caixin.com/2026-12-20/102517343.html?originReferrer=doubao)、[TechWeb](http://www.techweb.com.cn/it/2026-12-19/2981455.shtml) |
| E29 | 第 9 课 | 「FDE 今年 7 月才兴起」 | FDE（Forward Deployed Engineer，前线部署工程师）由 **Palantir** 首创并长期实行，2025–2026 年才被 AI 公司大规模借鉴 | [IDC 定义](https://www.idc.com/resource-center/definitions/what-is-forward-deployed-engineering/)、[Palantir 社区](https://community.palantir.com/t/who-are-palantir-fdes/6847) |
| E30 | 第 9 课 | 「Agent 从 2013 年诞生」 | 智能体概念可追溯到 1990 年代分布式 AI（Wooldridge & Jennings 等）；**LLM Agent** 自 2023 年起才成为产业热点。2013 年这个节点不成立 | [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents?lang=en-us) |
| E31 | 第 9 课 | 「计网网络层翻篇，面试不考」 | 恰恰相反，网络层是面试重点：IP/子网/路由、TCP/IP 模型、NAT、ICMP、ping 原理等 | [JavaGuide 计算机网络](https://javaguide.cn/cs-basics/network/other-network-questions.html) |
| E32 | 第 6 课 | 备案「最长 11 个工作日，河南 3～4 天」 | 法规上限是**二十个工作日**，各省通信管理局实际时长不同（腾讯云列有各省预估，河南不在短名单里），以管局和接入商页面为准 | [工信部《非经营性互联网信息服务备案管理办法》第 12 条](https://www.miit.gov.cn/gyhxxhb/jgsj/cyzcyfgs/bmgz/xxtxl/art/2024/art_84a0cfa0ebd049bbbe751dca9a008e56.html)、[腾讯云备案审核时长](https://cloud.tencent.cn/document/faq/243/19650) |
| E33 | 第 9 课 | 「3 分钱水晶头 + 5 毛网线卖 5 块 = 10 倍利润」 | 数字不闭合：0.53 元成本卖 5 元约合 9.4 倍，且没算人工、损耗、返修。当段子听，别当成本模型 | 算术核验 |

## C. 表述不严谨 / 需要补边界（15 条）

| 编号 | 出处 | 原笔记说法 | 补全说明 | 依据 |
|---|---|---|---|---|
| E34 | 第 4 课 | 「map 零值 ≠ 空值」 | 要分操作：**读** nil map 返回零值、不 panic；**写** nil map 才 panic；`make(map[K]V)` 是空但可写的 map | [Effective Go: Maps](https://go.dev/doc/effective_go#maps) |
| E35 | 第 5 课 | 「空结构体 `struct{}` 不占内存」 | `unsafe.Sizeof(struct{}{}) == 0` 成立；但作为 struct 的字段时可能因地址唯一性/对齐产生填充；作为 `map[K]struct{}` 的值、channel 元素时才真正零开销 | [Go Spec: Size and alignment guarantees](https://go.dev/ref/spec#Size_and_alignment_guarantees) |
| E36 | 第 5 课 | 不能比较的类型「含 map、unsafe.Pointer」 | 不能比较的还有 **slice、func**；struct / array 只有在所有字段/元素都可比较时才可比较；interface 比较时任一动态类型不可比会 panic | [Go Spec: Comparison operators](https://go.dev/ref/spec#Comparison_operators) |
| E37 | 第 7 课 | 「`select order by limit` 第一天都撑不过去」 | 太绝对。有索引 + 合理 LIMIT 的排序分页是常规做法；真正撑不住的是**深分页**（大 OFFSET）和大表无索引排序，后者才要游标/延迟关联/ES | [MySQL 官方：ORDER BY 优化](https://dev.mysql.com/doc/refman/8.0/en/order-by-optimization.html) |
| E38 | 第 7 课 | 「Go 三条法则」 | 不是三条，是 **19 条 Go Proverbs**；课上常引的三句是其中第 1、2、3 条 | [go-proverbs.github.io](https://go-proverbs.github.io/) |
| E39 | 第 7 课 | 「B+ 树与 B 树区别有三个」（没展开） | 补全：① B 树非叶子节点也存数据/指针，B+ 树非叶子只存索引键；② B+ 树所有数据都在叶子且叶子间有链表；③ B+ 树查询路径长度固定、范围查询只扫叶子 | [Wikipedia: B+ tree](https://en.wikipedia.org/wiki/B%2B_tree) |
| E40 | 第 8 课 | 「select 面试只考两种」 | 补全 select 高频考点：无 default 且无就绪分支则阻塞；有 default 走非阻塞；多个就绪**随机**选一个；nil channel 永远阻塞；空 `select{}` 永久阻塞；`for-select` + `done` 做退出 | [Go Spec: Select statements](https://go.dev/ref/spec#Select_statements) |
| E41 | 第 9 课 | 「Agent 四大块：提示词 / 上下文 / 记忆 / 浏览调度工程」 | 非通行划分。Anthropic 的区分是 **workflow（代码路径固定）与 agent（LLM 动态决定流程和工具使用）**；行业常见要素为 Planning、Tools、Memory、Action | [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents?lang=en-us) |
| E42 | 第 3 课 | 「公司规范强制用 Sprintf」 | 无法泛化。规范限制的通常是「日志/错误信息用统一格式、禁止随手 `+` 拼大字符串或格式化串」，不是禁用 `+` | 无公开来源，按个人经验处理 |
| E43 | 第 3 课 | 「int 默认跟系统位数走：64 位系统上 int = int64」 | 只对 64 位平台成立；Go 只保证 32 位与 64 位，int 在 32 位平台上是 32 位。跨平台序列化/协议字段一律用 `int32`/`int64` | [Go Spec: Numeric types](https://go.dev/ref/spec#Numeric_types) |
| E44 | 第 4 课 | 「切片扩容三步 + Go 1.18 优化」 | 补全：Go 1.18 起扩容更平滑——容量小于 256 时基本翻倍；大于等于 256 时按 `newcap += (newcap + 3*256) / 4`（约 1.25 倍起）增长，再按元素大小向上取整到内存规格 | [runtime/slice.go](https://go.dev/src/runtime/slice.go) |
| E45 | 第 7 课 | 「协程与线程的区别只有用户态 / 内核态」 | 补全：还有调度方（运行时 M:N vs 内核 1:1）、栈大小（goroutine 初始 2KB 可增长 vs 线程通常固定 MB 级）、切换成本（不陷入内核） | [Go: Under The Hood: Goroutine](https://golang.design/under-the-hood/en/part3concurrency/ch08goroutine/recap/) |
| E46 | 第 8 课 | 「close 后读出来是零值」 | 补全：读已关闭通道不阻塞、返回零值并立刻可读；要用 `v, ok := <-ch` 区分「零值」与「已关闭」，`for range ch` 会在关闭时自动结束；写已关闭 / 重复 close 都 panic | [Go Spec: Close and receive](https://go.dev/ref/spec#Close)、[Effective Go: Channels](https://go.dev/doc/effective_go#channels) |
| E47 | 第 7 课 | 「panic 三个关键词」 | 完整语义：`panic` 沿调用栈向上展开、逐层执行已注册的 `defer`；`recover` 只能在 `defer` 的函数里直接调用才有效；`panic(nil)` 在 Go 1.21 后也按正常 panic 处理 | [Go Blog: Defer, Panic, and Recover](https://go.dev/blog/defer-panic-and-recover)、[Go 1.21 Release Notes](https://go.dev/doc/go1.21) |
| E48 | 第 7 课 | 「生产环境不要用 panic」 | 原则对，但要说清：库代码应返回 `error`；只有「程序无法继续」的致命错误才 panic；并发 goroutine 里未 recover 的 panic 会让整个进程崩溃 | [Go Blog: Defer, Panic, and Recover](https://go.dev/blog/defer-panic-and-recover)、[Effective Go: Errors](https://go.dev/doc/effective_go#errors) |

## D. 无法核实 / 讲师个人经验（不计入错误，但不要当结论）

| 编号 | 出处 | 内容 | 处理 |
|---|---|---|---|
| D1 | 第 7 课 | 得物广告线应届 1.8 万起、硕士 2.3–2.8 万；双十一单日投放上亿；漏一条策略值上千万；同事被警察带走；非国家工作人员受贿一般 1～3 年 | 讲师个人见闻，无公开数据。法条本身有据：刑法第 163 条非国家工作人员受贿罪，数额较大处三年以下有期徒刑或拘役并处罚金，数额巨大处三年以上十年以下（[法院普法](http://www.zhfy.gov.cn/art/2026/5/15/art_4510_621755.html)）。薪资与内部金额仅作参考 |
| D2 | 第 2 课 | 老秦履历（2014 京东 → 得物 → B 站电竞赛事至 2023 → 回新乡）、英文名 David→Jerry 的段子 | 个人经历，笔记只保留时间线，不作事实引用 |
| D3 | 第 9 课 | 「清华姚班去 DeepSeek 实习开 5450 元」 | 原始转写疑为「5450 块 ETF」，未核实，不收录 |
| D4 | 第 9 课 | 「武大博士外挂案」 | 未核实，不收录 |
| D5 | 第 9 课 | 「面试官能感知你有没有开录音监听会议音频」 | 夸大；但远程面试的切屏检测/录屏监控真实存在，别作弊 |
| D6 | 第 9 课 | 薪资口径：实习 250–350/天、应届 1.5–1.8 万、正式 25–35 万、中位数 13–14 万 | 几个数字口径互相矛盾（月薪 vs 年包、不同城市/学历），只作「大致区间」听，不要当统计结论 |
| D7 | 第 9 课 | 「长鑫存储只招 985 硕士」 | 单一岗位样本，不能推广为行业规则 |
| D8 | 第 4 课 | 「B 站 2021 事故：二进制存 30 种状态」 | 作为「位运算省空间」的教学案例可以，具体事故细节未核实 |