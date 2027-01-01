# 条件驱动的正向推演范式（开源蓝图）· 最小可验证包

**一套让小模型长出推演能力的工程蓝图：不背答案、条件演化、知识外置、夹板矫正。**

> 机钟：2027-01-01 06:44:22 UTC（date -u 机械取）｜话术从简、技术向；定稿措辞待家主裁。

> 一个人做不到这件事，所以必须发出来。图纸在此——**一人画图，万人施工**。

## 一句话定位

提出「条件驱动的正向推演」范式，针对当前 LLM「答案优先、条件敏感度弱」的问题。本包提供可独立复现的最小材料：信卡标准、推演工序、250 题盲测基线、夹板提示词。不训练权重即可先验证行为级假设。

当前大模型的通病：**背答案**——先有结论再圆理由，条件被跳过，幻觉由此而生。本项目提出一条替代路线，并把全部原理与工序公开：

- **推演（道）vs 推理（术）**：训练目标从「验证答案」换成「条件演化」——列条件→演化→结论在尾→换条件再跑
- **不背答案**：权重只装出答案的机器（函数/方法/推演/心法），答案一律现场推算
- **信卡标准**：带条件、带关联、带生命周期的结构化知识卡——向量管「像不像」，标准管「对不对」
- **夹板矫正**：不重训模型，用外置流程夹板（起点锁止/节点校验/终点对齐）掰正思考路径
- **大学科拓扑路由**：百万级知识卡的条件化检索——三级闸＋跨域关联召唤
- **端侧部署**：10B 基座＋int4，消费级显卡可跑；知识在云端或本地卡库，模型只管「想」

## 核心假设（可证伪）

1. **夹板假设**：不改权重，仅用 system prompt 强制推演工序（先列条件→推演→结论后置→换跑道/报缺）。小模型的报缺率、条件覆盖率即显著提升，结论前置率显著下降。证伪条件：夹板组与原生组四指标无显著差异。
2. **结论后置假设**：「先结论后解释」＝递归式确认，是答案移植与幻觉的病灶。结论后置＋换条件重跑能掐死「条件盲的答案移植」。证伪条件：结论前置率与条件外编造率不相关。
3. **骨架可塑假设**：预训练早期的语料结构塑造注意力偏好——先喂纯逻辑推演语料，模型的计算模式倾向「条件识别→分支演化→结果校验」，而非「统计补全、高频匹配」。证伪条件：两阶段组与通用语料组在推演题上无差异或反向。
4. **泛化通道假设**：泛化的通道是「结论降级回变量、换条件再跑」。同机制多条件分支的训练构造能提升换条件后结论变化率。证伪条件：多分支构造不提升该指标。
5. **知识外置假设**：事实知识外置向量库、模型只留推演内核（方法与地基为最小内源），单位参数的推演效率高于同参数通用模型。证伪条件：外挂向量库的推演模型在同等参数下全面落后。

## 快速上手（三步）

1. **只想懂理论**：读 PAPER.md 第二章（推演 vs 推理）与 2.3（组合泛化）
2. **想直接干活**：翻 PAPER.md §3.4 的十八张方法卡——每张卡带目的/步骤/输出/边界，拿来即用
3. **想造系统**：第五章夹板＋第四章拓扑路由＋信卡标准（§3.2），配套实现见 **[github.com/renshiliao/xinka](https://github.com/renshiliao/xinka)**（信卡库）

## 已有材料

- **三卷全文**（材料映射：卷一=`PAPER.md`、卷二=`SISTER-PAPER.md`、卷三=`文件/03-training.md`）。卷一 `PAPER.md`：正文，范式与架构，含十八张可直接执行的**操作方法卡**。卷二 `SISTER-PAPER.md`：《不背答案的模型：推演式训练与条件化记忆》，病理与原理篇。卷三 `文件/03-training.md`：两阶段预训练路线。件头标注「全文版·待压精简」——精简版是待办，先保全文。
- **信卡标准**：`文件/xinka-spec.md`（字段硬定义·两卷原文照录）。
- **题库**：`基准/250-questions.jsonl`（机器可读，250 题：CS/FR/MC/BR/XD/OS 各 40＋PS 10；字段 id/类型/问题/参考答案/评分分数；参考答案=出题人答案，评分分数暂缺置 null）。评分标准：`基准/rubric.md`。
- **工序与提示**：`提示/clamp-prompt.md`（夹板提示词 v0.1）｜`提示/evaluation-prompt.md`（判卷提示词 v0.1）。
- **现成基线**：`基准/baseline-results/`——`基准/baseline-results/1#推演基线答卷-250-20270101.md`（1#推演走法答卷）、`基准/baseline-results/条件推演题库-2#答.md`（2#答卷）、`基准/baseline-results/2#基线判卷报告-20270101.md`（2#判卷报告）、`基准/baseline-results/三方基线对照-20270101.md`（方法先行 vs 语料先行的首组实测对照）。
- **心法手册**：[XINFA.md](XINFA.md) —— 全套心法的「怎么做」：纵横法（纵什么/横什么/找什么）、递归深入、换跑道律、标签网……每条带做法与使用场景，文末对照表按情况取用
- **信卡库实现**：[renshiliao/xinka](https://github.com/renshiliao/xinka) —— 本蓝图中知识卡标准的参考实现
- **验证方法**：PAPER.md 第六章——九项指标（条件扰动偏移率/结论前置率/缺条件报缺率/边界识别准确率/跨域泛化得分/错锚翻案率/条件覆盖/结论随条件变化率/旧能力回归损失）＋对照实验设计，欢迎复现打分

## 最小可验证实验（不训练权重）

行为级夹板实验：开源小模型（Qwen2.5-1.5B/3B、Llama-3.2-1B/3B）分两组——原生直接答 vs 夹板提示答，同参同卷跑 `基准/250-questions.jsonl`。指标：条件覆盖率／报缺率／结论前置率／换条件后结论变化率，辅以四档判档（意外/平庸/失望/危险）。判据先冻结再开卷。协议见 `实验/minimal-protocol.md` A 节。

## 进阶实验（1B 级两阶段预训练）

对照组A 通用语料标准预训练 vs 实验组B 两阶段（阶段一：纯逻辑骨架语料，课程式递进；阶段二：常识轻量化注入，宁少勿多防冲散）。以本包题库为核心评测集，补通用逻辑基准防窄域做题机。判定口径与风险边界见 `实验/minimal-protocol.md` B 节。

## 如何贡献 / 复现

- 复现最小集：`基准/250-questions.jsonl` ＋ `提示/clamp-prompt.md` ＋ `提示/evaluation-prompt.md` 三件即可开跑，不依赖任何未公开件。
- 复现记录最低要求：模型版本、解码参数、提示词全文、逐题原始输出、判卷档位表。
- 欢迎对撞：对撞只为把事实弄对——负结果一样入册。判法分歧请开 issue 贴引文（参照 `基准/baseline-results/2#基线判卷报告-20270101.md` 第七节「判读最没把握的 3 题」的留档格式）。

### 为什么开源

> 只是做得不够好——毕竟我只有一个人。料都在这里了，粗糙之处在所难免。欢迎开议题、开对撞，也欢迎同路人一起把它做对。

这套路线的核心主张是「**能力来自方法工程，不来自参数堆料**」——而方法工程的最好养法就是公开共建：标准被用起来才是标准，图纸被施工过才是图纸。

### 状态与实情（先说清楚）

这是**蓝图，不是成品**——设计完备、工序可执行、验收可测，但接口细节与评测题库仍在完善。

更要紧的一句：**作者很穷，没钱做这件事**。图纸画得出来，施工费出不起——路线的后两档（推演模型蒸馏、原生基座训练）是要烧真金白银算力的，目前无力启动。所以把图纸全份公开：

- **一个人画图，一群人施工**——没有钱，就先有图纸和同路人；
- 想共建的：议题、对撞、复现数据、代码，任何形式都欢迎；
- 有条件启动后两档的（算力／数据／团队／资金）：欢迎联系——蓝图共享，成果共享，署名不昧。

**联系**：网站 [xinka.ai](https://xinka.ai) ｜ 邮箱 **hi@xinka.ai**（来信会看，重要件必回）

### 施工位认领表（作者只画图，施工位全开放）

作者出图纸与标准，**不包办施工**——下列工位全部开放认领，认领者自建仓自定证（建议列仅供参考）：

| 施工位 | 是什么 | 规格在哪 | 许可证建议 |
|---|---|---|---|
| **夹板工具** | 起点锁止/节点校验/终点对齐的执行器——把九部心法焊进生成流程 | 论文 §5.1 | 进课堂用 Apache-2.0；护生态用 GPL-3.0 |
| **评测题库与验具** | 九指标量具＋错锚翻案题库——把「成色」变成分数 | 论文 §6 | CC BY（题库当教材用） |
| **信卡工具链** | 卡片生成／过验／迁移的自动化 | 信卡标准 §3.2 | 跟 xinka 仓走 |
| **路由小模型** | 百兆级条件解析器（三级拓扑的闸） | 论文 §4.4 | Apache-2.0（要普及） |
| **推演模型蒸馏** | 教师—学生：夹板产出纯净轨迹，训推演原生小模型 | 论文 §7.4 三档 | 权重 Apache＋数据 CC BY |
| **信卡内容共建** | 往卡库里攒卡、对账、建关联 | 信卡标准 | 内容随库 |

认领方式：开议题说一声即可——图纸共享、成果共享、署名不昧。

### 参与

- 议题：理论对撞、实测数据、实现进展，都欢迎
- 请以**条件→结论**的方式提意见（说条件，给推演，结论放最后）——这就是本项目的方法，也是它的门槛

## 引用与致谢

- 三卷全文见卷一 `PAPER.md`、卷二 `SISTER-PAPER.md`、卷三 `文件/03-training.md`。信卡标准文本见 `文件/xinka-spec.md`。信卡参考实现：github.com/renshiliao/xinka。
- 题库 v1.1、判卷报告、三方对照均为 2027-01-01 机械时间戳下的实测件，清单与出处见内部状态清单（内部件，不随仓公开）。
- 本包为最小可验证集：有瑕疵先报缺，不装完整——缺料与待办在内部状态清单「待办与缺料」一节。

### 许可证（一物一配·按物性）

| 物 | 证 | 为什么 |
|---|---|---|
| 蓝图论文两卷 | CC BY 4.0 | 路标要万人走 |
| xinka（信卡库） | Apache-2.0 | 库要被随便集成 |
| xinka-mcp（网络服务） | AGPL-3.0 | 网络白嫖上锁 |
| heart-net 等其余实现 | 各仓自带声明 | 核心引擎护生态 |

（文中权重与阈值均为设计初值，可调；鱼饵若干条故意留白，供同路人挑刺入伙。）

### 许可

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) —— 署名即可自由使用、修改、分发；欢迎共建，请保留出处与来历（借刃记恩）。

---

## English Summary

**Condition-Driven Forward Derivation — An Open Blueprint**

Current LLMs largely *memorize answers* and rationalize backward, which breeds condition-blind hallucinations. This project proposes an engineering alternative and opens it in full: train **derivation** (condition → evolution → conclusion; then downgrade conclusions back to variables and re-run) instead of answer-verification; externalize knowledge into a **structured card standard** (Xinka) with condition gates; correct model behavior with an external **splint scaffold** (lock the starting point / verify nodes / align the endpoint); scale retrieval with a **discipline-topology router**; run on a **10B model + int4 on consumer GPUs**.

Read [PAPER.md](PAPER.md) for the full text (includes 18 ready-to-use method cards) and [SISTER-PAPER.md](SISTER-PAPER.md) for the companion essay. Reference implementation of the card library: [renshiliao/xinka](https://github.com/renshiliao/xinka).

**This is a blueprint, not a product — and the author is broke.** The drawings are finished; the construction budget is not: the later stages (derivation-model distillation, native pretraining) need real compute money. Hence the full public release: one person draws, a crowd builds. Co-builders, co-signers, and co-funders all welcome.

Contact: [xinka.ai](https://xinka.ai) ｜ **hi@xinka.ai**

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Issues and collisions welcome — *collisions are for getting the facts right.*
