# Research Direction

以科学问题为中心的研究方向记录。论文和实验是证据，不把“聊过”伪装成精读，不把预印本伪装成 A 会主会。

## 当前状态

- 没有方向正式立项。
- 候选 01：混合架构查询/检索与重复计算。
- Q1 knowing–doing 骨架保留，但需要新对象或更好的耦合修复。
- Q3 表示基底保留，必须先绑定真实失败现象。
- Q5 RLVR vs 蒸馏暂停。
- “收益越高越容易违规”已淘汰。

## 结构

```text
data/
  questions.json     科学问题、状态与下一步
  papers.json        论文证据卡
  experiments.json   实验记录
  decisions.json     立项、暂停、淘汰及原因
docs/
  direction-map.md   可读版方向图与证据说明
```

## 收录范围

- NeurIPS 2026、ICML 2026、ICLR 2026、ACL 2026、EMNLP 2026；
- 其他 A 会、Findings、Workshop；
- 最近半年 arXiv 预印本；
- 标准是读过、深入探讨过或已经了解问题与结论。

## 关系类型

只使用五种关系：`supports`、`refutes`、`limits`、`tests`、`leads_to`。

## 更新规则

新增论文或实验时：

1. 分配稳定 ID；
2. 挂到一个科学问题下；
3. 标明关系、证据等级和状态；
4. 更新问题状态与下一步；
5. 淘汰或暂停时保留原因。

总览图是视图，`data/` 中的结构化记录是数据源。
