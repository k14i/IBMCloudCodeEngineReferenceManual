# Workload Guide

`src/CodeEngine` のサンプル説明を基に、Code Engine の主要実行モデルを整理します。

## 1. 実行モデル比較

| 種別 | 典型トリガー | スケーリングの見え方（サンプルベース） | 代表サンプル |
|---|---|---|---|
| Application | HTTP リクエスト / Event Subscription | トラフィックに応じて稼働、scale-to-zero の説明あり | `hello`, `helloworld`, `auth-oidc`, `grpc` |
| Job | 手動 submit / cron / event | run-to-completion、または daemon mode | `cronjob`, `daemonjob`, `trusted-profiles` |
| Function | HTTP 呼び出し / イベント処理 | 単機能・短処理向け | `helloworld-samples/*`, `function2job` |
| Fleet | task queue (`tasks-from-file`) | worker が動的に増減 | `serverless-fleets/*` |

## 2. どれを使うか

- 外部公開 endpoint が必要: **Application**
- 定期処理・バッチ処理: **Job**
- 軽量なイベント処理: **Function**
- 大量並列、GPU 利用、長大タスク集合: **Fleet**

## 3. サンプルで確認できる連携パターン

- App -> Job: `src/CodeEngine/app2job`
- Job -> App（project 内 private endpoint）: `src/CodeEngine/job2app`
- Function -> Job（CE API 呼び出し）: `src/CodeEngine/function2job`
- App + Function + Job + COS: `src/CodeEngine/gallery`
- App + Job + Eventing + COS: `src/CodeEngine/thumbnail`
- Observer Job -> Consumer JobRuns: `src/CodeEngine/kafka-observer`

## 4. 設計時の判断軸

1. 入力は HTTP か、キュー/イベントか
2. 処理は短時間か、長時間か
3. 並列度はどの程度必要か
4. 公開 endpoint が必要か（private でよいか）
5. 認証情報をどう渡すか（Secret/Trusted Profile）

## 5. 最小コマンド例

### Application

```bash
ibmcloud ce app create --name <app> --image <image>
```

### Job

```bash
ibmcloud ce job create --name <job> --image <image>
ibmcloud ce jobrun submit --job <job>
```

### Function

```bash
ibmcloud ce fn create --name <fn> --runtime nodejs-20 --inline-code fn.js
```

### Fleet

```bash
ibmcloud ce fleet create --name <fleet> --tasks-state-store <store> --image <image> ...
```

## 6. 次に読む

- [06_EVENTING_GUIDE.md](./06_EVENTING_GUIDE.md)
- [07_SECURITY_AND_IDENTITY.md](./07_SECURITY_AND_IDENTITY.md)
- [09_SERVERLESS_FLEETS_GUIDE.md](./09_SERVERLESS_FLEETS_GUIDE.md)
