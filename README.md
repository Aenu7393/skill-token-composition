# Skill Token Composition
### Skill Tokenの活性化と組合せによるロボット動作生成

**DAIGO NAMIKI** · 東北大学大学院情報科学研究科 山田研究室  
**Research in progress / 研究進行中** · 更新：2026-12-15

[動画デモ](https://daigo-skill-token-stacking.netlify.app/) · [実験と結果](docs/experiments.md) · [モデルの説明](docs/method.md) · [今後の研究](docs/roadmap.md) · [English](README.en.md)

## 研究概要

ロボットが多様な作業を学ぶとき、異なる動作の内部にも、共有・再利用できる細かな構成要素があるのではないか。本研究では、この構成要素を学習可能な **Skill Token** として表し、複数Tokenを異なる強さで活性化して動作を構成する方法を調べています。

Skill Tokenが保持する情報と、その使用強度を表す連続的な活性化係数を分け、Attentionで情報の伝達量を調整します。目標は、単純な成功率の向上だけでなく、**共通動作表現の獲得・活性化の操作・動作要素の再利用**を検証することです。

> 現在は研究概要、解析図、動画、完了済み予備実験の集計を公開する構成です。学習・評価コードは公開に向けて整理中です。性能上の優位性や未知の動作の組合せへの汎化は、確認済みの成果として扱いません。

## モデルの考え方

![LIBERO基本M5の二段階学習](assets/libero_m5_framework.svg)

*図はLIBEROの基本M5です。D3ILの主解析モデルとは構造・学習方法が異なります。*

| モデル系列 | 入力・表現 | このリポジトリで紹介する内容 |
|---|---|---|
| D3IL Stacking・v453 | State23・履歴5、F3層×12Skill＝36係数、G2層 | 動作別活性化・配置間の再現性・単一Token介入 |
| D3IL・v28親バンク版 | 保存した親36係数＋最新Stateから子活性化を生成 | 親活性化交換の保存動画。v453とは別モデル |
| LIBERO・基本M5 | 画像・State12・言語、連続24係数、F6層・G2層 | M1〜M5の構造比較と性能改善探索 |

詳しい入力・学習・Tokenの役割は[手法の説明](docs/method.md)にまとめています。

## D3ILで調べたこと

### 動作によって活性化パターンが変わるか

![13動作ラベルと36係数の活性化平均・標準偏差、seed1](assets/mean_sd_seed1_readable.png)

Stacking中の動作を13種類の幾何・運動ラベルに分け、各係数の平均とエピソード間の標準偏差を集計しました。上図はseed1の例です。ラベルは接触・把持の成否を直接測ったものではありません。

### 複数係数に動作識別の情報が含まれるか

| 分類器への入力 | Balanced Accuracy・3seed平均 |
|---|---:|
| 単一の活性化係数 | 13.2% |
| 全36係数 | 48.2% |
| State履歴 | 51.5% |

**同じDEV100で分類器を学習・評価した記述解析です。未知データへの汎化性能ではありません。** 単一係数は同じデータで選んだものです。定義・全seedの値は[実験記録](docs/experiments.md#d3ilの活性化解析)と[JSON](results/d3il_activation_classification.json)を参照してください。

### 別の配置でも応答が再現するか／活性化を操作するとActionが変わるか

<details>
<summary>配置間の再現性と単一Token介入の図を開く</summary>

![別配置群における動作別応答の再現性、seed1](assets/layout_reproducibility_seed1.png)

同一学習モデルについて、二つの配置群で13動作の平均応答を比較しています。Token番号はseed間で対応づけていません。

![一つの活性化係数を変更した際の生成Actionの変化](assets/single_token_effects_large.png)

F2T10は「Fの第2層・10番目のSkillに対応する係数」、F3T7は「第3層・7番目」です。この図は**生成された指令Actionの差**であり、実測した身体運動の変化とは区別します。

</details>

### 親活性化を入れ替えると、向かう先は変わるか

[**比較動画と活性化の変化を見る →**](https://daigo-skill-token-stacking.netlify.app/)

| 赤由来の親活性化 | 青由来の親活性化 |
|---|---|
| ![同じ受け側Stateで赤由来の親を使用](assets/v28_endpoint_red.png) | ![同じ受け側Stateで青由来の親を使用](assets/v28_endpoint_blue.png) |

v28の親バンク版で、**同じ受け側State**に異なる保存親を与えた代表例です。最新StateでFが子活性化を更新し、GがActionを生成します。全10条件のうちの1例であり、全条件で意味的な切替に成功したという結果ではありません。[動画の条件と出典](docs/experiments.md#親活性化の交換動画)

## LIBEROでの比較実験

LIBERO-Longの全10タスク、各20実演、seed0、各タスク5試行の完了済み予備結果です。

| モデル | 成功数 / 試行数 | 成功率 |
|---|---:|---:|
| M1・通常の連続潜在ベクトル | 26 / 50 | 52% |
| M5・Skill＋Activation Token・内部更新あり | 17 / 50 | 34% |

現段階では、M5の成功率上の優位性は確認できていません。M1〜M5すべての結果、共通条件、改善探索は[実験と結果](docs/experiments.md#libero-longの構造比較)に掲載しています。この比較は共通Encoderを固定した独自条件であり、STAR原論文の再現結果ではありません。

## 現在と今後

| 研究項目 | 状態 |
|---|---|
| D3ILの活性化解析・介入・保存動画の整理 | 実施済み |
| LIBERO-LongのM1〜M5・seed0予備比較 | 実施済み |
| M5の学習・復号・Action補正の改善探索 | 一部完了・継続中 |
| 親バンク・固定／可変長保持のLong10比較 | 検証中 |
| Skill Token追加による継続学習 | 実験設計段階 |
| 未学習の意味的な動作組合せへの汎化 | 検証計画段階 |

継続学習では、旧24個のSkillとG本体を保持して新しい4個を追加し、少数の実演で新タスクへ適応できるかを調べる予定です。**旧動作を維持できるか、旧Tokenの再利用が役立つかは未検証です。** [研究計画](docs/roadmap.md)

## 公開内容と参考資料

- [データ・モデル・実験記録の公開状況](docs/release_status.md)
- [元の実験結果と公開図の対応・SHA256](results/provenance.json)
- [README構成の参考と関連研究](docs/references.md)

READMEの構成は[STAR](https://github.com/iLearn-Lab/ICML25-STAR)と[QueST](https://github.com/pairlab/QueST)等を参考にし、文章・説明は本研究用に作成しています。研究で用いる環境は[D3IL](https://github.com/ALRhub/d3il)と[LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO)です。

研究進行中のため、本リポジトリは査読済み論文の成果として掲載するものではありません。
