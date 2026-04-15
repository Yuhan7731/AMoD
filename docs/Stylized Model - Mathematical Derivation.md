# Stylized Model — Mathematical Derivation

**Parent doc:** [[Paper Plan - Schedule-Contingent Pricing for AMoD]]
**Date:** April 2026
**Status:** First-pass derivation, needs verification

---

## 1. Model Setup

### 1.1 Primitives

- Peak period $[0, T]$ divided into $r$ equal slots
- Users: mass 1, WTP $v \sim U[0,1]$
- Commitment disutility: $\delta \geq 0$ (homogeneous across users, cost of committing to a slot in advance)
- Platform sets prices $p_s$ (scheduled) and $p_f$ (flexible), with $p_s \leq p_f$
- Vehicle throughput: each AV serves up to $r$ users per peak period (one per slot)
- $C_v$: monthly capital cost per AV
- $c_{op}$: operating cost per trip
- $\epsilon$: SLA violation tolerance
- $z = z_{1-\epsilon/r}$: normal quantile for chance constraint

### 1.2 User Choice

A user with WTP $v$ gets utility:
- Scheduled: $u_s = v - p_s - \delta$
- Flexible: $u_f = v - p_f$
- Outside option: $u_0 = 0$

User prefers scheduled over flexible iff:
$$v - p_s - \delta \geq v - p_f \iff p_f - p_s \geq \delta$$

**Key observation:** With homogeneous $\delta$, if $p_f - p_s > \delta$, ALL participating users prefer scheduled. If $p_f - p_s < \delta$, ALL prefer flexible. This gives two pure regimes (no mixing), which is actually ideal for a clean regime comparison.

### 1.3 Two Regimes

**Regime 1 (Per-Trip / All Flexible):** Set $p_f - p_s < \delta$ (or equivalently, only offer flexible).
$$N_f = 1 - p_f, \quad N_s = 0$$

**Regime 2 (Subscription / All Scheduled):** Set $p_f - p_s \geq \delta$ (users prefer scheduled).
$$N_s = (1 - p_s - \delta)^+, \quad N_f = 0$$

The platform chooses the more profitable regime. This comparison IS the paper's core result.

---

## 2. Regime 1: Per-Trip (All Flexible)

### 2.1 Fleet Sizing

All $N_f$ users arrive at random slots. Each user's slot is drawn uniformly from $\{1, \ldots, r\}$. Demand in slot $j$:

$$D_j \sim \text{Binomial}(N_f, 1/r) \approx \mathcal{N}\left(\frac{N_f}{r}, \frac{N_f(r-1)}{r^2}\right)$$

Fleet size via chance constraint $P(\max_j D_j \leq K) \geq 1 - \epsilon$:

$$K_1(N_f) = \frac{N_f}{r} + z \cdot \frac{\sqrt{N_f(r-1)}}{r}$$

### 2.2 Profit Function

Using $\lambda = N_f = 1 - p_f$ (so $p_f = 1 - \lambda$):

$$\Pi_1(\lambda) = \lambda(1-\lambda) - C_v \cdot K_1(\lambda) - \lambda \cdot c_{op}$$

$$= \lambda(1-\lambda) - C_v\left[\frac{\lambda}{r} + \frac{z\sqrt{r-1}}{r}\sqrt{\lambda}\right] - \lambda \cdot c_{op}$$

Define for convenience:
$$A \equiv 1 - c_{op} - \frac{C_v}{r}, \quad B \equiv \frac{z \cdot C_v \sqrt{r-1}}{r}$$

Then:
$$\boxed{\Pi_1(\lambda) = \lambda(A - \lambda) - B\sqrt{\lambda}}$$

### 2.3 Unit Cost

$$\bar{c}_1(\lambda) = c_{op} + \frac{C_v}{r} + \frac{B}{\sqrt{\lambda}}$$

This is **decreasing in $\lambda$** — the statistical economy of scale from demand pooling. Directly analogous to Yan's $\bar{c}(\lambda) = \frac{c}{2}\left(1 + \frac{\theta}{2\lambda + \theta}\right)$.

### 2.4 First-Order Condition

$$\frac{d\Pi_1}{d\lambda} = A - 2\lambda - \frac{B}{2\sqrt{\lambda}} = 0$$

Substitute $u = \sqrt{\lambda}$ (so $\lambda = u^2$):

$$A - 2u^2 - \frac{B}{2u} = 0 \implies 4u^3 - 2Au + B = 0$$

This is a **cubic equation** in $u$, exactly analogous to Yan's FOC. We denote the largest positive real root by $\tilde{u}$, and let $\tilde{\lambda} = \tilde{u}^2$.

### 2.5 Behavior of the Profit Function

Key properties of $\Pi_1(\lambda)$:

**Near $\lambda = 0^+$:**
$$\Pi_1(\lambda) \approx A\lambda - B\sqrt{\lambda} \to 0$$
$$\Pi_1'(\lambda) = A - 2\lambda - \frac{B}{2\sqrt{\lambda}} \to -\infty$$

The profit function starts at 0 and initially **decreases** (because the buffer cost $B/\sqrt{\lambda}$ dominates when $\lambda$ is tiny). This is the key structural feature: small demand is **unprofitable** because the per-user buffer cost is enormous.

**For large $\lambda$:**
$$\Pi_1'(\lambda) \to -\infty \quad (\text{dominated by } -2\lambda)$$

So $\Pi_1'$ starts at $-\infty$, may become positive for intermediate $\lambda$ (if $A$ is large enough), then returns to $-\infty$. This means:

- If $A$ is large (low $C_v$): $\Pi_1$ has a local minimum then a local maximum. The local max may be positive $\to$ viable per-trip service.
- If $A$ is small (high $C_v$): $\Pi_1$ is always decreasing $\to$ no viable per-trip service.

**This is exactly the same phase-transition structure as Yan's Proposition 1 / Remark 1.**

### 2.6 Phase Transition for Regime 1

The per-trip regime is viable iff $\Pi_1(\tilde{\lambda}) > 0$.

At the critical boundary $\Pi_1(\tilde{\lambda}) = 0$, we have simultaneously:
$$\tilde{\lambda}(A - \tilde{\lambda}) = B\sqrt{\tilde{\lambda}}$$
$$A - 2\tilde{\lambda} = \frac{B}{2\sqrt{\tilde{\lambda}}}$$

From the FOC: $B = 2\sqrt{\tilde{\lambda}}(A - 2\tilde{\lambda})$. Substituting into the zero-profit condition:

$$\tilde{\lambda}(A - \tilde{\lambda}) = 2\tilde{\lambda}(A - 2\tilde{\lambda})$$
$$A - \tilde{\lambda} = 2A - 4\tilde{\lambda}$$
$$3\tilde{\lambda} = A$$
$$\tilde{\lambda}_{crit} = \frac{A}{3}$$

Then $B_{crit} = 2\sqrt{A/3}(A - 2A/3) = \frac{2A}{3}\sqrt{\frac{A}{3}} = \frac{2A}{3}\cdot\frac{\sqrt{A}}{\sqrt{3}} = \frac{2A^{3/2}}{3\sqrt{3}}$

Since $B = z C_v \sqrt{r-1}/r$ and $A = 1 - c_{op} - C_v/r$, the critical $C_v$ satisfies:

$$\frac{z \cdot C_v^{crit,1} \sqrt{r-1}}{r} = \frac{2\left(1 - c_{op} - C_v^{crit,1}/r\right)^{3/2}}{3\sqrt{3}}$$

This implicitly defines $C_v^{crit,1}$ — the maximum AV cost for which per-trip AMoD is viable.

---

## 3. Regime 2: Subscription (All Scheduled)

### 3.1 Fleet Sizing

All $N_s$ users announce their slots in advance. The platform schedules them deterministically. With perfect load balancing (platform assigns slots):

$$K_2(N_s) = \frac{N_s}{r}$$

**No buffer needed.** This is the fundamental advantage of commitment.

(Note: if users self-select slots rather than being assigned, there would still be some imbalance. We assume platform assignment for the base case; user-selected slots is a robustness extension.)

### 3.2 Profit Function

Using $\mu = N_s = 1 - p_s - \delta$ (so $p_s = 1 - \delta - \mu$):

$$\Pi_2(\mu) = \mu(1 - \delta - \mu) - \frac{C_v \cdot \mu}{r} - \mu \cdot c_{op}$$

$$= \mu\left(1 - \delta - \mu - c_{op} - \frac{C_v}{r}\right)$$

$$\boxed{\Pi_2(\mu) = \mu(A - \delta - \mu)}$$

where $A = 1 - c_{op} - C_v/r$ as before.

### 3.3 Optimal Solution (Closed Form)

This is a standard quadratic. Optimal:

$$\boxed{\mu^* = \frac{A - \delta}{2} = \frac{1 - \delta - c_{op} - C_v/r}{2}}$$

$$\boxed{p_s^* = 1 - \delta - \mu^* = \frac{1 - \delta + c_{op} + C_v/r}{2}}$$

$$\boxed{\Pi_2^* = \frac{(A - \delta)^2}{4} = \frac{(1 - \delta - c_{op} - C_v/r)^2}{4}}$$

Viable iff $A > \delta$, i.e.:

$$C_v < r(1 - \delta - c_{op}) \equiv C_v^{crit,2}$$

### 3.4 Key Observation

**Regime 2's optimal profit is a simple closed-form quadratic, while Regime 1 requires solving a cubic.** This parallels Yan's finding that match-based pricing admits a simpler closed form than static pricing (Theorem 3 vs Proposition 1).

---

## 4. Regime Comparison: When Does Subscription Beat Per-Trip?

### 4.1 The Tradeoff

| | Regime 1 (Per-Trip) | Regime 2 (Subscription) |
|---|---|---|
| Market size | $\lambda^* = \tilde{\lambda}$ (larger, no $\delta$ penalty) | $\mu^* = (A-\delta)/2$ (smaller by $\delta$) |
| Unit cost | $c_{op} + C_v/r + B/\sqrt{\lambda^*}$ (includes buffer) | $c_{op} + C_v/r$ (no buffer) |
| Profit formula | $\tilde{\lambda}(A - \tilde{\lambda}) - B\sqrt{\tilde{\lambda}}$ | $(A-\delta)^2/4$ |

Subscription wins when the **buffer cost savings** exceed the **market size loss** from commitment disutility $\delta$.

### 4.2 Low $C_v$ Regime

When $C_v \to 0$: $B \to 0$, so $\Pi_1(\lambda) \to \lambda(A_0 - \lambda)$ where $A_0 = 1 - c_{op}$. Optimal $\lambda^* = A_0/2$, $\Pi_1^* = A_0^2/4$.

Meanwhile $\Pi_2^* = (A_0 - \delta)^2/4 < A_0^2/4 = \Pi_1^*$ (since $\delta > 0$).

**Result: For low $C_v$, per-trip dominates.** Intuitively, when AVs are cheap, the buffer cost is negligible, and the market-size advantage of per-trip outweighs subscription's cost advantage.

### 4.3 High $C_v$ Regime

As $C_v$ increases:
- $B$ grows linearly in $C_v$, making the buffer cost in Regime 1 increasingly painful
- Both $\Pi_1^*$ and $\Pi_2^*$ decrease, but $\Pi_1^*$ decreases faster (due to buffer)
- Eventually $\Pi_1^*$ hits zero at $C_v^{crit,1}$
- $\Pi_2^*$ hits zero at $C_v^{crit,2} = r(1-\delta-c_{op})$

**Key question: Is $C_v^{crit,2} > C_v^{crit,1}$?** If yes, there's a range of $C_v$ where ONLY subscription is viable — exactly the regime where Waymo-type services should consider subscription.

This is guaranteed when $\delta$ is not too large: as long as $\delta < 1 - c_{op}$, we have $C_v^{crit,2} > 0$. And $C_v^{crit,1}$ is strictly bounded by the implicit equation in Section 2.6. For moderate parameter values, we expect $C_v^{crit,2} > C_v^{crit,1}$.

### 4.4 Crossover Point

Define $C_v^{cross}$ as the point where $\Pi_1^* = \Pi_2^*$. For $C_v < C_v^{cross}$, per-trip is better; for $C_v > C_v^{cross}$, subscription is better (if viable).

The full regime diagram:

| $C_v$ range | Optimal regime | Why |
|---|---|---|
| $[0, C_v^{cross})$ | Per-trip | Buffer cost small; market size advantage dominates |
| $[C_v^{cross}, C_v^{crit,1})$ | Subscription | Buffer cost significant; commitment savings dominate. **Both regimes viable but subscription is more profitable** |
| $[C_v^{crit,1}, C_v^{crit,2})$ | Subscription | **Only subscription is viable** (per-trip collapses due to buffer cost) |
| $[C_v^{crit,2}, \infty)$ | No service | Too expensive even with subscription |

**This four-regime structure is our central analytical result. It tells an operator: measure your $C_v$ and you know which pricing paradigm to use.**

---

## 5. Iterative Pricing Analysis (Death Spiral)

### 5.1 Algorithm (analogous to Yan's Algorithm 1)

The platform uses an iterative approach to set per-trip prices:

**Algorithm (Iterative Pricing for Per-Trip AMoD):**
1. Initialize with conversion rate $\lambda^{(1)} \in (0, 1]$
2. Compute current cost: $c^{(k)} = c_{op} + C_v/r + B/\sqrt{\lambda^{(k)}}$
3. Update: $\lambda^{(k+1)} = \arg\max_{\lambda \in [0,1]} (1 - \lambda - c^{(k)})\lambda = \frac{1}{2}[1 - c^{(k)}]^+$
4. Repeat until convergence

### 5.2 Fixed Point Analysis

At a fixed point $\bar{\lambda}$ of the iteration:

$$\bar{\lambda} = \frac{1}{2}\left(A - \frac{B}{\sqrt{\bar{\lambda}}}\right)$$

$$2\bar{\lambda} = A - \frac{B}{\sqrt{\bar{\lambda}}}$$

Substitute $\bar{u} = \sqrt{\bar{\lambda}}$:

$$2\bar{u}^2 + \frac{B}{\bar{u}} = A \implies 2\bar{u}^3 - A\bar{u} + B = 0$$

Compare with the optimal FOC:

$$4u^{*3} - 2Au^* + B = 0$$

### 5.3 Overpricing Result

**Claim:** The iterative fixed point $\bar{\lambda}$ satisfies $\bar{\lambda} \leq \lambda^*$ (i.e., iterative pricing overprices).

**Proof sketch:** Let $f(\bar{u}) = 2\bar{u}^3 - A\bar{u} + B$ and $g(u^*) = 4u^{*3} - 2Au^* + B$.

At $u = u^*$: $f(u^*) = 2u^{*3} - Au^* + B = (2u^{*3} - Au^* + B)$.

From $g(u^*) = 0$: $B = 2Au^* - 4u^{*3}$, so:
$$f(u^*) = 2u^{*3} - Au^* + 2Au^* - 4u^{*3} = Au^* - 2u^{*3} = u^*(A - 2u^{*2}) = u^*(A - 2\lambda^*)$$

Since at the optimum $\lambda^* < A/2$ (from the quadratic without buffer, and the buffer only reduces the optimum), we have $A - 2\lambda^* > 0$, so $f(u^*) > 0$.

Since $f(\bar{u}) = 0$ and $f(u^*) > 0$, and $f$ is eventually increasing for large $u$, this implies $\bar{u} < u^*$, hence $\bar{\lambda} < \lambda^*$.

**This is the AMoD analog of Yan's Theorem 2: iterative per-trip pricing systematically overprices.**

### 5.4 Capacity Spiral (New, Beyond Yan)

In AMoD, overpricing has an additional consequence not present in Yan's setting:

1. Overpricing $\to$ lower demand $\bar{\lambda} < \lambda^*$
2. Lower demand $\to$ higher per-user buffer cost $B/\sqrt{\bar{\lambda}} > B/\sqrt{\lambda^*}$
3. Higher cost estimate $\to$ **larger fleet investment** $K(\bar{\lambda}) > K(\lambda^*)$ per user
4. Larger fleet $\to$ higher capital cost to recover $\to$ even higher prices

This is a **capacity spiral** that doesn't exist in Yan because Yan has no fleet investment decision. In AMoD, the death spiral has TWO reinforcing loops: pricing and investment.

Moreover, the fleet investment is **sunk** — once the platform buys too many vehicles based on inflated cost estimates, it's locked into a high-cost structure that forces continued overpricing.

---

## 6. Schedule-Contingent Pricing Properties

### 6.1 Optimal Price Comparison

Per-trip optimal price: $p_f^* = 1 - \lambda^*$ where $\lambda^*$ solves the cubic
Subscription optimal price: $p_s^* = (1 - \delta + c_{op} + C_v/r)/2$

The subscription price is **lower** than the per-trip price when:

$$p_s^* < p_f^* \iff \frac{1 - \delta + c_{op} + C_v/r}{2} < 1 - \lambda^*$$

$$\iff \lambda^* < \frac{1 + \delta - c_{op} - C_v/r}{2} = \frac{A + \delta}{2} - \delta = \frac{A - \delta}{2} = \mu^*$$

But we know $\mu^* < A/2$ and the per-trip $\lambda^*$ can be larger than $A/2$ only without the buffer penalty. With the buffer, $\lambda^* < A/2$. So the comparison is:

If $\lambda^* > \mu^* = (A-\delta)/2$: per-trip serves more users at lower per-user price
If $\lambda^* < \mu^*$: subscription serves more users at lower price

For moderate to high $C_v$ (where buffer is costly), $\lambda^*$ can be quite small, making $\lambda^* < \mu^*$ — meaning subscription simultaneously serves more users AND charges less.

**This is the altruistic property: in the right regime, subscription is cheaper for users AND more profitable for the platform.**

### 6.2 Marginal Buffer Cost Interpretation

In a mixed regime (with heterogeneous $\delta$, discussed in extensions), the optimal price gap satisfies:

$$p_f^* - p_s^* = \underbrace{\delta}_{\text{commitment compensation}} + \underbrace{\frac{\partial (C_v \cdot K)}{\partial N_f} - \frac{\partial (C_v \cdot K)}{\partial N_s}}_{\text{marginal buffer cost difference}}$$

$$= \delta + \frac{z \cdot C_v \sqrt{r-1}}{2r\sqrt{N_f}}$$

The platform pays users (via lower price) exactly the marginal fleet cost they save by committing. This is **information purchase**: the scheduled discount is the price the platform pays to acquire demand predictability.

---

## 7. Competition with Car Ownership

### 7.1 Setup

A car owner pays monthly cost $c_{own}$. They switch to AMoD subscription if:

$$p_s + \delta \leq c_{own}$$

At the optimal subscription price:
$$p_s^* = \frac{1 - \delta + c_{op} + C_v/r}{2}$$

The subscription attracts car owners iff $p_s^* + \delta \leq c_{own}$:

$$\frac{1 + \delta + c_{op} + C_v/r}{2} \leq c_{own}$$

$$C_v \leq r(2c_{own} - 1 - \delta - c_{op})$$

### 7.2 Viable Market Condition

For subscription AMoD to have a viable market competing with car ownership:

$$\boxed{C_v < r(2c_{own} - 1 - \delta - c_{op})}$$

**Numerical example:** $r = 6$, $c_{own} = 0.6$ (normalized), $\delta = 0.05$, $c_{op} = 0.05$:

$$C_v < 6(1.2 - 1 - 0.05 - 0.05) = 6 \times 0.1 = 0.6$$

If monthly AV cost is below $C_v = 0.6$ (in the normalized units), subscription AMoD can compete with car ownership.

---

## 8. Summary of Analytical Results

### Result Map

| Result | Statement | Analog in Yan |
|---|---|---|
| **Regime 1 optimal** | FOC gives cubic $4u^3 - 2Au + B = 0$. Viable iff $C_v < C_v^{crit,1}$. Phase transition (discontinuity) at $C_v^{crit,1}$. | Proposition 1, Remark 1 |
| **Regime 2 optimal** | Closed-form quadratic $\mu^* = (A-\delta)/2$. Viable iff $C_v < C_v^{crit,2}$. | Theorem 3 (simpler closed form) |
| **Iterative overpricing** | Fixed point of iterative pricing satisfies $\bar{\lambda} < \lambda^*$. AMoD has additional capacity spiral. | Theorems 1-2 |
| **Regime comparison** | Four regimes over $C_v$: per-trip optimal, subscription optimal, subscription only, no service | Remark 1 (but richer structure) |
| **Altruistic property** | For moderate-to-high $C_v$, subscription simultaneously has higher profit and lower user payments | Proposition 3 |
| **Ownership competition** | Subscription viable against cars iff $C_v < r(2c_{own} - 1 - \delta - c_{op})$ | New (not in Yan) |

### What Remains to be Done

1. **Rigorous proof of overpricing (Claim in Section 5.3):** The proof sketch needs to be tightened. Need to verify the monotonicity argument for the cubic.
2. **Exact characterization of $C_v^{cross}$:** The crossover between Regime 1 and Regime 2 requires equating $\Pi_1^*$ and $\Pi_2^*$, which involves matching a cubic solution to a quadratic. May not have closed form but can be characterized implicitly.
3. **Convergence analysis of iterative algorithm:** Need to show convergence (not just fixed-point characterization). Analogous to Yan's Theorem 1.
4. **Extension to heterogeneous $\delta$:** Needed for interior solutions where both types coexist. This is the richer model for extensions.
5. **Numerical calibration with real data.**

---

## 9. Extension: Heterogeneous Commitment Cost

For interior solutions where both scheduled and flexible users coexist, assume $\delta_i \sim U[0, \Delta]$ independent of $v_i \sim U[0,1]$.

Let $d = p_f - p_s \geq 0$ be the flexibility premium.

**Demand functions** (for $d \leq \Delta$ and $1 - p_f > 0$):

$$N_s = \frac{1}{\Delta}\int_0^{d} (1 - p_s - \delta)\, d\delta = \frac{d(2(1-p_s) - d)}{2\Delta}$$

$$N_f = \frac{\Delta - d}{\Delta}(1 - p_f) = \frac{(\Delta - d)(1 - p_s - d)}{\Delta}$$

The profit function becomes:

$$\Pi(p_s, d) = p_s \cdot N_s + (p_s + d) \cdot N_f - C_v \cdot K(N_s, N_f) - (N_s + N_f) \cdot c_{op}$$

where $K(N_s, N_f) = (N_s + N_f)/r + z\sqrt{r-1}\sqrt{N_f}/r$.

This is a two-variable optimization over $(p_s, d)$. The FOC system will be more complex but tractable. The key structural result should be:

$$d^* = \frac{z \cdot C_v \sqrt{r-1}}{2r\sqrt{N_f^*}} + \text{demand elasticity correction}$$

i.e., the optimal flexibility premium equals (approximately) the marginal buffer cost difference, confirming the "information purchase" interpretation.

**This extension is deferred to a later stage of the project.**
