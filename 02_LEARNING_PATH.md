# Learning Path

`src/CodeEngine` のサンプル群を、段階的に理解しやすい順で並べた推奨パスです。

## Path A: 入門（App/Job/Function の基本）

1. `src/CodeEngine/helloworld`
2. `src/CodeEngine/hello`
3. `src/CodeEngine/helloworld-samples/function-inline-nodejs`
4. `src/CodeEngine/helloworld-samples/function-inline-python`

この段階で押さえること:

- App の作成と URL 呼び出し
- JobRun の submit/logs
- Function の最小作成（inline/code bundle）

## Path B: 設定注入と連携

1. `src/CodeEngine/secrets-env`
2. `src/CodeEngine/secrets-vol`
3. `src/CodeEngine/configmaps-env`
4. `src/CodeEngine/configmaps-vol`
5. `src/CodeEngine/app2job`
6. `src/CodeEngine/job2app`
7. `src/CodeEngine/function2job`

この段階で押さえること:

- Secret/ConfigMap を env / volume で扱う差分
- App/Job/Function 間の呼び出しパターン
- Function から CE API を叩くための IAM API key 取り扱い

## Path C: Eventing

1. `src/CodeEngine/cron`
2. `src/CodeEngine/cronjob`
3. `src/CodeEngine/cos-event`
4. `src/CodeEngine/cos-event-job`
5. `src/CodeEngine/github`
6. `src/CodeEngine/cloudant-change-listener`
7. `src/CodeEngine/kafka-observer`

この段階で押さえること:

- Event Source + Subscription の基本
- 宛先 App と宛先 Job の違い
- 監視・起動（observer/wake-up）の実装パターン

## Path D: セキュリティと認証

1. `src/CodeEngine/auth`
2. `src/CodeEngine/auth-oidc`
3. `src/CodeEngine/auth-oidc-proxy`
4. `src/CodeEngine/trusted-profiles`
5. `src/CodeEngine/cos-to-sql`

この段階で押さえること:

- プロキシ型認証（Basic/OIDC）
- OIDC 設定ファイル（`oidc.properties`）運用
- Trusted Profile による API key レスなサービスアクセス

## Path E: ネットワークとプロトコル

1. `src/CodeEngine/network-test-app`
2. `src/CodeEngine/grpc`
3. `src/CodeEngine/websocket`
4. `src/CodeEngine/private-path-to-vpc-vsi`
5. `src/CodeEngine/satellite-connector-to-vpc-vsi`

この段階で押さえること:

- 接続問題の切り分け
- gRPC / WebSocket の実行モデル
- VPC バックエンド接続の構築・検証・クリーンアップ

## Path F: チュートリアルで総合演習

1. `src/CodeEngine/thumbnail`
2. `src/CodeEngine/gallery`
3. `src/CodeEngine/fotobox`

この段階で押さえること:

- 単一 App から App+Job+Function+Storage へ進化する設計
- Persistent Data Store / COS / Eventing を組み合わせた構成

## Path G: 大規模並列（Fleets）

1. `src/CodeEngine/serverless-fleets/README.md`
2. `src/CodeEngine/serverless-fleets/tutorials/docling`
3. `src/CodeEngine/serverless-fleets/tutorials/inferencing`
4. `src/CodeEngine/serverless-fleets/tutorials/simulation`

この段階で押さえること:

- task/worker の観察 (`fleet get`, `worker list`, `task list`)
- CPU/GPU プロファイルの使い分け
- COS 入出力 + fleet タスク定義（`commands.jsonl`）

## 進め方の目安

- 短時間で全体像: Path A → C → D
- 実案件を想定: Path A → B → D → E → G
- ハンズオン中心: Path A → F → G
