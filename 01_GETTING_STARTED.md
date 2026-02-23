# Getting Started

`src/CodeEngine` のサンプルを実行するための共通準備を、`src/CodeEngine/README.md` と各サンプル README の記載に沿って整理します。

## 1. 必須前提

`src/CodeEngine/README.md` に記載の共通前提:

- IBM Cloud アカウント（有償アカウント前提の記述あり）
- IBM Cloud CLI: `ibmcloud`
- Code Engine plugin: `code-engine` (`ce`)
- サンプルに応じて追加:
  - Cloud Object Storage plugin: `cos`
  - Event Streams plugin: `es`（Kafka 系）
  - `docker`（`build` 実行時）

サンプル固有でよく出る追加ツール:

- `jq`（`gallery`, `private-path-to-vpc-vsi`, `auth-oidc-proxy`, `function2job` など）
- `openssl`（`auth-oidc`, `auth-oidc-proxy`, `private-path-to-vpc-vsi` など）
- `rclone`（`serverless-fleets`）
- `terraform`（`fotobox` の自動セットアップ）

## 2. 初期セットアップ（共通）

```bash
ibmcloud plugin update --all --force
ibmcloud login
ibmcloud target -r <REGION> -g <RESOURCE_GROUP>
ibmcloud ce project create --name <PROJECT_NAME>
# 既存プロジェクトを使う場合
ibmcloud ce project select --name <PROJECT_NAME>
```

## 3. 最初の 1 本（推奨）

`src/CodeEngine/README.md` でも Apps/Batch Jobs の導入として `helloworld` が紹介されています。

```bash
cd src/CodeEngine/helloworld
./run
```

想定確認ポイント（`run` の内容準拠）:

- `helloworld` App の作成
- App URL への `curl` 応答確認
- 同じイメージで JobRun 実行確認

後片付け:

```bash
./run clean
```

## 4. `run` / `build` の基本ルール

`src/CodeEngine/README.md` の「Layout of the repository」より:

- `build`: コンテナイメージのビルド方法を示す
- `run`: サンプル実行と検証（多くはクリーンアップ付き）
- デフォルトイメージ参照は `icr.io/codeengine` を使うサンプルが多い
- `run clean` で再実行前の掃除を行う設計が多い

## 5. 実行前チェックリスト

1. `ibmcloud login` できている
2. `ibmcloud ce project current` で対象プロジェクトを確認
3. サンプル README の前提ツール（`jq` など）を満たす
4. `REGISTRY` や `COS_ID` など、サンプル固有 env が必要なら先に設定

## 6. 次に読む

- [02_LEARNING_PATH.md](./02_LEARNING_PATH.md)
- [03_SAMPLES_CATALOG.md](./03_SAMPLES_CATALOG.md)
- [05_OPERATIONS_AND_CLEANUP.md](./05_OPERATIONS_AND_CLEANUP.md)
