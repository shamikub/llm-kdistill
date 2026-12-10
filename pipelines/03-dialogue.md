# Pipeline 03：Dialogue（兩個 Agent 合作對話）

## 架構

```
[Agent A] ──問──→ [Agent B] ──答──→ [Agent A] ──追問──→ ...
                                                           │
                                                     [停止條件]
                                                           │
                                                       [知識庫]
```

## 兩種模式

關鍵差異：**誰掌握知識、目的是什麼**

### `examiner` 模式（找漏洞）
> 原本叫 Examiner–Answerer

```
Agent A 角色：懂這個領域的嚴格考官
Agent B 角色：被測試的答題者

A 的目標：找出 B 知識的不完整和錯誤
B 的目標：盡量回答完整
```

**A 的出題策略：**
- 「給我一個你說法不成立的反例」
- 「你說 X，但 Y 情況下呢？」
- 「這個回答哪裡你最不確定？」

**萃取的知識：** B 被迫補充的部分、被糾正的部分

---

### `teacher` 模式（挖隱性知識）
> 原本叫 Student–Teacher

```
Agent A 角色：完全不懂、但認真的學生
Agent B 角色：有豐富經驗的教師

A 的目標：找到聽不懂、說不清楚的地方並追問
B 的目標：解釋清楚
```

**A 的追問策略：**
- 「你說 X，但我不懂為什麼」
- 「這和我知道的 Y 有什麼不同？」
- 「可以給我一個具體例子嗎？」

**萃取的知識：** B 在解釋過程中說出的隱性知識（初始回答不會有的）

---

## 偽代碼

```python
def dialogue(topic: str, agent_a, agent_b, mode: str, max_rounds=5) -> list[Atom]:
    atoms = []

    if mode == "examiner":
        question = agent_a.ask(f"你是嚴格考官，對「{topic}」出一個能暴露知識盲區的問題")
        for _ in range(max_rounds):
            answer = agent_b.ask(question)
            atoms.extend(parse_to_atoms(answer))
            next_move = agent_a.ask(f"對方回答：{answer}\n哪裡不完整？追問或回覆 DONE")
            if "DONE" in next_move:
                break
            question = extract_question(next_move)

    elif mode == "teacher":
        explanation = agent_b.ask(f"解釋「{topic}」給完全不懂的人聽")
        for _ in range(max_rounds):
            question = agent_a.ask(f"你聽到：{explanation}\n你最不懂哪一點？問一個問題，或回覆 UNDERSTOOD")
            if "UNDERSTOOD" in question:
                break
            supplement = agent_b.ask(f"學生問：{question}\n詳細解釋，說明為什麼這裡容易搞混")
            atoms.extend(parse_to_atoms(supplement))
            explanation = supplement

    return atoms
```

## 兩種模式的本質差異

| | `examiner` 模式 | `teacher` 模式 |
|--|----------------|----------------|
| 誰「懂」 | Agent A（考官） | Agent B（教師） |
| 知識來自哪裡 | B 被逼出來的補充 | B 解釋時說的隱性知識 |
| 適合挖 | 錯誤、漏洞、邊界條件 | 難以言傳的默會知識 |
| 停止信號 | A 說「夠了」 | A 說「懂了」 |

## 實作選擇

- **同一個模型扮兩個角色**：便宜，但有自我確認偏誤的風險
- **兩個不同模型**：貴一點，但更能暴露知識差距

## 阿嘉莎範例（teacher 模式）

```
B（教師）：「阿嘉莎最著名的技巧是敘述性詭計，透過第一人稱隱藏兇手...」

A（學生）：「你說第一人稱，但波洛探案不是第三人稱嗎？」

B（補充）：「很好的問題——敘述性詭計不限於第一人稱。
            關鍵是讀者的視角代理人是誰。哈斯汀斯是讀者的眼睛，
            他的認知限制等同於讀者的認知限制...」
            ↑ 這句才是真正有價值的隱性知識
```
