# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
- STEP 1：合格（run 9975018、退行ケース 3/3、出典付与率 1.00）
- STEP 2：不合格（run 出典の指示なし 0/3、出典付与率 0.00）
- STEP 3：合格（run 元に戻した　3/3、出典付与率 1.00）
<details><summary>STEP 1 のログ</summary>

```
$ uv run --with mlflow==3.18.0 python -m app.gate
2026/12/13 06:35:49 INFO mlflow.store.db.utils: Creating initial MLflow database tables...
2026/12/13 06:35:49 INFO mlflow.store.db.utils: Updating database tables
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 9975018
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 6.35s
  ベースラインから変わったもの: なし（答えを決めるものは同じです。CI なら段階1を省けます）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・4.7 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・3.0 秒）
  モデルが混み合っています（503）。少し待ってから再実行してください。（30 秒待って再実行します）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・4.5 秒）
[集計]
  退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 4.1 秒・中央値 4.5 秒・最大 4.7 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: 9975018）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 06:36:47 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
```

</details>

<details><summary>STEP 2 のログ</summary>

```
$ uv run --with mlflow==3.18.0 python -m app.gate --name 出典の指示なし
[条件] モデル gemini-3.5-flash-lite ／ 指示 f5b3ae3f5037 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 9975018（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 6.34s
  ベースラインから変わったもの: 指示（答えが変わりうるので、段階1で測る必要があります）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・2.7 秒）
      回答の冒頭: 第1回講義資料によると、AIエンジニアリングにおける5つの工程は以下の通りです。  1. **問題設定**    - 入力と出力を決める    - 評価方法を決…
  lec02-lora     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・2.5 秒）
      回答の冒頭: 第2回の講義資料（p.51, p.52）によると、LoRAでは以下のように固定するものと学習するものが分かれています。  * **固定するもの：** 元の重み（…
  lec03-loop     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 3 回・4.1 秒）
      回答の冒頭: 第3回講義資料では、エージェントの「ループ」の仕組みについて以下のように説明されています。  * **基本的な仕組み**   モデルが次の操作（ツール呼び出しな…
[集計]
  退行ケースの合格率: 0.00（ベースライン 1.00 ± 0.00）
  出典付与率: 0.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 3.1 秒・中央値 2.7 秒・最大 4.1 秒（ベースライン 平均 2.6 秒）
[判定] 不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります
[run] MLflow に記録しました（experiment: lec08-gate ／ run: 出典の指示なし）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 07:16:28 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
```

</details>

<details><summary>STEP 3 のログ</summary>

```
@kametsu-art ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate --name 元に戻した
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 9975018（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 6.15s
  ベースラインから変わったもの: なし（答えを決めるものは同じです。CI なら段階1を省けます）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.8 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.4 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・3.8 秒）
[集計]
  退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 3.0 秒・中央値 2.8 秒・最大 3.8 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: 元に戻した）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 07:37:06 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
```

</details>

- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
2つの run を MLflow の Compare で並べると、値が違う条件は instructions_sha だけだった（model・index_sha などは同じ）。また、トレースで search_materials の出力を見ると lecture と page が返っており、検索は正常だった。このように、原因が検索ではなく出典の指示を消したことにあると、MLflow の run の比較とトレースから容易に切り分けられた。
- 気づき・疑問：
トレースログが残っていることでOpsがファクトベースで非常にスムーズに行えることがよく理解できた。
また、STEP 1 で 503 が1回出たが、ゲートが自動で再実行し、トレースにもエラーとして残っていたのは便利であった

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
本筋ではないが、「API の 503 で1回再試行が入り、トレースにもエラーとして残っていた。モデル以外にもサービスの混雑どの問題なども把握するために有効だということを理解した。
