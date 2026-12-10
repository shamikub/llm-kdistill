# LLM Knowledge Distillation — Agent Pipeline Survey

> 用不同的 **agent 互動架構**，把 LLM 腦裡的知識榨出來，存成可攜、模型無關的知識庫。

---

## 核心問題

同一個問題，用不同的 agent pipeline 問，結果截然不同。

這個 repo 研究：**哪種 agent 互動模式，能最有效地蒸餾出又多、又真、又便宜的知識？**

---

## Pipeline 是什麼？

不是「問句的語氣或措辭」，而是 **agent 之間的互動結構**：

- 幾個 agent？同一個模型還是多個模型？
- Agent 之間如何傳遞訊息？
- 誰問、誰答、誰評、誰合併？
- 迴圈結構是什麼？什麼時候停止？

---

## Pipeline 一覽

| # | 名稱 | 架構 | 廣度 | 準確性 | 成本 |
|---|------|------|------|--------|------|
| 01 | [Single Shot](./pipelines/01-single-shot.md) | 1模型→1次問答 | ★ | ★ | 極低 |
| 02 | [Ensemble](./pipelines/02-ensemble.md) | N模型並行→取交集/聯集 | ★★★ | ★★★ | 高 |
| 03 | [Recursive Expansion](./pipelines/03-recursive-expansion.md) | 術語→深挖→更多術語（BFS/DFS） | ★★★ | ★★ | 中 |
| 04 | [Examiner–Answerer](./pipelines/04-examiner-answerer.md) | 一個出題、一個答題、互相切磋 | ★★ | ★★★ | 中 |
| 05 | [Self-Reflection Loop](./pipelines/05-self-reflection.md) | 不斷追問自己還缺什麼 | ★★ | ★★ | 低 |
| 06 | [Role Assignment](./pipelines/06-role-assignment.md) | 多個角色各自貢獻→合併 | ★★★ | ★★ | 低 |
| 07 | [Debate](./pipelines/07-debate.md) | 兩方辯論→從攻防中提煉真知 | ★ | ★★★ | 中 |
| 08 | [Compression Chain](./pipelines/08-compression.md) | 廣→精→原子（逐步壓縮） | ★★ | ★★★ | 低 |
| 09 | [Graph Expansion](./pipelines/09-graph-expansion.md) | 一個概念→關聯概念→建知識圖 | ★★★ | ★★ | 高 |
| 10 | [Student–Teacher](./pipelines/10-student-teacher.md) | 學生反問→教師補充說明 | ★★ | ★★★ | 低 |
| 11 | [Red–Blue Team](./pipelines/11-red-blue-team.md) | 紅隊攻擊主張→藍隊防守→留存活者 | ★ | ★★★ | 中 |
| 12 | [Synthesis](./pipelines/12-synthesis.md) | 多路獨立萃取→合併→解矛盾 | ★★★ | ★★★ | 極高 |

---

## 選 Pipeline 的決策流程

```
你的優先目標是？
│
├─ 廣度（挖得越多越好）
│    └─ 03 Recursive Expansion → 09 Graph Expansion
│
├─ 準確性（寧少勿假）
│    └─ 11 Red–Blue → 02 Ensemble → 07 Debate
│
├─ 便宜（token 預算有限）
│    └─ 05 Self-Reflection → 08 Compression → 10 Student–Teacher
│
└─ 兩全（平衡起點）
     └─ 04 Examiner–Answerer → 06 Role Assignment
```

---

## 目錄

- [`pipelines/`](./pipelines/) — 各種 agent 互動架構（主體）
- [`evaluation/`](./evaluation/) — 如何判斷萃取品質
- [`formats/`](./formats/) — 可攜知識庫格式規格（YAML）
- [`experiments/`](./experiments/) — 實驗領域提案
