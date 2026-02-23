# Samples Catalog

`src/CodeEngine` 配下の主要サンプルを、用途別に詳細化した索引です。

## 1. 基礎サンプル

| ディレクトリ | 目的 | 主要ポイント | run/build |
|---|---|---|---|
| `src/CodeEngine/helloworld` | 最小 App + Job | App 応答確認、JobRun 実行確認 | あり / あり |
| `src/CodeEngine/hello` | 最小 Node.js App | App の最小実行 | あり / あり |
| `src/CodeEngine/sessions` | セッション例 | App 実行と基本確認 | あり / あり |
| `src/CodeEngine/fruit-counter` | Web UI 例 | Node.js アプリ構成 | なし / なし |

## 2. App / Job / Function 連携

| ディレクトリ | 目的 | README での説明要点 |
|---|---|---|
| `src/CodeEngine/app2job` | App から Job submit | HTTP PUT で Job 名を受け取り JobRun 実行 |
| `src/CodeEngine/job2app` | Job から App 呼び出し | 同一プロジェクト内 private endpoint 呼び出し |
| `src/CodeEngine/function2job` | Function から Job submit | Function が CE API を使い JobRun 作成 |
| `src/CodeEngine/bind-app` | App バインド | サービスバインド確認 |
| `src/CodeEngine/bind-job` | Job バインド | Job とバインド確認 |
| `src/CodeEngine/cecli` | App 内から CE CLI 呼び出し | API key を Secret 化して `ibmcloud ce app list` 実行 |

## 3. Eventing

| ディレクトリ | イベント種別 | 宛先 | 補足 |
|---|---|---|---|
| `src/CodeEngine/cron` | Cron | App | 毎分イベントを App で受信ログ確認 |
| `src/CodeEngine/cronjob` | Cron | Job | 定期 Job 実行 |
| `src/CodeEngine/cos-event` | COS object change | App | `/stats` でカウンタ確認、`COS_ID` 指定可 |
| `src/CodeEngine/cos-event-job` | COS object change | Job | JobRun が CE_DATA を表示 |
| `src/CodeEngine/github` | GitHub webhook | App | push イベントを想定、sample-commit で擬似実行 |
| `src/CodeEngine/github-webhook` | GitHub + Event Notifications | Job/Build 連携 | Adapter App を介した連携例 |
| `src/CodeEngine/cloudant-change-listener` | Cloudant changes | App/Function | daemon job で変更監視 |
| `src/CodeEngine/app-n-event-notification` | 証明書更新通知 | Event Notifications | 連携シナリオ説明 |
| `src/CodeEngine/kafka-observer` | Kafka offset 監視 | consumer job 起動 | observer/consumer 構成 |
| `src/CodeEngine/kafka` | Kafka 送受信 | App/Job | sender/receiver 実装 |

## 4. Security / Identity

| ディレクトリ | テーマ | 要点 |
|---|---|---|
| `src/CodeEngine/secrets-env` | Secret -> env | key が環境変数名になる |
| `src/CodeEngine/secrets-vol` | Secret -> volume | key がファイル名になる |
| `src/CodeEngine/configmaps-env` | ConfigMap -> env | 非機密設定の env 注入 |
| `src/CodeEngine/configmaps-vol` | ConfigMap -> volume | 非機密設定のファイル注入 |
| `src/CodeEngine/auth` | Basic 認証プロキシ | nginx + htpasswd |
| `src/CodeEngine/auth-oidc` | OIDC 認証 App | `oidc.properties` を Secret 化 |
| `src/CodeEngine/auth-oidc-proxy` | OIDC 認証プロキシ | origin app を非公開化して前段認証 |
| `src/CodeEngine/trusted-profiles` | Trusted Profile | Go/Java/Node/Python サンプル |
| `src/CodeEngine/cos-to-sql` | Trusted Profile + Eventing | COS -> App -> PostgreSQL |

## 5. Networking / Connectivity

| ディレクトリ | テーマ | 要点 |
|---|---|---|
| `src/CodeEngine/network-test-app` | 接続診断 | サービスバインド資格情報で疎通確認 |
| `src/CodeEngine/grpc` | gRPC | public client + project-local server |
| `src/CodeEngine/websocket` | WebSocket | server app + client job |
| `src/CodeEngine/private-path-to-vpc-vsi` | Private Path | VPC DB に非公開接続 |
| `src/CodeEngine/satellite-connector-to-vpc-vsi` | Satellite Connector | HTTP proxy + DB 接続の2ユースケース |

## 6. Fleets / 大規模並列

| ディレクトリ | テーマ | 要点 |
|---|---|---|
| `src/CodeEngine/serverless-fleets` | Fleets 全体 | one-time setup, launch, GPU, troubleshooting |
| `src/CodeEngine/serverless-fleets/tutorials/docling` | PDF -> Markdown | `commands.jsonl` でタスク定義 |
| `src/CodeEngine/serverless-fleets/tutorials/inferencing` | GPU batch inferencing | `run`/`run_h100` 比較 |
| `src/CodeEngine/serverless-fleets/tutorials/simulation` | Monte Carlo | 24 タスク並列の例 |
| `src/CodeEngine/beta/serverless-fleets` | Fleets（beta） | 補助説明 |
| `src/CodeEngine/experimental/serverless-fleets` | Fleets（experimental） | 補助説明 |

## 7. 可観測性 / 運用

| ディレクトリ | テーマ | 要点 |
|---|---|---|
| `src/CodeEngine/metrics-collector` | 資源メトリクス収集 | daemon / cron 実行モード |
| `src/CodeEngine/daemonjob` | daemon job | 常駐ジョブ基本 |
| `src/CodeEngine/bin` | ユーティリティ | `build-all`, `run-all`, `do-all` |

## 8. 総合チュートリアル

| ディレクトリ | テーマ | 段階構成 |
|---|---|---|
| `src/CodeEngine/thumbnail` | サービス成長パターン | prototype -> persistence -> event-driven |
| `src/CodeEngine/gallery` | App/Function/Job 組み合わせ | COS 永続化 + 色変換 |
| `src/CodeEngine/fotobox` | カメラ画像フロー | frontend app + upload function + downloader app |
| `src/CodeEngine/llm-translator-app` | Next.js + Python | CE での build/deploy 設定例 |

## 9. CI/CD

| ディレクトリ | テーマ | 要点 |
|---|---|---|
| `src/CodeEngine/github-action-workflows` | GitHub Actions | `component=build/app/fn` のワークフロー例 |
