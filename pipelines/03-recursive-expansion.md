# Pipeline 03：Recursive Expansion（術語遞歸展開）

## 架構

```
[種子術語]
     │
     ▼
[Round 1] Model 解釋術語 → 答案中出現新術語 T1, T2, T3
     │
     ▼
[Round 2] 分別解釋 T1, T2, T3 → 出現更多新術語 T4, T5...
     │
     ▼
[Round N] 直到沒有新術語出現 → 停止
     │
     ▼
[知識庫]（所有術語 + 解釋 + 關係）
```

## 特性

| 廣度 | 準確性 | 成本 |
|------|--------|------|
| ★★★ | ★★ | 中（輪數 × 術語數） |

## 核心概念

這是一個 **BFS（廣度優先）** 或 **DFS（深度優先）** 的知識圖遍歷。

- **BFS**：每輪把所有新術語加入隊列，等下一輪一起處理（適合廣泛探索）
- **DFS**：遇到新術語立刻往深挖（適合特定概念的深度挖掘）

## 偽代碼

```python
def recursive_expansion(seed_terms: list[str], model, max_rounds=5) -> KnowledgeGraph:
    graph = KnowledgeGraph()
    queue = set(seed_terms)
    visited = set()

    for round in range(max_rounds):
        new_terms = set()

        for term in queue:
            if term in visited:
                continue

            explanation = model.ask(f"解釋「{term}」，並指出說明中出現的相關術語")
            atom = parse_to_atom(explanation)
            extracted_terms = extract_terms(explanation)  # 從回答中找新術語

            graph.add_node(term, atom)
            graph.add_edges(term, extracted_terms)

            new_terms.update(extracted_terms - visited)
            visited.add(term)

        if not new_terms:
            break  # 停止條件：無新術語

        queue = new_terms

    return graph
```

## 術語提取的 Prompt 設計

```
解釋「[術語]」在 [領域] 中的意義。
解釋後，列出說明中出現的所有相關術語（格式：##術語列表## 開頭）。
```

讓模型自己標出新術語，省去額外的 parsing 工作。

## 停止條件

1. **無新術語**：連續一輪沒有新節點加入圖
2. **預算耗盡**：設定 `max_rounds` 或 `max_nodes`
3. **相似度收斂**：新一輪的術語 90% 以上是已知的
4. **人工 checkpoint**：每 N 輪暫停，讓驗證者確認方向

## 範例（以阿嘉莎為例）

**種子：** `["敘述性詭計"]`

```
Round 1：
  "敘述性詭計" → 解釋 → 出現新術語：
  [不可靠敘述者, 第一人稱視角限制, 讀者公平契約, 華生式敘述者]

Round 2：
  "不可靠敘述者" → 解釋 → [心理不可靠, 知識不可靠, Ford Madox Ford]
  "讀者公平契約"  → 解釋 → [Fair Play Rules, Knox's Decalogue, 線索埋設]
  "華生式敘述者" → 解釋 → [偵探的影子, 功能性配角, 視角屏蔽]

Round 3：
  "Knox's Decalogue" → 解釋 → [Ronald Knox, 黃金時代, 10條規則]
  ...

停止：Round 4 無新術語出現。
```

## 輸出特性

- 自然形成**知識圖**（概念 + 關係）
- 比單次問答廣很多，但深度參差不齊
- 越邊緣的術語，準確性越低（需額外驗證）
- 適合探索一個領域的「知識地圖」
