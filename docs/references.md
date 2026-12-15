# 関連研究とREADMEの参考

[READMEへ戻る](../README.md)

READMEの構成は、研究の概要・図・更新状況・実験条件を確認できる以下の公式リポジトリを参考にしました。文章や図を転載したものではありません。未収録の学習コードについて、既存リポジトリのインストールコマンドを本研究の再現手順として掲載していません。

| 研究・環境 | 参照先 | 本研究での関係 |
|---|---|---|
| STAR（ICML2025） | [論文](https://proceedings.mlr.press/v267/li25bo.html) · [公式実装](https://github.com/iLearn-Lab/ICML25-STAR) | 離散Skill表現・二段階学習の比較対象、README構成の参考 |
| QueST（NeurIPS2024） | [論文](https://arxiv.org/abs/2407.15840) · [公式実装](https://github.com/pairlab/QueST) | Action列のSkill表現・予測の比較対象、README構成の参考 |
| LOTUS（ICRA2024） | [公式ページ](https://ut-austin-rpl.github.io/Lotus/) · [実装](https://github.com/UT-Austin-RPL/Lotus) | 成長するSkillライブラリを用いた継続学習 |
| T2S | [原論文](https://arxiv.org/html/2508.01167v1) | Token共有・拡張による継続学習の近接研究 |
| D3IL | [公式実装](https://github.com/ALRhub/d3il) | Stackingの実験環境 |
| LIBERO | [論文](https://arxiv.org/abs/2306.03310) · [公式実装](https://github.com/Lifelong-Robot-Learning/LIBERO) | 共通ベンチマークと継続学習の環境 |

「既存研究にはToken追加・Skill合成がない」との包括的な主張は行いません。本研究の連続活性化と動作構成要素の再利用がどの条件で役立つかを比較・検証します。
