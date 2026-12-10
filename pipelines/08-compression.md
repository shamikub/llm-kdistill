# Pipeline 08：Compression Chain（逐步壓縮）

## 架構

```
[問題]
  │
  ▼
[長篇回答]（廣、雜、有廢話）
  │
  ▼ 「壓縮成 10 個要點」
[要點列表]（去噪）
  │
  ▼ 「每個要點濃縮成一句話」
[一句話知識]（精煉）
  │
  ▼ 「轉成 Knowledge Atom 格式」
[結構化 Atoms]（可存入知識庫）
```

## 特性

| 廣度 | 準確性 | 成本 |
|------|--------|------|
| ★★ | ★★★ | 低 |

## 核心概念

Compression 的假設：**LLM 一次說很多，但精華只在其中一小部分**。
逐步壓縮讓 LLM 自己過濾噪音，而不是靠人工事後整理。

## 偽代碼

```python
def compression_chain(question: str, model) -> list[Atom]:
    # 層 1：廣泛回答
    long_answer = model.ask(question + "\n盡可能詳細地回答，不用精簡。")

    # 層 2：提取要點
    bullet_points = model.ask(
        f"以下內容：\n{long_answer}\n\n"
        f"從中提取最重要的 10 個獨立知識點，用條列式表示。"
        f"每個點只說一件事，不要合併。"
    )

    # 層 3：濃縮成一句話
    one_liners = model.ask(
        f"以下 10 個知識點：\n{bullet_points}\n\n"
        f"每個濃縮成一句話（20 字以內），保留核心主張。"
    )

    # 層 4：轉成 Atom 格式
    atoms = model.ask(
        f"以下知識點：\n{one_liners}\n\n"
        f"轉成 YAML 格式，每個包含：claim、knowledge_type、confidence（你的主觀評分）。"
    )

    return parse_yaml_atoms(atoms)
```

## 為什麼有效

每一層壓縮都是一次「什麼重要、什麼不重要」的判斷。
讓 LLM 自己做這個判斷，比人工整理快，比直接解析長文準。

## 反向壓縮（Expansion 後接 Compression）

常見的高效組合：

```
03 Recursive Expansion → 得到大量 raw 知識
        ↓
08 Compression Chain → 把每個 raw 知識壓縮成 Atom
```

這樣可以在廣度和精煉度之間取得平衡。

## 什麼時候用

- 已有大量原始文字（訪談、文章、對話），想快速結構化
- 配合其他 pipeline 做後處理（特別是 Recursive Expansion 後）
- 預算有限，需要「最大 CP 值」的精煉

## 注意事項

- 壓縮層數越多，越容易丟失細節
- 有些知識不適合壓縮成一句話（例如流程性知識），這時要保留多句
- 建議在最後一層加入：「這 10 個裡面，哪些你最不確定？」
