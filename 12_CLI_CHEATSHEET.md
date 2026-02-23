# CLI Cheatsheet

`src/CodeEngine` の README とスクリプトで頻出するコマンドの逆引きです。

## 1. 共通セットアップ

```bash
ibmcloud plugin update --all --force
ibmcloud login
ibmcloud target -r <REGION> -g <RESOURCE_GROUP>
ibmcloud ce project create --name <PROJECT>
ibmcloud ce project select --name <PROJECT>
ibmcloud ce project current
```

## 2. Application

```bash
ibmcloud ce app create --name <APP> --image <IMAGE>
ibmcloud ce app update --name <APP> ...
ibmcloud ce app get --name <APP>
ibmcloud ce app logs --name <APP>
ibmcloud ce app list
ibmcloud ce app delete --name <APP> --force
```

## 3. Job / JobRun

```bash
ibmcloud ce job create --name <JOB> --image <IMAGE>
ibmcloud ce job create --name <JOB> --src . --wait
ibmcloud ce jobrun submit --job <JOB>
ibmcloud ce jobrun submit --name <JOBRUN> --image <IMAGE> --wait
ibmcloud ce jobrun get --name <JOBRUN>
ibmcloud ce jobrun logs --name <JOBRUN>
ibmcloud ce job list
ibmcloud ce job delete --name <JOB> --force
```

## 4. Function

```bash
ibmcloud ce fn create --name <FN> --runtime nodejs-20 --inline-code fn.js
ibmcloud ce fn create --name <FN> --runtime python-3.11 --build-source .
ibmcloud ce fn get --name <FN>
ibmcloud ce fn list
ibmcloud ce fn delete --name <FN> --force
```

## 5. Build / BuildRun

```bash
ibmcloud ce build create --name <BUILD> --source .
ibmcloud ce buildrun submit --build <BUILD> --wait
ibmcloud ce buildrun get --name <BUILDRUN>
ibmcloud ce buildrun logs --name <BUILDRUN>
ibmcloud ce build list
```

## 6. Eventing / Subscription

```bash
ibmcloud ce subscription list
ibmcloud ce subscription cron create --name <SUB> --destination-type job --destination <JOB> --schedule '*/1 * * * *'
ibmcloud ce subscription delete --name <SUB> --force
ibmcloud ce sub cos create --name <SUB> --bucket <BUCKET> --destination <APP_OR_JOB>
ibmcloud ce sub cos delete --name <SUB> --force
```

## 7. Secret / ConfigMap / PDS

```bash
ibmcloud ce secret create --name <SECRET> --from-env-file <FILE>
ibmcloud ce secret create --name <SECRET> --from-literal KEY=VALUE
ibmcloud ce secret list
ibmcloud ce secret delete --name <SECRET> --force

ibmcloud ce configmap create --name <CM> --from-literal KEY=VALUE
ibmcloud ce configmap list

ibmcloud ce persistentdatastore create --name <PDS> --cos-bucket-name <BUCKET> --cos-access-secret <SECRET>
```

## 8. Fleet

```bash
ibmcloud ce fleet create --name <FLEET> --tasks-state-store <STORE> --image <IMAGE> ...
ibmcloud ce fleet get --id <FLEET_ID>
ibmcloud ce fleet task list --fleet-id <FLEET_ID>
ibmcloud ce fleet worker list --fleet-id <FLEET_ID>
ibmcloud ce fleet worker delete --name <WORKER> --force
```

## 9. IAM / Trusted Profile（サンプルで利用）

```bash
ibmcloud iam service-id-create <NAME>
ibmcloud iam service-policy-create <SERVICE_ID> --roles Writer --service-name codeengine --service-instance <PROJECT_GUID>
ibmcloud iam service-api-key-create <KEY_NAME> <SERVICE_ID>

ibmcloud iam trusted-profile-create <PROFILE>
ibmcloud iam trusted-profile-link-create <PROFILE> --cr-type CE --link-crn <PROJECT_CRN> --link-component-type job --link-component-name <JOB>
ibmcloud iam trusted-profile-policy-create <PROFILE> --roles "Content Reader" --service-name cloud-object-storage --service-instance <COS_ID> --resource-type bucket --resource <BUCKET>
```

## 10. 実行・再実行の定型

```bash
cd src/CodeEngine/<sample>
./run clean
./run
```

大型サンプルでは環境変数で削除制御:

```bash
CLEANUP_ON_SUCCESS=false ./run
CLEANUP_ON_ERROR=false ./run
./run clean
```
