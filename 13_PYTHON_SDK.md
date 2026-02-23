# Python SDK (`code-engine-python-sdk`) ガイド

このドキュメントは `/Volumes/Volume0/Documents/sites/github.com/k14i/IBMCloudCodeEngineReferenceManual/src/code-engine-python-sdk` 配下のみを参照して作成しています。

## 1. 概要

`src/code-engine-python-sdk/README.md` によると、この SDK は IBM Cloud Code Engine API を Python から操作するためのクライアントライブラリです。

- パッケージ名: `ibm_code_engine_sdk`
- README 記載バージョン: `4.22.0`
- Python 要件: `3.9+`
- 提供サービスクラス:
  - `CodeEngineV2`
  - `IbmCloudCodeEngineV1`

## 2. リポジトリ構成（主要ファイル）

- `src/code-engine-python-sdk/README.md`
- `src/code-engine-python-sdk/pyproject.toml`
- `src/code-engine-python-sdk/requirements.txt`
- `src/code-engine-python-sdk/requirements-dev.txt`
- `src/code-engine-python-sdk/Makefile`
- `src/code-engine-python-sdk/ibm_code_engine_sdk/code_engine_v2.py`
- `src/code-engine-python-sdk/ibm_code_engine_sdk/ibm_cloud_code_engine_v1.py`
- `src/code-engine-python-sdk/examples/test_code_engine_v2_examples.py`
- `src/code-engine-python-sdk/test/unit/test_code_engine_v2.py`
- `src/code-engine-python-sdk/test/integration/test_v2.py`

## 3. インストール

`README.md` 記載:

```bash
pip install --upgrade "ibm_code_engine_sdk>=4.22.0"
```

または:

```bash
easy_install --upgrade "ibm_code_engine_sdk>=4.22.0"
```

## 4. 依存関係

### 実行時依存 (`requirements.txt`)

- `requests>=2.32.4,<3.0.0`
- `urllib3>=2.6.3,<2.7.0`
- `python_dateutil>=2.5.3,<3.0.0`
- `ibm_cloud_sdk_core>=3.16.0,<4.0.0`

### 開発/テスト依存 (`requirements-dev.txt`)

- `coverage`
- `pylint`
- `pytest`
- `pytest-cov`
- `pytest-rerunfailures`
- `responses`
- `black`

## 5. 利用開始（認証・初期化）

### 5.1 `CodeEngineV2` の初期化

`examples/test_code_engine_v2_examples.py` のコメントで、以下の設定キーが示されています。

- `CODE_ENGINE_URL`
- `CODE_ENGINE_AUTH_TYPE=iam`
- `CODE_ENGINE_APIKEY`
- `CODE_ENGINE_AUTH_URL`（必要な環境のみ）

設定は環境変数か、設定ファイルを `IBM_CREDENTIALS_FILE` に指定して読み込みます。

```python
from ibm_code_engine_sdk.code_engine_v2 import CodeEngineV2

code_engine_service = CodeEngineV2.new_instance()
```

`code_engine_v2.py` より:

- `DEFAULT_SERVICE_NAME = 'code_engine'`
- `DEFAULT_SERVICE_URL = 'https://api.au-syd.codeengine.cloud.ibm.com/v2'`
- `new_instance(version=...)` で API version を指定可能

サンプルでは:

- `version = '2025-08-27'`

が使われています（`examples/test_code_engine_v2_examples.py`, `test/unit/test_code_engine_v2.py`）。

### 5.2 `IbmCloudCodeEngineV1` の初期化

`ibm_cloud_code_engine_v1.py` より:

- `DEFAULT_SERVICE_NAME = 'ibm_cloud_code_engine'`
- `DEFAULT_SERVICE_URL = 'https://ibm-cloud-code-engine.cloud.ibm.com/api/v1'`

```python
from ibm_code_engine_sdk.ibm_cloud_code_engine_v1 import IbmCloudCodeEngineV1

service = IbmCloudCodeEngineV1.new_instance()
```

## 6. `CodeEngineV2` で操作できる主なリソース

`code_engine_v2.py` の `operation_id` から、以下の API 群が確認できます。

### 6.1 Project

- `list_projects`
- `create_project`
- `get_project`
- `delete_project`
- `get_project_egress_ips`
- `get_project_status_details`

### 6.2 Allowed outbound destination

- `list_allowed_outbound_destination`
- `create_allowed_outbound_destination`
- `get_allowed_outbound_destination`
- `update_allowed_outbound_destination`
- `delete_allowed_outbound_destination`

### 6.3 App / App Revision / App Instance

- `list_apps`
- `create_app`
- `get_app`
- `update_app`
- `delete_app`
- `list_app_revisions`
- `get_app_revision`
- `delete_app_revision`
- `list_app_instances`

### 6.4 Job / Job Run

- `list_jobs`
- `create_job`
- `get_job`
- `update_job`
- `delete_job`
- `list_job_runs`
- `create_job_run`
- `get_job_run`
- `delete_job_run`

### 6.5 Function / Runtime

- `list_function_runtimes`
- `list_functions`
- `create_function`
- `get_function`
- `update_function`
- `delete_function`

### 6.6 Binding

- `list_bindings`
- `create_binding`
- `get_binding`
- `delete_binding`

### 6.7 Build / Build Run

- `list_builds`
- `create_build`
- `get_build`
- `update_build`
- `delete_build`
- `list_build_runs`
- `create_build_run`
- `get_build_run`
- `delete_build_run`

### 6.8 Domain Mapping

- `list_domain_mappings`
- `create_domain_mapping`
- `get_domain_mapping`
- `update_domain_mapping`
- `delete_domain_mapping`

### 6.9 Config Map / Secret / Persistent Data Store

- `list_config_maps`
- `create_config_map`
- `get_config_map`
- `replace_config_map`
- `delete_config_map`
- `list_secrets`
- `create_secret`
- `get_secret`
- `replace_secret`
- `delete_secret`
- `list_persistent_data_store`
- `create_persistent_data_store`
- `get_persistent_data_store`
- `delete_persistent_data_store`

## 7. Pager（ページング）

`code_engine_v2.py` には、リスト系 API それぞれに Pager クラスがあります。

例:

- `ProjectsPager`
- `AppsPager`
- `JobsPager`
- `FunctionsPager`
- `BuildsPager`
- `BuildRunsPager`
- `DomainMappingsPager`
- `ConfigMapsPager`
- `SecretsPager`
- `PersistentDataStorePager`

`examples/test_code_engine_v2_examples.py` での典型利用:

```python
all_results = []
pager = ProjectsPager(client=code_engine_service, limit=100)
while pager.has_next():
    all_results.extend(pager.get_next())
```

## 8. エラーハンドリングとリトライ

### 8.1 例外

サンプルは `ApiException` を捕捉して失敗処理しています。

```python
from ibm_cloud_sdk_core import ApiException
```

### 8.2 リトライ

`test/integration/test_v2.py` では:

```python
code_engine_service.enable_retries(max_retries=0, retry_interval=10)
```

`test/unit/test_code_engine_v2.py` でも `enable_retries()` / `disable_retries()` が検証されています。

## 9. `CodeEngineV1` の機能範囲

`ibm_cloud_code_engine_v1.py` から、V1 側は kubeconfig 取得 API が中心です。

- `list_kubeconfig`（Deprecated soon の記載あり）
- `get_kubeconfig`

`test/unit/test_ibm_cloud_code_engine_v1.py` で request/response のテストが実装されています。

## 10. 最小利用例（V2）

以下はリポジトリ内サンプルに沿った最小例です。

```python
import json
from ibm_code_engine_sdk.code_engine_v2 import CodeEngineV2, ProjectsPager
from ibm_cloud_sdk_core import ApiException

service = CodeEngineV2.new_instance(version='2025-08-27')

try:
    pager = ProjectsPager(client=service, limit=100)
    projects = pager.get_all()
    print(json.dumps(projects, indent=2))
except ApiException as e:
    print(f'API error: {e}')
```

## 11. 開発・テスト（ローカル）

`Makefile` に以下のターゲットがあります。

- `make setup`（依存導入 + editable install）
- `make test-unit`
- `make test-int`
- `make lint`
- `make lint-fix`

主なコマンド:

```bash
python3 -m pip install -r requirements.txt
python3 -m pip install -r requirements-dev.txt
python3 -m pip install -e .
python3 -m pytest --cov=ibm_code_engine_sdk test/unit
```

### integration test 補助

`test/integration/prepare-integration-tests.sh` は、TLS/SSH secret 用のダミー鍵・証明書を生成します（`openssl` 使用）。

## 12. バージョン情報の確認ポイント

`src/code-engine-python-sdk` 内では次の値が確認できます。

- `README.md`: `4.22.0`
- `pyproject.toml`: `4.22.0`
- `ibm_code_engine_sdk/version.py`: `4.22.0`
- `setup.py`: `4.21.1`

運用時は、実際に使用するビルド経路（`pyproject.toml` ベースか `setup.py` ベースか）を確認してバージョン解釈を揃えるのが安全です。

