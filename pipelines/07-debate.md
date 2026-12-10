# Pipeline 07：Debate（辯論式）

## 架構

```
[爭議命題]
      │
      ├→ [Agent A：支持方] → 論點 A1, A2, A3
      │
      ├→ [Agent B：反對方] → 論點 B1, B2, B3
      │
      ▼
[A 回應 B 的攻擊] → 防禦或讓步
      │
[B 回應 A 的攻擊] → 防禦或讓步
      │
      ▼
[裁判 Agent 或人工] → 整理存活論點
      │
      ▼
[知識庫]（附上「這個知識有爭議」的標記）
```

## 特性

| 廣度 | 準確性 | 成本 |
|------|--------|------|
| ★ | ★★★ | 中 |

## 適用場景

Debate pipeline 專門處理**有真實爭議的知識**：
- 社群中有人說 A，有人說 B，兩邊都有道理
- 知識本身依賴價值觀或偏好（非純客觀）
- 想找出「哪些反駁是站得住腳的」

**不適合：** 沒有爭議的事實知識（浪費成本）

## 偽代碼

```python
def debate(proposition: str, model_a, model_b, judge=None, rounds=2) -> list[Atom]:
    # 初始立場
    for_args = model_a.ask(f"你完全支持以下命題，提出最強的論點：\n{proposition}")
    against_args = model_b.ask(f"你完全反對以下命題，提出最強的論點：\n{proposition}")

    history = [(for_args, against_args)]

    for round in range(rounds):
        # 交叉回應
        for_rebuttal = model_a.ask(
            f"對方反駁說：{against_args}\n你的回應是什麼？哪些批評你接受，哪些你反駁？"
        )
        against_rebuttal = model_b.ask(
            f"對方支持說：{for_args}\n你的回應是什麼？哪些論點你接受，哪些你反駁？"
        )

        for_args, against_args = for_rebuttal, against_rebuttal
        history.append((for_rebuttal, against_rebuttal))

    # 裁判（可以是第三個模型或人工）
    if judge:
        summary = judge.ask(f"以下辯論的完整紀錄：{history}\n整理雙方論點，哪些站得住腳，哪些被成功反駁？")
    else:
        summary = human_review(history)

    return parse_to_atoms(summary, tag="contested")
```

## 命題設計

好的辯論命題要有真實張力：

```
# 好的命題（有真實爭議）
「阿嘉莎晚期作品的品質明顯不如早中期」

# 差的命題（沒有張力）
「阿嘉莎是推理小說重要作家」（沒有人反對）
```

## 阿嘉莎範例命題

- 「《東方快車謀殺案》的結局是不公平的詭計」
- 「波洛系列比瑪波系列更有文學價值」
- 「阿嘉莎的書無法讓現代讀者真正猜中兇手」
- 「她的書最好的部分是詭計，角色塑造是弱點」

## 輸出特性

- Atoms 要標記 `knowledge_type: "contested"`
- 存入知識庫時附上「正方論點」和「反方論點」兩個 evidence
- 不強迫得出「誰對」的結論，而是呈現爭議結構
