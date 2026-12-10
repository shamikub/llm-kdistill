# Pipeline 05：Recursive（從種子往外展開）

## 架構

```
[種子概念]
     │
     ▼
[Round 1：展開]  → 新節點 A, B, C
     │
     ▼
[Round 2：展開 A, B, C]  → 新節點 D, E, F...
     │
     ▼
[直到停止條件]
     │
     ▼
[知識庫]
```

## 兩種模式

關鍵差異：**輸出的是知識「內容」還是知識「結構」**

### `content` 模式（挖知識內容）
> 原本叫 Recursive Expansion

```
每個節點問：「解釋這個術語，並指出說明中出現的相關術語」
輸出：術語 + 解釋文字（Atom 格式）
遍歷方式：BFS 或 DFS 均可
```

**Prompt 設計：**
```
解釋「[術語]」在 [領域] 中的意義。

解釋完後，列出說明中出現的所有相關術語：
##術語列表##
- 術語 1
- 術語 2
```

---

### `graph` 模式（建知識結構）
> 原本叫 Graph Expansion

```
每個節點問：「這個概念和哪些概念有關係，關係是什麼？」
輸出：節點 + 有向邊（關係類型）
遍歷方式：BFS（廣度優先，適合建完整地圖）
```

**關係類型：** `is-a` / `part-of` / `contrast` / `causes` / `used-in` / `associated`

**Prompt 設計：**
```
概念：「[術語]」
輸出 JSON：
{
  "definition": "一句話",
  "relations": [
    {"type": "is-a", "target": "上位概念", "note": "說明"},
    {"type": "contrast", "target": "對比概念", "note": "說明"}
  ]
}
```

---

## 偽代碼

```python
def recursive(seeds: list[str], model, mode: str, max_nodes=50) -> KnowledgeBase:
    queue = list(seeds)
    visited = set()
    result = KnowledgeBase()

    while queue and len(visited) < max_nodes:
        concept = queue.pop(0)  # BFS
        if concept in visited:
            continue

        if mode == "content":
            response = model.ask(content_prompt(concept))
            atom = parse_atom(response)
            new_terms = extract_term_list(response)
            result.add_atom(concept, atom)
            queue.extend(t for t in new_terms if t not in visited)

        elif mode == "graph":
            response = model.ask(graph_prompt(concept))
            data = parse_json(response)
            result.add_node(concept, definition=data["definition"])
            for rel in data["relations"]:
                result.add_edge(concept, rel["target"], type=rel["type"])
                if rel["target"] not in visited:
                    queue.append(rel["target"])

        visited.add(concept)

    return result
```

## 停止條件

```python
# 無新節點
if not (new_nodes - visited):
    stop()

# 節點數上限
if len(visited) >= max_nodes:
    stop()

# 收斂：新增比例低於閾值
if new_nodes / total_nodes < 0.05:
    stop()
```

## 兩種模式的輸出差異

| | `content` 模式 | `graph` 模式 |
|--|---------------|-------------|
| 輸出 | Atom（術語 + 解釋） | 圖（節點 + 邊） |
| 適合查詢 | 「X 是什麼？」 | 「X 和 Y 是什麼關係？」 |
| 適合後接 | 02 Iterative compress | 視覺化工具、圖資料庫 |
| 適合挖 | 領域內容 | 領域結構/地圖 |

## 阿嘉莎範例

**種子：** `["敘述性詭計"]`

```
content 模式輸出：
  "敘述性詭計" → 「透過限制敘述者的認知或身份來隱藏真相的技巧...」
  → 新術語：[不可靠敘述者, 公平競賽原則, 華生式配角]

graph 模式輸出：
  "敘述性詭計"
    --is-a--> "詭計類型"
    --contrast--> "物理性詭計"
    --requires--> "不可靠敘述者"
    --pioneered-by--> "阿嘉莎克莉絲蒂"
```
