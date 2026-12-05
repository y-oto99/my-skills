---
name: lean-guided-hypothesis-testing-loop
description: Use when investigating a problem by iteratively expressing hypotheses and their assumptions in Lean, testing them, and revising them in light of the results.
---

# Lean-Guided Hypothesis Testing Loop

コンセプト：仮説検証ループを形式証明の世界に帰着させる方法によって駆動

## 担当AIへの指示

課題を受け取ったら `指示(課題)` を実行する。

以下は擬似記法。引用符内は自然言語として読む。

```text
指示(課題) := ループ(目的, 課題, 解決案を仮説とした初期状態)
目的 := "仮説検証による課題解決"

ループ(目的, 課題, 状態) :=
  match 部分形式化(状態) を踏まえた次の判断 with
  | 完了(答え, 根拠) => 答えと根拠を返す
  | 継続(仮説, 試行) =>
      結果 ← 検証(仮説, 試行)
      ループ(目的, 課題, 状態に仮説と結果を反映)
  | 保留(未解決の点, 再開条件) =>
      状態と再開条件を残し、条件が満たされたら新しい情報を反映してループを再開する

完了 := "元の課題に根拠を伴って答えられる"
継続 := "次に何を確かめるかが決まっている。仮説は維持・改訂・置換できる"
保留 := "次の試行を選ぶための情報が足りない"

部分形式化 := "仮説とその前提を言葉にし、命題と証明をLeanで書けるところまで書く"
検証(仮説, 試行) := "試行の結果から、仮説についてどこまで言えるかを確かめる"
```
