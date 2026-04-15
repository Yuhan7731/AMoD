**方向A：Subscription Pricing + Fleet Sizing（最接近Yan的"Pricing Shared Rides"风格）**

**标题思路**: "Selling Access, Not Trips: Subscription Pricing and Fleet Sizing for Autonomous Mobility Services"

**核心模型**:

- 用户有两个选择：(1) 保留私家车（guaranteed access, 高固定成本），(2) 订阅AV服务（subscription fee, 有SLA约束的access guarantee）
- 平台决定：subscription价格、fleet size、service window承诺
- 关键数学结构：用户的mode choice model（logit或threshold model）+ 平台的chance-constrained fleet sizing

**核心insight（类似Yan论文的"pricing paradox"）**:

- **Pooling effect**: 当N个订阅用户共享一个fleet时，所需fleet size远小于N（类似AWS的超卖）。这个pooling ratio是subscription模式的经济基础。
- **但**: pooling的收益取决于用户时空需求的**相关性**——如果所有订户都在早8点要车去同一方向，pooling效果很差。这创造了一个**subscription design problem**: 平台应该如何设计不同tier（如peak-guaranteed vs off-peak-only）来最大化pooling效果？
- 这直接回到了你提到的**均值-方差**框架：subscription本质上是把用户的个体需求方差pool在一起，利用大数定律降低聚合不确定性。

**技术贡献**:

- 证明subscription pricing下fleet size的scaling law（类似√n scaling in newsvendor）
- 表征最优tier structure（类似airline revenue management的booking classes）
- 与per-trip pricing做welfare comparison

**为什么这能发TS/OR**: 它将一个**新的商业模式问题**（subscription MaaS）映射到了**经典的capacity planning + pricing**理论框架中，并且能产生非trivial的结构性insights。



Selling Access, Not Trips: Subscription Pricing and Fleet Sizing for Autonomous Vehicle Platforms
Chat:
https://claude.ai/share/dba2a76f-1632-4391-a1dd-0450514fa852



