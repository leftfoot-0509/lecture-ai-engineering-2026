# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP 1は合格。STEP 2は不合格。STEP 3は合格。
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：出典と根拠の回がないため、不合格になった。runの比較により`instructions_sha`が変更されていることが分かった。
- 気づき・疑問：何を比較するかを決定していれば、MLflowを使って変更を容易に確認することができる。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：モデルを`gemini-3.1-flash-lite`に変更して、`gemini-3.5-flash-lite`との結果の違いを確認した。
- 結果：
    - 品質

    | モデル | 退行ケースの合格率 | 出典付与率 |
    |---|---:|---:|
    | gemini-3.5-flash-lite | 1.00 | 1.00 |
    | gemini-3.1-flash-lite | 0.78 | 0.78 |

    - 速さ

    | モデル | `latency_sec` | `latency_sec_median` | `latency_sec_max` |
    |---|---:|---:|---:|
    | gemini-3.5-flash-lite | 2.57 | 2.33 | 3.31 | 
    | gemini-3.1-flash-lite | 2.91 | 2.66 | 4.04 |

    - 使う量

    | モデル | `requests_per_question` | `input_tokens` | `output_tokens` |
    |---|---:|---:|---:|
    | gemini-3.5-flash-lite | 2.33 | 7384 | 694 | 
    | gemini-3.1-flash-lite | 2.22 | 20395 | 2017 |

    - 版（API が返した版付きのモデル名）

    | モデル | `model_version` |
    |---|---|
    | gemini-3.5-flash-lite | gemini-3.5-flash-lite |
    | gemini-3.1-flash-lite | gemini-3.1-flash-lite |


- 気づき・疑問：新しいモデルである`gemini-3.5-flash-lite`の方が、入出力トークンが少なくなっているが、出典を付けることができていた。またわずかに、`latency_sec`が小さくなった。MLflowを用いることで、人の感覚では測ることのできないモデルの性能を確認できることに気づいた。
