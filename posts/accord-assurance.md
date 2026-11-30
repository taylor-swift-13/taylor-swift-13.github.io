# 从函数契约到库级保证：Accord 如何验证 C 接口的组合

**一段函数证明成功，不代表一整个库的调用方式就安全。** `list_push` 可以被证明会返回一条合法链表，但如果契约没有说明新链表和旧链表的关系，调用者就无法据此证明下一步 `list_length` 的前置条件。论文提出 Accord，用接口协议描述跨函数调用中的状态、资源和返回结果，再用 VST/Rocq 检查函数契约能否支撑协议。协议覆盖是否符合真实需求，仍需人工审查。

本文沿论文原图、原表和原公式说明这条论证链。图表及公式摘自论文 PDF，点击可查看原尺寸。

## 1. 为什么单个函数证明不够

论文先用 `list_length` 展示函数级验证中的规格与证明如何相互影响。实现用 C 的 `int` 计数，循环每次执行 `c = c + 1`。若只规定输入是一条合法链表，仍然不能证明加一不会溢出。契约必须补充链表长度上界：

$$
\operatorname{Zlength}(xs) \leq \operatorname{Int.max\_signed}.
$$

这里 `xs` 是表示链表内容的数学序列，`Zlength(xs)` 是它的数学长度，`Int.max_signed` 是 C 有符号整数可表示的最大值。这个条件让验证器能证明每次递增都留在 `int` 范围内。它也意味着调用者必须提供满足该条件的链表。

[![图 1　链表长度函数、契约和证明](../assets/papers/accord-assurance/fig1.png)](../assets/papers/accord-assurance/fig1.png)

*图 1　链表长度函数、契约和证明（原文第 4 页）。*

接着看图 2 和图 3。若 `push` 的后置条件只说“返回时仍有某条合法链表”，函数自身可以证明，但调用者不知道链表长度如何变化。于是 `new → push → push → remove → length` 的调用链无法推出 `length` 所需的长度上界。

契约要给出结果与输入之间的关系。`push(l,v)` 返回后表示为 `v :: xs`；`remove(l,v)` 返回后表示为删掉第一个 `v` 的结果，若没有匹配元素则保持 `xs`。这样调用者能逐步算出 `[] → [1] → [2,1] → [2]`，进而证明下一次 `length` 调用合法并返回 1。

[![图 2　插入和删除操作的两版契约](../assets/papers/accord-assurance/fig2.png)](../assets/papers/accord-assurance/fig2.png)

*图 2　插入和删除操作的两版契约（原文第 5 页）。*

[![图 3　依次调用五个链表接口的客户端](../assets/papers/accord-assurance/fig3.png)](../assets/papers/accord-assurance/fig3.png)

*图 3　依次调用五个链表接口的客户端（原文第 5 页）。*

[![图 4　从 C 源码到需求的保障论证](../assets/papers/accord-assurance/fig4.png)](../assets/papers/accord-assurance/fig4.png)

*图 4　从 C 源码到需求的保障论证（原文第 6 页）。*

这说明两种契约责任缺一不可：前置条件给实现证明所需的输入边界，后置条件则要把后续调用需要的信息传给调用者。

## 2. 开放库需要一份“调用状态说明”

开放库没有一个已知的 `main` 函数告诉验证器接口会怎样被调用。Accord 因此给库建立接口协议，记录全局资源、客户端借入并跨调用跟踪的资源，以及库管理对象的抽象状态。协议状态记作：

$$
\sigma = (\gamma,\beta,\ell).
$$

`γ` 表示全局状态与资源，`β` 表示跟踪中的借入资源，`ℓ` 表示库对象。简化链表例子里，`ℓ` 可以是一张映射，例如 `p ↦ [2,1]`，意思是句柄 `p` 当前表示内容为 `[2,1]` 的链表。

状态本身还不等于真实内存。协议为每个状态定义解释，将抽象记录连接到纯逻辑事实和分离逻辑中的空间资源：

$$
\llbracket(\gamma,\beta,\ell)\rrbracket_s
= \operatorname{GlobalRep}(\gamma) * \operatorname{BorrowRep}(\beta)
* \operatorname{LibObjRep}(\ell).
$$

下标 `s` 指空间资源部分。`*` 是分离逻辑的分离合取，表示各谓词描述的资源可以拆开持有。`GlobalRep`、`BorrowRep`、`LibObjRep` 分别描述全局资源、借入资源和库对象的具体内存表示。它让协议中的“`p` 是活链表”真正对应到可用的内存所有权。

[![式（4）　协议状态的逻辑解释](../assets/papers/accord-assurance/eq4.png)](../assets/papers/accord-assurance/eq4.png)

*式（4）　协议状态的逻辑解释（原文第 7 页）。*

对某个状态和接口，协议还定义调用守卫 `G_f`、本次额外借入资源 `BorrowIn_f` 和若干返回分支 `Br_f`。一个分支说明返回值、后继状态、额外逻辑事实及未纳入状态的剩余资源。因此同一个函数可以按成功、失败等不同结果进入不同后继状态。

## 3. 一条协议边如何接上函数契约

状态转移描述“协议允许什么”，函数契约描述“实现保证什么”。两者需要通过逐边蕴含证明接起来。论文的关键公式是：

$$
P_{E_{\sigma,f}}(w) \vdash F * P_f(w),
\qquad
\forall ret\in Ret_f,\;F * Q_f(w,ret) \vdash Q_{E_{\sigma,f}}(w,ret).
$$

逐项看：

- `E_{σ,f}` 是状态 `σ` 下调用函数 `f` 的协议边。
- `P_E` 是这条边的调用前条件，`P_f` 是函数自身的前置条件。
- `⊢` 表示逻辑蕴含。第一个蕴含要求协议边允许的调用，确实能满足函数所要求的条件。
- `Q_f` 是函数契约的后置条件，`Q_E` 是协议允许的返回结果与后继状态。
- `F` 是调用期间保持不变的资源。例如查询链表 `p` 时，另一条链表 `q` 的所有权应被保留。
- 第二个蕴含要求函数返回后，函数契约加上保留下来的 `F`，足以推出协议声明的返回分支。

这公式能抓住链表契约过弱的问题。假设 `push` 只保证“返回后有某条合法链表”，那么函数体证明可以成功。但协议若承诺结果是 `v :: xs`，第二个蕴含无法从任意合法链表推出这个精确关系，逐边证明就会失败。此时要补强 `push` 契约，再证明函数实现满足新契约。

[![式（9）　逐边契约的两项蕴含义务](../assets/papers/accord-assurance/eq9.png)](../assets/papers/accord-assurance/eq9.png)

*式（9）　逐边契约的两项蕴含义务（原文第 9 页）。*

## 4. 定理 11：从单步保证得到调用序列安全

论文把一次抽象协议运行记为 `r`，把客户端实际执行记为 `π`。如果 `π` 确实按 `r` 调用了库、每步提供要求的参数与资源，并维持下一次调用所依赖的状态，那么逐边证明可沿调用序列归纳：当前调用前持有协议状态，边证明推出函数前置条件，函数体证明保障该次执行安全，函数后置条件再恢复后继协议状态。

定理写成：

$$
\operatorname{ValidRun}_P(r) \land \operatorname{Realizes}_P(\pi,r)
\Longrightarrow \operatorname{Safe}_L(\pi).
$$

`ValidRun_P(r)` 表示调用序列是协议允许的；`Realizes_P(π,r)` 表示这段真实执行满足协议对参数、借入资源和状态保持的要求；`Safe_L(π)` 表示库调用没有发生 VST/Clight 模型覆盖的运行时错误。这个结论依赖每个函数体满足其契约、每条启用的协议边通过上述蕴含证明，以及已披露的外部函数假设。

[![式（10）　定理 11 的安全性结论](../assets/papers/accord-assurance/eq10.png)](../assets/papers/accord-assurance/eq10.png)

*式（10）　定理 11 的安全性结论（原文第 10 页）。*

第11页的图 5 解释了安全性与需求符合性之间的差别。机器证明的是协议接纳的执行都安全，即 `Π_P ⊆ Π_S`。需求本来允许的执行是否都被协议接纳，即 `Π_R ⊆ Π_P`，仍须人审查。作者还构造一条覆盖每个接口、每一步资源条件可满足的见证，排除协议空洞成立，但这不自动证明它覆盖了所有预期用法。

[![图 5　协议覆盖的执行和需求预期的执行](../assets/papers/accord-assurance/fig5.png)](../assets/papers/accord-assurance/fig5.png)

*图 5　协议覆盖的执行和需求预期的执行（原文第 11 页）。*

## 5. Accord 的工作流如何生成这些证明

Accord 先从需求和调用关系分析“调用者能提供什么、后续需要什么”，再形成自然语言契约与调用状态描述，交由人审查。随后它生成 Rocq 规格和候选协议，证明函数体及协议边。证明失败后，系统区分缺少证明技巧、契约表达不足和实现缺陷。最后重新构建证明并审计外部假设，再由人确认形式化内容是否符合需求。

[![图 6　Accord 的两阶段工作流](../assets/papers/accord-assurance/fig6.png)](../assets/papers/accord-assurance/fig6.png)

*图 6　Accord 的两阶段工作流（原文第 12 页）。*

## 6. 实验结果说明了什么

论文在 6 个基准家族、7 个实现上构造了保障论证。表 1 汇总 259 个函数体证明，5 个实现还构造了接口协议，共覆盖 52 个接口。额外的功能正确性验证出现在一个红黑树实现和 ML-DSA-65 的选定内部过程。`259/259` 是函数体覆盖数量，不表示所有功能属性都得到证明。

[![表 1　验证范围、证明数量与成本](../assets/papers/accord-assurance/table1.png)](../assets/papers/accord-assurance/table1.png)

*表 1　验证范围、证明数量与成本（原文第 16 页）。*

证明阶段是主要成本来源。表 2 把 Accord 与通用 OpenCode 基线放在同一 SHA-256/224 模块上比较。两个基线分别完成 11/25 和 19/25 个函数体，Accord 完成 25/25 并提交完整证据包。Accord 使用了更多机器时间和 token，且本实验没有提供同等预算下的消融比较，因此结果展示的是本次整套工作流的交付完成度，不能单独量化接口协议的贡献。

[![图 7　不同阶段与函数的证明成本](../assets/papers/accord-assurance/fig7.png)](../assets/papers/accord-assurance/fig7.png)

*图 7　不同阶段与函数的证明成本（原文第 17 页）。*

[![表 2　SHA 模块上的三组对照](../assets/papers/accord-assurance/table2.png)](../assets/papers/accord-assurance/table2.png)

*表 2　SHA 模块上的三组对照（原文第 18 页）。*

图 8 的历史 SLH-DSA 缺陷说明协议审查为什么重要。设置缓冲区的契约提出“先设算法”的调用限制。审查者追问这条限制背后的原因后，发现缓冲区长度与算法参数可能失去同步，导致后续越界读取。机器证明可以验证“遵守这条限制就安全”，但必须由人判断：这真是调用者的责任，还是实现本应处理的情况？

[![图 8(b)　缓冲区接口契约中的前置条件](../assets/papers/accord-assurance/fig8b.png)](../assets/papers/accord-assurance/fig8b.png)

*图 8(b)　缓冲区接口契约中的前置条件（原文第 18 页）。*

附录表 3 列出各组实验的硬件和工具链配置。

[![表 3　实验环境与基准分配](../assets/papers/accord-assurance/table3.png)](../assets/papers/accord-assurance/table3.png)

*表 3　实验环境与基准分配（原文第 34 页）。*

## 7. 这篇论文真正形式化了什么

Accord 把“上一次调用留下的状态是否足以支持下一次调用”写成数学对象：状态解释连接抽象对象与真实内存，协议边规定调用条件和后继分支，逐边蕴含证明连接函数契约与协议，定理 11 再沿有效运行归纳出安全性。

因此，接口协议的作用不是替人决定需求，而是把跨接口的假设、资源和承诺变成可检查的证明义务。机器能证明已声明的组合是否成立，也能发现函数契约不足；协议是否漏掉真实用户需要的组合，仍然需要对照设计意图审查。

## 原论文

Haokun Li 等，*Function Contracts and Beyond: Machine-Checked Assurance Cases for Conformance of C Libraries to Their Requirements*，2026。本文中的原图、原表和公式均取自论文原页。
