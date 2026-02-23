# Networking Guide

`src/CodeEngine` のネットワーク連携サンプルを、通信方式と接続先ごとに整理します。

## 1. 通信方式別サンプル

| サンプル | 通信方式 | 構成の要点 |
|---|---|---|
| `src/CodeEngine/network-test-app` | HTTP + service binding | 他IBM Cloudサービスへの疎通確認 |
| `src/CodeEngine/grpc` | gRPC | public client app + project-local server app |
| `src/CodeEngine/websocket` | WebSocket | server app + client job の組み合わせ |

## 2. VPC バックエンド接続サンプル

### `src/CodeEngine/private-path-to-vpc-vsi`

- ユースケース: Code Engine から VPC 上DBへ非公開接続
- `run` が VPC / subnet / security group / CE app + job まで構築
- 検証後に自動削除（`CLEANUP_ON_SUCCESS`）
- 調査用途で `CLEANUP_ON_ERROR=false` が使える

主要 env:

- `REGION`（README 既定値例: `eu-es`）
- `NAME_PREFIX`
- `CLEANUP_ON_SUCCESS`
- `CLEANUP_ON_ERROR`
- `VPC_SSH_KEY`

### `src/CodeEngine/satellite-connector-to-vpc-vsi`

- ユースケース1: HTTP proxy（Function 経由）
- ユースケース2: DB backend（App + Job）
- Satellite Connector を使った接続例

主要 env:

- `REGION`（README 既定値例: `us-east`）
- `NAME_PREFIX`
- `CLEANUP_ON_SUCCESS`
- `CLEANUP_ON_ERROR`
- `VPC_SSH_KEY`

## 3. 接続トラブル時の切り分け

1. `network-test-app` で最小疎通を確認
2. project 内 private 通信の挙動を `job2app`, `grpc` で確認
3. VPC 側の大規模構成は `CLEANUP_ON_ERROR=false` で残して調査
4. 最終的に `./run clean` で削除

## 4. 関連サンプル

- `src/CodeEngine/cos-to-sql`（private endpoint を含むサービス構成例）
- `src/CodeEngine/auth-oidc-proxy`（origin 非公開 + proxy 公開）
