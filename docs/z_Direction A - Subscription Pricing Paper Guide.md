# Selling Access, Not Trips / 卖"出行权"，不卖"单次出行"

## Subscription Pricing and Fleet Sizing for Autonomous Mobility Platforms
## 自动驾驶出行平台的订阅定价与车队规模优化

---

## 目录 Table of Contents

1. [核心研究问题 Core Research Question](#1-核心研究问题-core-research-question)
2. [从已有论文中学什么 What to Learn from Existing Papers](#2-从已有论文中学什么-what-to-learn-from-existing-papers)
3. [模型设定与符号详解 Model Setup & Notation](#3-模型设定与符号详解-model-setup--notation)
4. [Pooling模型（简化分析）The Pooling Model](#4-pooling模型简化分析-the-pooling-model)
5. [平台优化 Platform Optimization](#5-平台优化-platform-optimization)
6. [核心定理 Core Theorems](#6-核心定理-core-theorems)
7. [扩展 Extensions](#7-扩展-extensions)
8. [数值实验设计 Numerical Study Design](#8-数值实验设计-numerical-study-design)
9. [论文写作质量清单 Paper Framing & Quality Checklist](#9-论文写作质量清单-paper-framing--quality-checklist)
10. [贡献声明 Contribution Statement](#10-贡献声明-contribution-statement)

---

## 1. 核心研究问题 Core Research Question

### 问题是什么 The Problem

城市出行市场是碎片化的。网约车（ride-hailing）试图取代私家车，但失败了——家庭仍然看重私家车提供的 **guaranteed access（有保障的出行权）**。

Urban mobility is fragmented. Ride-hailing tried to replace private car ownership but failed — households still value the **guaranteed access** that ownership provides.

简单说 In simple words：
- **买车 Car ownership** = 卖的是"一连串随时可用的出行" sells a *chain of trips on demand*
- **网约车 Ride-hailing** = 卖的是"一次一次的出行，没有保障" sells *individual trips with no guarantee*

### 机会是什么 The Opportunity

自动驾驶车辆（AV）带来一种新商业模式：**订阅制出行（subscription-based mobility）**。

AVs enable a new business model: **subscription-based mobility**.

不是卖单次出行，而是卖 **可靠的、重复的出行权** —— 每月付费，平台保证在约定时间窗口内派车。

Instead of selling trips, the platform sells **reliable, recurring access** — a monthly fee in exchange for a guaranteed service window.

因为AV完全由平台中央调度（没有司机的战略行为），平台可以最优地安排和调度车队。

Because AVs are centrally controlled (no driver strategic behavior), the platform can schedule and route the fleet optimally.

### 三个核心问题 Three Core Questions

| 问题 Question | 对应变量 Variable |
|---|---|
| 车队需要多少辆车？How many vehicles? | 车队大小 Fleet size $K$ |
| 月费应该定多少？What monthly fee? | 订阅价格 Subscription price $p_{sub}$ |
| 什么条件下订阅比单次叫车和私家车更好？When does subscription win? | 对 $C_v$ 的区间分析 Regime analysis over $C_v$ |

### 核心经济逻辑：AWS类比 Key Economic Logic: AWS Analogy

如果100个通勤者的出发时间足够分散，远远不需要100辆车就能服务他们所有人。这就是 **统计多路复用（statistical multiplexing）** —— 和云计算的超卖（oversubscription）原理一样。不是每个用户同时都在用，所以总容量（capacity）可以远小于用户数。

If 100 commuters' departure times are sufficiently spread out, far fewer than 100 vehicles can serve all of them. This is statistical multiplexing — the same principle behind cloud computing's oversubscription.

**Pooling Ratio（共享比率）** $\Phi = N/K$ 衡量每辆AV替代多少辆私家车。

The **pooling ratio** $\Phi = N/K$ measures how many private cars one AV replaces.

---

## 2. 从已有论文中学什么 What to Learn from Existing Papers

### 2.1 Yan, Yan & Shen (2026) — "Pricing Shared Rides," *Operations Research*

**为什么这是主要模板 Why this is the primary template:**

这篇是结构上最接近的类比。Yan研究拼车定价；我们研究订阅出行定价。两者共享同一个经济引擎：**需求密度降低单位成本（demand density reduces unit cost）**。

This paper is the closest structural analog. Yan studies pricing for shared rides; we study pricing for subscribed access. Both share the same economic engine: *demand density reduces unit cost*.

**具体对应 Specific parallels:**

| 要素 Element                    | Yan的做法 Yan's Approach                                                         | 我们的对应 Our Analog                                                                                |
| ----------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **问题动机 Motivation**           | "为什么拼车一直失败？"（Figure 1：芝加哥数据中拼车匹配率持续下降）"Why do shared rides keep failing?"     | "为什么网约车没能替代私家车？"（40%空驶率，每次都要付费的心理负担）"Why did ride-hailing fail to replace car ownership?"       |
| **简化模型 Stylized model**       | 单OD对，2状态马尔可夫链，Poisson到达，指数停留时间 Single OD pair, 2-state Markov chain           | 单一高峰时段，每时段二项分布需求，正态近似 Single peak period, binomial demand per slot                              |
| **转化率 Conversion rate**       | $\lambda = 1 - p$（均匀WTP）uniform WTP                                           | $\lambda = 1 - p_{sub} - \beta W$（均匀WTP + 服务不便）uniform WTP + service disutility                 |
| **单位成本函数 Unit cost**          | $\bar{c}(\lambda)$：关于 $\lambda$ 递减（匹配率更高）decreasing (higher match rate)       | $\bar{c}(\lambda)$：关于 $\lambda$ 递减（pooling更好）decreasing (better pooling)                        |
| **核心机制 Core mechanism**       | 更多乘客 → 更高匹配率 → 更低成本 More riders → higher match rate → lower cost              | 更多订阅者 → 更好的需求池化 → 更低成本 More subscribers → better pooling → lower cost                           |
| **相变 Phase transition**       | 成本 $c$ 超过阈值时，最优 $\lambda^*$ 跳到0 When $c$ exceeds threshold, $\lambda^* \to 0$ | $C_v$ 超过 $\tilde{C}_v$ 时，最优 $\lambda^*$ 跳到0 When $C_v$ exceeds $\tilde{C}_v$, $\lambda^* \to 0$ |
| **"漂亮的数学结果" Impressive math** | 匹配定价的闭式解比静态定价更简单（Theorem 3）Match-based pricing has simpler closed form        | 灵活层折扣恰好等于边际车队成本节省（Theorem 4）Flexible discount = marginal fleet savings                          |
| **机制比较 Mechanism comparison** | 静态 → 迭代 → 匹配定价 Static → iterative → match-based                               | 单次 → 单层订阅 → 双层订阅 Per-trip → single-tier → two-tier subscription                                 |

**要复制的论文结构 Paper structure to replicate:**

1. **Introduction 引言**: 现实痛点 → 数据证据 → 建模空白 Real-world pain point → data evidence → modeling gap
2. **Stylized model 简化模型** (单OD/时段 single OD/period): 完整闭式解 Complete closed-form characterization
3. **General model 一般模型** (网络/多时段 network/multi-period): 计算方法 + 验证结构性结论 Computational approach + structural insights verified
4. **Numerical study 数值实验**: 真实数据校准，跨政策比较 Real data calibration, comparison across policies
5. **Conclusion 结论**: 对平台运营者的管理洞察 Managerial insights

### 2.2 Banerjee, Johari & Riquelme (2015) — "Pricing in Ride-Share Platforms," *ACM EC*

**核心教训 Key lesson: 静态 vs 动态定价的鲁棒性 Static vs. dynamic pricing robustness.**

他们证明静态定价在吞吐量上接近最优，但动态定价的主要优势是 **鲁棒性（robustness）** —— 对参数估计误差的容忍度高。

They show static pricing achieves near-optimal throughput, but dynamic pricing's main advantage is **robustness** — tolerance to parameter estimation errors.

在我们的背景下 In our context: 设计良好的订阅层结构可能比单一订阅价格对需求预测误差更鲁棒。A well-designed subscription tier structure may be more robust to demand forecast errors.

**技术教训 Technical lesson:** 他们的排队模型把市场分为"供给瓶颈"（低价时）和"需求瓶颈"（高价时）两个区间。我们的模型有类似的区间结构：低 $C_v$ 时瓶颈是获取需求；高 $C_v$ 时瓶颈是车队成本。

Their queueing model decomposes the market into supply-bottleneck (low price) and demand-bottleneck (high price) regimes. Our model has a similar structure: at low $C_v$, the constraint is demand; at high $C_v$, the constraint is fleet cost.

### 2.3 Bimpikis, Candogan & Saban (2019) — "Spatial Pricing in Ride-Sharing Networks," *Operations Research*

**核心教训 Key lesson: 需求的"平衡性"决定利润潜力 Demand "balance" determines profit potential.**

他们发现需求模式在空间上的平衡性是网络利润的关键决定因素。

They identify that the *balance* of demand patterns across locations is the key determinant of profitability.

对我们的模型 For our model: **时间上的平衡性**（出发时间的分散程度，即 $G(\cdot)$）是pooling效率的关键。所有人都8点出发的网络就像Bimpikis的不平衡空间网络——很难高效服务。

The *temporal balance* (how spread out departure times are, captured by $G(\cdot)$) is the key determinant of pooling efficiency.

### 2.4 Zhang, Jacquillat, Wang & Wang (2023) — "Routing Optimization with Vehicle-Customer Coordination," *Management Science*

**核心教训 Key lesson: 顾客灵活性作为设计杠杆 Customer flexibility as a design lever.**

他们证明让乘客步行到附近的接驳点可以显著提升路由效率。这直接对应我们的 **Tier B（灵活层）** 设计：接受更大时间窗口的用户给平台更多调度自由，减少车队需求。

They show allowing passengers to walk to pickup points improves routing efficiency. This maps directly to our **Tier B (Flexible)** design: users accepting wider windows give the platform more scheduling freedom.

### 2.5 Vazifeh, Santi, Resta, Strogatz & Ratti (2018) — "Addressing the Minimum Fleet Problem," *Nature*

**核心教训 Key lesson: 车队规模的理论下界 Theoretical fleet size lower bound.**

他们计算了在不延误任何乘客的前提下服务所有出行请求所需的最少车辆数。这给出了我们的 **确定性基线（deterministic baseline）**: $K_{det} = N/r$。我们的模型在此基础上增加了 **随机性缓冲（stochastic buffer）** 来保证SLA。

They compute the minimum vehicles needed to serve all requests without delay. This is our **deterministic baseline**: $K_{det} = N/r$. Our model adds the **stochastic buffer** to guarantee SLA.

### 2.6 Wei, Vaze & Jacquillat (2022) — "Transit Planning Under Ride-Hailing Competition," *Transportation Science*

**核心教训 Key lesson: 双层优化 + 模式竞争 Bi-level optimization with mode competition.**

他们的框架在上层优化公交调度，下层建模用户在公交和网约车之间的选择均衡。我们的 **Theorem 3**（与私家车竞争）有同样的双层结构。

Their framework optimizes transit (upper level) while modeling user mode choice equilibrium (lower level). Our **Theorem 3** has the same bi-level structure.

**写作教训 Framing lesson:** 他们围绕政策相关问题定位论文。我们也应该围绕：**什么条件下订阅AV能取代私家车？Under what conditions can subscription AV replace car ownership?**

### 2.7 Miller & How (2017) — "Demand Estimation and Chance-Constrained Fleet Management," *IEEE IROS*

**核心教训 Key lesson: 不确定性下的机会约束车队规划 Chance-constrained capacity planning.**

他们用贝叶斯需求估计 + 机会约束做车队调度。我们的车队规模公式 $K^*(N) = N/r + z_{1-\epsilon/r} \cdot \sqrt{N(r-1)}/r$ 就是一个机会约束公式。

Our fleet sizing formula is exactly a chance-constrained formulation. Their work validates this approach.

### 2.8 Schiffer et al. (2022) — "A Business Class for AMoD," *Transportation Research Part C*

**核心教训 Key lesson: 最接近的已有工作 Closest existing work.**

他们为AMoD系统建模不同用户类别和服务质量合约。**关键区别 Critical difference:** 他们仍在on-demand范式内。我们的新意是从 *trip-based, on-demand* 转向 *subscription-based, scheduled* 需求。

They model service-level contracts for heterogeneous users. **Critical difference:** they remain in the on-demand paradigm. Our novelty is the shift to *subscription-based, scheduled* demand.

### 2.9 Chow et al. (2018) — "Fractionally Owned AV Fleet Sizing," *Transportation Research Part C*

**核心教训 Key lesson: 基于时间段的AV使用权 Time-slot-based access to AVs.**

他们建模用户购买未来时间段以保证AV服务。这最接近我们的想法，但框架是时间段 **拍卖（auction）** 而非月度 **订阅（subscription）**。我们的框架（订阅作为与私家车竞争的出行权保障）更通用、更有商业意义。

Closest to our idea, but framed as time-slot **auctions** rather than monthly **subscriptions**. Our framing is more general and commercially relevant.

---

## 3. 模型设定与符号详解 Model Setup & Notation

### 3.1 需求侧 Demand Side

#### 用户群体 User Population

| 符号 Symbol | 含义 Meaning | 说明 Notes |
|---|---|---|
| $1$（归一化 normalized） | 潜在用户的总质量 Total mass of potential users | 连续质量模型；$N \in [0,1]$ 表示订阅的比例 Continuum model; $N$ = fraction who subscribe |

**为什么用连续质量 Why continuum?** 可以用微积分做优化。这是OR定价文献的标准做法（Yan、Banerjee、Bimpikis都这么做）。结果是关于比例的，无论城市实际有多少人都适用。

Allows calculus-based optimization. Standard in OR pricing literature. Results are about proportions, so they hold regardless of city size.

#### 出行需求 Travel Demand

| 符号 Symbol | 含义 Meaning | 例子 Example |
|---|---|---|
| $t_i$ | 用户 $i$ 想要出发的时间 User $i$'s desired departure time | 用户A想8:05出发，用户B想7:40出发 |
| $G(\cdot)$ | 出发时间的累积分布函数（CDF）CDF of departure times | $G(t) = P(t_i \leq t)$ |
| $g(\cdot)$ | 出发时间的概率密度函数（PDF）PDF of departure times | $g(t) = G'(t)$；均匀分布下 under uniform: $g(t) = 1/T$ |
| $[0, T]$ | 高峰时段 Peak period | $T = 120$ 分钟，对应7:00–9:00 |

**$G(\cdot)$ 的角色 The role of $G(\cdot)$:**

$G$ 刻画需求的 **集中度（concentration）**。这是决定pooling效率的最关键参数。

$G$ captures demand *concentration*. It is the most critical parameter for pooling efficiency.

- **点质量 Point mass**（$G$ = 8:00的delta函数）: 所有人同时出发 → 需要 $K = N$ 辆车 → $\Phi = 1$（和私家车一样）All depart simultaneously → $\Phi = 1$ (no better than ownership)
- **均匀分布 Uniform**（$G = U[0,T]$）: 需求最大程度分散 → $K \approx N/r$ → $\Phi \approx r$（每辆AV替代 $r$ 辆车）Demand maximally spread → $\Phi \approx r$
- **钟形分布 Bell-shaped**（现实情况 realistic）: $\Phi$ 在1和 $r$ 之间 Between 1 and $r$

**基础假设 Base case:** $G \sim U[0, T]$（均匀分布 uniform）。这给出最干净的闭式结果。鲁棒性检验用Beta或截断正态分布。Yields cleanest closed forms. Robustness checks use Beta or truncated normal.

#### 支付意愿 Willingness to Pay (WTP)

| 符号 Symbol | 含义 Meaning | 例子 Example |
|---|---|---|
| $v$ | 用户对月度通勤出行权的估值 User's monthly valuation for commute access | 外科医生 Surgeon: $v = \$800$/月; 自由职业者 freelancer: $v = \$100$/月 |
| $F(\cdot)$ | WTP的累积分布函数 CDF of WTP | $F(x) = P(v \leq x)$ |
| $\bar{v}$ | WTP的上界 Upper bound | 归一化为1 Normalized to 1 |

**和网约车文献的关键区别 Critical distinction from ride-hailing literature:**

在Yan的模型中，$v$ 是用户对 **单次出行** 的WTP。在我们的模型中，$v$ 是用户对 **月度出行权** 的WTP —— 即"每天有可靠的车来接我"值多少钱。这个重新定义使得订阅成为自然的产品。

In Yan's model, $v$ is WTP for a *single trip*. Here, $v$ is WTP for *monthly access* — the value of reliable daily transportation. This reframing makes subscription the natural product.

**基础假设 Base case:** $F \sim U[0, 1]$（均匀分布）。这给出 **线性需求函数** $N = 1 - p_{sub} - \beta W$，直接对应Yan的 $\lambda = 1 - p$。Gives a **linear demand function**, directly paralleling Yan's $\lambda = 1 - p$.

**独立性假设 Independence assumption:** $v$ 和 $t_i$ 独立 ——  用户的WTP不取决于她何时通勤。大致合理（出发时间由工作安排决定，不由收入决定）。如果放松这个假设，会产生额外的tradeoff：高WTP用户的出发时间可能更集中，加剧高峰需求。

$v$ and $t_i$ are independent. Approximately true (departure time driven by work schedule, not income). Relaxing this creates an extra tradeoff.

### 3.2 供给侧 Supply Side

| 符号 Symbol | 含义 Meaning                                         | 例子 Example                                                                              |
| --------- | -------------------------------------------------- | --------------------------------------------------------------------------------------- |
| $K$       | 车队大小（决策变量）Fleet size (decision variable)           | 195辆 vehicles                                                                           |
| $C_v$     | 每辆AV的月度资本成本 Monthly capital cost per AV            | \$2,000/月 (含折旧、保险、维护、停车 includes depreciation, insurance, maintenance, parking)         |
| $c_{op}$  | 每次出行的运营成本 Operating cost per trip                  | \$5 (能源、轮胎磨损、过路费；因为没有司机所以低 energy, wear, tolls; low because no driver)                  |
| $\tau$    | 平均出行时长 Average trip duration                       | 15分钟 minutes                                                                            |
| $d$       | 平均调度/空驶时间 Average repositioning time (deadheading) | 5分钟 minutes                                                                             |
| $r$       | 每辆车在高峰时段的吞吐量 Vehicle throughput per peak period    | $r = \lfloor T/(\tau+d) \rfloor$；例如 e.g. $\lfloor 120/20 \rfloor = 6$ 次/车 trips/vehicle |

**为什么 $C_v$ 高而 $c_{op}$ 低 Why $C_v$ is high and $c_{op}$ is low:**

- AV是昂贵资产（每辆15万美元以上）。这使得车队利用率至关重要。AVs are expensive assets (\$150K+). Fleet utilization is critical.
- 没有司机，边际出行成本只有能源+磨损。这是和网约车的根本成本结构差异。Without a driver, marginal cost is just energy + wear.
- 如果AV很便宜，订阅就没意义了——给每人一辆就好。**订阅的价值恰恰来自AV很贵。** If AVs were cheap, subscription wouldn't matter. **Subscription's value comes precisely from AVs being expensive.**

**吞吐量 $r$ Throughput $r$:** 一辆AV在高峰时段能依次服务的最大用户数。这是pooling ratio $\Phi$ 的理论上限。在确定性极限（$N \to \infty$）下，$\Phi \to r$。

The max users one AV can serve sequentially during peak hours. This is the theoretical upper bound on $\Phi$. In the deterministic limit, $\Phi \to r$.

### 3.3 服务水平协议 Service Level Agreement (SLA)

| 符号 Symbol  | 含义 Meaning                                             | 例子 Example                            |
| ---------- | ------------------------------------------------------ | ------------------------------------- |
| $W$        | 服务时间窗口（半宽）Service window (half-width)                  | 10分钟：车辆在 $[t_i - 10, t_i + 10]$ 内到达   |
| $\epsilon$ | SLA违约容忍度 SLA violation tolerance                       | 0.05（95%准时保证 on-time guarantee）       |
| $z_\alpha$ | 标准正态分布的 $\alpha$ 分位数 Standard normal $\alpha$-quantile | $z_{0.95} = 1.645$；$z_{0.99} = 2.326$ |

**$W$ 和 $K$ 的tradeoff:**

- $W$ 越小 → 越接近私家车体验（$W=0$）→ 需要更大车队 Smaller $W$ → closer to car experience → larger fleet
- $W$ 越大 → 用户体验越差 → 车队可以更小 Larger $W$ → worse experience → smaller fleet
- 这就是 **可靠性（reliability）** 和 **效率（efficiency）** 之间的核心张力 Core tension between reliability and efficiency

### 3.4 用户选择模型 User Choice Model

每个用户选择效用最高的选项 Each user picks highest utility option:

| 选项 Option                      | 效用 Utility                                | 关键特征 Key Feature                                                           |
| ------------------------------ | ----------------------------------------- | -------------------------------------------------------------------------- |
| **买车 Own a car**               | $u_{own} = v - c_{own}$                   | 完美出行权 Perfect access（$W=0$, 100%可靠 reliable）                               |
| **订阅AV Subscribe to AV**       | $u_{sub} = v - p_{sub} - \beta W$         | 在窗口内保证 Guaranteed within window；$\beta$ = 每分钟窗口的不便系数 disutility per minute |
| **单次叫车 Per-trip ride-hailing** | $u_{trip} = v - p_{trip} \cdot n_{trips}$ | 无承诺、无保证 No commitment, no guarantee                                        |

| 符号 Symbol | 含义 Meaning | 例子 Example |
|---|---|---|
| $c_{own}$ | 月度拥车成本 Monthly car ownership cost | \$600/月 (车贷+保险+停车+油费 loan+insurance+parking+fuel) |
| $p_{sub}$ | 月度订阅价格（决策变量）Monthly subscription price (decision variable) | 待优化 To be optimized |
| $\beta$ | 等待窗口的不便系数 Disutility coefficient for service window | \$5/分钟窗口 per min of window |
| $p_{trip}$ | 单次叫车价格 Per-trip price | \$15/次 per trip |
| $n_{trips}$ | 月度出行次数 Monthly trip count | ~40次（来回通勤×20工作日 round-trip × 20 workdays） |

**基础模型简化 Base model simplification:** 只看订阅 vs 买车（二选一）。用户订阅当且仅当 User subscribes iff:

$$p_{sub} + \beta W \leq c_{own}$$

即 $c_{own} - \beta W$ 是订阅定价的 **天花板（pricing ceiling）**。在 $v \sim U[0,1]$ 下 Under uniform WTP:

$$N = 1 - p_{sub} - \beta W$$

这是一个线性需求函数。 This is a linear demand function.

---

## 4. Pooling模型（简化分析）The Pooling Model

### 4.1 时间离散化 Time Discretization

把高峰时段 $[0, T]$ 分成 $r$ 个等长的 **时间槽（slot）**，每个长 $T/r$。在每个slot内，一辆车只能服务一个用户（一个slot等于一个服务周期 $\tau + d$）。

Divide peak period $[0, T]$ into $r$ equal **slots**, each of length $T/r$. Within each slot, one vehicle serves exactly one user.

| Slot 1 | Slot 2 | … | Slot $r$ |
|---|---|---|---|
| $[0, T/r]$ | $[T/r, 2T/r]$ | … | $[(r-1)T/r, T]$ |
| 每辆车≤1用户 Each vehicle ≤1 user | 每辆车≤1用户 | | 每辆车≤1用户 |

### 4.2 每个Slot的需求 Demand per Slot

设 $D_j$ = 出发时间落在第 $j$ 个slot内的用户数。Let $D_j$ = users whose departure falls in slot $j$.

均匀分布 $G$ 下：每个用户以概率 $1/r$ 落在slot $j$ 中，彼此独立。Under uniform $G$: each user falls in slot $j$ with probability $1/r$, independently.

$$D_j \sim \text{Binomial}(N, 1/r)$$

大 $N$ 时用正态近似 For large $N$, normal approximation:

$$D_j \approx \text{Normal}\left(\mu = \frac{N}{r},\; \sigma^2 = \frac{N(r-1)}{r^2}\right)$$

**数值例子 Numerical example**（$N = 1000$, $r = 6$）:
- 每slot均值 Mean: $\mu = 167$
- 每slot标准差 Std dev: $\sigma = \sqrt{1000 \times 5}/6 \approx 11.8$
- 95%区间 95% range: $[143, 191]$

### 4.3 通过机会约束确定车队规模 Fleet Size via Chance Constraint

**目标 Goal:** 保证在 **每一个** slot内，需求不超过车队容量 $K$，概率 $\geq 1 - \epsilon$。

Ensure that in *every* slot, demand ≤ capacity $K$, with probability $\geq 1 - \epsilon$.

$$P\left(\max_{j=1}^{r} D_j \leq K\right) \geq 1 - \epsilon$$

**Union bound**（保守但简洁 conservative but clean）:

$$P(D_j \leq K) \geq 1 - \epsilon/r, \quad \forall j$$

**正态近似下 Under normal approximation:**

$$\boxed{K^*(N) = \underbrace{\frac{N}{r}}_{\text{基础负载 base load}} + \underbrace{z_{1-\epsilon/r} \cdot \frac{\sqrt{N(r-1)}}{r}}_{\text{SLA缓冲 buffer}}}$$

- **基础负载 Base load** $N/r$: 如果需求完美分散，确定性世界中需要的车辆数 Deterministic need if demand perfectly spread
- **SLA缓冲 Buffer** $\propto \sqrt{N}$: 应对随机需求聚集的额外容量；**亚线性增长** Extra capacity for random clumping; grows **sub-linearly**

### 4.4 Pooling Ratio（共享比率）

$$\boxed{\Phi(N) = \frac{N}{K^*(N)} = \frac{r}{1 + z_{1-\epsilon/r} \cdot \sqrt{\frac{r-1}{N}}}}$$

**三个关键洞察 Three Key Insights:**

| 洞察 Insight | 结论 Statement | 含义 Implication |
|---|---|---|
| **#1: 大市场极限 Large-market limit** | $\Phi(N) \to r$，当 $N \to \infty$ | 每辆AV精确替代 $r$ 辆私家车 Each AV replaces exactly $r$ cars |
| **#2: 递增且凹 Increasing & concave** | $\Phi'(N) > 0$, $\Phi''(N) < 0$ | 更多用户 → 更好pooling，但边际递减 More users → better pooling, diminishing returns |
| **#3: 依赖SLA SLA dependence** | 更严SLA（更小 $\epsilon$）→ 更大 $z$ → 更低 $\Phi$ | 可靠性需要额外车队容量 Reliability costs fleet capacity |

**数值示例 Numerical illustration**（$r = 6$, $\epsilon = 0.05$）:

| $N$（订阅者 subscribers） | $K^*$（车辆 vehicles） | $\Phi$（共享比率 pooling ratio） |
| -------------------- | ------------------ | -------------------------- |
| 100                  | 26                 | 3.8                        |
| 1,000                | 195                | 5.1                        |
| 10,000               | 1,757              | 5.7                        |
| 100,000              | 16,950             | 5.9                        |

---

## 5. 平台优化 Platform Optimization

### 5.1 利润函数 Profit Function

用 $\lambda = N = 1 - p_{sub} - \beta W$ 作为转化率 Using $\lambda$ as conversion rate:

$$\Pi(\lambda) = \underbrace{\lambda(1 - \beta W - \lambda)}_{\text{收入 Revenue}} - \underbrace{\frac{\lambda C_v}{r}}_{\text{基础车队成本 Base fleet cost}} - \underbrace{z \cdot \frac{C_v\sqrt{r-1}}{r} \cdot \sqrt{\lambda}}_{\text{缓冲车队成本 Buffer fleet cost}} - \underbrace{\lambda \cdot c_{op}}_{\text{运营成本 Operating cost}}$$

### 5.2 有效单位成本 Effective Unit Cost

$$\bar{c}(\lambda) = c_{op} + \frac{C_v}{r} + z \cdot \frac{C_v\sqrt{r-1}}{r\sqrt{\lambda}}$$

这个 $\bar{c}(\lambda)$ 关于 $\lambda$ **递减** —— 来自需求池化的统计规模经济。

**Decreasing in $\lambda$** — the statistical economy of scale from demand pooling.

| 组成 Component | 表达式 Expression | 随 $\lambda$ 的变化 Behavior |
|---|---|---|
| 运营成本 Operating cost | $c_{op}$ | 不变 Constant |
| 基础车队成本份额 Base fleet share | $C_v / r$ | 不变 Constant |
| 缓冲成本份额 Buffer share | $z C_v \sqrt{r-1} / (r\sqrt{\lambda})$ | **递减 Decreasing** — 这就是pooling效应 |

**和Yan的 $\bar{c}(\lambda)$ 的对比 Parallel with Yan:**

| | Yan（拼车 Shared Rides） | 我们（订阅 Subscription） |
|---|---|---|
| $\lambda \to \infty$ 时的极限成本 | $c/2$（完美匹配 perfect matching） | $c_{op} + C_v/r$（完美pooling） |
| 成本为何递减 Why cost decreases | 匹配率更高 Higher match rate | 缓冲被更多用户分摊 Buffer amortized |
| 收敛速度 Convergence rate | $O(1/\lambda)$ | $O(1/\sqrt{\lambda})$ |
| 正反馈 Positive feedback | 更多乘客→更好匹配→更低成本→更低价→更多乘客 | 更多订阅→更好pooling→更低成本→更低价→更多订阅 |

---

## 6. 核心定理 Core Theorems

### Theorem 1: 最优订阅价格 Optimal Subscription Price

**对标 Parallels Yan的 Proposition 1 + Theorem 3.**

最优转化率 $\lambda^*$ 满足 The optimal conversion rate satisfies:

$$\lambda^* = \left[\frac{1}{2}\left(1 - \beta W - c_{op} - \frac{C_v}{r}\right) - \frac{z^2 C_v^2(r-1)}{4r^2 A}\right]^+$$

其中 $A$ 可以从一阶条件（FOC）推导出闭式表达。$[x]^+ = \max(x, 0)$。

最优价格 Optimal price: $p_{sub}^* = 1 - \beta W - \lambda^*$。

**比较静态 Comparative statics:**

| 参数增大 Parameter ↑ | 对 $p_{sub}^*$ 的影响 Effect | 直觉 Intuition |
|---|---|---|
| $C_v$（AV成本）| ↑ 价格上升 | 更高成本传递给用户 Higher cost passed to users |
| $\beta W$（服务不便）| ↓ 价格下降 | 必须用更低价格补偿更差体验 Must compensate worse experience |
| $r$（吞吐量 throughput）| ↓ 价格下降 | 更高效的车队→可以收更少 More efficient fleet → charge less |
| $\lambda$（更多用户）| ↓ 价格下降 | 更好pooling → 更低成本 → 正反馈 Positive feedback loop |

**相变（Phase Transition）—— 对标 Parallels Yan的 Remark 1:**

当 $C_v$ 超过临界阈值 When $C_v$ exceeds a critical threshold:

$$\tilde{C}_v = r \cdot \frac{(1 - \beta W - c_{op})^2}{4 + z^2(r-1)/r}$$

最优 $\lambda^*$ 从正值 **跳变到0**（服务停止）。$\lambda^*$ jumps discontinuously to 0. The service becomes unviable.

这回答了 This answers: **"AV需要多便宜，订阅才可行？" "How cheap must AVs be for subscription to work?"**

### Theorem 2: 订阅 vs 单次叫车 Subscription vs. Per-Trip

**对标 Parallels Yan的 Propositions 2–3.**

**(a) 车队效率比较 Fleet efficiency:** 订阅的单位成本 < 单次叫车的单位成本，当且仅当订阅用户够多 Subscription unit cost < per-trip iff subscriber base large enough:

$$\lambda_{sub}^* > \left(\frac{z C_v \sqrt{r-1}}{r(c_{trip} - c_{op} - C_v/r)}\right)^2$$

**(b) 利润比较 Profit comparison:** 订阅利润 > 单次利润，当 $C_v \in (C_v^{low}, \tilde{C}_v)$（中间区间 intermediate range）。

| $C_v$ 区间 Regime | 赢家 Winner | 原因 Why |
|---|---|---|
| 低 $C_v$ Low | 单次叫车 Per-trip | AV便宜，空驶成本可忍受；单次的灵活性更有价值 Deadheading tolerable; per-trip flexibility valuable |
| 中 $C_v$ Medium | **订阅 Subscription** | 利用率很重要；pooling优势占主导 Utilization matters; pooling dominates |
| 高 $C_v$ High | 都不可行 Neither viable | 即使订阅也无法实现足够的pooling Even subscription can't pool enough |

**(c) 用户支付比较 Rider payment:** 在中间 $C_v$ 区间，订阅用户付得更少 **同时** 平台赚得更多 —— 双赢，来自更好的车队利用率。这和Yan的匹配定价的"利他"性质完全类比。

In the intermediate range, subscription users pay less *and* platform earns more — a **win-win** from better fleet utilization. Parallels Yan's "altruistic" property.

### Theorem 3: 与私家车竞争 Competition with Private Ownership

**这是本文独有的结果 Novel result (no direct parallel in Yan).**

在大市场极限下 In the large-market limit，订阅AV能从私家车手中抢市场当且仅当 subscription captures market iff:

$$C_v < r \cdot (c_{own} - \beta W - c_{op})$$

一般情况 In general:

$$C_v < r \cdot (c_{own} - \beta W - c_{op}) \cdot \left(1 - \frac{c_{own} - \beta W - c_{op}}{2(1 - \beta W)}\right) \cdot \frac{1}{1 + z^2(r-1)/(4r\lambda^*)}$$

**数值例子 Numerical example:** $r = 6$, $c_{own} = \$600$/月, $\beta W = \$50$/月, $c_{op} = \$50$/月:

$$C_v < 6 \times (600 - 50 - 50) = \$3{,}000/\text{月 month}$$

每辆AV月成本低于\$3,000就可以支撑一个可行的订阅服务来替代私家车。

Each AV costing less than \$3,000/month can support viable subscription service replacing car ownership.

**直觉 Intuition:** AV月度成本 < 吞吐量倍数 × （拥车成本 - 服务不便 - 运营成本）

$C_v$ must be less than throughput $r$ times (ownership cost minus service disutility minus operating cost).

---

## 7. 扩展 Extensions

### Extension 1: 双层定价 Two-Tier Pricing

**对标 Parallels Yan的 solo + shared rides (Appendix A.1).**

| 层级 Tier | 窗口 Window | 价格 Price | 用户得到 User gets | 平台得到 Platform gets |
|---|---|---|---|---|
| A（保证层 Guaranteed） | $W_A$（小 small） | $p_A$（高 high） | 紧凑接驳窗口 Tight window | 更少调度自由 Less scheduling freedom |
| B（灵活层 Flexible） | $W_B > W_A$（大 larger） | $p_B < p_A$（低 lower） | 更宽窗口、更低价 Wider window, lower price | 更多调度自由→更小车队 More freedom → smaller fleet |

**Theorem 4 (sketch):** 最优灵活折扣等于 Optimal flexible discount equals:

$$p_A^* - p_B^* = \underbrace{\beta(W_B - W_A)}_{\text{不便补偿 disutility compensation}} + \underbrace{\left(\frac{\partial K^*}{\partial N_B}\bigg|_{N_B^*} - \frac{\partial K^*}{\partial N_A}\bigg|_{N_A^*}\right) \cdot C_v}_{\text{边际车队成本节省 marginal fleet cost savings}}$$

用户的灵活性被精确地货币化了——这是一个 **激励相容（incentive-compatible）** 的定价结果。

Users' flexibility is precisely monetized — an **incentive-compatible** pricing result.

### Extension 2: 调度信息的价值 Value of Scheduling Information

比较当 $\alpha$ 比例的需求提前已知时的车队规模 Compare fleet size when fraction $\alpha$ known in advance:

$$K^*(\alpha) = \frac{N}{r} + z_{1-\epsilon/r} \cdot \frac{\sqrt{N(1-\alpha)(r-1)}}{r}$$

调度信息的价值 Value of scheduling:

$$\text{VoS}(\alpha) = z_{1-\epsilon/r} \cdot \frac{\sqrt{N(r-1)}}{r} \cdot (1 - \sqrt{1-\alpha})$$

**关键洞察 Key insight:** VoS 关于 $\alpha$ 递增且凹。VoS is increasing and concave in $\alpha$.

| $\alpha$（调度比例 % scheduled） | 车队节省（占最大值%）Fleet savings (% of max) |
|---|---|
| 20% | $1 - \sqrt{0.8} \approx 10.6\%$ |
| 50% | $1 - \sqrt{0.5} \approx 29.3\%$ |
| 80% | $1 - \sqrt{0.2} \approx 55.3\%$ |
| 100% | 100% |

即使只有部分需求被调度，也有显著的车队节省。前20%的调度信息价值不成比例地高。

Even partial scheduling yields significant fleet savings. The first 20% of scheduled demand is disproportionately valuable.

---

## 8. 数值实验设计 Numerical Study Design

### 数据来源 Data Sources

- **NYC黄色出租车 / Chicago TNP 数据**（公开 public）: 估计 $G(\cdot)$（出发时间分布）、$\tau$（出行时长）、$d$（调度时间）
- **校准 $r$ Calibrate $r$**: 从平均出行+调度时间计算吞吐量
- **敏感性分析 Sensitivity analysis**: 对 $(C_v, \epsilon, W, \beta)$ 做参数扫描

### 输出表格 Output Tables（对标Yan的Table 2）

| 指标 Metric | 订阅 Subscription | 单次叫车 Per-Trip | 私家车 Private Ownership |
|---|---|---|---|
| 月度用户支付 Monthly payment | | | |
| 平台利润 Platform profit | | | |
| 所需车队规模 Fleet size | | | |
| 车队利用率 Utilization rate | | | |
| Pooling ratio $\Phi$ | | | |
| 服务水平（实际）Service level | | | |

### 关键图表 Key Figures

1. **$\Phi$ vs $N$** —— 递增凹形，收敛到 $r$ Increasing concave, converges to $r$
2. **利润地形图 Profit landscape** over $(p_{sub}, K)$ —— 展示最优点和可行区域 Optimal point and viability region
3. **区间图 Regime diagram** over $C_v$ —— 单次占优、订阅占优、不可行三个区间 Per-trip-dominant, subscription-dominant, no-service regions
4. **调度价值 VoS($\alpha$)** —— 凹曲线 Concave curve
5. **对 $G(\cdot)$ 的敏感性 Sensitivity to $G$** —— 比较均匀、Beta、截断正态 Compare uniform, beta, truncated normal

---

## 9. 论文写作质量清单 Paper Framing & Quality Checklist

### 高质量TS/OR论文的特征 What Makes a TS/OR Paper High Quality

基于对目标论文的分析（Yan 2026, Banerjee 2015, Bimpikis 2019, Wei-Jacquillat 2022）:

#### ✅ 用现实痛点驱动 Real-World Pain Point as Motivation
- **要做 Do:** 用数据展示网约车没能取代私家车（40%空驶率、拼车比例下降、对私家车市场份额停滞）Start with data showing ride-hailing's failure
- **不要 Don't:** 从"我们解一个优化问题"开始 Start with "we solve an optimization problem"

#### ✅ 简化模型 → 完整刻画 Stylized Model → Complete Characterization
- **要做 Do:** 用最简模型捕捉核心tradeoff（单时段、均匀分布、闭式结果）Simplest model with core tradeoff
- **不要 Don't:** 直接跳到复杂网络模型 Jump to complex network model

#### ✅ 反直觉或结构性清晰的结果 Counter-Intuitive or Clean Results
- $\tilde{C}_v$ 处的相变 Phase transition (Theorem 1)
- "灵活折扣 = 边际车队成本节省" Flexible discount = marginal fleet savings (Theorem 4)
- "订阅对平台更赚钱，对用户也更便宜" Subscription is more profitable AND cheaper in the right regime (Theorem 2c)

#### ✅ 新机制 vs 现有机制的比较 New vs. Existing Mechanism Comparison
- 订阅 vs 单次叫车 Subscription vs. per-trip (Theorem 2)
- 订阅 vs 私家车 Subscription vs. ownership (Theorem 3)
- 每个比较是 **结构性的** Each comparison is *structural* —— "在什么条件下A优于B" not just "A比B好5%"

#### ✅ 可扩展的数值验证 Scalable Numerical Validation
- 简化模型的insights在真实数据上得到验证 Stylized insights verified on real data
- 多个敏感性分析 Multiple sensitivity analyses

#### ✅ 清晰的贡献定位 Clear Contribution Positioning

**要强调的文献空白 Literature gap to emphasize:**

| 维度 Dimension | 已有文献 Existing Literature | 本文 This Paper |
|---|---|---|
| 需求模型 Demand | 随机单次到达 Random per-trip | 调度重复 + 随机 Scheduled recurring + spontaneous |
| 收入结构 Revenue | 按次收费 Per-trip pricing | 月度订阅 Monthly subscription |
| 优化目标 Objective | 最大化吞吐/利润 Max throughput/profit | 保证出行权SLA，最小化车队 Guarantee SLA, min fleet |
| 需求不确定性 Uncertainty | 完全随机 Fully random | 调度部分确定 Scheduled portion deterministic |
| 竞争对手 Competitor | 其他出行模式 Other ride modes | 私家车拥有权 Car ownership (access guarantee) |

---

## 10. 贡献声明 Contribution Statement

> 据我们所知，我们开发了第一个针对订阅制自动驾驶出行服务的分析框架。我们的模型捕捉了根本性的pooling经济学：通过将随机的单次需求转化为有计划的重复需求，平台利用大数定律显著减少车队需求——相对于私家车和按次叫车都大幅降低。我们以闭式形式刻画了最优订阅价格和车队规模，识别了订阅优于替代方案的区间条件，并量化了调度信息的价值。使用真实出行数据，我们证明订阅制AV服务可以将服务城市通勤者所需的车辆数量减少为原来的 $1/r$（$r$ 为车辆吞吐量），具体节省取决于需求集中度、服务水平要求和AV资本成本。
>
> We develop, to our knowledge, the first analytical framework for subscription-based autonomous mobility services. Our model captures the fundamental pooling economics: by converting random per-trip demand into scheduled recurring demand, the platform exploits the law of large numbers to dramatically reduce fleet requirements relative to both private ownership and per-trip ride-hailing. We characterize in closed form the optimal subscription price and fleet size, identify the regimes where subscription dominates alternatives, and quantify the value of scheduling information. Using real-world trip data, we demonstrate that subscription-based AV service can reduce the number of vehicles needed to serve urban commuters by a factor of $r$ (the vehicle throughput), with the precise savings depending on demand concentration, service-level requirements, and AV capital costs.
