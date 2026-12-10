# Pipeline 12：Synthesis（多路合併 + 解矛盾）

## 架構

```
  ┌─ [路徑 A：Role Assignment] ─→ Atoms A ─┐
  ├─ [路徑 B：Recursive Expansion] ─→ Atoms B ─┤
  └─ [路徑 C：Ensemble] ─→ Atoms C ─────────┘
                                               │
                                               ▼
                                     [合併去重]
                                               │
                                               ▼
                                     [找矛盾：A 說 X，B 說 ¬X]
                                               │
                                               ▼
                                     [解矛盾 Agent]
                                               │
                              ┌────────────────┼────────────────┐
                              ▼                ▼                ▼
                         [一個對]         [都對，      [都錯，
                         [一個錯]       情境不同]     第三種]
                              │                │                │
                              └────────────────┴────────────────┘
                                               │
                                               ▼
                                          [知識庫]
```

## 特性

| 廣度 | 準確性 | 成本 |
|------|--------|------|
| ★★★ | ★★★ | 極高 |

## 適用場景

Synthesis 是**所有 pipeline 的組合技**，適合：
- 知識庫的最終建立（不計成本，要最好的結果）
- 研究性的知識萃取（準確性第一）
- 當單一 pipeline 結果不夠可信時

## 偽代碼

```python
def synthesis(topic: str, models: list, max_pipelines=3) -> list[Atom]:
    # Phase 1：多路萃取（並行）
    all_atoms = []
    all_atoms += role_assignment(topic, models[0])        # 多角色
    all_atoms += recursive_expansion([topic], models[1])  # 術語展開
    all_atoms += ensemble(topic, models)                  # 多模型

    # Phase 2：去重與合併
    unique_atoms = semantic_dedup(all_atoms)

    # Phase 3：找矛盾
    contradictions = find_contradictions(unique_atoms)
    # 語意矛盾：「阿嘉莎晚期作品差」vs「晚期作品更成熟」

    # Phase 4：解矛盾
    resolved_atoms = []
    for (atom_a, atom_b) in contradictions:
        resolution = resolver_model.ask(f"""
兩個主張互相矛盾：
主張 A：{atom_a.claim}
主張 B：{atom_b.claim}

請分析：
1. 哪個更正確？
2. 還是兩個都對，但說的是不同情境？
3. 還是兩個都過度簡化，真相更複雜？
輸出修正後的主張。
""")
        resolved_atoms.extend(parse_to_atoms(resolution))

    # 非矛盾的 atoms 直接保留
    non_contradicted = [a for a in unique_atoms if a not in flatten(contradictions)]

    return non_contradicted + resolved_atoms
```

## 矛盾類型分類

| 矛盾類型 | 範例 | 解法 |
|---------|------|------|
| 一對一錯 | 「她有 66 本書」vs「她有 70 本書」 | 查外部事實 |
| 情境不同 | 「波洛更好」vs「瑪波更好」 | 加情境條件（「對於喜歡...的讀者」）|
| 層次不同 | 「詭計很巧妙」vs「詭計很老套」 | 分層（早期/晚期，或不同詭計類型）|
| 真實爭議 | 「羅傑案違反公平原則」vs「沒有」 | 標記為 `contested`，存入兩方論點 |

## 實作建議

- Phase 1 的多路可以**並行跑**（省時間，不省成本）
- 語意去重建議用 embedding 相似度（threshold: 0.85）
- 矛盾偵測可以先讓 LLM 掃一遍（比人工快），再人工確認高信心的

## 什麼時候用

- 建立「正式版本」的知識庫
- 有充足預算的情況
- 想要最高品質、最完整的知識覆蓋
