# Pipeline 10：Student–Teacher（學生反問教師）

## 架構

```
[Teacher Agent 解釋]
        │
        ▼
[Student Agent 聽完，找不懂的地方]
        │  「你說 X，但我不懂為什麼...」
        ▼
[Teacher Agent 補充說明]  ← 這裡才是隱性知識的所在
        │
        ▼
[Student 再問]
        │
     [直到 Student 滿意]
        │
        ▼
[知識庫]（重點：Teacher 的補充說明，不是初始解釋）
```

## 特性

| 廣度 | 準確性 | 成本 |
|------|--------|------|
| ★★ | ★★★ | 低 |

## 核心洞察

**教師的初始解釋 ≠ 最有價值的知識。**

隱性知識藏在「被迫解釋」的過程裡：
- 學生問了一個蠢問題 → 教師在澄清時說出了真正的核心
- 學生誤解了 → 教師在糾正時暴露了「大家容易搞錯的地方」

## 偽代碼

```python
def student_teacher(topic: str, teacher_model, student_model, max_rounds=5) -> list[Atom]:
    atoms = []

    # Teacher 初始解釋
    explanation = teacher_model.ask(
        f"請解釋「{topic}」。假設對方是聰明但完全不懂這個領域的人。"
    )

    for round in range(max_rounds):
        # Student 找問題
        student_question = student_model.ask(f"""
你剛聽到這個解釋：
{explanation}

你是一個認真的學生，你有哪些地方：
1. 聽不懂
2. 覺得說得不清楚
3. 想要更具體的例子
4. 感覺前後矛盾

提出最有價值的一個問題（不要提太多，只問最重要的）。
如果你已經完全理解了，回覆 UNDERSTOOD。
""")

        if "UNDERSTOOD" in student_question:
            break

        # Teacher 補充（這裡才是精華）
        supplement = teacher_model.ask(f"""
學生問：{student_question}

請回答這個問題。在回答中，說明：
1. 為什麼這個問題很好（哪裡確實容易搞混）
2. 更清楚的解釋
3. 一個具體的例子
""")

        atoms.extend(parse_to_atoms(supplement))
        explanation = supplement  # 下一輪的起點是這次的補充

    return atoms
```

## 學生角色設計

學生的「誤解方向」決定了教師會補充什麼：

| 學生角色 | 傾向問的問題 | 能挖出的知識 |
|---------|------------|------------|
| 完全新手 | 「這個詞是什麼意思？」 | 術語的精確定義 |
| 有點知道的人 | 「這跟我知道的 X 一樣嗎？」 | 細節差異和邊界 |
| 懷疑論者 | 「你說的真的成立嗎？」 | 限制條件和反例 |
| 實務導向者 | 「那我實際上要怎麼做？」 | 操作層面的隱性知識 |

## 阿嘉莎範例

```
Teacher：「阿嘉莎最著名的技巧是敘述性詭計，
          也就是透過第一人稱敘述隱藏兇手身份...」

Student：「你說第一人稱，但波洛探案不是第三人稱嗎？
          那敘述性詭計是怎麼運作的？」

Teacher：「很好的問題——其實敘述性詭計不限於第一人稱。
          關鍵是作者選擇「讓讀者的視角跟著誰走」。
          在波洛系列中，哈斯汀斯是讀者的視角代理人，
          他的認知限制等同於讀者的認知限制...
          [這裡出現新的、更精確的知識]」
```

## 什麼時候用

- 想深挖概念的「模糊地帶」
- 知道初始回答肯定不完整，想讓模型自己發現不足
- 適合做完 Recursive Expansion 後的「深度補強」
