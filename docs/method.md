# モデルと学習方法

[READMEへ戻る](../README.md)

本研究には複数の実装系列があります。下のLIBERO構造を、そのまま過去のD3IL実験に当てはめることはしません。

## 共通の着眼点

Skill Tokenは、動作構成要素の情報を保持する学習可能なベクトルです。活性化係数は、その要素の寄与を調整する連続値です。係数は互いに独立したSigmoid出力であり、総和1の確率分布ではありません。各Tokenに一つの人間可読な意味が対応すると仮定しません。

G内のActivation Token（旧称Mask Token）と、R/Fが予測する活性化係数は別の対象です。現在のLIBERO M4/M5ではActivation Tokenは学習可能な補助Tokenであり、G内でSkill情報を読み取ります。活性化係数そのものを出すのはR/Fの出力ヘッドです。

## LIBEROの基本M1〜M5

### 入出力

| 箇所 | 入力 | 出力 |
|---|---|---|
| 画像Encoder | 128×128 RGB・2視点 | 各2048次元、固定ResNet-18 |
| 言語Encoder | タスク指示 | 512次元、固定CLIP-base |
| State処理 | 関節7＋手先位置3＋指2 | TRAIN統計で標準化した12次元 |
| R | 教師Action8×7 | 0〜1の連続24係数 |
| F | 10時刻×4108特徴＋言語512 | 0〜1の連続24係数 |
| G | 24係数とモデル固有の学習済みToken | Action8×7 |

画像・言語Encoderは固定し、Batch Normalization統計も固定します。State専用のランダムMLPを固定して使う構成ではありません。言語はF内で1個の文脈Tokenへ射影し、10時刻の観測Tokenと一緒に処理します。GへState・画像・言語を直接入力しません。

RはActionのみを受ける非再帰MLPです。STARと同規模のAction Encoder trunk（56→128→512）に、512→24の連続出力ヘッドを付けます。FはD384・6層・6head、GはD192・2層・8headです。

### 構造比較

| モデル | 24係数の使い方 | G内のSkill中間表現 |
|---|---|---|
| M1 | 通常の潜在ベクトルをMLPで1Tokenに変換 | 明示的Skill Tokenなし |
| M2 | Skill24の重み付き和を1Tokenとして入力 | 個別Skill間のAttention更新なし |
| M3 | 活性化したSkill24を個別Tokenとして入力 | 更新あり、Activation Tokenなし |
| M4 | Skill24を参照し、Activation Token24＋Action Query8を更新 | Skill表現は層内で更新しない |
| M5 | Skill24＋Activation Token24＋Action Query8を更新 | Skillも更新する |

M3〜M5は入口でz_i E_iを作り、各Attention層でも射影後のValueへz_iを掛けます。補助TokenとAction Queryのゲートは1です。係数が厳密0ならSkillをKeyから除外します。M2にもGの非線形処理はありますが、個別Skill Token同士をAttentionで更新する条件ではありません。

### 二段階学習

1. **Stage1：Action→R→z→G→Action。** R・G・Skill辞書・補助Token等をAction L1で学習します。
2. **Stage2：Observation→F→z→G→Action。** R・G・辞書・補助Token等を固定し、Fのみを活性化MSE＋共通係数×Action L1で学習します。固定Gを通じたFへの勾配は維持します。

Long10予備比較はStage1＝100、Stage2＝250epoch、最終checkpoint固定です。検証MSEによる重み選別や早期停止は行いません。推論時にRや教師Actionは使いません。

## D3IL主解析：v453

State23（sin/cosを含む）・履歴5、D192・8head、F3層×12Skill、G2層、10Action予測／10実行の系列です。Fの各層に対応する36係数を解析しています。BC50epoch後のRLではG・辞書を固定してFを更新する系列で、ポスターの主解析は3seedの名目RL25k checkpointです。LIBEROの24係数・二段階RMLP学習とは別です。

F2T10は第2層・10番目のSkillに対応する係数です。seedが違うモデルの同じToken番号を、同じ動作要素として平均しません。

## D3IL親バンク動画：v28

LSTM型RとState Encoderを持つ別系列です。保存DP区間Lの親36係数を保持し、最新StateからFが子36係数を更新します。Gは子からActionを生成します。学習後の親と区間長をバンクへ保存します。動画に用いるGMM群は事後解析であり、GMMが学習時のDP境界や保持長を決めたものではありません。

## 現在のLIBERO親バンク探索

基本M5の固定R出力を使って教師列をクラスタ区間へ分け、その区間を再帰Transformerで親24係数へ圧縮する簡略版です。親と最新画像・State・言語からFが子24係数を出します。同じ重み・バンクで固定保持と可変保持を比べています。**区間全体の再構成誤差で区切りを決めるD3IL方式そのものの移植ではありません。** 学習・区間決定・推論条件を系列ごとに区別します。
