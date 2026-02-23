# Operations And Cleanup

`src/CodeEngine` の `run` / `build` スクリプトの実装パターンをもとに、運用時の実行手順を整理します。

## 1. `run/build` の共通契約

`src/CodeEngine/README.md` の説明と各スクリプト実装からの共通点:

- `build` はイメージを作って push する例が多い
- `run` は「作成 -> 検証 -> 削除」まで含む例が多い
- 多くの `run` が `clean` 関数を持ち、`./run clean` をサポート
- 多くのサンプルが `REGISTRY` を切り替え可能

## 2. 実際に `clean` を持つサンプル（代表）

- `src/CodeEngine/helloworld/run`
- `src/CodeEngine/hello/run`
- `src/CodeEngine/cron/run`
- `src/CodeEngine/cronjob/run`
- `src/CodeEngine/cos-event/run`
- `src/CodeEngine/cos-event-job/run`
- `src/CodeEngine/function2job/run`
- `src/CodeEngine/grpc/run`
- `src/CodeEngine/websocket/run`
- `src/CodeEngine/private-path-to-vpc-vsi/run`
- `src/CodeEngine/satellite-connector-to-vpc-vsi/run`
- `src/CodeEngine/auth-oidc-proxy/run`

## 3. よく使う環境変数（スクリプト由来）

### 共通系

- `REGISTRY`: pull/push 先のレジストリ
- `NOCACHE`: Docker build のキャッシュ制御

### COS/Eventing 系

- `COS_ID`: 既存 COS instance を指定（`cos-event`, `cos-event-job`）

### 大型 E2E サンプル系

- `REGION`: 実行リージョン
- `NAME_PREFIX`: リソース命名接頭辞
- `CLEANUP_ON_SUCCESS`: 正常時自動削除
- `CLEANUP_ON_ERROR`: 異常時自動削除
- `VPC_SSH_KEY`: VSI への SSH 用キー名（VPC 系サンプル）

## 4. 実行の基本フロー

```bash
cd src/CodeEngine/<sample>
./run
./run clean
```

再実行時の推奨:

1. `./run clean` を先に実施
2. 必要な env を再設定
3. `./run` を実施

## 5. 失敗時の確認順

1. ログイン状態
   ```bash
   ibmcloud account show
   ```
2. 対象プロジェクト
   ```bash
   ibmcloud ce project current
   ```
3. リソース状態
   ```bash
   ibmcloud ce app list
   ibmcloud ce job list
   ibmcloud ce fn list
   ibmcloud ce subscription list
   ```
4. 実行ログ
   ```bash
   ibmcloud ce app logs --name <app>
   ibmcloud ce jobrun logs --name <jobrun>
   ibmcloud ce buildrun logs --name <buildrun>
   ```

## 6. 大型サンプル運用の注意

`private-path-to-vpc-vsi`, `satellite-connector-to-vpc-vsi`, `auth-oidc-proxy` は、resource group / project / VPC などをまとめて作成・削除する構成です。

- `CLEANUP_ON_SUCCESS=false` で構成を残して検証可能
- 失敗調査時は `CLEANUP_ON_ERROR=false` が有効
- 検証完了後は `./run clean` を実施

## 7. 一括実行ユーティリティ

`src/CodeEngine/bin/README.md` より:

- `build-all`: 全サンプル build
- `run-all`: 全サンプル run
- `run-all-parallel`: 並列 run
- `do-all`: build + run

大量実行前は、個別サンプルで `clean` 動作を確認してから使うのが安全です。
