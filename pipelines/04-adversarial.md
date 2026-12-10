# Pipeline 04：Adversarial（兩個 Agent 對抗）

## 架構

```
[Agent A：攻擊方] ←────────────────────┐
        │ 提出攻擊 / 論點               │
        ▼                              │
[Agent B：防守方]                      │
        │ 防守 / 修正主張               │
        └──────────────────────────────┘
        │ N 輪後
        ▼
[裁判 / 人工整理]
        │
        ▼
[知識庫]
```

## 兩種模式

關鍵差異：**目的是呈現張力，還是過濾品質**

### `debate` 模式（探索爭議）
> 原本叫 Debate

```
輸入：一個有真實爭議的命題
輸出：雙方論點整理（不強求「誰對」）

A 角色：完全支持命題
B 角色：完全反對命題
目的：把爭議的結構說清楚
```

**知識庫標記：** `knowledge_type: "contested"`，存入兩方論點作為 evidence

**適用情境：** 社群中有真實分歧的議題（例：某作者晚期作品好不好）

---

### `red-blue` 模式（過濾品質）
> 原本叫 Red–Blue Team

```
輸入：一批 raw atoms（通常是其他 pipeline 的輸出）
輸出：只留下「扛得住攻擊」的主張

A 角色（紅隊）：無條件攻擊 B 的每個主張，找反例和漏洞
B 角色（藍隊）：防守，接受批評或反駁，修正主張
目的：讓不可靠的知識在這輪被淘汰
```

**知識庫標記：** 存活的 atoms 信心分提高，被淘汰的廢棄或降級

**適用情境：** 不管命題有沒有爭議，都要先測試強度

---

## 偽代碼

```python
def adversarial(input, agent_a, agent_b, mode: str, rounds=2) -> list[Atom]:

    if mode == "debate":
        proposition = input  # 一個命題字串
        for_args = agent_b.ask(f"完全支持：「{proposition}」，提出最強論點")
        against_args = agent_a.ask(f"完全反對：「{proposition}」，提出最強論點")

        for _ in range(rounds):
            for_rebuttal = agent_b.ask(f"對方批評：{against_args}\n你的回應？")
            against_rebuttal = agent_a.ask(f"對方支持：{for_args}\n你的回應？")
            for_args, against_args = for_rebuttal, against_rebuttal

        return parse_contested_atoms(for_args, against_args)

    elif mode == "red-blue":
        raw_atoms = input  # list[Atom]
        surviving = []

        for atom in raw_atoms:
            current = atom.claim
            alive = True

            for _ in range(rounds):
                attack = agent_a.ask(
                    f"主張：「{current}」\n找反例或漏洞。無懈可擊則回覆 SOLID"
                )
                if "SOLID" in attack:
                    surviving.append(atom.with_confidence(0.9))
                    break

                defense = agent_b.ask(
                    f"你的主張：「{current}」\n對方攻擊：{attack}\n防守或修正。無法防守則回覆 CONCEDE"
                )
                if "CONCEDE" in defense:
                    alive = False
                    break

                current = extract_revised_claim(defense)

            if alive:
                surviving.append(Atom(claim=current, confidence=0.75))

        return surviving
```

## 命題設計（`debate` 模式）

好的辯論命題要有真實張力——

```
# 好的命題
「阿嘉莎晚期作品的品質明顯不如早中期」

# 差的命題（沒有張力，不適合 debate）
「阿嘉莎是推理小說的重要作家」
```

## 兩種模式的核心差異

| | `debate` | `red-blue` |
|--|----------|------------|
| 輸入 | 一個爭議命題 | 一批 raw atoms |
| A 的角色 | 有前設立場的反方 | 無條件攻擊者 |
| 輸出 | 爭議結構（兩方論點） | 存活的高信心知識 |
| 知識性質 | 保留爭議標記 | 去除不可靠的 |
| 適合放在哪 | 知識庫的「爭議區」 | 知識庫主體 |
