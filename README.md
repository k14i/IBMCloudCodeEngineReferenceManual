# IBM Cloud Code Engine ユーザー向けドキュメント

このディレクトリは、`src/CodeEngine` 配下のコンテンツだけを参照して再構成したユーザー向けガイドです。  
記載対象は以下です。

- `src/CodeEngine/README.md` の全体構成（Tutorials / Samples / run-build パターン）
- 各サンプルの `README.md`
- 各サンプルの `run` / `build` スクリプト

## ドキュメントの読み順

1. [01_GETTING_STARTED.md](./01_GETTING_STARTED.md)  
   環境準備、最初のサンプル実行、`run/build` の共通作法
2. [02_LEARNING_PATH.md](./02_LEARNING_PATH.md)  
   学習順（入門→実践→高度）
3. [03_SAMPLES_CATALOG.md](./03_SAMPLES_CATALOG.md)  
   サンプル一覧と用途
4. [04_WORKLOAD_GUIDE.md](./04_WORKLOAD_GUIDE.md)  
   App/Job/Function/Fleet の使い分け
5. [05_OPERATIONS_AND_CLEANUP.md](./05_OPERATIONS_AND_CLEANUP.md)  
   運用、再実行、クリーンアップ
6. [06_EVENTING_GUIDE.md](./06_EVENTING_GUIDE.md)  
   Cron/COS/GitHub/Cloudant/Kafka のイベント連携
7. [07_SECURITY_AND_IDENTITY.md](./07_SECURITY_AND_IDENTITY.md)  
   Secrets/ConfigMaps/OIDC/Trusted Profiles
8. [08_NETWORKING_GUIDE.md](./08_NETWORKING_GUIDE.md)  
   gRPC/WebSocket/VPC 接続
9. [09_SERVERLESS_FLEETS_GUIDE.md](./09_SERVERLESS_FLEETS_GUIDE.md)  
   Fleets 基礎とチュートリアル
10. [10_OBSERVABILITY_GUIDE.md](./10_OBSERVABILITY_GUIDE.md)  
    metrics-collector を使った可観測性
11. [11_CICD_GUIDE.md](./11_CICD_GUIDE.md)  
    GitHub Actions 連携
12. [12_CLI_CHEATSHEET.md](./12_CLI_CHEATSHEET.md)  
    よく使う CLI コマンド逆引き

## 目的別ショートカット

- 最初に 1 本だけ実行: `src/CodeEngine/helloworld`
- Secret/ConfigMap の注入確認: `src/CodeEngine/secrets-env`, `src/CodeEngine/configmaps-env`
- イベント駆動の基本: `src/CodeEngine/cron`, `src/CodeEngine/cos-event`
- 認証・認可: `src/CodeEngine/auth-oidc`, `src/CodeEngine/auth-oidc-proxy`, `src/CodeEngine/trusted-profiles`
- VPC 連携: `src/CodeEngine/private-path-to-vpc-vsi`, `src/CodeEngine/satellite-connector-to-vpc-vsi`
- 大規模並列: `src/CodeEngine/serverless-fleets`

## このガイドの前提

- `src/CodeEngine/README.md` で示される前提を踏襲
- 多くのサンプルは `run`/`build` を持つ（`run clean` 対応が多い）
- そのまま動かす場合は pre-built image（`icr.io/codeengine`）前提のサンプルが多い

## 参考文献

- [IBM/CodeEngine: Samples for using Code Engine](https://github.com/IBM/CodeEngine)
- [IBM/code-engine-python-sdk: Python SDK for IBM Cloud Code Engine](https://github.com/IBM/code-engine-python-sdk)
