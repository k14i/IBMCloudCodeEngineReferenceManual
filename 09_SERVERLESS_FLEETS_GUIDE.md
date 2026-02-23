# Serverless Fleets Guide

`src/CodeEngine/serverless-fleets` と配下チュートリアルの内容を基に、Fleets の使い方を整理します。

## 1. Fleets の特徴（README 記載）

- 大規模並列タスク実行
- worker の動的スケール
- 従量課金
- GPU 対応
- VPC 連携
- タスク状態は task state store（COS）に保持

## 2. 主要リソース

- Fleet
- Task
- Worker
- Task state store
- Subnet pool
- Registry secret

## 3. One-time setup で必要なもの

`src/CodeEngine/serverless-fleets/README.md` の前提:

- `ibmcloud`
- `jq`
- `rclone`

初期化例:

```bash
NAME_PREFIX=ce-fleet-sandbox REGION=eu-de ./init-fleet-sandbox
```

この手順で README 上は以下の用途の COS/PDS を準備:

- `fleet-task-store`
- `fleet-input-store`
- `fleet-output-store`

## 4. 最小 Fleet 実行

`src/CodeEngine/serverless-fleets/run`:

```bash
./run
```

実行後の観察コマンド:

```bash
ibmcloud ce fleet get --id <fleet-id>
ibmcloud ce fleet task list --fleet-id <fleet-id>
ibmcloud ce fleet worker list --fleet-id <fleet-id>
```

## 5. 実行バリエーション

### GPU 実行

```bash
./run_gpu
```

README 記載の考え方:

- `--gpu <family>:<count>`
- 例: `l40s:1`

### 並列タスク

```bash
./run_parallel_tasks
```

- `--tasks` で総タスク数
- `--max-scale` で同時実行上限
- worker profile / CPU / memory の組み合わせで worker 数が決まる

### 単語カウント例

README には「novels の単語カウント」シナリオも含まれる

## 6. チュートリアル別の使い分け

### Docling

ディレクトリ: `src/CodeEngine/serverless-fleets/tutorials/docling`

- `commands.jsonl` で PDF ごとの docling コマンドを定義
- `./run` で CPU 実行
- `./run_gpu` で GPU 実行
- `/input` と `/output` に PDS を mount

### Batch Inferencing

ディレクトリ: `src/CodeEngine/serverless-fleets/tutorials/inferencing`

- `./build` でイメージ作成
- `./run`（L40s）/ `./run_h100`（H100）
- `HUGGINGFACEHUB_API_TOKEN` を env で渡す
- model cache をデータストアにマウントする構成例あり

### Monte Carlo Simulation

ディレクトリ: `src/CodeEngine/serverless-fleets/tutorials/simulation`

- `./build` で simulation イメージ作成
- `commands.jsonl` に ticker 単位タスク定義
- `./run` で並列実行し結果を COS に出力

## 7. トラブルシュートの視点

1. `fleet get` でタスク状態（pending/running/successful/failed）
2. `worker list` で profile と state を確認
3. task 定義ファイル（`commands.jsonl`）の形式確認
4. registry secret / data store mount の設定確認

## 8. 片付け

- sandbox 作成手順を使った場合:
  ```bash
  NAME_PREFIX=ce-fleet-sandbox REGION=eu-de ./init-fleet-sandbox clean
  ```
- tutorial 実行後は output バケットの成果物も確認
