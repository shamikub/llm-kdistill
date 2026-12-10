# Pipeline 01：Single Shot（單模型單次問答）

## 架構

```
[問題] → [Model A] → [答案] → [存入知識庫]
```

## 特性

| 廣度 | 準確性 | 成本 |
|------|--------|------|
| ★ | ★ | 極低 |

## 說明

最基礎的 pipeline，沒有任何 agent 互動。
用途是當 **baseline**：其他所有 pipeline 都應該比這個好，
不然代表複雜架構沒有帶來價值。

## 偽代碼

```python
def single_shot(question: str, model: str) -> Atom:
    answer = model.ask(question)
    return parse_to_atom(answer)
```

## 什麼時候用

- 測試某個領域「直接問能拿到什麼」（作為 baseline）
- 預算極度有限時的應急做法
- 答案的正確性已有外部方式驗證

## 什麼時候不該用

- 知識品質有要求時
- 冷門行話（單次問太容易拿到通泛答案）

## 輸出特性

- 偏向教科書式、安全、表面
- LLM 不會主動說出「不常見」的部分
- 適合已知的、結構化的知識，不適合隱性知識
