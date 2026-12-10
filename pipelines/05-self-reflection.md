# Pipeline 05：Self-Reflection Loop（自我追問）

## 架構

```
[問題] → [Model] → 答案 v1
                      │
                      ▼
              「你還缺什麼？」
                      │
                      ▼
                  答案 v2（補充）
                      │
                      ▼
              「你還缺什麼？」
                      │
                      ▼
                  答案 v3（補充）
                      │
                   [直到沒有新補充]
                      │
                      ▼
                   [知識庫]
```

## 特性

| 廣度 | 準確性 | 成本 |
|------|--------|------|
| ★★ | ★★ | 低 |

## 核心 Prompt

```
你剛才的回答是：[前一輪的答案]

請問：
1. 你沒有提到但同樣重要的是什麼？
2. 你的哪個說法可能在某些情況下是錯的？
3. 一個在這個領域工作了 20 年的人，看到你的回答，
   他最可能說「你忘了說 ___」的是什麼？

請補充，不要重複前面已說過的內容。
```

## 偽代碼

```python
def self_reflection(question: str, model, max_rounds=4) -> list[Atom]:
    all_atoms = []
    history = []

    # 第一輪
    answer = model.ask(question)
    all_atoms.extend(parse_to_atoms(answer))
    history.append(answer)

    for round in range(max_rounds - 1):
        reflection_prompt = f"""
你剛才說了：
{chr(10).join(history)}

你沒說到但重要的是什麼？
一個領域老手看到你的回答，最可能補充什麼？
如果沒有任何補充，回覆 COMPLETE。
"""
        supplement = model.ask(reflection_prompt)

        if "COMPLETE" in supplement:
            break

        new_atoms = parse_to_atoms(supplement)
        if not new_atoms:
            break

        all_atoms.extend(new_atoms)
        history.append(supplement)

    return all_atoms
```

## 變體：知識邊界查探

在最後一輪加入：

```
在你剛才說的所有內容裡：
- 哪些你最確定？
- 哪些你不太確定？
- 哪些如果讓領域專家來看，他可能不同意？
```

用這個來給 atoms 自動標注信心等級。

## 什麼時候用

- 預算有限，但想比 single-shot 更完整
- 配合其他 pipeline 做「補漏」步驟
- 快速探索一個不熟悉的領域

## 限制

- 模型傾向說「我補充了但其實沒有實質內容」
- 越到後輪，補充的東西越表面或重複
- 需要設定停止條件（建議不超過 4 輪）
