# Pipeline 11：Red–Blue Team（紅隊攻擊–藍隊防守）

## 架構

```
[Blue Team 提出主張]
        │
        ▼
[Red Team 攻擊：找漏洞、反例、過度簡化]
        │
        ▼
[Blue Team 防守：接受批評或反駁]
        │
        ▼
[Red Team 再攻]
        │
   [N 輪後停止]
        │
        ▼
[裁判：整理存活下來的主張]
        │
        ▼
[知識庫]（只收「扛得住攻擊」的知識）
```

## 特性

| 廣度 | 準確性 | 成本 |
|------|--------|------|
| ★ | ★★★ | 中 |

## 和 Debate 的差別

| | Debate (07) | Red–Blue (11) |
|--|-------------|---------------|
| 目的 | 探索爭議，呈現兩方 | 過濾品質，只留真知 |
| 立場 | 兩方都有前設立場 | Blue 提主張，Red 無條件攻擊 |
| 輸出 | 爭議結構 | 存活的高信心知識 |
| 適合 | 有真實爭議的命題 | 任何需要品質把關的知識 |

## 偽代碼

```python
def red_blue_team(claims: list[str], blue, red, judge=None, rounds=2) -> list[Atom]:
    surviving_claims = []

    for claim in claims:
        current_claim = claim
        is_alive = True

        for round in range(rounds):
            # Red Team 攻擊
            attack = red.ask(f"""
藍隊的主張：「{current_claim}」

你是紅隊，你的工作是找出這個主張的漏洞：
1. 有沒有反例讓這個主張失效？
2. 這個主張是否過度簡化？
3. 這個主張在什麼情況下是錯的？

如果這個主張完全正確、無懈可擊，回覆 UNBREAKABLE。
""")

            if "UNBREAKABLE" in attack:
                surviving_claims.append(Atom(claim=current_claim, confidence=0.95))
                break

            # Blue Team 防守
            defense = blue.ask(f"""
你的主張是：「{current_claim}」
紅隊攻擊說：{attack}

你的回應：
1. 哪些批評你接受？（需要修改主張）
2. 哪些批評你反駁？（主張仍然成立）
3. 修正後的主張是什麼？

如果無法防守，回覆 CONCEDE。
""")

            if "CONCEDE" in defense:
                is_alive = False
                break

            # 更新主張（可能被修改了）
            current_claim = extract_revised_claim(defense)

        if is_alive:
            surviving_claims.append(Atom(claim=current_claim, confidence=0.8))

    return surviving_claims
```

## 紅隊的攻擊策略清單

讓 Red Team Agent 知道可以用哪些招：

```
- 反例攻擊：「給我一個這個說法不成立的具體例子」
- 過度概化：「這個說法其實只在 X 情況下成立」
- 定義攻擊：「你說的 [關鍵詞] 其實有歧義」
- 因果攻擊：「你說 A 導致 B，但其實是 C 導致 B」
- 時代攻擊：「這個說法在 [時期] 是對的，但現在不是了」
```

## 阿嘉莎範例

**Blue 主張：** 「阿嘉莎的書使用的是公平競賽原則，讀者有能力猜出兇手」

**Red 攻擊：**
> 反例：《羅傑謀殺案》的結局，大多數讀者事後才知道線索在哪，
> 在閱讀過程中不可能合理推斷。這違反了「讀者有能力猜出」的前提。

**Blue 防守：**
> 我接受——主張需要修正：「阿嘉莎的書*提供了*必要線索，
> 但是否能猜出取決於讀者的閱讀策略（主動找線索 vs. 享受閱讀）」

**存活的修正主張：** 「阿嘉莎提供了猜出兇手所需的線索，但多數讀者在初讀時不會主動識別這些線索」

→ 這比原始主張**更精確、更有知識量**

## 什麼時候用

- 已有一批 raw atoms，想過濾品質
- 配合其他 pipeline 做最終的品質把關
- 特別適合放在 Recursive Expansion 或 Role Assignment 之後
