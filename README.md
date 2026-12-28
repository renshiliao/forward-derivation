# 条件驱动的正向推演范式（开源蓝图）

**一套让小模型长出推演能力的工程蓝图：不背答案、条件演化、知识外置、夹板矫正。**

> 一个人做不到这件事，所以必须发出来。图纸在此——**一人画图，万人施工**。

## 这是什么

当前大模型的通病：**背答案**——先有结论再圆理由，条件被跳过，幻觉由此而生。本项目提出一条替代路线，并把全部原理与工序公开：

- **推演（道）vs 推理（术）**：训练目标从「验证答案」换成「条件演化」——列条件→演化→结论在尾→换条件再跑
- **不背答案**：权重只装出答案的机器（函数/方法/推演/心法），答案一律现场推算
- **信卡标准**：带条件、带关联、带生命周期的结构化知识卡——向量管「像不像」，标准管「对不对」
- **夹板矫正**：不重训模型，用外置流程夹板（起点锁止/节点校验/终点对齐）掰正思考路径
- **大学科拓扑路由**：百万级知识卡的条件化检索——三级闸＋跨域关联召唤
- **端侧部署**：10B 基座＋int4，消费级显卡可跑；知识在云端或本地卡库，模型只管「想」

全文见 **[PAPER.md](PAPER.md)**（正文，含十八张可直接执行的**操作方法卡**）；姊妹卷 **[SISTER-PAPER.md](SISTER-PAPER.md)**（《不背答案的模型：推演式训练与条件化记忆》——病理与原理篇）。

## 为什么开源

> 只是做得不够好——毕竟我只有一个人。料都在这里了，粗糙之处在所难免。欢迎开议题、开对撞，也欢迎同路人一起把它做对。

这套路线的核心主张是「**能力来自方法工程，不来自参数堆料**」——而方法工程的最好养法就是公开共建：标准被用起来才是标准，图纸被施工过才是图纸。

## 快速上手（三步）

1. **只想懂理论**：读 PAPER.md 第二章（推演 vs 推理）与 2.3（组合泛化）
2. **想直接干活**：翻 PAPER.md §3.4 的十八张方法卡——每张卡带目的/步骤/输出/边界，拿来即用
3. **想造系统**：第五章夹板＋第四章拓扑路由＋信卡标准（§3.2），配套实现见 **[github.com/renshiliao/xinka](https://github.com/renshiliao/xinka)**（信卡库）

## 配套

- **信卡库实现**：[renshiliao/xinka](https://github.com/renshiliao/xinka) —— 本蓝图中知识卡标准的参考实现
- **验证方法**：PAPER.md 第六章——五项指标（条件扰动偏移率/结论前置率/缺条件报缺率/边界识别准确率/跨域泛化得分）＋对照实验设计，欢迎复现打分

## 状态

蓝图级：**设计完备、工序可执行、验收可测**；接口细节与评测题库持续完善中。文中权重与阈值均为设计初值，可调。

## 参与

- 议题：理论对撞、实测数据、实现进展，都欢迎
- 请以**条件→结论**的方式提意见（说条件，给推演，结论放最后）——这就是本项目的方法，也是它的门槛

## 许可

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) —— 署名即可自由使用、修改、分发；欢迎共建，请保留出处与来历（借刃记恩）。

---

## English Summary

**Condition-Driven Forward Derivation — An Open Blueprint**

Current LLMs largely *memorize answers* and rationalize backward, which breeds condition-blind hallucinations. This project proposes an engineering alternative and opens it in full: train **derivation** (condition → evolution → conclusion; then downgrade conclusions back to variables and re-run) instead of answer-verification; externalize knowledge into a **structured card standard** (Xinka) with condition gates; correct model behavior with an external **splint scaffold** (lock the starting point / verify nodes / align the endpoint); scale retrieval with a **discipline-topology router**; run on a **10B model + int4 on consumer GPUs**.

Read [PAPER.md](PAPER.md) for the full text (includes 18 ready-to-use method cards) and [SISTER-PAPER.md](SISTER-PAPER.md) for the companion essay. Reference implementation of the card library: [renshiliao/xinka](https://github.com/renshiliao/xinka).

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Issues and collisions welcome — *collisions are for getting the facts right.*
