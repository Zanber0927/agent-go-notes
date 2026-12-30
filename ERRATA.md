# 勘误总表（ERRATA）

> 对 13 份课堂材料逐条核对后的纠错记录。编号 `E01`–`E78`，按性质分四类（D 类为未核实 / 个人经验条目，细节已按隐私要求隐去）：
>
> - **A 转写 / 口误**：录音转写听错、同音错字，还原即可。
> - **B 事实错误**：说法与事实不符，给出正确说法和出处。
> - **C 表述不严谨**：方向对但过度简化，补上边界条件。
> - **D 无法核实 / 个人经验**：无公开来源；出于隐私与严谨考虑，具体内容已隐去，仅保留编号占位。
>
> 核对时间：2026-12-25（第 1–9 课）；2026-12-28 追加第 10–12 课（E49–E59）；2026-12-29 追加第 13–14 课（E60–E73）；2026-12-30 完成隐私整理，并用微信输入法原始逐字稿复核补记 E74–E78。

## A. 转写 / 口误（10 条）

| 编号 | 出处 | 原笔记说法 | 结论与纠正 | 依据 |
|---|---|---|---|---|
| E01 | 第 3 课 | 反斜杠 `\` 是取商 | 错了。Go 的整除（取商）是正斜杠 `/`，取余是 `%`；`\` 在 Go 里只出现在字符串转义（`\n`）和行继续里，不是运算符 | [Go Spec: Arithmetic operators](https://go.dev/ref/spec#Arithmetic_operators) |
| E02 | 第 2 课 | 存储三大件之外还有「Conda 等基础工具组件」 | 逐字稿原样是「Mongoose、Conda」，属于 ASR 转写错误；按上下文应指 **MongoDB、Consul** 一类存储 / 配置组件，不是 Python 的包管理器 Conda | [MongoDB 官网](https://www.mongodb.com/)、[Consul 官网](https://developer.hashicorp.com/consul) |
| E03 | 第 2 课 | 「三元格」 | 应为冯唐的**九字真言**：「不着急，不害怕，不要脸」，出自冯唐《三十六大》 | [豆瓣《三十六大》摘录](https://book.douban.com/subject/20278799/blockquotes?sort=page_num&start=20)、[澎湃新闻](https://m.thepaper.cn/newsDetail_forward_8993580) |
| E04 | 第 7 课 | RAG = 搜索增强生成 | 应为**检索增强生成**（Retrieval-Augmented Generation） | [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents?lang=en-us)（文中即用 retrieval / RAG 的说法） |
| E05 | 第 7 课 | 余弦公式是「向量积 ÷ 模的积」 | 应为**点积（内积）÷ 两向量模的积**：cosθ = (a·b) / (|a|·|b|)。向量积（叉积）得到的是向量，不能拿来做 cos | [Wikipedia: Dot product](https://en.wikipedia.org/wiki/Dot_product)、[Cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity) |
| E06 | 7 课 | 「翻转二分查找」 | 标准叫法是**旋转数组（有序数组旋转）的二分查找**，LeetCode 33 / 81 | [LeetCode 33](https://leetcode.cn/problems/search-in-rotated-sorted-array/)、[LeetCode 81](https://leetcode.cn/problems/search-in-rotated-sorted-array-ii/) |
| E07 | 第 9 课 | 「边框模型」 | 应为**旁路缓存 Cache-Aside**（读：先缓存、未命中回源并回填；写：先更新库、再删缓存） | [Microsoft Learn: Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) |
| E08 | 第 9 课 | 「计算机信息系统损害罪」 | 刑法没有这个罪名。对应的是：第 285 条（非法侵入计算机信息系统罪；非法获取计算机信息系统数据、非法控制计算机信息系统罪；提供侵入、非法控制计算机信息系统程序、工具罪）与第 286 条（破坏计算机信息系统罪） | [四川长安网·刑法第285/286条解读](http://www.sichuanpeace.gov.cn/gcsy/20261130/3000473.html)、[最高法·危害计算机信息系统安全刑案解释](https://www.court.gov.cn/fabu/xiangqing/3085.html) |
| E09 | 第 9 课 | 「路书 Agent / personal Agent / loop Agent」 | 非标准术语，疑为 ReAct 等词的误转，不作为概念学习 | [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents?lang=en-us) |
| E10 | 第 5 课 | 「多态通过重写和覆盖实现」 | Go 没有继承与重写（override）。多态靠**接口**：类型隐式实现接口方法即可，即「鸭子模型」 | [Go FAQ](https://go.dev/doc/faq)、[Go Spec: Interface types](https://go.dev/ref/spec#Interface_types) |

## B. 事实错误（34 条）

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
| E28 | 第 7 课 | 博客园被罚「300 万还是 500 万」 | **罚款合计 100 万元**（两项行为各 50 万元），另查实违法业务收入 500 多万元 | [财新](https://china.caixin.com/2026-12-20/102517343.html?originReferrer=doubao)、[TechWeb](http://www.techweb.com.cn/it/2026-12-19/2981455.shtml) |
| E29 | 第 9 课 | 「FDE 今年 7 月才兴起」 | FDE（Forward Deployed Engineer，前线部署工程师）由 **Palantir** 首创并长期实行，2025–2026 年才被 AI 公司大规模借鉴 | [IDC 定义](https://www.idc.com/resource-center/definitions/what-is-forward-deployed-engineering/)、[Palantir 社区](https://community.palantir.com/t/who-are-palantir-fdes/6847) |
| E30 | 第 9 课 | 「Agent 从 2013 年诞生」 | 智能体概念可追溯到 1990 年代分布式 AI（Wooldridge & Jennings 等）；**LLM Agent** 自 2023 年起才成为产业热点。2013 年这个节点不成立 | [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents?lang=en-us) |
| E31 | 第 9 课 | 「计网网络层翻篇，面试不考」 | 恰恰相反，网络层是面试重点：IP/子网/路由、TCP/IP 模型、NAT、ICMP、ping 原理等 | [JavaGuide 计算机网络](https://javaguide.cn/cs-basics/network/other-network-questions.html) |
| E32 | 第 6 课 | 备案「最长 11 个工作日，部分省份 3～4 天」 | 法规上限是**二十个工作日**，各省通信管理局实际时长不同（腾讯云列有各省预估），以管局和接入商页面为准 | [工信部《非经营性互联网信息服务备案管理办法》第 12 条](https://www.miit.gov.cn/gyhxxhb/jgsj/cyzcyfgs/bmgz/xxtxl/art/2024/art_84a0cfa0ebd049bbbe751dca9a008e56.html)、[腾讯云备案审核时长](https://cloud.tencent.cn/document/faq/243/19650) |
| E33 | 第 9 课 | 「3 分钱水晶头 + 5 毛网线卖 5 块 = 10 倍利润」 | 数字不闭合：0.53 元成本卖 5 元约合 9.4 倍，且没算人工、损耗、返修。当段子听，别当成本模型 | 算术核验 |
| E49 | 第 12 课 | 触发限流返回错误码 503 | 限流的标准 HTTP 状态码是 **429 Too Many Requests**（2012 年 RFC 6585 定义，可带 `Retry-After`）；503 表示服务暂不可用 | [RFC 6585 §4](https://datatracker.ietf.org/doc/rfc6585/)、[MDN 429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429) |
| E50 | 第 11 课 | 「盐必须严格保密，泄露则混淆白做」 | 错。**盐不需要保密**，通常和哈希存在同一行里；它的作用是让同密码不同用户哈希不同、防预计算表，只需唯一且随机。需要保密的是 **pepper**（放在应用侧/KMS 的密钥） | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |
| E51 | 第 11 课 | 建议方案「盐 + SHA-256」，说面向用户业务足够 | 不推荐。SHA-256/MD5 是**快哈希**，GPU 每秒可猜巨量；OWASP 推荐慢哈希：**Argon2id**（≥19 MiB、2 次迭代、并行度 1）> scrypt > bcrypt（cost≥10）> PBKDF2 | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)、[IETF password storage draft](https://www.ietf.org/archive/id/draft-ietf-kitten-password-storage-09.html) |
| E52 | 第 11 课 | 「某公司数百万用户数据泄露被欧盟开出上百亿罚单」 | 可对应的公开案例是 **Meta 2023 年 5 月被罚 12 亿欧元**（GDPR 史上最高，约 90 多亿人民币）——处罚原因是**欧盟用户数据非法传回美国**，不是被拖库；别把两件事混成一件 | [EDPB 公告](https://www.edpb.europa.eu/news/news/2023/12-billion-euro-fine-facebook-result-edpb-binding-decision_it?categoryid=2826674)、[光明网](https://m.gmw.cn/2023-05/23/content_1303381772.htm) |

| E60 | 第 13 课 | 「约 1991–1992 互联网起点」；「1992 年，中科院向外网发出中国第一封电子邮件『越过长城，走向世界』」 | 邮件是 **1987-09-14** 由**北京计算机应用技术研究所**试发（9-20 送达德国卡尔斯鲁厄大学，中德合作项目 CANET），既不是 1992 年也不是中科院；钱天白是 1990-11-28 代表中国注册 `.cn` 域名的人，常被误当成发信人。WWW：1989-03 Berners-Lee 提案（CERN），1991 公开上线，1993-04 CERN 宣布放入公有领域 | [CNNIC《中国互联网发展大事记》](http://www.edu.cn/ke_yan_yu_fa_zhan/gai_kuang/xin_wen_gong_gao/200603/t20060323_78013.shtml)、[中新网](http://www.chinanews.com.cn/gn/news/2009/08-07/1808014.shtml)、[CERN: The birth of the Web](https://home.cern/science/computing/birth-web) |
| E61 | 第 14 课（第 13 课热身同） | 「加密不可逆，用在密码上：加盐 + MD5 后存库；脱敏可逆，能解回原文」 | 概念反了：**加密（对称 / 非对称）是可逆的**（有密钥就能还原）；**哈希（加盐 MD5 等）才是不可逆的**，严格说不叫加密；**脱敏**是展示层遮蔽 / 替换（`138****1234`），本来就不打算还原。所以邮箱 / 手机号正确存法是「**加密值**（可还原，用于发信 / 核验）+ **脱敏值**（用于展示）」两列并存 | [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)、[OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |
| E62 | 第 14 课 | 「Go 官方风格倾向蛇形」 | 错。Go 官方规范（Effective Go、Code Review Comments）用 **MixedCaps / mixedCaps 驼峰**：导出标识符大驼峰、非导出小驼峰，不用下划线；蛇形主要给**数据库字段、URL 路径、JSON 字段**（Go 里通过 struct tag 指定） | [Effective Go: MixedCaps](https://go.dev/doc/effective_go#mixed-caps)、[Go Code Review Comments](https://go.dev/wiki/CodeReviewComments#mixed-caps) |
| E63 | 第 14 课 | 雪花算法「时间戳 = 当前时间 − 1970 年 1 月 1 日的秒数」 | 单位错了：雪花用**毫秒**级时间戳（41 位约 `2^41 ms ≈ 69.7 年`）。课堂 32 位示例里的 4 位序列（2⁴=16）是简化画法，真实标准是 12 位 / 每毫秒 4096 个 | [Twitter: Announcing Snowflake](https://blog.twitter.com/engineering/en_us/a/2010/announcing-snowflake)、[bwmarrin/snowflake](https://github.com/bwmarrin/snowflake) |
| E64 | 第 14 课 | 「牧童科技——东南亚版《王者荣耀》MLBB 的开发商」 | 应为**沐瞳科技（Moonton）**，上海公司，MLBB（《决胜巅峰》）研发发行商；2021 年被字节跳动收购（约 40 亿美元），2026 年出售给沙特 Savvy Games（超 60 亿美元） | [澎湃新闻](https://m.thepaper.cn/newsDetail_forward_34443014)、[沐瞳官网](https://cn.moonton.com/about/index.html)、[IT之家](https://it.ithome.com/archiver/1/023/550.htm) |
| E65 | 第 14 课 | 「美团开源的 Leaf（已开源十多年）」 | Leaf 于 **2019 年 3 月**开源（美团技术团队博客 2019-03-07 公告），距今约 7 年，不是「十多年」；开源版含号段模式 + Snowflake 模式 | [美团技术团队：Leaf 开源公告](https://tech.meituan.com/2019/03/07/open-source-project-leaf.html) |
| E66 | 第 14 课 | 「GitHub 上有人基于雪花魔改出索尼算法」 | Sonyflake 是 **Sony 官方开源**的 Go 库（sony/sonyflake），灵感来自 Snowflake，不是网友魔改；位宽不同：39 位时间（单位 10ms）+ 8 位序列 + 16 位机器号，寿命约 174 年、支持 2¹⁶ 台机器 | [sony/sonyflake](https://github.com/sony/sonyflake)、[HelloGitHub 收录](https://hellogithub.com/repository/d4a03494e1d14ed3aca95c4a27fa27e0) |

## C. 表述不严谨 / 需要补边界（29 条）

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
| E53 | 第 12 课 | 「HTTP 恒为 200，前端只看业务 code」 | 是一种常见约定（部分国内大厂如此），不是标准；REST 风格按 HTTP 语义返回 401/403/404/429 同样广泛使用。关键是团队内统一，前端只认一种判断逻辑 | [IANA HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes)、[MDN HTTP 状态码](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status) |
| E54 | 第 11 课 | 「DDoS 直接上高防 WAF」 | 流量型 DDoS（堵门）靠高防 IP / 流量清洗 / CDN 分流；WAF 管的是应用层攻击（CC、SQL 注入、XSS），规则针对 HTTP 对话 | [OWASP: Web Application Firewall](https://owasp.org/www-community/Web_Application_Firewall) |
| E55 | 第 11 课 | 「CHAR 定长更省空间、读取更快」 | 对定长哈希值基本成立（无长度前缀、无碎片），但要补：utf8mb4 下 CHAR(N) 是 N 个字符、每字符最多 4 字节，存 hex 哈希应配 ascii 字符集；VARCHAR 多 1–2 字节长度前缀，适合变长文本 | [MySQL: CHAR and VARCHAR](https://dev.mysql.com/doc/refman/8.0/en/char.html) |
| E56 | 第 11 课 | 「① math 包加密（数学难度高，公司对公司用得多）」 | 表述不明，推测指 RSA 非对称加密（用于密钥交换/签名/公司间传输）；**可逆加密不能用来存密码**，密码必须走单向慢哈希 | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |
| E57 | 第 12 课 | 「前后端端口不同（5173 与 8080），浏览器会拦下跨域请求」 | 用 Vite `server.proxy` 把 `/api` 代理到 8080 后，浏览器只看到同源的 5173，**不跨域**；跨域发生在浏览器直连 8080（生产环境域名/端口不同、未做 Nginx 反代）时，需后端 CORS 或同源反代 | [Vite: server.proxy](https://vitejs.dev/config/server-options.html#server-proxy)、[MDN: CORS](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/CORS) |
| E58 | 第 12 课 | 固定窗口限流 + local cache 实现 | 两个边界：① local cache 只在单机有效，多实例要 Redis 集中计数（`INCR`+`EXPIRE`）；② 固定窗口有**临界突刺**（窗口交界 0.2 秒内可放行 2 倍请求），改进用滑动窗口/令牌桶/漏桶 | [RFC 6585](https://datatracker.ietf.org/doc/rfc6585/) |
| E59 | 第 12 课 | 301 / 302 对应关系「讲者自陈记不清」 | 按标准：**301 Moved Permanently 永久**；**302 Found 临时**；307/308 才保证方法不变 | [IANA HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes) |

| E67 | 第 14 课 | 「MySQL 单表约 200 万行性能尚可，500 万–1000 万行直线下降」 | 行数不是绝对阈值：取决于行宽、索引、查询模式、缓冲池大小。业界常用参考是阿里《Java 开发手册》——「单表行数超过 500 万行或者单表容量超过 2GB，才推荐进行分库分表」，另有「约 2000 万行」的经验说法。真正要避免的是无索引、深分页、大事务 | [阿里巴巴 Java 开发手册（阿里云开发者社区）](https://developer.aliyun.com/article/628692)、[掘金：500 万行是经验还是铁律](https://juejin.cn/post/6844903872134135816) |
| E68 | 第 13 课 | 「同一站点下所有请求携带的 Cookie 都相同」 | 不严谨：浏览器按 Domain / Path / Secure / SameSite / 过期时间匹配后决定带哪些，**不同路径可能只带一个子集**；只有根路径（`Path=/`）且同域的 Cookie 才每个请求都带。`HttpOnly` 的 Cookie `document.cookie` 读不到，属正常现象 | [RFC 6265](https://datatracker.ietf.org/doc/html/rfc6265)、[MDN: Using HTTP cookies](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Guides/Cookies) |
| E69 | 第 13 课 | 「四种登录态：Cookie / Session / JWT / Token」 | 口径不统一，便于记但别当分类学：**Cookie** 是浏览器存储与自动携带机制；**Session** 是服务端会话状态（通常用 Cookie 存 SessionID 关联）；**Token** 是服务端签发凭证的统称；**JWT** 是 Token 的一种自包含格式（三段：header.payload.signature）。更本质的分法：服务端有状态（Session）vs 无状态（JWT / 自包含 Token） | [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)、[RFC 7519 (JWT)](https://datatracker.ietf.org/doc/html/rfc7519) |
| E70 | 第 13 课 | 「对称加密最常见的运用场景之一，就是脱敏」 | 两个概念：对称加密解决「存起来 / 传出去不可读、需要时可还原」；脱敏是展示层遮蔽、不还原。项目里常**先加密存、再脱敏展示**，但「对称加密 = 脱敏」不成立 | [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html) |
| E71 | 第 14 课 | 伪随机「底层有一张随机数表，每次按表取值」 | 伪随机 = **种子 + 确定性算法**（如 PCG、ChaCha8，Go 标准库 `math/rand/v2` 默认用 ChaCha8），同种子同序列，不靠预存一张表；真随机依赖硬件熵源（`crypto/rand`） | [Go: math/rand/v2](https://pkg.go.dev/math/rand/v2)、[Go: crypto/rand](https://pkg.go.dev/crypto/rand) |
| E72 | 第 14 课 | GET/POST 区别的答题模板收尾「综合比较，POST 更好」 | 不成立：没有谁更好，**按语义选**——查询用 GET（安全、幂等、可缓存），提交 / 修改用 POST（不幂等，需自己做幂等保障）。说「POST 更好」会跟 RESTful「GET 查 POST 增」自相矛盾 | [MDN HTTP 请求方法](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Methods)、[RFC 9110 §9.2](https://www.rfc-editor.org/rfc/rfc9110) |

| E73 | 第 13 课 | 「约 1991–1992，CERN 提出 WWW 万维网协议」 | 时间线补全：1989-03 Tim Berners-Lee 在 CERN 提交 WWW 提案；1990 年底写出首个浏览器 / 服务器；1991-08 首个公网网站 info.cern.ch 上线；1993-04 CERN 宣布 WWW 技术放入公有领域，此后才大规模普及 | [CERN: The birth of the Web](https://home.cern/science/computing/birth-web)、[W3C: History](https://www.w3.org/History.html) |

## D. 无法核实 / 个人经验（细节已隐去）

> 早期版本曾逐条收录课堂上的讲师个人经历、公司内部见闻、薪资数字与未核实案例。出于隐私保护与事实严谨，D1–D18 的具体内容已全部删除，不在本仓库任何位置保留可识别信息。
>
> 各课正文与勘误表中如仍出现 `D1`–`D18` 编号，仅表示对应说法属于「未核实 / 个人经验」，不提供细节，也不作为事实依据。

## E. 2026-12-30 微信输入法逐字稿复核补记

用本地导出的微信输入法原始逐字稿重新比对第 1–14 课及附录 A 后，补充修正以下 5 处（E02、E28 也据逐字稿与公开报道同步校准）：

| 编号 | 出处 | 原笔记说法 | 纠正 | 依据 |
|---|---|---|---|---|
| E74 | 第 2 课 | 「段位论：青铜/白银/黄金/钻石/王者」及「绝大多数人卡在第 3 步之前」 | 逐字稿没有段位论，也没有该数据；删除，改为课堂原话「王者 100 星看大局观与沟通能力」。第 3 步的原话是「项目必须真实、上线、有人使用」 | 微信输入法逐字稿《四步学习路线与复盘核心方法》 |
| E75 | 第 5 课 | Go Proverbs 第 16 条 Errors are values | 官方列表中是**第 15 条**，第 16 条是 Don't just check errors, handle them gracefully | [Go Proverbs](https://go-proverbs.github.io/) |
| E76 | 第 7 课 | 余弦相似度「方向和长度比例越接近 → 越相似」 | 余弦相似度只看**方向**（向量夹角），与向量长度无关；工程上常先归一化，归一化后点积 = 余弦 | 余弦相似度定义 |
| E77 | 附录 A | 「课上说的 301 永久、302 临时就是标准答案」 | 课堂原话实际说反了（「301 暂时转移、302 永久转移」）；**标准答案仍是 301 永久、302 临时**，附录已改为注明课堂口误 | [RFC 9110 §15.4](https://www.rfc-editor.org/rfc/rfc9110#section-15.4) |
| E78 | 第 01 课 | 「同时开 7～8 个项目窗口」 | 逐字稿是「开了七八个窗口，同时四五个项目在推进」，已按原话改写 | 微信输入法逐字稿《Go 第一课》 |