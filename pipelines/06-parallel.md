# Pipeline 06：Parallel（N 路並行 → 合併）

## 架構

```
         ┌→ [來源 1] → Atoms 1 ─┐
[問題] ──┼→ [來源 2] → Atoms 2 ─┼→ [合併邏輯] → [知識庫]
         └→ [來源 N] → Atoms N ─┘
```

## 三種模式

關鍵差異：**N 路的「差異來源」是什麼**

### `ensemble` 模式（多模型）
> 原本叫 Ensemble

```
來源：N 個不同的 LLM（Claude、GPT-4o、Gemini...）
差異來源：訓練數據和架構不同
合併：
  交集 → 高信心知識（所有模型都說）
  聯集 → 廣覆蓋（任一模型說的都收）
  差集 → 找各模型的獨特知識或盲區
```

**適合找：** 不同模型的知識差距、交叉驗證事實

---

### `role` 模式（多角色）
> 原本叫 Role Assignment

```
來源：同一個 LLM，但每次給不同的角色設定
差異來源：認知框架不同（歷史學者 vs 讀者社群 vs 批評者）
合併：直接聯集，用 source_role 標記來源
```

**適合找：** 同一主題的不同視角、社群行話

**角色設計原則：** 每個角色應該天然注意到**不同的東西**，不能太相似

---

### `synthesis` 模式（多 pipeline）
> 原本叫 Synthesis

```
來源：多個不同 pipeline 的輸出
差異來源：挖掘方法不同（Recursive 挖廣度、Adversarial 挖準確性...）
合併：
  1. 語意去重（embedding 相似度 > 0.85 → 合併）
  2. 找矛盾（A 說 X，B 說 ¬X）
  3. 解矛盾（第三個 agent 裁判）
```

**適合：** 建立「正式版本」知識庫，預算充足時的最終手段

---

## 偽代碼

```python
def parallel(question, sources, mode: str) -> list[Atom]:

    # 並行跑所有來源
    results = [source.run(question) for source in sources]  # 可真正並行

    if mode == "ensemble":
        atoms_per_source = [parse_to_atoms(r) for r in results]
        intersection = find_common(atoms_per_source, min_count=len(sources))
        union = find_all_unique(atoms_per_source)
        return tag_confidence(intersection, high=0.9) + tag_confidence(
            union - intersection, low=0.5
        )

    elif mode == "role":
        all_atoms = []
        for i, atoms in enumerate(results):
            for atom in parse_to_atoms(atoms):
                atom.source_role = sources[i].role_name
            all_atoms.extend(atoms)
        return deduplicate(all_atoms)

    elif mode == "synthesis":
        all_atoms = []
        for r in results:
            all_atoms.extend(parse_to_atoms(r))

        unique = semantic_dedup(all_atoms, threshold=0.85)
        contradictions = find_contradictions(unique)

        resolved = []
        for (a, b) in contradictions:
            resolution = resolver.ask(
                f"主張 A：{a.claim}\n主張 B：{b.claim}\n"
                f"哪個對？或兩個都對但情境不同？或兩個都過度簡化？"
            )
            resolved.extend(parse_to_atoms(resolution))

        non_contradicted = [a for a in unique if a not in flatten(contradictions)]
        return non_contradicted + resolved
```

## 三種模式的取捨

| | `ensemble` | `role` | `synthesis` |
|--|------------|--------|-------------|
| 成本 | 高（N 個模型） | 低（1 個模型） | 極高（多 pipeline） |
| 差異來源 | 訓練數據 | 認知框架 | 挖掘方法 |
| 交集信心 | 最高 | 中 | 高 |
| 適合 | 事實驗證 | 多視角探索 | 最終知識庫 |

## 矛盾類型（`synthesis` 模式）

| 類型 | 範例 | 解法 |
|------|------|------|
| 一對一錯 | 「她有 66 本」vs「她有 70 本」 | 查外部事實 |
| 情境不同 | 「波洛更好」vs「瑪波更好」 | 加情境條件 |
| 層次不同 | 「詭計精彩」vs「詭計老套」 | 分層（早期/晚期）|
| 真實爭議 | 「羅傑案違反公平原則」vs「沒有」| 標記 `contested` |
