# AV Project — Discussion Summary

**Date:** April 2026  
**Participants:** Yuhan + Collaborator Albert Cao 
**Context:** Two conversations about the research direction, scope, and decomposition for the AV subscription pricing and fleet sizing paper.

---

## Core Framing: The Spectrum

The research is anchored by a spectrum between two extremes:

- **Left extreme (status quo):** Per-trip ride-hailing. One price per trip. No commitment, no guarantee.
- **Right extreme:** Long-term Tesla lease + FSD. Unlimited access, fixed monthly cost. Essentially private car ownership without the car.

**The research question:** Where on this spectrum can a subscription-based AV service be profitable? Under what conditions? Can we mathematically describe what happens at intermediate points — selling monthly miles/tokens rather than individual trips or unlimited access?

### The "Selling Tokens" Analogy

The subscription model is analogous to selling LLM tokens (e.g., ChatGPT at $20/month vs. $100/month). The user buys a monthly allocation of miles. Key behavioral insight: users don't compute exact usage — they buy a tier that "feels like enough" based on their pattern, similar to how people upgrade from ChatGPT Plus to Pro without counting tokens. If the platform makes the user wait, it could cost fewer miles (flexibility discount). The goal is to make the experience close enough to private car ownership that some fraction of car owners switch.

---

## Three-Layer Research Decomposition

The collaborator proposed decomposing the research into three distinct layers, each potentially a separate paper:

### Layer 1: Macro-Level System Description

**What it is:** A mathematical formulation of all the key relationships in the system — supply, demand, pricing, fleet density, service level, costs, and how they interact.

**Not an optimization problem.** This layer doesn't solve for an optimal anything. It describes the system: what are the variables, how do they relate, and what structural properties emerge? Similar to how Yan's "Pricing Shared Rides" paper characterizes when the Walrasian "death spiral" occurs — not solving for the optimal price, but showing what happens under different parameter regimes.

**Key variables identified:**

| Side | Variables | Notes |
|------|-----------|-------|
| **Demand** | Spatial-temporal demand distribution, price sensitivity, passenger mode choice | Spatial spread affects how hard it is to serve; temporal concentration determines peak fleet need |
| **Supply** | Vehicle density, operating cost, charging infrastructure density | Charging modeled as average time-to-charge (function of charger density), not exact locations |
| **Tradeoffs** | Waiting time vs. cost, revenue vs. cost | Fleet size matters only through its effect on waiting time. More fleet = less wait but higher capital cost |

**Critical simplification decisions:**
- Do NOT use logit for passenger choice — it makes everything nonlinear and intractable. Use production function / supply-demand framework instead.
- Fleet size → reduce to waiting time (a function of vehicle density relative to demand density)
- Charging infrastructure → reduce to average charging time (a function of charger density in the area)
- Don't model individual passengers — model densities and distributions
- The system must be described at a macro scale, not micro. One or two users can't move the needle (the carbon credit cautionary tale: individual behavioral incentives don't work when the scale mismatch is too large).

**Output:** Structural results about under what conditions (density ratios, price levels, demand patterns) the system is viable. Which parameter regimes lead to profitability? Where does it break down?

**Connection to Layer 2:** Layer 1's variables become Layer 2's parameters. Everything Layer 1 describes, Layer 2 takes as given and optimizes over.

**Possible merger with Layer 2:** If Layer 1 is simple enough, it folds into Layer 2 as the model setup section. If it's complex enough (many non-obvious structural results), it stands alone.

### Layer 2: Operator/Investor-Level Planning

**What it is:** Given the system model from Layer 1, solve the planning problem: How many vehicles? What pricing tiers? What service area? What level of service?

**The audience is an operator entering a city.** "I'm Waymo. I want to launch in Austin. Your model tells me: given Austin's demand density, commute patterns, and competitor pricing, I need X vehicles, should price at Y, and can expect Z profit margin."

**Decision variables:** Fleet size, subscription price(s), service area boundaries, charging infrastructure investment (capital cost), operating hours.

**Key insight:** This is where the subscription model's advantage over ride-hailing becomes concrete. In ride-hailing, you can only influence supply through driver incentives (indirect, expensive). With AVs, you have direct control — you can even operate at a loss for certain trips (loyalty programs, cross-subsidization) because there's no driver to compensate.

### Layer 3: Real-Time Operational Control

**What it is:** The actual control algorithm — dynamic pricing, vehicle repositioning, matching, schedule execution. Given that planning decisions are made, how do you operate the system minute-to-minute?

**Nature of the problem:** Not a pure Markov process — some information is persistent (fleet state, subscription commitments), some is streaming (new ride requests). Somewhere between dynamic programming and online optimization. "Like LSTM — some things I always know, some things I continuously incorporate."

**Explicit decision NOT to focus here first.** Reasons:
1. This is what ride-hailing companies already work on (even with human drivers), and they haven't solved it. Not our comparative advantage.
2. With recent AI agent tools (e.g., Claude Code, automated benchmarking), well-defined optimization problems are increasingly automatable. The hard part is knowing WHAT to optimize, not HOW.
3. Matching is particularly complex (bipartite graph + temporal uncertainty + RL for delayed matching) and is its own subfield. Getting dragged into matching details would derail the paper.

**Deferred to later work.** Can become a separate paper or thesis chapter once Layers 1–2 are established.

---

## Why AV Is Structurally Different from Ride-Hailing

The collaborator drew a key analogy: **Airlines are OR's greatest success story because they control both supply and demand simultaneously.** They set prices, manage capacity (seats), and schedule operations — all centrally. This is why OR techniques (revenue management, scheduling optimization) work so well for airlines.

AV platforms have the same structural property:
- **No driver agency.** In ride-hailing, you must incentivize drivers to reposition — indirect, costly, unreliable. With AVs, you send the vehicle directly.
- **Centralized fleet control.** Every vehicle is a company asset, not an independent contractor. You can operate individual trips at a loss if strategically beneficial.
- **Pre-commitment possible.** Subscriptions are like airline tickets — selling a future contract, not an on-demand service. This enables overbooking/pooling strategies.

This is NOT just a cost difference (no driver salary). It's a structural difference in controllability that changes the entire optimization landscape.

---

## Methodological Approach

### Style: Proof-Based Interpretation (like Yan's paper)

The target is analytical characterization, not black-box optimization. The paper should prove structural properties:
- Under what parameter regimes is subscription viable?
- What drives the phase transition between viable and non-viable?
- How do key variables (density, price, demand concentration) interact?

This contrasts with computational optimization papers that say "the solver tells you to do X" and then discuss why. The goal is derivation of properties, not discussion of numerical results.

### Target Venue: Transportation Science or Operations Research

The analytical style and structural contribution align with TS/OR expectations. Not a CS/ML venue — no algorithmic novelty claim needed.

### What to Read First

- **Yan, Yan & Shen (2026), "Pricing Shared Rides"** — Primary template. Study how they characterize the Walrasian death spiral, derive regime conditions, and present structural results.
- **Production function / supply-demand models** — The collaborator suggested looking at economic production curve approaches rather than discrete choice models for demand, to keep the math tractable.
- **Jinhua's early AV fleet management paper (~2018)** — The advisor's original work that recognized the AV-as-asset opportunity. Starting point for the literature lineage.

---

## Collaboration Structure

| Role             | Responsibility                                                                                                                                                |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Collaborator** | High-level insights, mathematical formulation ideas, help with proofs and structural analysis. Available intermittently (working at Uber starting June 2026). |
| **Yuhan**        | Primary implementer. Reading literature, building formulations, writing the paper, determining feasibility. Controls the pace.                                |

**Agreed working mode:** Yuhan drives progress and timeline. Collaborator provides input when available — high-level direction, mathematical insights, feedback on formulations. Similar to how the RL matching paper worked with the other collaborator (Jiang Xuan).

---

## Open Questions

- [ ] Can Layers 1 and 2 be one paper or should they be separate? Depends on complexity of Layer 1.
- [ ] What is the right demand model that avoids logit complexity but captures mode choice? Production function approach needs more investigation.
- [ ] How to handle spatial heterogeneity without making the model intractable? Density-based abstraction seems promising but needs formalization.
- [ ] What data to use for numerical calibration? NYC taxi / Chicago TNP data for demand distributions; AV cost estimates from industry reports.
- [ ] How does this connect to the thesis? Layer 1+2 (system description + planning) maps directly to the scheduling–operations bridge: subscription converts random demand into (partially) scheduled demand, changing the fleet sizing problem from pure operations to joint scheduling-operations.

---

## Key Takeaway

The most valuable contribution is NOT solving an optimization problem — it's **understanding the system well enough to know what to optimize.** Layer 1 (what are the variables and how do they interact?) is the intellectual core. Layer 2 (given that understanding, what should an operator do?) is the practical payoff. Layer 3 (real-time control) is downstream execution that will increasingly be handled by automated tools. The research should focus where human insight is irreplaceable: structural understanding of a new market paradigm.
