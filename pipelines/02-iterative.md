# Pipeline 02：Iterative（單模型自我循環）

## 架構

```
[問題] → [Model] → 答案 v1
                      │
                      ▼
              [再問一次：根據模式]
                      │
                      ▼
                  答案 v2（補充或壓縮）
                      │
                   [重複直到停止條件]
                      │
                      ▼
                   [知識庫]
```

## 兩種模式

### `expand` 模式（找盲點、補漏）
> 原本叫 Self-Reflection Loop

**每輪問：**
```
你剛才的回答：[前一輪答案]

補充你沒說到的：
1. 一個有 20 年經驗的老手看了你的回答，他最可能說「你忘了說___」是什麼？
2. 什麼情況下你的回答是不完整的？
3. 最邊緣、最少人知道的部分是什麼？

如果沒有任何補充，回覆 COMPLETE。
```

**停止條件：** 無新補充、或超過 N 輪

---

### `compress` 模式（提煉精華）
> 原本叫 Compression Chain

**流程：**
```
步驟 1：讓 Model 給長篇詳細的回答（不用精簡）
步驟 2：「從以上內容提取 10 個獨立知識點，條列式，每點只說一件事」
步驟 3：「每個知識點濃縮成一句話（20 字以內），保留核心主張」
步驟 4：「轉成 YAML 格式：claim + knowledge_type + confidence」
```

**停止條件：** 壓縮到原子級別後結束（通常 3–4 步）

---

## 偽代碼

```python
def iterative(question: str, model, mode: str, max_rounds=4) -> list[Atom]:
    answer = model.ask(question)
    all_atoms = parse_to_atoms(answer)

    if mode == "expand":
        for _ in range(max_rounds):
            supplement = model.ask(expand_prompt(answer))
            if "COMPLETE" in supplement:
                break
            new_atoms = parse_to_atoms(supplement)
            if not new_atoms:
                break
            all_atoms.extend(new_atoms)
            answer = supplement

    elif mode == "compress":
        bullets = model.ask(f"從以下內容提取 10 個獨立知識點：\n{answer}")
        one_liners = model.ask(f"每個知識點濃縮成一句話：\n{bullets}")
        all_atoms = model.ask(f"轉成 YAML atoms：\n{one_liners}", output_format="yaml")

    return all_atoms
```

## 什麼時候選哪個模式

| 情境 | 模式 |
|------|------|
| 擔心漏掉什麼，想盡量挖完 | `expand` |
| 已有大量文字，想整理成精簡 atoms | `compress` |
| 配合 05 Recursive 後處理 | `compress` |
| 配合 06 Parallel 後處理 | `compress` |

## 注意事項

- `expand` 模式：越到後輪，補充的內容越邊緣，準確度也越低，建議不超過 4 輪
- `compress` 模式：壓縮層數太多會丟失細節，複雜的流程性知識不適合壓縮成一句話
