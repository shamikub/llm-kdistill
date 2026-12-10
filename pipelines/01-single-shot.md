# Pipeline 01：Single Shot

## 架構

```
[問題] → [Model] → [答案] → [知識庫]
```

## 定位

這是 **baseline**，不是正式的萃取 pipeline。  
其他所有 pipeline 都應該比這個好，不然就代表複雜架構沒有帶來價值。

每次開始新領域時，先跑 Single Shot，記錄結果，  
再跑其他 pipeline，比較差了多少。

## 偽代碼

```python
def single_shot(question: str, model) -> list[Atom]:
    answer = model.ask(question)
    return parse_to_atoms(answer)
```

## 輸出特性

- 偏向教科書式，表面、安全
- 冷門行話幾乎問不到
- 適合：已知領域的基本知識確認、成本極度有限時的應急
