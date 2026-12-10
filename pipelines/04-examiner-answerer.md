# Pipeline 04：Examiner–Answerer（考官–答題者）

## 架構

```
[Examiner Agent]  ←──────────────────────┐
      │ 出題（根據答題者的回答追問）        │
      ▼                                   │
[Answerer Agent]                          │
      │ 回答                              │
      ▼                                   │
[Examiner 評分/追問] ────────────────────┘
      │ 滿意或達到輪數上限
      ▼
[知識庫]
```

## 特性

| 廣度 | 準確性 | 成本 |
|------|--------|------|
| ★★ | ★★★ | 中 |

## 兩種實作方式

### A. 同一個模型，兩個角色
用同一個 LLM，但在 Examiner 和 Answerer 之間切換 system prompt。
便宜，但可能有「自我確認偏誤」（模型傾向同意自己的答案）。

### B. 兩個不同模型
Examiner 用一個模型，Answerer 用另一個。
能暴露兩個模型的知識差距，更難出現自我確認偏誤。

## 偽代碼

```python
def examiner_answerer(topic: str, examiner, answerer, max_rounds=6) -> list[Atom]:
    atoms = []
    history = []

    # Examiner 先出第一題
    question = examiner.ask(
        f"你是一個嚴格的考官，要測試對方對「{topic}」的掌握程度。"
        f"出一個能暴露對方知識盲區的問題。"
    )

    for round in range(max_rounds):
        # Answerer 回答
        answer = answerer.ask(question, context=history)
        atoms.append(parse_to_atom(answer))
        history.append((question, answer))

        # Examiner 評估並決定下一步
        next_action = examiner.ask(
            f"對方的回答：{answer}\n"
            f"請評估：1) 哪裡說得不完整？ 2) 哪裡可能有誤？\n"
            f"根據評估，出下一個追問。如果已經夠了，回覆 DONE。",
            context=history
        )

        if "DONE" in next_action:
            break

        question = extract_question(next_action)

    return atoms
```

## Examiner 的出題策略

考官應該被指示用這些策略出題（這裡問法技巧才有用）：
- 「給我一個反例」
- 「如果 X 不成立，你的回答還有效嗎？」
- 「你剛才說 A，但我知道 B 情況下不是這樣，請解釋」
- 「用更具體的情境說明你的答案」

## 範例（以阿嘉莎為例）

```
Examiner：「說明阿嘉莎的『公平競賽原則』，
           並舉一個她違反了這個原則的例子。」

Answerer：「公平競賽原則是指作者必須給讀者足夠的線索...
           [某本書] 被一些讀者認為違反了原則，因為...」

Examiner：「你說「一些讀者認為」，但事實上社群對此有強烈爭議。
           說明爭議雙方的具體論點。」

Answerer：「支持的一方認為...反對的一方認為...」

Examiner：「如果讀者在讀完之後才知道這個爭議，
           他們通常更支持哪一方？為什麼？」
```

## 什麼時候用

- 想深挖一個特定概念（不追求廣度）
- 有明確的「知識品質」目標（Examiner 可以設定標準）
- 想找出答案的漏洞和不完整之處
