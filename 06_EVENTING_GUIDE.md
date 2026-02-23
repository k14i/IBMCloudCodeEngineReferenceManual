# Eventing Guide

`src/CodeEngine` のイベント連携サンプルを、イベント種別ごとに整理します。

## 1. Eventing の基本構成

サンプルで共通して確認できる構成:

1. イベント発生元（Cron / COS / GitHub / Cloudant / Kafka）
2. Code Engine 側の受け口（App / Job / Function）
3. ログまたはステータスで結果検証

## 2. Cron 系

### `src/CodeEngine/cron`

- Cron Event Source -> App
- 1分ごとに JSON payload を送信
- App は Header/Body をログ出力

### `src/CodeEngine/cronjob`

- Cron Event Source -> Job
- 定期実行タスクの基本形

## 3. COS 系

### `src/CodeEngine/cos-event`

- COS object の変更イベント -> App
- `run` は App 作成、subscription 作成、ファイル upload/delete まで実施
- `/stats` でイベントカウント検証
- `COS_ID` 指定で既存 COS を利用可能

### `src/CodeEngine/cos-event-job`

- COS object の変更イベント -> Job
- イベントを受けると JobRun が作成され、`CE_DATA` を出力

## 4. GitHub 系

### `src/CodeEngine/github`

- GitHub webhook（push）を App で受信する想定
- サンプルでは `sample-commit` を `curl` で送って擬似実行

### `src/CodeEngine/github-webhook`

- GitHub -> Event Notifications -> Code Engine Job/Build の構成例
- Adapter App で payload を橋渡しする設計

## 5. Cloudant 変更監視

### `src/CodeEngine/cloudant-change-listener`

- daemon Job として Cloudant changes を継続監視
- 変更ごとに App/Function 呼び出し
- 1インスタンス運用前提（同時多重起動は非推奨の説明あり）
- 停止/再起動時に `DB_LAST_SEQ` を ConfigMap で扱う設計

## 6. Kafka 系

### `src/CodeEngine/kafka-observer`

- observer（daemon Job）がトピック/パーティションを監視
- 新規メッセージ到着時に consumer JobRun を起動
- `resources/kafkadata` で topic -> consumer mapping を定義

### `src/CodeEngine/kafka`

- sender/receiver で Kafka 連携を実装する基本サンプル

## 7. 設計時の観点

1. 宛先を App にするか Job にするか
   - 即時応答 API: App
   - バッチ処理: Job
2. payload の受け取り形式
   - App: HTTP body/header
   - Job: env（例: `CE_DATA`）
3. 外部サービス連携時の認証
   - Secret / Service Binding / Trusted Profile を使い分け

## 8. 最小確認コマンド

```bash
ibmcloud ce subscription list
ibmcloud ce app logs --name <app>
ibmcloud ce jobrun list
ibmcloud ce jobrun logs --name <jobrun>
```
