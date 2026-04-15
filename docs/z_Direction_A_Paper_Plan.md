# Selling Access, Not Trips: Subscription Pricing and Fleet Sizing for Autonomous Mobility Platforms

## Working Paper Summary & Research Guide

---

## Table of Contents

1. [Core Research Question](#1-core-research-question)
2. [What to Learn from Existing Papers](#2-what-to-learn-from-existing-papers)
3. [Model Setup — Detailed Notation](#3-model-setup--detailed-notation)
4. [The Pooling Model (Stylized Analysis)](#4-the-pooling-model-stylized-analysis)
5. [Platform Optimization](#5-platform-optimization)
6. [Core Theorems](#6-core-theorems)
7. [Extensions](#7-extensions)
8. [Numerical Study Design](#8-numerical-study-design)
9. [Paper Framing & Quality Checklist](#9-paper-framing--quality-checklist)
10. [Contribution Statement](#10-contribution-statement)

---

## 1. Core Research Question

### The Problem

Urban mobility is fragmented. Ride-hailing tried to replace private car ownership but failed — households still value the **guaranteed access** that ownership provides. Car ownership sells a *chain of trips on demand*; ride-hailing sells *individual trips with no guarantee*.

### The Opportunity

Autonomous vehicles (AVs) enable a new business model: **subscription-based mobility**. Instead of selling trips, the platform sells **reliable, recurring access** — a monthly fee in exchange for a guaranteed service window. Because AVs are centrally controlled (no driver strategic behavior), the platform can schedule and route the fleet optimally.

### Three Core Questions

| Question                                                    | Variable                     |
| ----------------------------------------------------------- | ---------------------------- |
| How many vehicles does the fleet need?                      | Fleet size $K$               |
| What should the monthly fee be?                             | Subscription price $p_{sub}$ |
| When does subscription beat per-trip and private ownership? | Regime analysis over $C_v$   |

### The Key Economic Logic (AWS Analogy)

If 100 commuters' departure times are sufficiently spread out, far fewer than 100 vehicles can serve all of them. This is statistical multiplexing — the same principle behind cloud computing's oversubscription. The **pooling ratio** $\Phi = N/K$ measures how many private cars one AV replaces.

---

## 2. What to Learn from Existing Papers

### 2.1 Yan, Yan & Shen (2026) — "Pricing Shared Rides," *Operations Research*

**Why this is the primary template:**

This paper is the closest structural analog. Yan studies pricing for shared rides; we study pricing for subscribed access. Both share the same economic engine: *demand density reduces unit cost*.

**Specific lessons:**

| Element | Yan's Approach | Our Analog |
|---------|---------------|------------|
| **Problem motivation** | "Why do shared rides keep failing?" (Figure 1: declining match rates in Chicago data) | "Why did ride-hailing fail to replace car ownership?" (40% deadheading, visible per-trip costs) |
| **Stylized model** | Single OD pair, 2-state Markov chain, Poisson arrivals, exponential sojourn | Single peak period, binomial demand per slot, normal approximation |
| **Conversion rate** | $\lambda = 1 - p$ (uniform WTP) | $\lambda = 1 - p_{sub} - \beta W$ (uniform WTP + service disutility) |
| **Unit cost function** | $\bar{c}(\lambda) = \frac{c}{2}(1 + \frac{\theta}{2\lambda + \theta})$, decreasing in $\lambda$ (higher match rate) | $\bar{c}(\lambda) = c_{op} + \frac{C_v}{r} + z \cdot \frac{C_v\sqrt{r-1}}{r\sqrt{\lambda}}$, decreasing in $\lambda$ (better pooling) |
| **Core mechanism** | More riders → higher match rate → lower cost | More subscribers → better demand pooling → lower cost |
| **Phase transition** | When cost $c$ exceeds a threshold, optimal $\lambda^*$ jumps to 0 | When $C_v$ exceeds $\tilde{C}_v$, optimal $\lambda^*$ jumps to 0 |
| **"Impressive math moment"** | Match-based pricing has simpler closed form than static pricing (Theorem 3) | Flexible-tier discount exactly equals marginal fleet cost savings (Theorem 4) |
| **New mechanism vs. baseline** | Static → iterative → match-based pricing | Per-trip → single-tier subscription → two-tier subscription |
| **Numerical validation** | Chicago ride-hailing data, 244 rider types | NYC taxi data, multiple zones and time periods |

**Paper structure to replicate:**

1. **Introduction**: Real-world pain point → data evidence → modeling gap
2. **Stylized model** (single OD/period): Complete closed-form characterization
3. **General model** (network/multi-period): Computational approach + structural insights verified
4. **Numerical study**: Real data calibration, comparison across policies
5. **Conclusion**: Managerial insights for platform operators

### 2.2 Banerjee, Johari & Riquelme (2015) — "Pricing in Ride-Share Platforms," *ACM EC*

**Key lesson: Static vs. dynamic pricing robustness.**

They show that static pricing achieves near-optimal throughput, but dynamic pricing's main advantage is **robustness** — tolerance to parameter estimation errors. In our context: a well-designed subscription tier structure may be more robust to demand forecast errors than a single flat subscription price.

**Technical lesson:** Their queueing model decomposes the market into supply-bottleneck (low price) and demand-bottleneck (high price) regimes. Our model has a similar regime structure: at low $C_v$, the binding constraint is demand acquisition; at high $C_v$, the binding constraint is fleet cost.

### 2.3 Bimpikis, Candogan & Saban (2019) — "Spatial Pricing in Ride-Sharing Networks," *Operations Research*

**Key lesson: Demand "balance" determines profit potential.**

They identify that the *balance* of demand patterns across locations is the key determinant of network profitability. For our model: the *temporal balance* (how spread out departure times are, captured by $G(\cdot)$) is the key determinant of pooling efficiency. A network where all demand concentrates at 8:00 AM is like Bimpikis's unbalanced spatial network — hard to serve efficiently.

**Extension opportunity:** Our base model is single-location. A spatial extension using Bimpikis-style network analysis could characterize how spatial demand imbalance interacts with temporal concentration.

### 2.4 Zhang, Jacquillat, Wang & Wang (2023) — "Routing Optimization with Vehicle-Customer Coordination," *Management Science*

**Key lesson: Customer flexibility as a design lever.**

They show that allowing passengers to walk to nearby pickup points significantly improves routing efficiency. This directly maps to our **Tier B (Flexible)** design: users who accept a wider service window give the platform more scheduling freedom, reducing fleet requirements.

**Technical lesson:** Their model jointly optimizes vehicle routes and customer access behavior. Our two-tier pricing implicitly does the same: the price discount for Tier B incentivizes users to self-select into the flexible option, and the platform uses that flexibility to optimize fleet routing.

### 2.5 Vazifeh, Santi, Resta, Strogatz & Ratti (2018) — "Addressing the Minimum Fleet Problem," *Nature*

**Key lesson: Theoretical fleet size lower bound.**

They compute the minimum number of vehicles needed to serve all trip requests without delay. This provides our **deterministic baseline**: $K_{det} = N/r$. Our model adds the **stochastic buffer** on top of this baseline to guarantee SLA under demand uncertainty.

**Numerical benchmark:** Their NYC result (3,000 vehicles to serve 13,000+ taxi trips) gives a real-world calibration point for pooling ratios.

### 2.6 Wei, Vaze & Jacquillat (2022) — "Transit Planning Under Ride-Hailing Competition," *Transportation Science*

**Key lesson: Bi-level optimization with mode competition.**

Their framework optimizes transit scheduling (upper level) while modeling user mode choice equilibrium with ride-hailing (lower level). Our **Theorem 3** (competition with private ownership) has the same bi-level structure: the platform optimizes pricing/fleet (upper level), users choose between subscription and ownership (lower level).

**Framing lesson:** They position the paper around a *policy-relevant* question (how should transit adapt to ride-hailing?). We should similarly frame around: *under what conditions can subscription AV replace private car ownership?*

### 2.7 Miller & How (2017) — "Demand Estimation and Chance-Constrained Fleet Management," *IEEE IROS*

**Key lesson: Chance-constrained capacity planning under demand uncertainty.**

They use Bayesian demand estimation + chance constraints for fleet dispatch. Our fleet sizing formula $K^*(N) = N/r + z_{1-\epsilon/r} \cdot \sqrt{N(r-1)}/r$ is exactly a chance-constrained formulation. Their work validates this approach in a ride-hailing context.

### 2.8 Schiffer et al. (2022) — "A Business Class for Autonomous Mobility-on-Demand," *Transportation Research Part C*

**Key lesson: Closest existing work — service-level contracts for heterogeneous users.**

They model an AMoD system with different user classes and service quality contracts, plus on-demand hiring of idle vehicles when supply falls short. **Critical difference from our work:** they remain in the on-demand paradigm. Our model's novelty is the shift from *trip-based, on-demand* to *subscription-based, scheduled* demand.

### 2.9 Chow et al. (2018) — "Fractionally Owned AV Fleet Sizing," *Transportation Research Part C*

**Key lesson: Time-slot-based access to AVs.**

They model users purchasing future time slots for guaranteed AV service. This is the closest to our idea, but framed as time-slot **auctions** rather than monthly **subscriptions**. Our framing (subscription as access guarantee competing with car ownership) is more general and commercially relevant.

---

## 3. Model Setup — Detailed Notation

### 3.1 Demand Side

#### User Population

| Symbol | Meaning | Notes |
|--------|---------|-------|
| $1$ (normalized) | Total mass of potential users | Continuum model; $N \in [0,1]$ represents fraction who subscribe |

**Why continuum?** Allows calculus-based optimization. Standard in OR pricing literature (Yan, Banerjee, Bimpikis all use this). Results express proportions, so they hold regardless of actual city size.

#### Travel Demand

| Symbol | Meaning | Example |
|--------|---------|---------|
| $t_i$ | User $i$'s desired departure time | User A wants 8:05 AM, user B wants 7:40 AM |
| $G(\cdot)$ | CDF of departure times across users | $G(t) = P(t_i \leq t)$ |
| $g(\cdot)$ | PDF of departure times (density of $G$) | $g(t) = G'(t)$; under uniform: $g(t) = 1/T$ |
| $[0, T]$ | Peak period (support of $G$) | $T = 120$ min for a 7:00–9:00 AM rush |

**The role of $G(\cdot)$:**
- $G$ captures demand *concentration*. It is the most critical parameter for pooling efficiency.
- **Point mass** ($G$ = delta at 8:00): All users depart simultaneously → $K = N$ needed → pooling ratio $\Phi = 1$ (no better than ownership).
- **Uniform** ($G = U[0,T]$): Demand maximally spread → $K \approx N/r$ → pooling ratio $\Phi \approx r$ (each AV replaces $r$ cars).
- **Bell-shaped** (realistic): Pooling ratio between 1 and $r$, depending on the spread (variance of $G$).

**Base case assumption:** $G \sim U[0, T]$ (uniform). This yields the cleanest closed-form results. Robustness checks use Beta or truncated normal distributions.

#### Willingness to Pay (WTP)

| Symbol | Meaning | Example |
|--------|---------|---------|
| $v$ | User's monthly valuation for commute access | Surgeon: $v = \$800$/mo; freelancer: $v = \$100$/mo |
| $F(\cdot)$ | CDF of WTP across users | $F(x) = P(v \leq x)$ |
| $\bar{v}$ | Upper bound of WTP support | Normalized to 1 |

**Critical distinction from ride-hailing literature:** In Yan's model, $v$ is WTP for a *single trip*. Here, $v$ is WTP for *monthly access* — the value of having reliable daily transportation. This reframing is what makes subscription the natural product.

**Base case assumption:** $F \sim U[0, 1]$ (uniform). This gives a **linear demand function** $N = 1 - p_{sub} - \beta W$, directly paralleling Yan's $\lambda = 1 - p$.

**Independence assumption:** $v$ and $t_i$ are independent — a user's WTP does not depend on when they commute. This is approximately true (departure time is driven by work schedule, not income). Relaxing this creates an additional tradeoff: high-WTP users may have more concentrated departure times, worsening peak demand.

### 3.2 Supply Side

| Symbol | Meaning | Example Value |
|--------|---------|---------------|
| $K$ | Fleet size (decision variable) | 195 vehicles |
| $C_v$ | Monthly capital cost per AV | \$2,000/mo (includes depreciation, insurance, maintenance, parking) |
| $c_{op}$ | Operating cost per trip | \$5 (energy, tire wear, tolls; low because no driver) |
| $\tau$ | Average trip duration | 15 minutes |
| $d$ | Average repositioning time (deadheading) | 5 minutes |
| $r$ | Vehicle throughput per peak period | $r = \lfloor T/(\tau+d) \rfloor$; e.g., $\lfloor 120/20 \rfloor = 6$ trips/vehicle |

**Why $C_v$ is high and $c_{op}$ is low:**
- AVs are expensive assets (\$150K+ per vehicle). This makes fleet utilization critical.
- Without a driver, marginal trip cost is just energy + wear. This is the fundamental cost structure change from ride-hailing.
- If AVs were cheap, subscription wouldn't matter — just deploy one per person. **Subscription's value comes precisely from AVs being expensive.**

**Throughput $r$:** The maximum number of users one AV can serve sequentially during peak hours. This is the theoretical upper bound on the pooling ratio $\Phi$. In the deterministic limit ($N \to \infty$), $\Phi \to r$.

### 3.3 Service Level Agreement (SLA)

| Symbol | Meaning | Example |
|--------|---------|---------|
| $W$ | Service window (half-width) | 10 minutes: vehicle arrives within $[t_i - 10, t_i + 10]$ |
| $\epsilon$ | SLA violation tolerance | 0.05 (95% on-time guarantee) |
| $z_\alpha$ | Standard normal $\alpha$-quantile | $z_{0.95} = 1.645$; $z_{0.99} = 2.326$ |

**The $W$–$K$ tradeoff:**
- Smaller $W$ → closer to private car experience ($W=0$) → larger fleet needed
- Larger $W$ → worse user experience → smaller fleet suffices
- This is the core tension between **reliability** and **efficiency**

### 3.4 User Choice Model

Each user picks the option with highest utility:

| Option | Utility | Key Feature |
|--------|---------|-------------|
| **Own a car** | $u_{own} = v - c_{own}$ | Perfect access ($W=0$, 100% reliable) |
| **Subscribe to AV** | $u_{sub} = v - p_{sub} - \beta W$ | Guaranteed within window; $\beta$ = disutility per minute of window |
| **Per-trip ride-hailing** | $u_{trip} = v - p_{trip} \cdot n_{trips}$ | No commitment, no guarantee |

| Symbol | Meaning | Example |
|--------|---------|---------|
| $c_{own}$ | Monthly car ownership cost | \$600/mo (loan + insurance + parking + fuel) |
| $p_{sub}$ | Monthly subscription price (decision variable) | To be optimized |
| $\beta$ | Disutility coefficient for service window | \$5/min of window |
| $p_{trip}$ | Per-trip price | \$15/trip |
| $n_{trips}$ | Monthly trip count | ~40 (round-trip commute × 20 workdays) |

**Simplification for base model:** Focus on subscription vs. ownership (two-way choice). User subscribes iff:

$$p_{sub} + \beta W \leq c_{own}$$

This means $c_{own} - \beta W$ is the **pricing ceiling** for subscription. Under $v \sim U[0,1]$:

$$N = 1 - p_{sub} - \beta W$$

This is a linear demand function — the fraction of users who subscribe decreases linearly in the effective price $p_{sub} + \beta W$.

---

## 4. The Pooling Model (Stylized Analysis)

### 4.1 Time Discretization

Divide the peak period $[0, T]$ into $r$ equal **slots**, each of length $T/r$. Within each slot, one vehicle can serve exactly one user (the slot equals one service cycle $\tau + d$).

| Slot 1 | Slot 2 | … | Slot $r$ |
|--------|--------|---|----------|
| $[0, T/r]$ | $[T/r, 2T/r]$ | … | $[(r-1)T/r, T]$ |
| Each vehicle serves ≤1 user | Each vehicle serves ≤1 user | | Each vehicle serves ≤1 user |

### 4.2 Demand per Slot

Let $D_j$ = number of users whose departure falls in slot $j$.

Under uniform $G$: each user falls in slot $j$ with probability $1/r$, independently.

$$D_j \sim \text{Binomial}(N, 1/r)$$

For large $N$, use normal approximation:

$$D_j \approx \text{Normal}\left(\mu = \frac{N}{r},\; \sigma^2 = \frac{N(r-1)}{r^2}\right)$$

**Numerical example** ($N = 1000$, $r = 6$):
- Mean per slot: $\mu = 167$
- Std dev per slot: $\sigma = \sqrt{1000 \times 5}/6 \approx 11.8$
- 95% range: $[143, 191]$

### 4.3 Fleet Size via Chance Constraint

**Goal:** Ensure that in *every* slot, demand does not exceed fleet capacity $K$, with probability $\geq 1 - \epsilon$.

$$P\left(\max_{j=1}^{r} D_j \leq K\right) \geq 1 - \epsilon$$

**Union bound** (conservative but clean):

$$P(D_j \leq K) \geq 1 - \epsilon/r, \quad \forall j$$

**Normal approximation:**

$$K \geq \frac{N}{r} + z_{1-\epsilon/r} \cdot \frac{\sqrt{N(r-1)}}{r}$$

$$\boxed{K^*(N) = \underbrace{\frac{N}{r}}_{\text{base load}} + \underbrace{z_{1-\epsilon/r} \cdot \frac{\sqrt{N(r-1)}}{r}}_{\text{SLA buffer}}}$$

- **Base load** $N/r$: deterministic fleet need if demand were perfectly spread
- **SLA buffer** $\propto \sqrt{N}$: extra capacity for random demand clumping; grows sub-linearly

### 4.4 Pooling Ratio

$$\boxed{\Phi(N) = \frac{N}{K^*(N)} = \frac{r}{1 + z_{1-\epsilon/r} \cdot \sqrt{\frac{r-1}{N}}}}$$

**Three Key Insights:**

| Insight | Statement | Implication |
|---------|-----------|-------------|
| **#1: Large-market limit** | $\Phi(N) \to r$ as $N \to \infty$ | Each AV replaces exactly $r$ private cars in the limit |
| **#2: Increasing & concave** | $\Phi'(N) > 0$, $\Phi''(N) < 0$ | More users → better pooling, but diminishing returns |
| **#3: SLA dependence** | Stricter SLA (smaller $\epsilon$) → larger $z$ → lower $\Phi$ | Reliability costs fleet capacity |

**Numerical illustration** ($r = 6$, $\epsilon = 0.05$):

| $N$ (subscribers) | $K^*$ (vehicles) | $\Phi$ (pooling ratio) |
|---|---|---|
| 100 | 26 | 3.8 |
| 1,000 | 195 | 5.1 |
| 10,000 | 1,757 | 5.7 |
| 100,000 | 16,950 | 5.9 |

---

## 5. Platform Optimization

### 5.1 Profit Function

Using $\lambda = N = 1 - p_{sub} - \beta W$ as the conversion rate:

$$\Pi(\lambda) = \underbrace{\lambda(1 - \beta W - \lambda)}_{\text{Revenue}} - \underbrace{\frac{\lambda C_v}{r}}_{\text{Base fleet cost}} - \underbrace{z \cdot \frac{C_v\sqrt{r-1}}{r} \cdot \sqrt{\lambda}}_{\text{Buffer fleet cost}} - \underbrace{\lambda \cdot c_{op}}_{\text{Operating cost}}$$

### 5.2 Effective Unit Cost

$$\bar{c}(\lambda) = c_{op} + \frac{C_v}{r} + z \cdot \frac{C_v\sqrt{r-1}}{r\sqrt{\lambda}}$$

This is **decreasing in $\lambda$** — the statistical economy of scale from demand pooling.

| Component | Expression | Behavior in $\lambda$ |
|-----------|------------|----------------------|
| Operating cost | $c_{op}$ | Constant |
| Base fleet cost share | $C_v / r$ | Constant |
| Buffer cost share | $z C_v \sqrt{r-1} / (r\sqrt{\lambda})$ | **Decreasing** — this is the pooling effect |

**Parallel with Yan's $\bar{c}(\lambda)$:**

| | Yan (Shared Rides) | Ours (Subscription) |
|---|---|---|
| Unit cost limit as $\lambda \to \infty$ | $c/2$ (perfect matching) | $c_{op} + C_v/r$ (perfect pooling) |
| Why cost decreases | Higher match rate | Buffer amortized over more users |
| Convergence rate | $O(1/\lambda)$ | $O(1/\sqrt{\lambda})$ |
| Positive feedback | More riders → better matches → lower cost → lower price → more riders | More subscribers → better pooling → lower cost → lower price → more subscribers |

---

## 6. Core Theorems

### Theorem 1: Optimal Subscription Price

**Parallels Yan's Proposition 1 + Theorem 3.**

The optimal conversion rate $\lambda^*$ satisfies:

$$\lambda^* = \left[\frac{1}{2}\left(1 - \beta W - c_{op} - \frac{C_v}{r}\right) - \frac{z^2 C_v^2(r-1)}{4r^2 A}\right]^+$$

where $A$ is derivable in closed form from the FOC, and $[x]^+ = \max(x, 0)$.

Optimal price: $p_{sub}^* = 1 - \beta W - \lambda^*$.

**Comparative statics:**

| Parameter increases | Effect on $p_{sub}^*$ | Intuition |
|---|---|---|
| $C_v$ (AV cost) | ↑ | Higher cost passed to users |
| $\beta W$ (service disutility) | ↓ | Must compensate worse experience with lower price |
| $r$ (throughput) | ↓ | More efficient fleet → can charge less |
| $\lambda$ (more users) | ↓ | Better pooling → lower cost → lower price (positive feedback) |

**Phase Transition (parallels Yan's Remark 1):**

When $C_v$ exceeds a critical threshold:

$$\tilde{C}_v = r \cdot \frac{(1 - \beta W - c_{op})^2}{4 + z^2(r-1)/r}$$

the optimal $\lambda^*$ jumps discontinuously to 0. The service becomes unviable. This answers: **"How cheap must AVs be for subscription to work?"**

### Theorem 2: Subscription vs. Per-Trip Comparison

**Parallels Yan's Propositions 2–3.**

**(a) Fleet efficiency:** Subscription unit cost < per-trip unit cost iff subscriber base is large enough:

$$\lambda_{sub}^* > \left(\frac{z C_v \sqrt{r-1}}{r(c_{trip} - c_{op} - C_v/r)}\right)^2$$

**(b) Profit comparison:** Subscription profit > per-trip profit when $C_v \in (C_v^{low}, \tilde{C}_v)$ — an intermediate range.

| $C_v$ Regime | Winner | Why |
|---|---|---|
| Low $C_v$ | Per-trip | AVs cheap enough that deadheading cost is tolerable; per-trip flexibility more valuable |
| Medium $C_v$ | **Subscription** | Utilization matters; pooling advantage dominates |
| High $C_v$ | Neither viable | Even subscription can't achieve sufficient pooling |

**(c) Rider payment:** In the intermediate $C_v$ range, subscription users pay less *and* the platform earns more — a **win-win** from better fleet utilization. This parallels Yan's "altruistic" property of match-based pricing.

### Theorem 3: Competition with Private Ownership

**Novel result (no direct parallel in Yan).**

Subscription captures market from car ownership iff:

$$C_v < r \cdot (c_{own} - \beta W - c_{op})$$

(large-market limit). In general:

$$C_v < r \cdot (c_{own} - \beta W - c_{op}) \cdot \left(1 - \frac{c_{own} - \beta W - c_{op}}{2(1 - \beta W)}\right) \cdot \frac{1}{1 + z^2(r-1)/(4r\lambda^*)}$$

**Numerical example:** $r = 6$, $c_{own} = \$600$/mo, $\beta W = \$50$/mo, $c_{op} = \$50$/mo:

$$C_v < 6 \times (600 - 50 - 50) = \$3{,}000/\text{mo}$$

Each AV costing less than \$3,000/month can support a viable subscription service that replaces car ownership.

---

## 7. Extensions

### Extension 1: Two-Tier Pricing

**Parallels Yan's solo + shared rides (Appendix A.1).**

| Tier | Window | Price | User gets | Platform gets |
|------|--------|-------|-----------|---------------|
| A (Guaranteed) | $W_A$ (small) | $p_A$ (high) | Tight pickup window | Less scheduling freedom |
| B (Flexible) | $W_B > W_A$ | $p_B < p_A$ | Wider window, lower price | More scheduling freedom → lower fleet need |

**Theorem 4 (sketch):** The optimal flexible discount equals:

$$p_A^* - p_B^* = \underbrace{\beta(W_B - W_A)}_{\text{disutility compensation}} + \underbrace{\left(\frac{\partial K^*}{\partial N_B}\bigg|_{N_B^*} - \frac{\partial K^*}{\partial N_A}\bigg|_{N_A^*}\right) \cdot C_v}_{\text{marginal fleet cost savings}}$$

Users' flexibility is precisely monetized — this is an **incentive-compatible** pricing result.

### Extension 2: Value of Scheduling Information

Compare fleet size when fraction $\alpha$ of demand is known in advance:

$$K^*(\alpha) = \frac{N}{r} + z_{1-\epsilon/r} \cdot \frac{\sqrt{N(1-\alpha)(r-1)}}{r}$$

Value of scheduling:

$$\text{VoS}(\alpha) = z_{1-\epsilon/r} \cdot \frac{\sqrt{N(r-1)}}{r} \cdot (1 - \sqrt{1-\alpha})$$

**Key insight:** VoS is increasing and concave in $\alpha$.

| $\alpha$ (% scheduled) | Fleet savings (% of maximum) |
|---|---|
| 20% | $1 - \sqrt{0.8} \approx 10.6\%$ |
| 50% | $1 - \sqrt{0.5} \approx 29.3\%$ |
| 80% | $1 - \sqrt{0.2} \approx 55.3\%$ |
| 100% | 100% |

Even partial scheduling yields significant fleet savings. The first 20% of scheduled demand is disproportionately valuable.

---

## 8. Numerical Study Design

### Data Sources

- **NYC Yellow Cab / Chicago TNP data** (public): Estimate $G(\cdot)$ (departure time distribution), $\tau$ (trip duration), $d$ (repositioning time)
- **Calibrate $r$** from average trip + repositioning times
- **Sensitivity analysis** over $(C_v, \epsilon, W, \beta)$

### Output Tables (paralleling Yan's Table 2)

| Metric                 | Subscription | Per-Trip | Private Ownership |
| ---------------------- | ------------ | -------- | ----------------- |
| Monthly user payment   |              |          |                   |
| Platform profit        |              |          |                   |
| Fleet size needed      |              |          |                   |
| Fleet utilization rate |              |          |                   |
| Pooling ratio $\Phi$   |              |          |                   |
| Service level (actual) |              |          |                   |

### Key Figures

1. **Pooling ratio $\Phi$ vs. $N$** — shows increasing, concave shape; convergence to $r$
2. **Profit landscape** over $(p_{sub}, K)$ — shows the optimal point and the viability region
3. **Regime diagram** over $C_v$ — shows per-trip-dominant, subscription-dominant, and no-service regions
4. **Value of scheduling** $\text{VoS}(\alpha)$ — concave curve
5. **Sensitivity to $G(\cdot)$** — compare uniform, beta, truncated normal departure distributions

---

## 9. Paper Framing & Quality Checklist

### What Makes a TS/OR Paper High Quality

Based on analysis of the target papers (Yan 2026, Banerjee 2015, Bimpikis 2019, Wei-Jacquillat 2022):

#### ✅ Real-World Pain Point as Motivation
- **Do:** Start with data showing ride-hailing's failure to displace car ownership (40% deadheading, declining shared ride adoption, stagnant market share vs. private vehicles)
- **Don't:** Start with "we solve an optimization problem"

#### ✅ Stylized Model → Complete Characterization
- **Do:** Use the simplest possible model that captures the core tradeoff (single period, uniform distributions, closed-form results)
- **Don't:** Jump to a complex network model without first establishing structural insights

#### ✅ Counter-Intuitive or Structurally Clean Results
- The "phase transition" at $\tilde{C}_v$ (Theorem 1)
- "Flexible discount = marginal fleet savings" (Theorem 4)
- "Subscription is simultaneously more profitable for the platform AND cheaper for users" in the right $C_v$ regime (Theorem 2c)

#### ✅ New Mechanism vs. Existing Mechanism Comparison
- Subscription vs. per-trip pricing (Theorem 2)
- Subscription vs. private ownership (Theorem 3)
- Each comparison should be *structural* (under what conditions does A dominate B?), not just numerical (A is 5% better)

#### ✅ Scalable Numerical Validation
- Stylized insights verified on real data at scale
- Multiple sensitivity analyses
- Comparison tables across policies

#### ✅ Clear Contribution Positioning

**Literature gap to emphasize:**

| Dimension | Existing Literature | This Paper |
|-----------|-------------------|------------|
| Demand model | Random per-trip arrivals | Scheduled recurring + spontaneous |
| Revenue structure | Per-trip pricing | Monthly subscription fee |
| Optimization objective | Max throughput/profit | Guarantee access SLA, min fleet |
| Demand uncertainty | Fully random | Scheduled portion deterministic |
| Competitor | Other ride modes | Private car ownership (access guarantee) |

---

## 10. Contribution Statement

> We develop, to our knowledge, the first analytical framework for subscription-based autonomous mobility services. Our model captures the fundamental pooling economics: by converting random per-trip demand into scheduled recurring demand, the platform exploits the law of large numbers to dramatically reduce fleet requirements relative to both private ownership and per-trip ride-hailing. We characterize in closed form the optimal subscription price and fleet size, identify the regimes where subscription dominates alternatives, and quantify the value of scheduling information. Using real-world trip data, we demonstrate that subscription-based AV service can reduce the number of vehicles needed to serve urban commuters by a factor of $r$ (the vehicle throughput), with the precise savings depending on demand concentration, service-level requirements, and AV capital costs.
