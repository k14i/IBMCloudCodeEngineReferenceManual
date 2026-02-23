# Observability Guide

`src/CodeEngine/metrics-collector` を中心に、Code Engine リソースのメトリクス可視化を整理します。

## 1. 目的

`metrics-collector` は、稼働中の Code Engine app/job/build の

- CPU
- memory
- （任意）disk usage

を収集するサンプルです。

## 2. 導入モード

### モード A: 数十秒間隔（daemon job）

```bash
ibmcloud ce job create \
  --name metrics-collector \
  --src . \
  --mode daemon \
  --cpu 0.25 \
  --memory 0.5G \
  --wait

ibmcloud ce jobrun submit \
  --job metrics-collector \
  --env INTERVAL=30
```

### モード B: 分間隔（cron subscription）

```bash
ibmcloud ce job create \
  --name metrics-collector \
  --src . \
  --mode task \
  --cpu 0.25 \
  --memory 0.5G \
  --wait

ibmcloud ce subscription cron create \
  --name collect-metrics-every-minute \
  --destination-type job \
  --destination metrics-collector \
  --schedule '*/1 * * * *'
```

## 3. 主要設定

- `INTERVAL`: 収集間隔（秒）
- `COLLECT_DISKUSAGE=true`: disk usage 収集を有効化

README 記載の注意:

- disk usage は pod filesystem 全体のサイズを扱う
- ephemeral storage 使用量そのものの厳密計測用途ではない

## 4. IBM Cloud Logs での確認

README での主要フィルタ:

```text
metric:instance-resources
```

Logs view 設定例（README 準拠）:

- query: `app:"codeengine" AND message.metric:"instance-resources"`
- 主要列: `message.component_type`, `message.component_name`, `message.message`

## 5. 指標の見方（README 由来）

- `cpu.usage`
- `cpu.current`
- `cpu.configured`
- `memory.usage`
- `memory.current`
- `memory.configured`
- `disk_usage.current`

コンポーネント種別:

- `app`
- `job`
- `build`

## 6. 実務での使い方

1. collector を先に導入
2. 負荷をかけるサンプル（例: fleet、job、app）を実行
3. Logs / Dashboard で CPU・メモリ傾向を確認
4. CE リソース設定（cpu/memory/scale）を調整
