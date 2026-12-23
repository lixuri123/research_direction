# 研究方向图：已读论文与已做实验

更新：2026-12-23  
用途：选方向 + 长期阅读记录  
原则：以科学问题为中心；论文和实验是证据，不把聊过等同于精读，不把预印本等同于 A 会主会。

## 收录范围

- 重点来源：NeurIPS 2026、ICML 2026、ICLR 2026、ACL 2026、EMNLP 2026。
- 补充来源：其他 A 会/顶刊、Findings、Workshop、最近半年 arXiv 预印本。
- 收录标准：读过、深入探讨过或已经了解其问题与结论。
- 证据等级分开标注：`主会`、`Findings/Workshop`、`预印本`、`待核 venue`。
- 状态：`探索中`、`候选`、`待证伪`、`暂停`、`已淘汰`。目前没有方向正式立项。

## 一页总览

```text
                         机制可解释性
                              |
        ------------------------------------------------
        |              |              |                |
  Q1 可读≠可用     Q2 混合架构     Q3 表示基底      Q5 训练改变什么
  候选             候选 01         候选             暂停/待重估
        |              |              |                |
  knowing-doing    查询/检索分工   SAE vs 神经元    RLVR vs 蒸馏
  参数绑定         重复计算        电路可靠性       Pass@K/内部漂移
        |
  Q6 Agent 约束与状态失效（行为现象层）
  长任务约束已有 benchmark；收益→违规已淘汰

  Q4 干预证据是否可信（横切所有问题）
  steering / patching / DAS 的有效性、副作用与伪因果
```

| 问题 | 当前判断 | 最强证据 | 你的实验 | 下一步 |
|---|---|---|---|---|
| Q1 内部信息为什么可读却不可用？ | 候选 | Knowing–Doing Gap、When2Tool | latent-repair、约束选择 pilot | 找新对象，如参数绑定；或做更好的耦合修复 |
| Q2 混合架构如何构造查询、完成检索？重复计算为何有益或有害？ | 候选 01 | Key Handoff、Who Asks Who Answers | Qwen3.5-2B 第 4–7 层 loop | 固定变量，拆 linear/full/MLP |
| Q3 SAE、神经元与电路，哪个基底更可信？ | 候选 | 2026 电路可靠性论文组 | SAE hands-on、20 神经元 | 先定现象，再比较基底 |
| Q4 干预为什么有效、失效或误导？ | 横切方法问题 | Parasite Features、Multiple Mediators | steering+loop、SAE feature 干预 | 所有机制结论都要加因果对照 |
| Q5 RLVR 与蒸馏改变的是同一类能力吗？ | 暂停/待重估 | Venhoff、Fixed-SAE Track | RFT 与 Instruct Pass@K | 文献足够后再决定是否恢复 |
| Q6 Agent 为什么不使用已有约束/状态？ | 行为层候选 | StateTrack、House Rules | 历史选择、价格约束、旅行 pilot | 不重复 benchmark；转机制或边界条件 |

---

# Q1：内部信息为什么可读却不可用？

状态：**候选**  
核心分歧：探针能读出判断，不等于模型在行动时使用了该判断；外部提醒有效，也不等于内部耦合已修复。

## 论文证据

| ID | 论文 | 来源等级 | 关键发现 | 对你的价值/限制 |
|---|---|---|---|---|
| P01 | [Model-Adaptive Tool Necessity Reveals the Knowing-Doing Gap in LLM Tool Use](https://arxiv.org/abs/2605.14038) | NeurIPS 2026，arXiv 标注 Camera Ready | 工具必要性与行动准备都可线性读出，但在晚层最后 token 近乎正交 | 双探针骨架；认知标签是客观必要性，不是主观信念 |
| P02 | [LLM Agents Already Know When to Call Tools - Even Without Reasoning](https://neurips.cc/virtual/2026/loc/sydney/poster/148531) | NeurIPS 2026 官方 poster | 探针读出工具必要性，Probe&Prefill 减少工具调用 | “探针+提醒”已被占位，只能作 baseline |
| P03 | [Patches of Nonlinearity: Instruction Vectors in Large Language Models](https://aclanthology.org/2026.acl-long.559/) | ACL 2026 Long | instruction vector 像后期电路选择器，作用非线性、超可加 | 约束可能不是被删除，而是路径被改选 |
| P04 | [How Do Agentic LLMs Decide to Call Tools? A Tool-Call Vector Shaped by Suppression](https://arxiv.org/abs/2610.09624) | NeurIPS 2026，arXiv 标注 Main Poster | tool-call vector 可因果翻转行动；分析动词通过抑制特征起作用 | 最小配对 + patching + transcoder 的范式 |
| P05 | [Beyond the Black Box: Interpretability of Agentic AI Tool Use](https://arxiv.org/abs/2605.06890) | 预印本 | SAE feature probe 可读工具需求与风险；raw residual probe 更准 | SAE 价值在定位和命名，不在最高准确率 |
| P06 | Internal-State Probes Read the Situation, Not the Action | ICML 2026 Workshop | 探针容易读出场景，却难以预测未来行动，跨域迁移弱 | 警告：读出约束文本不等于读出行动意图 |

## 你的实验

- **E05 latent-repair**：单跳已知、组合失败；注入桥梁城市并 loop 有交互效应，但内部感知仍弱，explicit two-step 更强。
- **E07 约束选择 pilot**：独立诊断正确时仍可能违规；但“收益越高越容易违规”未稳定复现，已淘汰该表述。

## 未解决问题

1. 新对象：模型知道正确参数，却在工具调用中填入旧值或错误值，即参数绑定 gap。
2. 更好的方法：只在认知与行动不一致时做最小内部干预，比较强制 token、预填充提醒和始终 steering 的收益与副作用。
3. 因果标准：探针方向正交之外，必须用 patching/steering 证明信号能控制行动。

---

# Q2：混合架构如何构造查询、完成检索？重复计算为何有益或有害？

状态：**候选 01**  
核心分歧：全注意力负责精确检索、循环状态负责控制的二分法，正在被“线性注意力构造查询、循环记忆也可被查询、信号可解码但影响变弱”等结果修正。

## 论文证据

| ID | 论文 | 来源等级 | 关键发现 | 未解释点 |
|---|---|---|---|---|
| P07 | [What Attention Recalls and Recurrence Controls in Hybrid Language Models](https://aclanthology.org/2026.findings-emnlp.2061/) | Findings of EMNLP 2026 | exact retrieval 主要经 attention；language/persona 主要经 recurrent state | cache 通道结论不能直接等同于层计算分工 |
| P08 | [The Key Handoff: Retrieval in Hybrid Language Models](https://arxiv.org/abs/2609.32942) | 预印本 | recurrent layers 携带 bridge key，attention 将其转化为答案；部分后续 recurrent memory 可被 key 查询 | 不同信息类型为何读取能力不同 |
| P09 | [Who Asks, Who Answers: Linear Attention Builds the Query in Hybrid Language Models](https://arxiv.org/abs/2611.01909) | 预印本 | linear attention 构造 softmax attention 的 query；transplant 可重定向检索 | query 在重复计算后如何变化 |
| P10 | [How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory](https://arxiv.org/abs/2612.28608) | 预印本 | 答案仍可从 linear-attention outputs 解码，但对输出影响约缩小一个数量级；等范数噪声不是中性对照 | 可解码性与可用性由什么决定 |
| P11 | [Attention Spoils Recurrence: Reversing Memory Roles in Hybrid Language Models](https://arxiv.org/abs/2612.21548) | 预印本 | 训练可改变 recurrent memory 的检索能力 | 功能分工有多少来自架构、多少来自训练激励 |
| P12 | Depth Without Composition | 预印本，待核细节 | 与两跳组合失败相邻 | 引用前核查模型、任务和结论边界 |

## 你的实验

- **E05 latent-repair**：Qwen3.5-2B-Base 为 18 层 linear attention + 6 层 full attention；重复的第 4–7 层恰好是一个完整周期。
- 配对重统计：注入正确城市后 loop，原模板题对净 +46/256，迁移模板净 -25/256。
- 限制：模板、初始准确率、提升空间同时变化；完整层包含 attention、MLP、norm；第 7 层输出重入第 4 层是分布外输入。

## 下一步证伪

固定实体、事实、候选和问法，只改变重复对象：完整 4–7 层、4–6 层、第 7 层、attention 子模块、MLP 子模块、真实配对 activation replacement。先按初始置信度分层，再比较收益与损害。

---

# Q3：SAE、神经元与电路，哪个表示基底更可信？

状态：**候选**  
核心分歧：SAE 特征更易命名，不必然更具因果忠实性；神经元基底更直接，也不必然可读或可干预。

## 论文证据

| ID | 论文 | 来源等级 | 关键点 |
|---|---|---|---|
| P13 | All Circuits Lead to Rome | ICML 2026 主会 | 重新审视 circuit/sheaf discovery 的功能各向异性 |
| P14 | Query Circuits | ICML 2026 主会 | 用电路解释模型如何回答用户 prompt |
| P15 | Certified Circuits | ICML 2026 主会 | 给 mechanistic circuits 稳定性保证 |
| P16 | Formal Mechanistic Interpretability | ICLR 2026 主会 | 自动电路发现与可证明保证 |
| P17 | Many Circuits, One Mechanism | TMLR 2026 | 同一机制可对应多条电路；不能写成 NeurIPS 主会 |
| P18 | Barez et al. mechanistic interpretability survey，arXiv:2611.08438 | 预印本综述 | SAE、探针、电路与干预的系统地图；第 7 章尚未完全理解 |
| P19 | Matryoshka SAE / feature absorption 相关工作 | 背景，venue 待核 | 吸收率可大幅下降，但 toy 复现未成功 |

## 你的实验

- **E02 SAE hands-on**：Qwen3.5-2B layer 8 SAE 评估与单特征干预；单例显示特征作用非单调，不能泛化。
- **E03 Matryoshka toy**：未复现 absorption 修复，seed 方差大于方法效应。
- **E04 20 神经元实验**：猜对 6、猜错 10、无模式 4；单神经元消融效应很小。结论是可读模式不等于单点因果杠杆。

## 未解决问题

- 先找一个真实失败现象，再比较 SAE、神经元和电路谁能定位、预测并修复它。
- 可读性协议不同会得到相反结论，需要同模型、同单位、同评估协议的调和实验。

---

# Q4：干预为什么有效、失效或误导？

状态：**横切方法问题**  
它不单独决定方向，但决定其他方向的证据是否可信。

## 论文证据

| ID | 论文 | 来源等级 | 关键点 |
|---|---|---|---|
| P20 | Parasite Features: Causal Abstraction Through Spurious Pathways | NeurIPS 2026 主会 | DAS 可能拼出通过 interchange test、却不是模型正常使用的方向 |
| P21 | The Curse of Multiple Mediators | NeurIPS 2026 主会 | activation patching 存在隐藏交互效应 |
| P22 | Fine-Grained Analysis of Shared Syntactic Mechanisms | ACL 2026 Long | 细粒度共享句法机制与干预分析 |
| P23 | The Cylindrical Representation Hypothesis for Language Model Steering | ICML 2026 主会 | steering 表征几何 |
| P24 | Steer Like the LLM | ICML 2026 主会 | 让 activation steering 模仿 prompting |
| P25 | Persona Vectors | NeurIPS 2026 主会 | 监控和控制性格特征 |
| P26 | Geometric Decomposition of Prompt Steering | NeurIPS 2026 主会 | prompt steering 的几何分解 |

## 你的实验

- **E05 steering+loop**：注入单独有害、loop 单独有益、组合最好，说明干预需要被后续计算整合；但 wrong-city foil 未证明模型稳定按注入桥梁检索。
- **E02 SAE feature 干预**：单特征缩放非单调，batch ablation 才显出主要驱动特征。

## 证据标准

任何机制结论至少需要：正向干预、反向干预、随机/无关对照、真实配对替换、未见样本泛化。只有效应量、没有对照，不算机制证据。

---

# Q5：RLVR 与蒸馏改变的是同一类能力吗？

状态：**暂停 / 待重估**  
原假设：RLVR 主要重加权已有正确路径，蒸馏更可能引入新路径。现有证据支持一部分，但没有完成同 base、同数据、同 token budget 的严格对照。

## 论文证据

| ID | 论文 | 来源等级 | 关键点 |
|---|---|---|---|
| P27 | Base Models Know How to Reason, Thinking Models Learn When | ICML 2026 主会 | 9 对模型中，hybrid 恢复约 76% RL gap、约 11% SFT-distillation gap |
| P28 | DeepSearch | ICLR 2026 主会 | RLVR 训练内使用 MCTS；不是蒸馏或能力边界扩张的直接证明 |
| P29 | What Does an LLM Learn from Reinforcement Learning? Fixed-SAE Track | 预印本 | RL 内部漂移小、渐进、偏晚层；steering 可恢复约 80% RL 增益 |
| P30 | Failure-Prefix Conditioning | 预印本 | 失败前缀让模型学习从错误中间状态恢复；成功前缀镜像想法已有相邻工作 |
| P31 | Navigating by Old Maps | NeurIPS 2026 主会 | 静态机制定位在 post-training 后可能失效 |
| P32 | Transcoder Adapters for Reasoning-Model Diffing | NeurIPS 2026 主会 | 用 transcoder adapter 比较 reasoning model 差异 |
| P33 | Mechanistic Data Attribution | ICML 2026 主会 | 追踪可解释单元的训练来源 |
| P34 | Evolution of Concepts in Language Model Pre-Training | ICLR 2026 主会 | 预训练中概念形成过程 |
| P35 | How Do Transformers Learn to Associate Tokens | ICLR 2026 主会 | 用梯度主导项解释 token association 学习 |

## 你的实验

- **E01 RFT / Instruct Pass@K**：RFT Pass@1 仅 +0.44pp，置信区间包含 0；Instruct Pass@1 +16.06pp，但 Pass@16 差距消失。与“重加权”一致，不是证明。
- 限制：正式 256 次采样未完成；teacher 未定；chat template 是混杂因素；137 条 pending answers 未完成审查。

## 恢复条件

只有当问题能写成可证伪机制假设，并且两张卡内能完成严格对照时才恢复。不能只重复 Pass@1 提升。

---

# Q6：Agent 为什么不使用已有约束或状态？

状态：**行为层候选**  
长任务约束失效、规则更新和上下文压缩已有 benchmark 与外部修复。价值不在重复测违规率，而在机制、边界条件或更好的修复。

## 论文证据

| ID | 论文 | 来源等级 | 关键点 |
|---|---|---|---|
| P36 | When LLMs Forget What They Believe: State Integrity Collapse | EMNLP 2026 主会 | 能复述约束却不执行；Structured State Anchoring 可恢复 |
| P37 | House Rules | NeurIPS 2026 主会 | 长任务中途修改硬约束/软偏好；symbolic shield 可阻止违规 |
| P38 | Governance Decay | 预印本 | 上下文压缩删除约束后违规上升；constraint pinning 可恢复 |
| P39 | ODCV-Bench | 预印本 | KPI 压力下约束违规 benchmark；不提供内部机制证据 |

## 你的实验

- **E06 历史选择 pilot**：事实更新后仍可能选旧选项，但“显式历史选择造成惯性”未稳定复现，暂停。
- **E07 价格约束 pilot**：主任务出现价差相关违规，但 Base、hotel、模板和旅行复现不一致。
- **E08 旅行 pilot**：收益增加没有稳定提高违规；位置效应覆盖收益效应。用户已判定“收益越高越容易违规”不成立。

## 淘汰记录

- **已淘汰**：收益越高越容易违规。原因：旅行实验无稳定趋势，位置与措辞效应更强。
- **暂停**：历史选择惯性。原因：显式选择没有稳定增加旧选项重选。
- **不重复**：只测长任务违规率、只加提醒、只加规则过滤。已有 anchoring、pinning、shield。

---

# 实验索引

| ID | 实验 | 状态 | 一句话结论 |
|---|---|---|---|
| E01 | RFT / Instruct Pass@K | 暂停 | 与重加权一致，但证据不足 |
| E02 | SAE 加载、评估与特征干预 | 已完成初步 | 工具链跑通；单例干预不能泛化 |
| E03 | Matryoshka SAE toy | 未复现 | seed 方差大于方法效应 |
| E04 | 20 神经元猜测与消融 | 已完成 | 可读模式不等于单神经元因果杠杆 |
| E05 | latent-repair 两跳组合 | 候选证据 | steering+loop 有交互效应；内部感知和机制解释仍弱 |
| E06 | 历史选择与状态更新 | 暂停 | 更新失败存在，历史选择惯性未证实 |
| E07 | 价格竞争下硬约束选择 | 已淘汰原表述 | 主任务有信号，跨任务不稳定 |
| E08 | 旅行路线收益与位置 | 已完成 | 收益效应不成立，位置效应待验证 |

# 当前决策

1. 没有方向正式立项。
2. 候选 01 是混合架构查询/检索与重复计算。
3. Q1 的 knowing–doing 骨架保留，但要换新对象或做更好的耦合修复。
4. Q3 保留为表示基底问题，必须先绑定真实失败现象。
5. Q5 暂停，不因已有实验投入而强行恢复。
6. Q6 不再重复 benchmark；收益→违规表述已淘汰。

# 更新规则

新增论文或实验时，只做三件事：

1. 给它一个稳定 ID；
2. 挂到一个科学问题下，标明支持、反驳、限制、检验或引出；
3. 更新该问题的状态和下一步。

不要因为新增一篇论文就重画整张图。总览只保留问题、状态、关键证据和下一步。
