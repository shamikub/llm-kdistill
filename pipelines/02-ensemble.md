# Pipeline 02：Ensemble（多模型並行 → 取交集/聯集）

## 架構

```
           ┌→ [Model A] → 答案 A ─┐
[問題] ────┼→ [Model B] → 答案 B ─┼→ [合併邏輯] → 知識庫
           └→ [Model C] → 答案 C ─┘
```

## 特性

| 廣度 | 準確性 | 成本 |
|------|--------|------|
| ★★★ | ★★★ | 高（N 倍） |

## 合併邏輯

### 交集（Intersection）→ 高信心知識
所有模型都同意的部分。
```
confidence = high（3/3 模型提到）
```
適合挖：**核心事實、不容易錯的規則**

### 聯集（Union）→ 廣覆蓋知識
任一模型提到的都收入。
```
confidence = low（僅 1/3 提到）需額外驗證
```
適合挖：**罕見邊緣知識、探索未知角落**

### 差集（Diff）→ 模型特有知識
只有某個模型說，其他沒說的。
```
confidence = unknown，可能是獨特知識，也可能是幻覺
```
適合挖：**找出不同模型的知識盲區**

## 偽代碼

```python
def ensemble(question: str, models: list) -> list[Atom]:
    answers = [model.ask(question) for model in models]
    atoms_per_model = [parse_to_atoms(a) for a in answers]

    intersection = find_common(atoms_per_model, threshold=len(models))
    union = find_all_unique(atoms_per_model)
    diffs = find_model_exclusive(atoms_per_model)

    return tag_confidence(intersection, union, diffs)
```

## 實作考量

- **語意比對**，不是字串比對：「goroutine 會洩漏」和「goroutine leak 是常見問題」是同一件事
- 比對可以再用一個 LLM 做（meta-model）
- 建議先用 2 個模型，驗證架構有效再加第三個

## 範例（以阿嘉莎克莉絲蒂為例）

問：「阿嘉莎最常被討論的詭計手法是什麼？」

| 模型 | 回答重點 |
|------|---------|
| Claude | 敘述性詭計、最不可能的兇手、alibi 操作 |
| GPT-4o | 敘述性詭計、雙重身份、心理盲點利用 |
| Gemini | 最不可能的兇手、敘述者不可靠、場景封閉 |

**交集（高信心）：** 敘述性詭計、最不可能的兇手
**聯集補充：** alibi 操作、雙重身份、心理盲點、場景封閉

## 什麼時候用

- 預算足夠，對準確性要求高
- 要區分「所有 LLM 都知道」vs「某個 LLM 特有」的知識
- 做知識庫的信心分數校準
