# Pipeline 架構總覽

## 六個核心架構

原本 12 個 pipeline 合併後，真正獨立的骨架只有 6 個。
差異來自**兩個維度**：

```
agent 數量：  1 個      2 個（合作）  2 個（對抗）  N 個（並行）
              │            │              │              │
              ▼            ▼              ▼              ▼
         01 Single    03 Dialogue   04 Adversarial  06 Parallel
         02 Iterative 05 Recursive
```

| # | 架構 | Agent 數 | 互動方式 | 合併了什麼 |
|---|------|---------|---------|-----------|
| 01 | Single Shot | 1 | 一次問答 | — |
| 02 | Iterative | 1 | 自我循環 | Self-Reflection + Compression |
| 03 | Dialogue | 2（合作） | 來回對話 | Examiner–Answerer + Student–Teacher |
| 04 | Adversarial | 2（對抗） | 攻防 | Debate + Red–Blue Team |
| 05 | Recursive | 1–N | 展開圖 | Recursive Expansion + Graph Expansion |
| 06 | Parallel | N | 並行合併 | Ensemble + Role Assignment + Synthesis |

---

## 決策樹

```
你的主要目標？
│
├─ 快速看看這個領域有什麼
│    └─ 01 Single Shot（先看 baseline）
│
├─ 一個模型，想問更完整
│    ├─ 想「補漏/找盲點」→ 02 Iterative（expand 模式）
│    └─ 想「從雜亂中提煉精華」→ 02 Iterative（compress 模式）
│
├─ 兩個 agent 合作深挖
│    ├─ 想「找錯誤/漏洞」→ 03 Dialogue（examiner 模式）
│    └─ 想「逼出隱性知識」→ 03 Dialogue（teacher 模式）
│
├─ 兩個 agent 對抗
│    ├─ 有真實爭議，想呈現兩方 → 04 Adversarial（debate 模式）
│    └─ 想過濾品質，只留真知 → 04 Adversarial（red-blue 模式）
│
├─ 從一個概念出發，自動往外擴
│    ├─ 要挖知識「內容」→ 05 Recursive（content 模式）
│    └─ 要建知識「結構/關係圖」→ 05 Recursive（graph 模式）
│
└─ 多路並行，要廣度和準確
     ├─ 多個不同模型 → 06 Parallel（ensemble 模式）
     ├─ 一個模型多角色 → 06 Parallel（role 模式）
     └─ 組合多個 pipeline → 06 Parallel（synthesis 模式）
```

---

## 組合方式

Pipeline 可以串聯，常見的高效組合：

```
[廣] 05 Recursive（content）→ 大量 raw atoms
                ↓
[濾] 04 Adversarial（red-blue）→ 只留扛得住攻擊的
                ↓
[深] 03 Dialogue（teacher）→ 把模糊的問清楚
                ↓
[壓] 02 Iterative（compress）→ 格式化成乾淨的 atoms
```
