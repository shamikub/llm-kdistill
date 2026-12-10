# Pipeline 設計總覽

## 核心維度

每個 pipeline 在三個維度上有不同的取捨：

- **廣度（Coverage）**：能撈出多少不同的知識點
- **準確性（Accuracy）**：撈出來的有多少是真的
- **成本（Cost）**：花多少 token / API 呼叫

三個不能同時最大——這是設計時的根本取捨。

---

## 架構分類

### 單路（Single-path）
一個 agent，線性流程。快、便宜，但視角單一。
> 01 Single Shot、05 Self-Reflection、08 Compression

### 多路並行（Multi-path Parallel）
多個 agent 同時跑，結果再合併。廣、準，但貴。
> 02 Ensemble、06 Role Assignment、12 Synthesis

### 對抗式（Adversarial）
兩個 agent 互相攻防。準確性高，廣度低。
> 04 Examiner–Answerer、07 Debate、11 Red–Blue

### 遞迴展開（Recursive）
輸出變成下一輪的輸入，自動深挖。廣度高，需要停止條件。
> 03 Recursive Expansion、09 Graph Expansion、10 Student–Teacher

---

## 組合策略

Pipeline 可以串聯：

```
[廣度優先] 03 Recursive Expansion
      ↓ 得到大量 raw atoms
[品質過濾] 11 Red–Blue Team
      ↓ 刪掉不可靠的
[深度補強] 10 Student–Teacher
      ↓ 把模糊的地方問清楚
[格式化] → Knowledge Atom YAML
```

或並聯後合併：

```
06 Role Assignment ─┐
03 Recursive       ─┼→ 12 Synthesis（合併解矛盾）→ 知識庫
02 Ensemble        ─┘
```

---

## 停止條件設計

遞迴型 pipeline 需要明確的停止條件，否則無限跑：

| 停止條件 | 適用 Pipeline | 說明 |
|---------|--------------|------|
| 無新術語出現 | 03、09 | 連續 N 輪沒有新節點加入圖 |
| 信心閾值達標 | 05、11 | 存活率超過 X% |
| 預算耗盡 | 全部 | 設定 max_rounds 或 max_tokens |
| 人工確認 | 04、10 | 驗證者說「夠了」 |
| 相似度收斂 | 02、12 | 新一輪答案與上一輪差異 < 閾值 |
