## 1. 为什么单个函数证明不够

`list_length` 用 C 的 `int` 计数，循环每次执行 `c = c + 1`。若只规定输入是一条合法链表，仍然不能证明加一不会溢出。契约必须补充链表长度上界：

$$
\operatorname{Zlength}(xs) \leq \operatorname{Int.max\_signed}.
$$

`xs` 是链表内容对应的数学序列，`Zlength(xs)` 是节点数，`Int.max_signed` 是 C 有符号整数的最大值。调用者须证明这个上界。

图 1(a) 中，循环每经过一个节点就加一。图 1(c) 的不变式把链表分成已经访问的前缀和剩余的后缀，计数器等于前缀长度。只要后缀还有节点，计数就严格小于总长度。此时用上图 1(b) 绿色的上界，恰好能证明下一次加一安全。

[![图 1　链表长度函数、契约和证明](../assets/papers/accord-assurance/fig1.png)](../assets/papers/accord-assurance/fig1.png)

*图 1　链表长度函数、契约和证明（原文第 4 页）。*

图 2(b)(c) 的红色版本都把结果写成某个序列 `ys`。调用者知道链表仍然合法，却失去了它与输入 `xs` 的关系。绿色版本把插入结果写成 `v :: xs`，即把 `v` 加到表头；删除则移除首个匹配元素，找不到就保留原序列。

[![图 2　插入和删除操作的两版契约](../assets/papers/accord-assurance/fig2.png)](../assets/papers/accord-assurance/fig2.png)

*图 2　插入和删除操作的两版契约（原文第 5 页）。*

沿图 3 的成功调用逐行算：新表为空，两次插入得到 `[2,1]`，删除 1 后只剩 `[2]`。因此高亮处既能满足长度上界，也能推出返回值是 1。若沿用图 2 红色版本，证明在这一行就缺少长度信息。

[![图 3　依次调用五个链表接口的客户端](../assets/papers/accord-assurance/fig3.png)](../assets/papers/accord-assurance/fig3.png)

*图 3　依次调用五个链表接口的客户端（原文第 5 页）。*

图 4 的上排有两项机器检查。先把 C 源码翻译成 Clight，再证明函数体满足契约；随后证明契约足以支撑协议中的调用。下方的需求通过人工审查连接到这两类规格：即使机器证明通过，人仍须判断协议有没有漏掉应当支持的调用。

[![图 4　从 C 源码到需求的保障论证](../assets/papers/accord-assurance/fig4.png)](../assets/papers/accord-assurance/fig4.png)

*图 4　从 C 源码到需求的保障论证（原文第 6 页）。*

## 2. 协议怎样记录一次调用

[![式（1）　接口函数的契约](../assets/papers/accord-assurance/eq1.png)](../assets/papers/accord-assurance/eq1.png)

**式（1）把一次调用写成前置条件、函数调用、后置条件。** 从左向右读：对每组逻辑输入 $w$，调用者提供 $P_f(w)$，函数接收实际 C 参数 $\mathrm{args}_f(w)$；若返回 $ret$，调用者就获得 $Q_f(w,ret)$。例如 `length` 的逻辑输入是指针和序列 $(p,xs)$，C 函数只接收 $p$。把 $xs$ 留在规约里，才能说清返回值等于哪条序列的长度。

[![式（2）　接口协议的六个组成部分](../assets/papers/accord-assurance/eq2.png)](../assets/papers/accord-assurance/eq2.png)

**式（2）把一次调用放回库的使用过程。** 前三项给出有哪些接口、有哪些状态，以及每个状态代表哪些具体事实和内存资源。后三项按接口给出调用条件 $G$、可能的返回分支 $B$、调用者本次须额外借出的资源 BorrowIn。例如查询长度时，协议已经持有链表，只需确认句柄存活、长度在范围内，无须调用者另借缓冲区。

[![式（3）　状态空间的三个分量](../assets/papers/accord-assurance/eq3.png)](../assets/papers/accord-assurance/eq3.png)

**式（3）的乘号是笛卡尔积。** 每个状态都要从三个集合各取一个分量：全局状态、跨调用跟踪的借入资源、库管理的对象。在链表例子里，三个位置可以依次填入分配器状态、空借入集合、句柄映射。映射中的 `p ↦ [2,1]` 记录了下次查询要用的序列。

[![式（4）　协议状态的逻辑解释](../assets/papers/accord-assurance/eq4.png)](../assets/papers/accord-assurance/eq4.png)

**式（4）把状态变成可以用于证明的断言。** 下标 $p$ 表示关于值的纯逻辑事实，下标 $s$ 表示关于内存和权限的空间断言。右侧的 $*$ 是分离合取，要求三组资源可以分别持有。比如句柄表记着 `p ↦ [2,1]`，LibObjRep 就必须提供相应的链表表示：内存中的节点确实依次保存 2 和 1，并有访问它们所需的权限。

[![式（5）　一次调用的返回分支](../assets/papers/accord-assurance/eq5.png)](../assets/papers/accord-assurance/eq5.png)

**式（5）说明一次返回要交代四件事。** next 是下个状态，ret 是返回值，prop 是该分支额外保证的事实，res 是后继状态之外交还的资源。查询 `[2,1]` 的分支保持状态、返回 2、无需额外事实或剩余资源。带输出缓冲区的接口则可以通过 res 说明交还的缓冲区里写入了什么。

[![式（6）　协议允许的抽象转移](../assets/papers/accord-assurance/eq6.png)](../assets/papers/accord-assurance/eq6.png)

**式（6）决定状态图上能否走出一步。** 双向箭头右侧要求调用条件 $G_f$ 成立，并且存在一个结果 $o$ 和分支 $br$，使该分支的 next 恰好等于目标状态。查询长度时，原状态本身就是目标，所以这一步是自环。这里的“存在”只表示协议列出了这种可能；函数实现能否支撑协议，还要看式（9）。

## 3. 函数契约如何支撑协议边

[![式（7）　从指定状态调用函数的边契约](../assets/papers/accord-assurance/eq7.png)](../assets/papers/accord-assurance/eq7.png)

**式（7）把起点固定为状态 $\sigma$。** 它保留了式（1）的调用形式，但前后条件都带上了 $\sigma,f$。同一个 `length(p)`，在句柄已释放和句柄仍存活的状态下，调用资格就不同。

[![式（8）　协议边的前置条件与后置条件](../assets/papers/accord-assurance/eq8.png)](../assets/papers/accord-assurance/eq8.png)

**式（8）第一行描述调用前要凑齐什么。** 左半边要求当前状态的纯事实和守卫同时成立；右半边要求既持有状态对应的内存，又能单独提供 BorrowIn。后两行描述返回后能交出什么：必须找到一个声明过的分支，实际返回值与它的 ret 一致，后继状态的事实、内存以及分支承诺的剩余资源同时成立。因而，若契约允许返回错误码，协议也要有能解释这种返回的分支。

[![式（9）　逐边契约的两项蕴含义务](../assets/papers/accord-assurance/eq9.png)](../assets/papers/accord-assurance/eq9.png)

**式（9）的两个蕴含分别管调用前和调用后。** $\vdash$ 表示左边可推出右边。第一个蕴含从边的前置条件中取出函数需要的 $P_f$，把其余资源记为 $F$。例如同时持有链表 `p` 和 `q`，查询 `p` 时可把 `q` 留在 $F$ 里。第二个蕴含对每个返回值检查：函数给出的 $Q_f$ 与同一个 $F$ 合起来，必须足以推出边的后置条件。这样查询结束后，两条链表都还能用。

图 2 的弱插入契约正好卡在第二个蕴含。它只给出“存在某个结果序列”，而边承诺结果是 `v :: xs`。即使该函数体已经验证，Rocq 也无法从前者推出后者。

## 4. 定理 11：从单步保证得到调用序列安全

定理 11 假设每个函数体满足契约，每条启用的协议边满足式（9），外部函数也履行约定。

[![式（10）　定理 11 的安全性结论](../assets/papers/accord-assurance/eq10.png)](../assets/papers/accord-assurance/eq10.png)

*式（10）　定理 11 的安全性结论（原文第 10 页）。*

**式（10）按调用次数做归纳。** $r$ 是协议路径，ValidRun 要求它的每一步都满足式（6）。$\pi$ 是实际执行，Realizes 要求客户端提供相符的参数和内存，并在两次调用间保持协议状态。从首次调用的初始资源出发，式（9）给出本次调用的前提，若返回又能恢复下一步所需状态。结论 Safe 只涵盖库调用中由 Clight/VST 排除的运行时错误。

图 5(a) 中，蓝框装着协议覆盖的具体执行，它落在安全边界以内。机器证明的是协议接纳的执行都安全，即 `Π_P ⊆ Π_S`。需求本来允许的执行是否都被协议接纳，即 `Π_R ⊆ Π_P`，仍须人审查。图 5(b) 中的点是抽象路径见证：作者构造一条覆盖每个接口、每一步资源条件可满足的见证，排除协议空洞成立，但这不自动证明它覆盖了所有预期用法。

[![图 5　协议覆盖的执行和需求预期的执行](../assets/papers/accord-assurance/fig5.png)](../assets/papers/accord-assurance/fig5.png)

*图 5　协议覆盖的执行和需求预期的执行（原文第 11 页）。*

## 5. Accord 的工作流如何生成这些证明

图 6 上排是控制流程，下排是每一步产生的规格或证据。两个红圈分别审查初始需求理解和最终证明包。Accord 先从需求和调用关系分析“调用者能提供什么、后续需要什么”，再形成自然语言契约与调用状态描述，交由人审查。随后它生成 Rocq 规格和候选协议，证明函数体及协议边。证明失败后，系统区分缺少证明技巧、契约表达不足和实现缺陷。最后重新构建证明并审计外部假设，再由人确认形式化内容是否符合需求。

[![图 6　Accord 的两阶段工作流](../assets/papers/accord-assurance/fig6.png)](../assets/papers/accord-assurance/fig6.png)

*图 6　Accord 的两阶段工作流（原文第 12 页）。*

## 6. 实验结果说明了什么

论文在 6 个基准家族、7 个实现上构造了保障论证。表 1 汇总 259 个函数体证明，5 个实现还构造了接口协议，共覆盖 52 个接口。额外的功能正确性验证出现在一个红黑树实现和 ML-DSA-65 的选定内部过程。`259/259` 是函数体覆盖数量，不表示所有功能属性都得到证明。

[![表 1　验证范围、证明数量与成本](../assets/papers/accord-assurance/table1.png)](../assets/papers/accord-assurance/table1.png)

*表 1　验证范围、证明数量与成本（原文第 16 页）。*

图 7(a) 中，PROVE 占各测量基准自动阶段时间的 82% 以上、token 的 88% 以上。(b) 把这段时间拆开，Rocq 检查占据大部分工具调用时间。(c) 再按函数拆分，最耗时的三个函数至少占函数证明任务活动时间的 61.7%。表 2 把 Accord 与通用 OpenCode 基线放在同一 SHA-256/224 模块上比较。两个基线分别完成 11/25 和 19/25 个函数体，Accord 完成 25/25 并提交完整证据包。Accord 使用了更多机器时间和 token，且本实验没有提供同等预算下的消融比较，因此结果展示的是本次整套工作流的交付完成度，不能单独量化接口协议的贡献。

[![图 7　不同阶段与函数的证明成本](../assets/papers/accord-assurance/fig7.png)](../assets/papers/accord-assurance/fig7.png)

*图 7　不同阶段与函数的证明成本（原文第 17 页）。*

[![表 2　SHA 模块上的三组对照](../assets/papers/accord-assurance/table2.png)](../assets/papers/accord-assurance/table2.png)

*表 2　SHA 模块上的三组对照（原文第 18 页）。*

图 8 的历史 SLH-DSA 缺陷说明协议审查为什么重要。图 8(b) 高亮的前置条件要求 algId 已经设置，从而提出“先设算法”的调用限制。审查者追问这条限制背后的原因后，发现缓冲区长度与算法参数可能失去同步，导致后续越界读取。机器证明可以验证“遵守这条限制就安全”，但必须由人判断：这真是调用者的责任，还是实现本应处理的情况？

[![图 8(b)　缓冲区接口契约中的前置条件](../assets/papers/accord-assurance/fig8b.png)](../assets/papers/accord-assurance/fig8b.png)

*图 8(b)　缓冲区接口契约中的前置条件（原文第 18 页）。*

[![表 3　实验环境与基准分配](../assets/papers/accord-assurance/table3.png)](../assets/papers/accord-assurance/table3.png)

*表 3　实验环境与基准分配（原文第 34 页）。*

表 3 的 E2 行同时包含 SHA 和全部 RQ3 运行，说明表 2 的三个方法使用同一硬件与验证工具链。其他基准分布在不同机器上，因此表 1 中跨基准的耗时还受硬件配置影响。

## 7. 组合证明的边界

Accord 把“上一次调用留下的状态是否足以支持下一次调用”写成数学对象：状态解释连接抽象对象与真实内存，协议边规定调用条件和后继分支，逐边蕴含证明连接函数契约与协议，定理 11 再沿有效运行归纳出安全性。

因此，接口协议的作用不是替人决定需求，而是把跨接口的假设、资源和承诺变成可检查的证明义务。机器能证明已声明的组合是否成立，也能发现函数契约不足；协议是否漏掉真实用户需要的组合，仍然需要对照设计意图审查。

## 原论文

Haokun Li 等，*Function Contracts and Beyond: Machine-Checked Assurance Cases for Conformance of C Libraries to Their Requirements*，2026。
