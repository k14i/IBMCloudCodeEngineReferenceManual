# Security And Identity

`src/CodeEngine` のセキュリティ関連サンプルを、機密情報管理・認証・ID連携の観点で整理します。

## 1. Secret / ConfigMap の注入パターン

| サンプル | 注入方法 | 特徴 |
|---|---|---|
| `src/CodeEngine/secrets-env` | env | secret key が環境変数名になる |
| `src/CodeEngine/secrets-vol` | volume | secret key がファイル名になる |
| `src/CodeEngine/configmaps-env` | env | 非機密設定の env 注入 |
| `src/CodeEngine/configmaps-vol` | volume | 非機密設定のファイル注入 |

使い分けの実務目安（サンプルの文脈準拠）:

- 機密情報: Secret
- 非機密の設定: ConfigMap
- ファイルで扱いたい: volume

## 2. 認証プロキシ / OIDC

### `src/CodeEngine/auth`

- nginx プロキシで Basic 認証
- origin app を直接公開せず、認証を前段に置く構成

### `src/CodeEngine/auth-oidc`

- OIDC で App を保護
- `oidc.properties` を作成し `ibmcloud ce secret create --from-env-file` で注入
- `OIDC_REDIRECT_URL` などを env で設定

### `src/CodeEngine/auth-oidc-proxy`

- origin / auth / proxy の3コンポーネント構成
- `run` で project・app 群を作成
- `CLEANUP_ON_SUCCESS` / `CLEANUP_ON_ERROR` で後片付け制御
- `oidc.properties` があれば認証構成を有効化

## 3. Trusted Profiles

### `src/CodeEngine/trusted-profiles`

- API key をコードに埋めず COS へアクセス
- Go/Java/Node/Python の実装例
- Job 作成時に `--trusted-profiles-enabled=true` を有効化

### `src/CodeEngine/cos-to-sql`

- Trusted Profile を使って COS / Secrets Manager / PostgreSQL 連携
- COS write イベントで App を起動し CSV をDBへ投入する流れ

## 4. CE API 操作の認証例

### `src/CodeEngine/function2job`

- Function 内で CE API を呼ぶため `CE_API_KEY` を使用
- `run` が Service ID / policy / API key 作成と Secret 格納まで自動化

### `src/CodeEngine/cecli`

- App 内から IBM Cloud CLI で `ibmcloud ce app list` 実行
- API key を Secret として注入

## 5. セキュア運用の確認ポイント

1. Secret と ConfigMap の混在を避ける（用途で分離）
2. 公開不要な origin app は cluster-local を検討
3. OIDC の client secret / cookie key は Secret に格納
4. 長期的には Trusted Profile ベースへ寄せる
