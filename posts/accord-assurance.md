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

**式（1）把函数契约分为调用前和返回后。** 原文例 2 取图 1(b) 的 `list_length`。逻辑输入 $w=(l,xs)$ 记住链表指针 $l$ 和调用前的内容 $xs$，实际 C 调用只传 $l$。前置条件要求 $\mathrm{Zlength}(xs)\leq\mathrm{Int.max\_signed}$，并持有 $\mathrm{list\_rep}(l,xs)$，即内存中确有这条链表。若调用返回，后置条件给出 $ret=\mathrm{Zlength}(xs)$，并交还同一个链表表示。因此，调用者既知道返回值，也知道链表内容得到了保留。

[![式（2）　接口协议的六个组成部分](../assets/papers/accord-assurance/eq2.png)](../assets/papers/accord-assurance/eq2.png)

**式（2）定义整个库的接口协议。** 前三项 $F,S,\llbracket\cdot\rrbracket$ 给出接口集合、状态集合和状态的含义。后三项逐个接口定义：$G$ 决定何时可以调用，$B$ 列出允许的返回分支，$\mathrm{BorrowIn}$ 规定调用者此次须额外提供的资源。原文例 4 沿用图 2 的链表库。查询长度时，协议已经持有链表节点所需的权限，所以 $\mathrm{BorrowIn}_{\rm length}(w)=\mathrm{emp}$。调用者仍要传入指针来指明查哪条链表。

[![式（3）　状态空间的三个分量](../assets/papers/accord-assurance/eq3.png)](../assets/papers/accord-assurance/eq3.png)

**式（3）中的乘号是笛卡尔积，一个状态要从三个集合各取一项。** 例 4 取 $\sigma=(\mu_{\rm mgr},\varnothing,\ell)$。第一项是分配器的状态标签。第二项为空，表示协议没有跨调用保留从客户端借来的资源。第三项是对象表 $\ell$，其中一项 $p\mapsto xs$ 表示指针 $p$ 对应一条仍然存活、内容为 $xs$ 的链表。

[![式（4）　协议状态的逻辑解释](../assets/papers/accord-assurance/eq4.png)](../assets/papers/accord-assurance/eq4.png)

**式（4）把状态记录解释为可以证明的断言。** 下标 $p$ 表示逻辑条件，例 4 在这里取 $\mathrm{True}$。下标 $s$ 表示内存资源：全局项提供分配和释放所需的 `mem_mgr`，借入项为 $\mathrm{emp}$，对象项为 $\ell$ 中的每条记录提供一份 $\mathrm{list\_rep}(p,xs)$。分离合取 $*$ 要求这些资源能分别提供。原文脚注还用 SHA-256 说明两类断言的区别：缓冲区已有 $n$ 个字节时，$0\leq n<64$ 是逻辑条件；持有实际存着这个 $n$ 的上下文内存，则是空间条件。

[![式（5）　一次调用的返回分支](../assets/papers/accord-assurance/eq5.png)](../assets/papers/accord-assurance/eq5.png)

**式（5）用四个分量描述一个返回分支。** 例 4 令 $o$ 表示候选的查询结果。只有 $o=\mathrm{Zlength}(xs)$ 时才有分支 $(\sigma,o,\mathrm{True},\mathrm{emp})$。第一项说明查询后仍处于原状态，第二项规定返回值就是 $o$，第三项表示没有额外的逻辑条件，第四项表示没有状态之外需要交还的资源。链表本身已经包含在第一项 $\sigma$ 中。

[![式（6）　协议允许的抽象转移](../assets/papers/accord-assurance/eq6.png)](../assets/papers/accord-assurance/eq6.png)

**式（6）说明何时允许从状态 $\sigma$ 走到 $\sigma'$。** 守卫必须成立，还要能找到一个以后者为下一状态的返回分支。原文例 6 把它用于长度查询：$p\mapsto xs\in\ell$ 保证查的是协议跟踪的链表，长度上界保证计数能放进 C 的 `int`。两项都成立时，例 4 的分支给出 $\sigma'=\sigma$。所以图上的查询边从原状态回到原状态，返回值等于 $xs$ 的长度。

## 3. 函数契约如何支撑协议边

[![式（7）　从指定状态调用函数的边契约](../assets/papers/accord-assurance/eq7.png)](../assets/papers/accord-assurance/eq7.png)

**式（7）把起点 $\sigma$ 固定，再写函数 $f$ 的契约。** $E_{\sigma,f}$ 中的 $\forall w$ 仍遍历逻辑输入，调用的也是式（1）中同一个 C 函数。变化在前后条件：$P_E$ 要求输入和起始状态相符，$Q_E$ 说明返回后整个协议状态怎样变化。附录 E 查询 $p$ 时，函数契约只需这条链表及长度上界；边契约还要交代协议跟踪的分配器资源在返回后仍然可用。

[![式（8）　协议边的前置条件与后置条件](../assets/papers/accord-assurance/eq8.png)](../assets/papers/accord-assurance/eq8.png)

**式（8）展开边契约，括号中的两项分别是逻辑条件和内存资源。** 调用前，$\llbracket\sigma\rrbracket_p\land G_f$ 要求当前状态有效且允许调用；$\llbracket\sigma\rrbracket_s * \mathrm{BorrowIn}_f(w)$ 要求状态中的资源和调用者额外借出的资源同时到位。在附录 E 中，查询 $[1]$ 需要分配器资源和这条链表，两者都来自当前状态。

返回后，$\exists o,br$ 表示必须找到一个能解释这次实际返回的分支。逐项核对：返回值等于 $br.\mathrm{ret}$，分支的逻辑条件成立，内存满足后继状态，并能交出 $br.\mathrm{res}$。附录 D 的 `Gen` 给出了借入再交还的实例：调用者在入口提供分配器资源 `Mgr`，每个返回分支都把它列在 `res` 中。

[![式（9）　逐边契约的两项蕴含义务](../assets/papers/accord-assurance/eq9.png)](../assets/papers/accord-assurance/eq9.png)

**式（9）要求用同一份保留资源 $F$ 接上调用前后两个蕴含。** $A\vdash B$ 表示有了 $A$ 就能推出 $B$。调用前的方向是从协议到函数：在附录 E 查询 $[1]$ 的那一步，边的前置条件提供长度上界和 $\mathrm{list\_rep}(p,[1])$，足够满足函数的 $P_f$；分配器资源可以留在 $F$ 中。

调用后的方向是从函数回到协议：对函数契约允许的**每个**返回值，$F * Q_f$ 都必须推出边的后置条件。这里 $Q_f$ 给出返回值 $1$ 和原链表，加上保留的分配器资源，刚好恢复协议承诺的状态。若契约容许某个结果，而协议的所有分支都解释不了它，第二个蕴含就无法成立。

固定一个协议允许的调用，比较它正常返回时的行为（返回值和返回后的状态），有：

@@opinion-begin@@

程序实际可能产生的行为 ⊆ 函数规约允许的行为 ⊆ 协议允许的行为。

@@opinion-end@@

第一个包含由函数体证明保证；第二个包含由式（9）的第二个蕴含保证。对整条执行序列（trace），这个比较要求客户端每一步都满足协议的调用条件，并在两次调用之间保持协议所需的资源。若某次调用只满足函数前置条件，协议可以在这一步就排除整条序列。

图 2 的弱插入契约正好卡在第二个蕴含。它只给出“存在某个结果序列”，而边承诺结果是 `v :: xs`。即使该函数体已经验证，Rocq 也无法从前者推出后者。

**谁决定哪些资源要借入？** 例 4 把分配器资源放在全局状态里，附录 D 的密钥生成接口却把它列为 `BorrowIn`，要求调用者提供。第 5.1 节说明智能体依据经人工审查的调用分析作出划分，但没有给出从代码唯一确定划分的规则。即使向调用者多要了资源，式（9）的证明也可能通过。这种约定是否排除了预期用法，仍由人对照需求判断（第 4.4 节）。

@@opinion-begin@@

论文增加的实质是检查两层规格能否接上，并把这个结论推广到一串调用。如果两层规格一起漏掉了同一种合法用法，这些证明仍可能全部通过。

@@opinion-end@@

## 4. 定理 11：从单步保证得到调用序列安全

定理 11 假设每个函数体满足契约，每条启用的协议边满足式（9），外部函数也履行约定。

[![式（10）　定理 11 的安全性结论](../assets/papers/accord-assurance/eq10.png)](../assets/papers/accord-assurance/eq10.png)

*式（10）　定理 11 的安全性结论（原文第 10 页）。*

[![原文第 10 页，定义 9 有效路径与定义 10 路径的具体实现](../assets/papers/accord-assurance/run-definitions.png)](../assets/papers/accord-assurance/run-definitions.png)

**定义 9：$\mathrm{ValidRun}_P(r)$。** 路径 $r$ 可以有限或无限，起点可以是任意 $\sigma_0\in S$。第 $k$ 步从 $\sigma_{k-1}$ 调用 $f_k$，逻辑输入为 $w_k$，后继为 $\sigma_k$。对路径中的**每一步**，把式（6）展开，都必须同时满足：

$$
\begin{aligned}
& G_{f_k}(\sigma_{k-1},w_k),\\
& \exists o\in O_{f_k},\; br\in\mathrm{Br}_{f_k}(\sigma_{k-1},w_k,o)
   \quad\text{s.t.}\quad br.\mathrm{next}=\sigma_k.
\end{aligned}
$$

第一行检查当前状态允许这次调用，第二行检查路径上写的下一状态确实是某个允许分支的后继。这两项只涉及路径 $r$ 和协议 $P$。

**定义 10：$\mathrm{Realizes}_P(\pi,r)$。** 给定具体执行 $\pi$ 和路径 $r$，论文考虑顺序执行，客户端对库的调用既不重叠也不嵌套。当且仅当以下三项同时成立，$\pi$ 实现 $r$：

1. **首次调用前**，客户端的实际状态满足 $\llbracket\sigma_0\rrbracket$。这里“满足”指实际状态中有一部分资源使命题成立。
2. **每次调用时**，$\pi$ 中的库调用与 $r$ 记录的调用按顺序一一对应。第 $k$ 次实际调用的函数是 $f_k$，C 参数是 $\mathrm{args}_{f_k}(w_k)$，客户端能在 $\sigma_{k-1}$ 跟踪的资源之外独立提供 $\mathrm{BorrowIn}_{f_k}(w_k)$。
3. **若第 $k$ 次调用返回 $ret$**，必须存在一个结果 $o$ 和对应分支 $br$，使 $br.\mathrm{next}=\sigma_k$，且返回时的实际状态满足式（8）中**这个分支**的后置条件。这要求 $ret=br.\mathrm{ret}$，分支事实成立，后继状态的资源与分支交还的资源均到位。客户端随后持续满足 $\llbracket\sigma_k\rrbracket$，直到下一次库调用。

式（10）把两个条件合起来：$r$ 的每一步都合法，且具体执行 $\pi$ 实现了这条 $r$，就能推出 $\mathrm{Safe}_L(\pi)$。

证明沿调用次数归纳。第一步由初态提供资源；每一步用式（8）凑齐边的前置条件，再用式（9）接上已证明的函数契约。如果调用返回，边的后置条件给出下一步需要的状态。如果调用一直不返回，安全结论约束它已经执行的每一步，无需假定它会终止。

图 5 右边画的是协议接受的**抽象路径**。附录 E 的见证依次新建空表、插入 1、查询长度、删除 1、释放链表。左边画的是**具体执行**。中间的 Realizes 要求两边逐步对应：在查询这一步，实际指针须指向值为 1 的单节点链表，客户端能提供相应权限，返回值也须为 1。

左图有两个方向的包含关系。$\Pi_P\subseteq\Pi_S$ 表示协议覆盖的具体执行都是安全的，由定理 11 保证。$\Pi_R\subseteq\Pi_P$ 表示需求允许的用法都被协议覆盖，由人审查。第 4.4 节给出一个极端情形：如果守卫把每个接口调用都挡住，协议就只接受零次调用的路径。此时安全结论依然成立，却覆盖不了任何需要实际调用库的用法。

右图的黑点是覆盖所有接口的见证路径。附录 E 的五步各用一次接口，且每步的资源条件分别可满足。论文特别指出，证明每一步各自可满足，还不能推出某个具体客户端能依次取得所有选定的结果；后者需要把这些结果连成同一次执行。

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
