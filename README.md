# LLM Knowledge Distillation — Agent Pipeline Survey

> 用不同的 **agent 互動架構**，把 LLM 腦裡的知識榨出來，存成可攜、模型無關的知識庫。

---

## 核心問題

同一個問題，用不同的 agent pipeline 問，結果截然不同。

這個 repo 研究：**哪種 agent 互動模式，能最有效地蒸餾出又多、又真、又便宜的知識？**

---

## 什麼是 Pipeline？

不是「問句的語氣或措辭」，而是 **agent 之間的互動結構**：

- 幾個 agent？同一個模型還是多個模型？
- Agent 之間如何傳遞訊息？
- 誰問、誰答、誰評、誰合併？
- 迴圈結構是什麼？什麼時候停止？

---

## 六個核心架構

12 個表面上不同的做法，合併後只有 **6 個真正獨立的骨架**，差異在參數：

| # | 架構 | Agent | 互動 | 模式參數 | 廣度 | 準確性 | 成本 |
|---|------|-------|------|---------|------|--------|------|
| 01 | [Single Shot](./pipelines/01-single-shot.md) | 1 | 一次 | — | ★ | ★ | 極低 |
| 02 | [Iterative](./pipelines/02-iterative.md) | 1 | 自我循環 | `expand` / `compress` | ★★ | ★★ | 低 |
| 03 | [Dialogue](./pipelines/03-dialogue.md) | 2（合作） | 來回對話 | `examiner` / `teacher` | ★★ | ★★★ | 中 |
| 04 | [Adversarial](./pipelines/04-adversarial.md) | 2（對抗） | 攻防 | `debate` / `red-blue` | ★ | ★★★ | 中 |
| 05 | [Recursive](./pipelines/05-recursive.md) | 1–N | 展開圖 | `content` / `graph` | ★★★ | ★★ | 中 |
| 06 | [Parallel](./pipelines/06-parallel.md) | N | 並行合併 | `ensemble` / `role` / `synthesis` | ★★★ | ★★★ | 高 |

---

## 選 Pipeline 的決策流程

```
你的主要目標？
│
├─ 快速看 baseline           → 01 Single Shot
│
├─ 一個模型，更完整
│    ├─ 補漏/找盲點          → 02 Iterative（expand）
│    └─ 提煉大量文字          → 02 Iterative（compress）
│
├─ 兩個 agent，合作
│    ├─ 找錯誤/漏洞          → 03 Dialogue（examiner）
│    └─ 逼出隱性知識          → 03 Dialogue（teacher）
│
├─ 兩個 agent，對抗
│    ├─ 有爭議，呈現兩方      → 04 Adversarial（debate）
│    └─ 過濾品質，只留真知    → 04 Adversarial（red-blue）
│
├─ 從種子往外展開
│    ├─ 挖知識內容            → 05 Recursive（content）
│    └─ 建知識結構/關係圖     → 05 Recursive（graph）
│
└─ 多路並行，要廣度和準確
     ├─ 多個不同模型          → 06 Parallel（ensemble）
     ├─ 一個模型多角色        → 06 Parallel（role）
     └─ 組合多個 pipeline     → 06 Parallel（synthesis）
```

---

## 常用組合

```
[廣] 05 Recursive（content）→ 大量 raw atoms
              ↓
[濾] 04 Adversarial（red-blue）→ 只留扛得住的
              ↓
[深] 03 Dialogue（teacher）→ 把模糊的問清楚
              ↓
[壓] 02 Iterative（compress）→ 格式化成乾淨 atoms
```

---

## 目錄

- [`pipelines/`](./pipelines/) — 六個核心架構（主體）
- [`evaluation/`](./evaluation/) — 如何判斷萃取品質
- [`formats/`](./formats/) — 可攜知識庫格式規格（YAML）
- [`experiments/`](./experiments/) — 實驗領域提案
