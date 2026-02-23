# CI/CD Guide

`src/CodeEngine/github-action-workflows` の workflow ファイルを基に、GitHub Actions での Code Engine デプロイ構成を整理します。

## 1. 参照ディレクトリ

- `src/CodeEngine/github-action-workflows/my-ce-app`
- `src/CodeEngine/github-action-workflows/my-docker-app`
- `src/CodeEngine/github-action-workflows/my-img-app`
- `src/CodeEngine/github-action-workflows/my-ce-py-func`

## 2. 共通パターン

各 workflow は `ibm/code-engine-github-action@v1` を使用し、`with` に以下を渡します。

- `api-key`（通常 `secrets.IBM_IAM_API_KEY`）
- `region`
- `project`
- `component`（`build` / `app` / `fn`）

## 3. シナリオ別 workflow

### A. Build + Push

ファイル: `src/CodeEngine/github-action-workflows/my-ce-app/build-push.yml`

- `component: 'build'`
- `image`, `registry-secret`, `build-source` を指定
- `image-with-digest` 出力の利用例あり

### B. App を source から deploy

ファイル: `src/CodeEngine/github-action-workflows/my-ce-app/deploy-ce-app.yml`

- `component: 'app'`
- `build-source` 指定で build + deploy

### C. Dockerfile build-strategy

ファイル: `src/CodeEngine/github-action-workflows/my-docker-app/build-dockerfile-app.yml`

- `component: 'app'`
- `build-strategy: 'dockerfile'`
- `port`, `cpu`, `memory` を指定

### D. 既存 image で app deploy

ファイル: `src/CodeEngine/github-action-workflows/my-img-app/my-img-app.yml`

- `component: 'app'`
- `image: icr.io/codeengine/helloworld:latest` のように既存イメージ参照

### E. Python Function deploy

ファイル: `src/CodeEngine/github-action-workflows/my-ce-py-func/deploy-ce-py-func.yml`

- `component: 'fn'`
- `runtime: python-3.11`
- `build-source` 指定

## 4. 最低限必要な設定

1. GitHub repository secret に IAM API key を登録
2. workflow 内の `region`, `project`, `resource-group` を実環境値に更新
3. 必要なら `registry-secret` / `image` を環境に合わせて更新

## 5. 運用時の確認

- GitHub Actions の job ログ
- Code Engine 側で対象コンポーネントの状態確認
  - `ibmcloud ce app list`
  - `ibmcloud ce fn list`
  - `ibmcloud ce build list`
