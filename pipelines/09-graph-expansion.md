# Pipeline 09：Graph Expansion（知識圖譜展開）

## 架構

```
[種子概念]
      │
      ▼
  提取節點（概念）和邊（關係）
      │
      ├─ [概念 A] ──is-a──→ [概念 B]
      ├─ [概念 A] ──used-in──→ [概念 C]
      └─ [概念 A] ──contrast──→ [概念 D]
            │
            ▼
      對每個新概念重複
            │
            ▼
      直到圖收斂
            │
            ▼
      輸出：知識圖（可視化 + 可查詢）
```

## 特性

| 廣度 | 準確性 | 成本 |
|------|--------|------|
| ★★★ | ★★ | 高 |

## 和 Recursive Expansion 的差別

| | Recursive Expansion (03) | Graph Expansion (09) |
|--|--------------------------|---------------------|
| 輸出 | 術語 + 解釋 | 概念 + 關係（有向圖） |
| 重點 | 知識的內容 | 知識的結構 |
| 適合 | 挖深度 | 建地圖 |

## 關係類型設計

```python
RELATION_TYPES = [
    "is-a",          # 分類（波洛 is-a 偵探）
    "part-of",       # 組成（詭計 part-of 推理小說）
    "contrast",      # 對比（本格 contrast 社會派）
    "precedes",      # 時間順序（黃金時代 precedes 現代推理）
    "causes",        # 因果
    "used-in",       # 使用情境
    "associated",    # 廣義關聯
]
```

## 偽代碼

```python
def graph_expansion(seed: str, model, max_nodes=50) -> KnowledgeGraph:
    graph = KnowledgeGraph()
    queue = [seed]
    visited = set()

    while queue and len(graph.nodes) < max_nodes:
        concept = queue.pop(0)
        if concept in visited:
            continue

        result = model.ask(f"""
概念：「{concept}」

請輸出以下格式（JSON）：
{{
  "definition": "一句話定義",
  "relations": [
    {{"type": "is-a/part-of/contrast/...", "target": "相關概念", "note": "說明"}},
    ...
  ]
}}

只輸出 JSON，不要其他文字。
""")

        node_data = parse_json(result)
        graph.add_node(concept, definition=node_data["definition"])

        for rel in node_data["relations"]:
            graph.add_edge(concept, rel["target"], type=rel["type"], note=rel["note"])
            if rel["target"] not in visited:
                queue.append(rel["target"])

        visited.add(concept)

    return graph
```

## 停止條件

```python
# 條件 1：節點數上限
if len(graph.nodes) >= max_nodes:
    stop()

# 條件 2：圖收斂（新節點比例低）
new_ratio = new_nodes_this_round / total_nodes
if new_ratio < 0.05:  # 新增不到 5%
    stop()

# 條件 3：人工確認
if human_says_enough():
    stop()
```

## 阿嘉莎範例

**種子：** `"敘述性詭計"`

```
"敘述性詭計"
├──is-a──→ "詭計類型"
├──contrast──→ "物理性詭計"
├──used-in──→ "阿嘉莎代表作"
├──requires──→ "不可靠敘述者"
└──pioneered-by──→ "阿嘉莎克莉絲蒂"

"不可靠敘述者"
├──is-a──→ "敘事技巧"
├──contrast──→ "全知觀點"
└──seen-in──→ "現代心理驚悚"
```

## 輸出的價值

- 可以直接視覺化成**知識地圖**
- 能回答「X 和 Y 是什麼關係？」這類問題
- 適合做成**可查詢的知識圖資料庫**（Neo4j、簡單的 JSON graph）
