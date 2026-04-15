# Schedule-Contingent Pricing for Autonomous Mobility-on-Demand

## 自动驾驶按需出行的调度条件定价

**Working Title:** "Why Per-Trip Pricing Fails for AMoD: Schedule-Contingent Pricing and Fleet Investment"

**Date:** April 2026
**Status:** Research plan — ready for stylized model development

---

## 目录

1. [核心论点](#1-核心论点)
2. [经济学基础 Ride-Hailing vs AMoD](#2-经济学基础-ride-hailing-vs-amod)
3. [The Spectrum 从 Per-Trip 到 Full Ownership](#3-the-spectrum)
4. [与 Yan 2026 的对标与差异化](#4-与-yan-2026-的对标与差异化)
5. [Stylized Model Setup](#5-stylized-model-setup)
6. [核心定理目标](#6-核心定理目标)
7. [论文结构](#7-论文结构)
8. [竞争文献与定位](#8-竞争文献与定位)
9. [数值实验设计](#9-数值实验设计)
10. [Open Questions and Next Steps](#10-open-questions-and-next-steps)
11. [从旧方案中保留的有用元素](#11-从旧方案中保留的有用元素)

---

## 1. 核心论点

### 一句话

Per-trip pricing 是 ride-hailing 时代的产物，它在 AMoD 中系统性地失败。不是因为 AV 太贵，而是因为 per-trip 定价下需求不可预测性与资本密集度的组合创造了一个结构性困境。Schedule-contingent pricing 通过把需求不确定性转化为可调度的承诺，从根本上改变了成本结构。

### 核心研究问题

Given AMoD's cost structure (high fixed, low marginal) and control structure (direct vehicle dispatch), what is the profit-maximizing demand composition between committed/scheduled users and flexible/walk-in users, and how does it depend on system parameters?

### 三个子问题

| 问题 | 对应变量 |
|---|---|
| AMoD 平台应该以什么比例获取 scheduled vs flexible 需求 | Demand composition alpha = Ns / (Ns + Nf) |
| Fleet size 和 pricing menu 如何联合优化 | (ps, pf, K) |
| 什么条件下 AMoD 能从私家车市场抢份额 | Regime analysis over Cv |

---

## 2. 经济学基础 Ride-Hailing vs AMoD

### 2.1 核心结构差异

Ride-hailing 和 AMoD 的本质区别不是技术层面的（有人 vs 无人驾驶），而是成本结构和控制权的联动变化。

| 维度 | Ride-hailing | AMoD |
|---|---|---|
| 控制权 | 间接（司机是 contractor，用 surge pricing 来激励） | 直接（vehicle 是资产，平台完全调度） |
| 成本结构 | 高边际成本（每趟付司机），低/无固定成本 | 高固定成本（fleet investment），低边际成本 |
| 自然定价 | Per-trip（因为边际成本主导，且无法给 contractor 承诺排班） | 这就是我们的研究问题 |
| 需求信息 | 完全随机（无法提前获取） | 可以通过 commitment 获取部分确定性 |
| 供给弹性 | 高（可以临时招募司机） | 低（fleet 是沉没投资） |

### 2.2 关键洞察

Ride-hailing 用 per-trip pricing 不是因为 per-trip 最优，而是因为在没有 direct control 的情况下 per-trip 是唯一可行的。你没法给 contractor 承诺固定排班，所以你也没法给用户承诺固定服务。

AMoD 移除了这个约束。你完全可以给用户承诺，因为你完全控制车辆。问题是：AMoD 平台应不应该利用这个新的控制权来改变定价结构？如果应该，应该改变多少？

### 2.3 Per-trip AMoD 是最差的组合

如果 AMoD 照搬 ride-hailing 的 per-trip 定价：
- 它继承了 ride-hailing 的需求不可预测性（没有任何提前信息）
- 同时增加了 fleet 资本负担（ride-hailing 不拥有车队，没有 buffer investment 问题）
- 结果：per-trip AMoD 比 ride-hailing 多了资本成本，但没有获得任何 ride-hailing 没有的优势

这解释了 Waymo 目前 per-trip 模式的 unit economics 困境。它本质上是用最昂贵的方式做 ride-hailing。

### 2.4 Airlines 类比

航空公司是 OR 最大的成功故事，因为它们同时控制供给和需求：设定价格、管理容量（座位）、安排排班，全部中央控制。这正是为什么 OR 技术（revenue management, scheduling optimization）在航空领域如此有效。

AMoD 具有相同的结构性质：
- 没有 driver agency。不需要激励司机 reposition，直接调度。
- 中央车队控制。每辆车都是公司资产。可以在个别行程上亏损。
- Pre-commitment 可能。Subscription 类似机票，卖的是未来合约不是即时服务。可以 overbooking/pooling。

---

## 3. The Spectrum

### 3.1 光谱框架

研究锚定在两个极端之间的一条光谱上：

- 左端（status quo）：Per-trip ride-hailing。一次一价。无承诺无保证。
- 右端：Tesla lease + FSD。无限使用，固定月费。本质上是私家车所有权但不拥有车。

研究问题：光谱中间的哪个位置对 AMoD 平台最有利？

### 3.2 卖 Token 的类比

订阅模式类似卖 LLM token（如 ChatGPT 20美元/月 vs 100美元/月）。用户买月度里程额度。关键行为洞察：用户不会精确计算使用量，他们买一个感觉够用的 tier，就像人们从 ChatGPT Plus 升级到 Pro 而不计算 token 数一样。

注意：Token-based 设计在数学上等价于 screening over a continuum of types。这会大幅增加复杂度，不放在第一篇论文中。第一篇用 two-type（scheduled vs flexible）足够。Token-based 可作为 extension 或第二篇论文。

### 3.3 alpha 作为设计变量

我们把 spectrum 上的位置形式化为 demand composition alpha：

- alpha = 0：纯 per-trip。所有需求随机到达，fleet 完全靠 stochastic buffer 覆盖。
- alpha = 1：纯 scheduled subscription。所有需求提前确定。Fleet sizing = deterministic scheduling。
- alpha in (0,1)：部分需求是 committed 的，部分是 walk-in。

alpha 是平台通过 pricing menu (ps, pf) 内生决定的设计变量，不是外生给定的。

---

## 4. 与 Yan 2026 的对标与差异化

### 4.1 Yan 真正做了什么

表面上 Yan 研究 shared ride pricing。实际上他的贡献是揭示了一个结构性困境：在 shared rides 中，成本取决于价格（通过 match rate），这导致：

1. 最优静态定价有 discontinuity（Proposition 1, Remark 1）
2. 实践中的迭代定价系统性地 overprice，甚至把平台逐出市场（Theorems 1-2）
3. Match-based pricing 不仅更赚钱，且同时降低用户支付（Proposition 3），即 altruistic 性质

关键：他不是声称找到最优算法，而是诊断了一个问题（为什么 shared rides 失败），然后提出一个机制来解决。论文的说服力来自对 status quo 失败原因的深刻分析。

### 4.2 我们的对标结构

| 要素 | Yan (Shared Rides) | 我们 (AMoD Schedule-Contingent) |
|---|---|---|
| 核心困境 | 成本取决于价格（via match rate） | 车队成本取决于需求的可预测性（via demand composition） |
| Status quo 的问题 | 静态定价后无法保证 match，成本不确定 | Per-trip 定价，需求完全不可预测，buffer 成本高 |
| 迭代定价的陷阱 | Overprices，需求下降，match rate 下降，成本上升，死亡螺旋 | Overprices，用户不来，pooling 差，成本上升，死亡螺旋 + over-investment（多了 capacity 维度） |
| 新机制 | 价格取决于 matching outcome（matched vs solo） | 价格取决于 commitment level（scheduled vs flexible） |
| Phase transition | 服务从可行到不可行 | 定价范式从 per-trip 到 subscription 的质变 |
| Altruistic property | Match-based 同时更赚钱且用户付更少 | Schedule-contingent 同时更赚钱且用户付更少 |

### 4.3 Yan 没有的，我们的核心差异化

差异 1 Capacity investment 决策。Yan 的 cost c 是外生的。我们的 fleet size K 是内生的投资决策，取决于 demand composition。这带来了 joint pricing + capacity investment 问题，Yan 里没有。

差异 2 需求的质而非量。Yan 中所有 demand 是同质的，lambda 越大越好。我们的 demand 有内生的异质性（scheduled vs flexible），同样数量的需求、不同的组成对应完全不同的车队成本。

差异 3 Scaling law 的质变。Yan 的 unit cost 以 O(1/lambda) 改善。我们的改善取决于 composition：
- All flexible: O(1/sqrt(N)) 改善
- All scheduled: 已经是最优，没有随 N 的改善空间
- Commitment 把问题从 stochastic capacity planning 变成 deterministic scheduling，这是质变不是量变

差异 4 Competition with car ownership。Yan 比较的是不同 pricing policies。我们还比较了 AMoD vs 私家车，一个完全不同的 competitor，有不同的 value proposition（guaranteed access）。

### 4.4 论文 punchline（区别于 Yan 的核心 insight）

The primary value of demand commitment in AMoD is not revenue predictability. It is demand predictability, which transforms fleet sizing from a stochastic buffer problem into a deterministic scheduling problem, fundamentally changing the cost structure.

Per-trip AMoD inherits ride-hailing's cost disadvantage (demand unpredictability) while adding fleet capital burden. It is the worst of both worlds. Schedule-contingent pricing resolves this by purchasing demand information through price discounts, converting stochastic capacity planning into deterministic scheduling.

---

## 5. Stylized Model Setup

### 5.1 需求侧

用户群体：总质量归一化为 1（连续质量模型）。每个用户有 WTP v ~ U[0,1] 和时间灵活性类型。

三种选择：

| 选项 | 用户做什么 | 平台做什么 | 对标 Yan |
|---|---|---|---|
| Scheduled（承诺） | 支付 ps，提前告知出发 slot | 确定性调度，无需 buffer | Matched rider |
| Flexible（灵活） | 支付 pf > ps，随机到达 | 需要 stochastic buffer | Unmatched rider |
| 不使用（开私家车） | 支付 c_own | 无 | 不转化 |

用户选择模型（简化）。用户根据 WTP v 选择：
- 选 scheduled 如果 v >= ps + delta（delta 是提前承诺的不便成本）
- 选 flexible 如果 v >= pf 但 v < ps + delta（或者不愿承诺）
- 选私家车/不使用 otherwise

在 v ~ U[0,1] 下这给出线性需求函数。具体的行为模型可以进一步简化或调整，关键是 Ns 和 Nf 是 (ps, pf) 的函数。

### 5.2 供给侧

| 符号 | 含义 | 说明 |
|---|---|---|
| K | Fleet size（决策变量） | 沉没投资，在观察需求之前决定 |
| Cv | 每辆 AV 的月度资本成本 | 含折旧保险维护停车 |
| c_op | 每次出行的运营成本 | 能源轮胎磨损，因无司机所以很低 |
| r | 每辆车在高峰时段的吞吐量 | r = floor(T / (tau + d)) |

### 5.3 时间结构与 Fleet Sizing

高峰时段 [0, T] 分为 r 个等长 slot。每个 slot 内一辆车服务一个用户。

Scheduled demand：每个 scheduled 用户提前告知 slot。平台做确定性调度。每个 slot 的 scheduled demand 是已知的，约 Ns/r（假设均匀分配或平台安排）。

Flexible demand：每个 flexible 用户在某个随机 slot 到达。Dj_flex ~ Binomial(Nf, 1/r)。

Fleet sizing（chance constraint）：

K(Ns, Nf) = (Ns + Nf)/r + z_{1-epsilon/r} * sqrt(Nf * (r-1)) / r

关键结构：Buffer 只取决于 Nf。Scheduled users 不贡献 stochastic buffer。

### 5.4 利润函数

Pi(Ns, Nf) = Ns * ps(Ns, Nf) + Nf * pf(Ns, Nf) - Cv * K(Ns, Nf) - (Ns + Nf) * c_op

或者等价地用 (ps, pf) 表示（通过需求函数把 Ns, Nf 写成 ps, pf 的函数）。

### 5.5 有效单位成本

Scheduled user 的边际车队成本：
d(Cv * K)/dNs = Cv / r （常数）

Flexible user 的边际车队成本：
d(Cv * K)/dNf = Cv/r + z * Cv * sqrt(r-1) / (2r * sqrt(Nf))（递减但始终大于 scheduled）

Marginal buffer cost gap = 平台为获取信息愿意支付的价格：
Delta_MC = z * Cv * sqrt(r-1) / (2r * sqrt(Nf))

### 5.6 与 Yan 模型的结构对比

| 要素 | Yan | 我们 |
|---|---|---|
| 系统状态 | 2-state Markov chain（0 or 1 rider waiting） | r slots，每 slot 的需求是 scheduled（确定）+ flexible（随机） |
| 成本函数 | c_bar(lambda) = (c/2)(1 + theta/(2lambda+theta))，decreasing in lambda | c_bar(Ns,Nf) = c_op + Cv/r + z*Cv*sqrt(r-1)/(r*sqrt(Nf))，decreasing in Nf |
| 决策变量 | lambda（conversion rate） | (ps, pf, K) 或等价地 (Ns, Nf, K) |
| Capacity | 无（cost c 外生） | K 是内生投资决策 |
| 正反馈 | 更多 rider -> 更高 match rate -> 更低成本 | 更多 scheduled users -> 更低 buffer -> 更低成本 |

---

## 6. 核心定理目标

### Theorem 1 Per-Trip Pricing 的最优解与 Phase Transition

对标 Yan 的 Proposition 1 + Remark 1。

当 ps = pf（per-trip，不区分 scheduled/flexible）时，最优转化率 lambda* 及其关于 Cv 的 phase transition。

- 存在临界 Cv_tilde，当 Cv > Cv_tilde 时 lambda* = 0（服务不可行）
- 在 Cv 接近 Cv_tilde 时存在 discontinuity

### Theorem 2 迭代定价的 Death Spiral

对标 Yan 的 Theorems 1-2。这是 paper 最有诊断力的部分。

形式化一个 iterative pricing + capacity planning algorithm：
1. 初始 per-trip 价格，估计成本（含 buffer），调价
2. 证明：此算法系统性地 overprice + over-invest
3. 原因：迭代定价假设 buffer 成本不变，但降价会增加需求、降低 per-user buffer 成本

在 AMoD 中这比 Yan 更险恶，因为涉及沉没的 capacity investment：
- Pricing spiral: 高价 -> 少需求 -> buffer 占比更高 -> 单位成本更高 -> 更高价
- Capacity spiral: 按高 buffer 估计投资 -> 被迫高价覆盖资本成本 -> 进一步抑制需求

### Theorem 3 Schedule-Contingent Pricing 的最优解

对标 Yan 的 Theorem 3。这是主要建设性结果。

最优 (ps*, pf*, K*) 的刻画。关键结构性质：

pf* - ps* = delta + Delta_MC(Nf*)

即最优灵活性溢价 = 承诺不便补偿 + 边际 buffer 成本差。

这是一个 incentive-compatible 的结果。用户的时间灵活性被精确地货币化了。平台通过价格折扣购买需求信息。

### Theorem 4 Regime Analysis（Cv 区间）

对标 Yan 的 Remark 1，但内涵不同。

存在三个 Cv 区间：

| Cv 区间 | 最优 alpha* | 经济含义 |
|---|---|---|
| 低 Cv | alpha* = 0（per-trip） | Buffer 成本可忽略，flexibility 更有价值 |
| 中 Cv | alpha* in (0,1) | 定价范式转变点。AMoD subscription 的 sweet spot |
| 高 Cv | alpha* 高但市场萎缩 | 需要最大化 commitment 来降低成本，但市场规模受限 |

关键：alpha* 从 0 跳变到正值的临界点 Cv_crit 是一个 phase transition。在 Yan 中这是服务从可行到不可行，在我们这里是定价范式从 per-trip 到 subscription 的质变。

更深的 insight：Cv 越高 alpha* 越大。AV 越贵，平台越应该推 subscription/commitment。

### Theorem 5 Altruistic Property

对标 Yan 的 Proposition 3。

在中间 Cv 区间，schedule-contingent pricing 同时实现：
- 平台利润更高
- 用户平均支付更低

原因：commitment 减少了 buffer，成本节省大于价格歧视带走的消费者剩余。

### Theorem 6 Competition with Car Ownership

Yan 没有的新结果。

AMoD subscription 能抢占私家车市场当且仅当：
Cv < r * (c_own - delta - c_op) * f(alpha*)

其中 f(alpha*) 是关于最优 demand composition 的修正函数。

Managerial insight：
- Per-trip AMoD 的市场 = ride-hailing 市场的子集（因为更贵）
- Subscription AMoD 的市场 = 私家车替代市场（完全不同的 TAM，大一个数量级）
- AMoD 的市场规模取决于它选择光谱上的哪个位置

---

## 7. 论文结构

### 对标 Yan 的五段式但有自己的 twist

| Section | 内容 | 对标 Yan |
|---|---|---|
| 1 Introduction | Waymo/Cruise 的 per-trip 困境，ride-hailing vs AMoD 结构差异，建模空白 | Yan 的 Figure 1（Chicago 数据） |
| 2 Literature Review | AMoD pricing, MaaS bundle, RM overbooking, fleet sizing | Yan Section 2 |
| 3 Stylized Model | 单市场 two-type users joint pricing + fleet sizing | Yan Section 3.1 |
| 3.1 Per-trip pricing (status quo) | Theorem 1 (最优 + phase transition) + Theorem 2 (迭代定价 death spiral) | Yan Prop 1 + Thm 1-2 |
| 3.2 Schedule-contingent pricing | Theorem 3 (最优解) + Theorem 4 (regime analysis) + Theorem 5 (altruistic) | Yan Thm 3 + Props 2-3 |
| 3.3 Competition with ownership | Theorem 6 | 新 |
| 4 Numerical Study | NYC taxi data calibration policy comparison | Yan Section 4 |
| 5 Conclusion | Managerial insights for AMoD operators | Yan Section 5 |

### 关键写作原则（from Yan and Albert）

1. 用现实痛点驱动：不从我们解一个优化问题开始，而从为什么 Waymo 的 unit economics 不好开始
2. 简化模型到完整刻画：最简模型捕捉核心 tradeoff，先 closed-form 再 numerical
3. 不 claim 最优：分析 status quo 的 pitfall，展示一个结构性更好的机制
4. 每个比较是结构性的：在什么条件下 A 优于 B，不是 A 比 B 好百分之几
5. Proof-based interpretation（from Albert）：证明结构性质，不是讨论数值结果

---

## 8. 竞争文献与定位

### 8.1 最直接的竞争者

| 论文 | 和我们的关系 | 关键区别 |
|---|---|---|
| Yan, Yan and Shen (2026) OR | 结构模板 | 他们做 matching pricing for shared rides。我们做 commitment pricing for AMoD。他们没有 capacity investment |
| Xiao and Kang (2025) Service Science | Service Bundle Sizing and Pricing for Mobility Services | 他们做 bundle sizing + pricing with elastic demand。但没有 screening/incentive compatibility，没有 commitment vs flexibility 的 tradeoff |
| Freund, Lobel and Zhao (2025) MSOM | On the Supply of AVs in Platforms | 他们研究 AV 在平台中的 supply chain misalignment（IC vs platform）。我们的 setting 是 pure AMoD（无 IC） |
| Schiffer et al. (2022) TRC | Business Class for AMoD | Service-level contracts for AMoD。但仍在 on-demand 范式内。我们的新意是从 trip-based 到 subscription-based |
| Chow et al. (2018) TRC | Fractionally Owned AV Fleet Sizing | 时间段拍卖。最接近我们但框架是 auction 不是 subscription |

### 8.2 支撑性文献

| 论文 | 我们借鉴什么 |
|---|---|
| Banerjee, Johari and Riquelme (2015) ACM EC | 静态 vs 动态定价的鲁棒性分析 |
| Bimpikis, Candogan and Saban (2019) OR | 需求平衡性决定利润。我们的时间平衡性类比 |
| Zhang, Jacquillat, Wang and Wang (2023) MS | 顾客灵活性作为设计杠杆，对应我们的 flexible tier |
| Vazifeh et al. (2018) Nature | Fleet size 理论下界 K_det = N/r |
| Wei, Vaze and Jacquillat (2022) TS | 双层优化 + 模式竞争框架 |

### 8.3 我们的文献定位 Gap Statement

| 维度 | 已有文献 | 本文 |
|---|---|---|
| 需求模型 | Random per-trip arrivals | Endogenous mix of scheduled + flexible |
| 定价决策 | Price level | Pricing menu (schedule-contingent) |
| 成本结构 | Exogenous per-trip cost | Endogenous fleet investment (high fixed low marginal) |
| 优化 | Max profit given cost | Joint pricing + capacity investment |
| 竞争对手 | Other ride modes | Car ownership (access guarantee) |
| 核心机制 | Demand density lowers cost | Demand predictability lowers cost |

---

## 9. 数值实验设计

### 9.1 数据来源

- NYC Yellow Cab 或 Chicago TNP 数据（公开）：估计 G(.) 出发时间分布、tau 出行时长、d 调度时间
- 校准 r：从平均出行 + 调度时间计算吞吐量
- AV 成本估计：来自行业报告（Waymo Cruise 公开数据）
- 敏感性分析：对 (Cv, epsilon, delta, r) 做参数扫描

### 9.2 输出表格（对标 Yan 的 Table 2）

| 指标 | Per-trip (status quo) | Schedule-contingent | 私家车 |
|---|---|---|---|
| 平台利润率 | | | n/a |
| 用户月度支付 scheduled | n/a | | |
| 用户月度支付 flexible | | | |
| Fleet size | | | |
| Fleet utilization | | | |
| Buffer 占比 | | | |
| alpha（scheduled 比例） | 0 | | n/a |

### 9.3 关键图表

1. alpha* vs Cv：展示 phase transition（从 alpha* = 0 跳到正值）
2. 利润 landscape over (ps, pf) for fixed Cv
3. Regime diagram over Cv：per-trip 占优、subscription 占优、不可行
4. Death spiral illustration：迭代定价路径 vs 最优
5. Altruistic property：用户支付 vs 平台利润的 Pareto 比较
6. 与私家车竞争边界：Cv vs c_own space

---

## 10. Open Questions and Next Steps

### 10.1 需要尽快解决的建模问题

- 用户选择模型的微观基础：用户选 scheduled vs flexible 的行为模型需要简洁但合理。可能的方案：(a) 时间灵活性类型 gamma，(b) 直接用 commitment disutility delta 作为 reduced form，(c) 所有用户都可以选任意一个只取决于价格差，最简但可能缺乏微观基础
- Scheduled demand 的分配：scheduled users 的 slot 分配是他们自选的还是平台分配的？如果自选，分配也是随机的（但提前已知）。如果平台分配，可以做到完美均匀。这影响 fleet sizing 的公式
- 利润函数的一阶条件：需要推导并验证 closed-form 可行性（sqrt(Nf) 项使问题非标准）

### 10.2 中期工作

- 证明 Theorem 2（迭代定价 convergence + overpricing），需要形式化 iterative algorithm
- 验证 phase transition 的精确条件
- 数值实验的 data pipeline

### 10.3 长期或后续论文

- Token-based menu design（screening over continuum of types）
- 空间维度（density-based production function，如 Albert 建议）
- 动态 pricing + real-time fleet control（Layer 3）
- 多平台竞争或 platform entry game

### 10.4 协作与时间线

| 阶段 | 内容 | 时间 |
|---|---|---|
| Phase 1 | Stylized model 利润函数推导 + 一阶条件 + closed-form 验证 | 4-6 weeks |
| Phase 2 | Theorems 1-5 的完整证明 | 6-10 weeks |
| Phase 3 | Numerical study NYC data | 4-6 weeks |
| Phase 4 | 写作 + 投稿 | 4-6 weeks |
| 总计 | | 5-7 months |

---

## 11. 从旧方案中保留的有用元素

以下来自之前的 Direction A Paper Plan 和 Meeting Notes，在新框架中仍然有用。

### 11.1 Pooling Ratio 公式（保留）

Phi(N) = N / K*(N) = r / (1 + z * sqrt((r-1)/N))

仍然是核心数学工具。但在新框架中 N 被分解为 Ns + Nf，且 buffer 只取决于 Nf。

### 11.2 AWS 超卖类比（保留作为 Introduction 素材）

如果 100 个通勤者出发时间足够分散，远不需要 100 辆车。这个 pooling 效果取决于需求的时间分散程度。但 commitment 可以让平台主动安排分散程度（scheduled users 可以被平台分配到不同 slot），这是 per-trip 模式做不到的。

### 11.3 Value of Scheduling Information（保留可能成为 extension）

K*(alpha) = N/r + z * sqrt(N * (1-alpha) * (r-1)) / r

VoS(alpha) = z * sqrt(N * (r-1)) / r * (1 - sqrt(1-alpha))

VoS 关于 alpha 递增且凹。前 20% 的 scheduling information 价值不成比例地高（约 10.6% fleet savings）。

### 11.4 双层定价的基本思路（已融入新框架）

旧方案中的 Tier A（guaranteed）和 Tier B（flexible）的思路已融入 scheduled vs flexible 框架。关键改进：新框架明确了这是一个 information purchase 而不仅仅是 service differentiation。

### 11.5 与私家车竞争的阈值条件（保留成为 Theorem 6）

旧方案中 Cv < r * (c_own - beta*W - c_op) 的基本结构保留，但在新框架中需要用 alpha* 修正。

### 11.6 三层分解 from Albert（指导整体研究 scope）

- Layer 1（宏观系统描述）：本文的 stylized model 对应 Layer 1
- Layer 2（运营商规划）：本文的优化结果对应 Layer 2
- Layer 3（实时调度）：明确 defer 到后续工作

Albert 的判断仍然成立：最有价值的贡献不是解优化问题，而是理解系统。这也是为什么 paper 的核心应该是 diagnostic results（Theorems 1-2），而不仅仅是 constructive results（Theorems 3-5）。

### 11.7 Meeting Notes 中其他值得保留的 idea

不要用 logit 做需求模型（from Albert）：logit 使一切非线性且不可解。用 production function 或 supply-demand 框架。在 stylized model 中我们用均匀分布 + 线性需求，这已经足够。

车队规模只通过 waiting time 影响用户：不需要直接建模 K，而是建模 K 通过 service quality（waiting time / reliability）对需求的影响。在 stylized model 中我们用 SLA violation probability epsilon 来刻画这一点。

宏观尺度建模：不要建模个体乘客，建模密度和分布。一两个用户不能改变系统（碳积分的警示：个体行为激励在规模不匹配时失效）。

---

## 附录 Key References

1. Yan, C., Yan, J., and Shen, Y. (2026). Pricing Shared Rides. Operations Research.
2. Xiao, Q. and Kang, J.E. (2025). Service Bundle Sizing and Pricing for Mobility Services. Service Science.
3. Freund, D., Lobel, I., and Zhao, J. (2025). On the Supply of Autonomous Vehicles in Platforms. MSOM.
4. Banerjee, S., Johari, R., and Riquelme, C. (2015). Pricing in Ride-Share Platforms. ACM EC.
5. Bimpikis, K., Candogan, O., and Saban, D. (2019). Spatial Pricing in Ride-Sharing Networks. Operations Research.
6. Zhang, W., Jacquillat, A., Wang, K., and Wang, S. (2023). Routing Optimization with Vehicle-Customer Coordination. Management Science.
7. Vazifeh, M.M., et al. (2018). Addressing the Minimum Fleet Problem. Nature.
8. Wei, K., Vaze, V., and Jacquillat, A. (2022). Transit Planning Under Ride-Hailing Competition. Transportation Science.
9. Schiffer, M. et al. (2022). A Business Class for AMoD. Transportation Research Part C.
10. Chow, J. et al. (2018). Fractionally Owned AV Fleet Sizing. Transportation Research Part C.
