# 知識原子格式（Knowledge Atom Format）

## 設計理念

每個知識原子（atom）只說**一件事**。  
原子是知識庫的最小單位，可以被獨立引用、更新、或廢棄，不影響其他 atom。

---

## YAML 格式規格

```yaml
# knowledge-atom schema v1.0

id: "ka-{domain}-{uuid8}"          # 例: ka-go-a1b2c3d4
version: 1

# 知識本體
claim: |
  [一句話描述這個知識，主動語態]

domain:                             # 領域標籤（可多個）
  - go
  - concurrency

tags:                               # 更細粒度的標籤
  - goroutine
  - memory-leak
  - best-practice

# 信心與驗證
confidence: 0.8                     # 0.0–1.0，萃取者主觀評分
verified: false                     # 是否由領域專家人工確認
verifier_notes: ""                  # 驗證備註（有疑問的點）
needs_review: false                 # 標記為「待深挖」

# 解釋與證據
explanation: |
  [2–5 句話解釋這個 claim 為什麼成立，或在什麼情況下成立]

evidence:
  - type: example                   # example / reasoning / counter-example / analogy
    content: |
      [具體例子或推理]

  - type: counter-example
    content: |
      [反例或限制條件]

# 萃取 metadata
extraction:
  model: "claude-sonnet-4-6"
  date: "2026-12-09"
  strategy: "adversarial"           # 使用的問法策略
  prompt_summary: |
    [一行描述當時怎麼問的]

# 關聯
related_atoms:
  - "ka-go-b5c6d7e8"               # 相關的 atom ids

contradicts:
  - "ka-go-f9a0b1c2"               # 與哪個 atom 有矛盾（待解決）

supersedes: ""                      # 此 atom 取代哪個舊 atom

# 知識類型
knowledge_type: "rule"              # fact / rule / heuristic / jargon / anti-pattern / mental-model
```

---

## 知識類型說明

| type | 說明 | 範例 |
|------|------|------|
| `fact` | 客觀事實，不依賴情境 | "Go 的 goroutine 預設 stack 是 2KB" |
| `rule` | 在特定條件下成立的規則 | "channel 關閉前確認沒有 writer" |
| `heuristic` | 經驗法則，可能有例外 | "當 goroutine 超過 10K，先檢查是否有 leak" |
| `jargon` | 術語及其語境 | "`fan-out` 在 pipeline 中指一對多的分發模式" |
| `anti-pattern` | 常見的錯誤做法 | "在 for loop 裡 defer，會到函式結束才釋放" |
| `mental-model` | 思維框架 | "把 channel 想成帶 buffer 的同步點，不是 queue" |

---

## 完整範例

```yaml
id: "ka-go-3f7a1b2c"
version: 1

claim: |
  在 Go 中，goroutine leak 最常見的原因是
  channel 的 sender 和 receiver 生命週期不對齊，
  導致 goroutine 永遠阻塞在 channel 操作上。

domain:
  - go
  - concurrency

tags:
  - goroutine-leak
  - channel
  - anti-pattern

confidence: 0.85
verified: false
verifier_notes: "需確認 'most common' 的說法，可能因使用場景而異"
needs_review: false

explanation: |
  當 goroutine 等待從 channel 讀取但 sender 已結束（channel 未關閉），
  或等待寫入但 receiver 已結束（channel buffer 滿），
  goroutine 會永遠掛在那裡。
  GC 不會回收正在阻塞的 goroutine，因為它仍持有 channel 的引用。

evidence:
  - type: example
    content: |
      func leak() {
        ch := make(chan int)
        go func() {
          ch <- 1  // 如果沒有人讀，這個 goroutine 永遠不結束
        }()
        // 函式結束，ch 超出 scope，但 goroutine 仍存活
      }

  - type: counter-example
    content: |
      使用 context 傳入 goroutine，配合 select + ctx.Done()，
      可以確保 goroutine 在 context 取消時退出，避免 leak。

extraction:
  model: "claude-sonnet-4-6"
  date: "2026-12-09"
  strategy: "misconception-trap"
  prompt_summary: "問 goroutine 很輕所以不用管 leak，讓 LLM 糾正"

related_atoms:
  - "ka-go-context-cancel-pattern"

contradicts: []
supersedes: ""

knowledge_type: "anti-pattern"
```

---

## 目錄結構建議

```
knowledge-base/
├── index.yaml              # 所有 atom 的索引（id、domain、tag、verified）
├── go/
│   ├── concurrency/
│   │   ├── ka-go-3f7a1b2c.yaml
│   │   └── ...
│   └── error-handling/
├── linux/
│   └── networking/
└── academia/
    └── cs-conference/
```
