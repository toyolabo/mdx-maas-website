---
layout: page
title: 埋め込み API（Embeddings API）
description: mdx-MaaS の埋め込み API（OpenAI 互換の Embeddings API）の使い方です。テキストをベクトルに変換して、意味検索・RAG・分類などに使えます。認証、2027 年 1 月の再開以降に受け付けるリクエストパラメータ（許可リスト）、使用量の計上、Python と curl の使用例、エラーへの対応を説明します。
last_modified_at: 2026-12-27
---

mdx-MaaS の **埋め込み API**（OpenAI 互換の Embeddings API）の使い方です。API キーをお持ちでない方は、[ユーザーポータル](../index.md#application-process) から利用を申請してください。

## 概要

テキストを、決まった長さの数値の並び（ベクトル、埋め込み）に変換します。意味の近い文章ほどベクトルも近くなるので、意味検索・RAG（検索拡張生成）・分類・クラスタリング・似た文章の判定などに使えます。

**エンドポイント**: `POST /v1/embeddings`

**ベースURL**: [https://api.maas.mdx1.jp](https://api.maas.mdx1.jp)

**利用できるモデル**:

| モデル名 | ベクトルの次元数 | 1 つの入力の上限 |
|---|---|---|
| `google/embeddinggemma-2` | 768 | 8,192 トークン |

モデルの説明は [利用可能なモデル一覧](../models.md#google-embeddinggemma-2) をご覧ください。

> 埋め込みモデルは、即時応答 API（`/v1/chat/completions`）と Batch API では使えません。反対に、チャット用のモデルを埋め込み API で指定することもできません。どちらも `400 Bad Request` が返ります。

## 認証

すべてのリクエストには、APIキーによる認証が必要です。APIキーはHTTPヘッダーの`Authorization`フィールドにBearer Token形式で指定します。即時応答 API と同じ API キーを使えます。

```
Authorization: Bearer <your-api-key>
```

## 最初のリクエストの待ち時間 {#cold-start}

計算資源を有効に使うため、アクセスがないときはモデルと計算ノードを停止しています。しばらく利用がなかったモデルへの最初のリクエストは起動を待つことになり、応答までに **15〜20 分程度** かかることがあります。起動後は通常の応答速度で利用できます。

**クライアント側のタイムアウトは 30 分程度（1800 秒）に設定することを推奨します。** 既定のタイムアウトが短いクライアントでは、起動を待っている間に接続が切れることがあります。

| クライアント | 既定のタイムアウト | 設定方法 |
|---|---|---|
| OpenAI Python SDK | 10 分 | `OpenAI(timeout=1800)` |
| curl | なし | `--max-time 1800` |

本ドキュメントの使用例には、この設定を入れています。

## 再開後のリクエストの受け付け方（2027 年 1 月〜） {#input-rules}

2027 年 1 月に予定しているサービスの再開以降、埋め込み API は次のとおりになります（[即時応答 API](chat-completions.md#input-rules) と同じ仕組みです）。

- 本文のトップレベルのキーは、下の [リクエストパラメータ](#parameters) に挙げた **許可リストにあるものだけ** を受け付けます。それ以外のキーがあると **422** を返し、エラーメッセージにそのキー名を示します。OpenAI Python SDK の `extra_body` に入れた値も、本文に展開して同じ許可リストで検査します。`extra_headers`・`extra_query`・`timeout` を本文に入れると **400** です。
- 埋め込み API の使用量（入力のトークン数）は、**即時応答 API と同じ API キーごとのトークン上限（短期・長期ウィンドウ）に計上**されます。これまでは上限の対象外でしたが、再開以降は上限に達すると 429 を返します（[制限事項](#limits)、[使用量の計上](chat-completions.md#accounting)）。
- リクエスト本文全体の大きさは **32 MiB まで** です（超えると 413）。
- `input` などの文字列に NUL 文字（`\u0000`）や不正なサロゲート文字を含めることはできません。含んでいると、JSON 内の位置を示した **400** を返します。JSON の入れ子が 100 段を超える本文も 400 です。

## リクエストパラメータ {#parameters}

### 必須パラメータ

| パラメータ | 型 | 説明 |
|---|---|---|
| `model` | string | モデル名（例: `google/embeddinggemma-2`） |
| `input` | string または array | ベクトルに変換するテキスト。複数のテキストをまとめて変換するときは、文字列の配列にします。トークン ID の配列（`int[]`、`int[][]`）も指定できます |

### オプションパラメータ {#options}

| パラメータ | 型 | 説明 |
|---|---|---|
| `encoding_format` | string | `"float"`（既定。数値の配列で返す）または `"base64"`（float32 のバイト列を base64 にした文字列で返す） |
| `user` | string | エンドユーザーの識別子（任意） |
| `dimensions` | integer | 出力の次元数（整数だけ。`true`／`false` を指定すると 422）。許可リストには含まれますが、このモデルでは指定すると `400 Bad Request` が返ります（下の注を参照） |
| `truncate_prompt_tokens`、`add_special_tokens`、`embed_dtype` | — | vLLM 拡張。許可リストに含まれ、そのままモデルに渡されます（通常は指定不要です）。OpenAI Python SDK では `extra_body` で指定します |
| `cache_salt` | string | 受け付けますが、埋め込み API では使われません（指定しても無視されます） |

上の 2 つの表に **ないキー** を本文に入れると 422 になります（2027 年 1 月の再開以降）。

> `dimensions`（出力の次元数を減らす指定）には対応していません。指定すると `400 Bad Request` が返ります。次元数を減らしたいときは、受け取ったベクトルの先頭から必要な数（512・256・128 など）を取り出し、長さが 1 になるように正規化し直してください。このモデルは、先頭を切り詰めて使えるように学習されています。

## 入力の先頭に付ける文言 {#prompts}

このモデルは、入力の先頭に用途を表す文言を付けると精度が上がるように学習されています。API はこの文言を自動では付けないので、送る前にテキストに付けてください（出典: [モデルカード](https://huggingface.co/google/embeddinggemma-2)）。`{...}` の部分を実際のテキストに置き換えます。

検索のように、質問（クエリ）と文書で文言が違う用途:

- 検索
  - クエリ: `task: search result | query: {クエリ}`
  - 文書: `title: {タイトル} | text: {本文}`（タイトルが無いときは `title: none | text: {本文}`）
- 質問応答
  - 質問: `task: question answering | query: {質問}`
  - 文書: `title: {タイトル} | text: {本文}`
- 事実確認
  - 主張: `task: fact checking | query: {主張}`
  - 根拠の文書: `title: {タイトル} | text: {本文}`
- コード検索
  - クエリ: `task: code retrieval | query: {クエリ}`
  - コード: `title: {タイトルまたはファイル名} | text: {コード}`

すべての入力に同じ文言を付ける用途:

- 分類: `task: classification | query: {テキスト}`
- クラスタリング: `task: clustering | query: {テキスト}`
- 文の類似度: `task: sentence similarity | query: {テキスト}`

## レスポンス形式

```json
{
  "object": "list",
  "data": [
    {"object": "embedding", "index": 0, "embedding": [0.0681, -0.0292, 0.0319, ...]},
    {"object": "embedding", "index": 1, "embedding": [...]}
  ],
  "model": "google/embeddinggemma-2",
  "usage": {"prompt_tokens": 13, "total_tokens": 13}
}
```

- `embedding` は 768 個の数値の配列です（上の例では途中から省略しています）。
- `data` は、`input` に渡した順に並びます（`index` が入力の位置）。
- 返るベクトルは、長さが 1 になるように正規化されています。そのため、2 つのベクトルの内積がそのままコサイン類似度になります。

## 使用例

### 必要なライブラリのインストール

```bash
pip install openai numpy
```

### 1. テキストをベクトルに変換する（Python）

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",
    api_key="your-api-key-here",
    timeout=1800,  # 最初のリクエストは起動を待つことがあるため 30 分
)

response = client.embeddings.create(
    model="google/embeddinggemma-2",
    input=["東京の天気は？", "大阪の名物は？"],
)

print(len(response.data))               # 2（入力の数）
print(len(response.data[0].embedding))  # 768（ベクトルの次元数）
print(response.usage.prompt_tokens)     # 入力のトークン数
```

### 2. テキストをベクトルに変換する（curl）

```bash
curl https://api.maas.mdx1.jp/v1/embeddings \
  --max-time 1800 \
  -H "Authorization: Bearer your-api-key-here" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "google/embeddinggemma-2",
    "input": ["東京の天気は？", "大阪の名物は？"]
  }'
```

### 3. 意味検索（Python）

クエリと文書をそれぞれベクトルに変換し、内積（= コサイン類似度）が大きい順に並べます。先頭に付ける文言は [入力の先頭に付ける文言](#prompts) を参照してください。

```python
import numpy as np
from openai import OpenAI

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",
    api_key="your-api-key-here",
    timeout=1800,
)
MODEL = "google/embeddinggemma-2"

documents = [
    "浅草寺は、東京都台東区にある都内最古の寺院です。",
    "大阪城は、豊臣秀吉が築いた城として知られています。",
    "富士山は、静岡県と山梨県にまたがる日本一高い山です。",
]
query = "東京で古いお寺を見たい"

doc_vectors = np.array([
    d.embedding
    for d in client.embeddings.create(
        model=MODEL,
        input=[f"title: none | text: {t}" for t in documents],
    ).data
])
query_vector = np.array(
    client.embeddings.create(
        model=MODEL,
        input=f"task: search result | query: {query}",
    ).data[0].embedding
)

scores = doc_vectors @ query_vector  # ベクトルは正規化済みなので、内積 = コサイン類似度
for i in np.argsort(-scores):
    print(f"{scores[i]:.3f}  {documents[i]}")
```

大量の文書を変換するときは、1 回のリクエストにまとめる数を数十〜数百件程度にして、何回かに分けて送ってください。

## エラーハンドリング

APIは以下のHTTPステータスコードを返す可能性があります:

### 400 Bad Request

- **原因**: 次のいずれか
    - 指定したモデルが存在しない、または埋め込みに対応していない（チャット用のモデルを指定した）
    - `dimensions` を指定した
    - 入力が長すぎる（1 つの入力が 8,192 トークンを超える）、または `input` が空の配列
    - 文字列に NUL 文字や不正なサロゲート文字が含まれている（2027 年 1 月〜。`detail` に JSON 内の位置が入ります）
- **レスポンス例（チャット用のモデルを指定した場合）**:

    ```json
    {
      "detail": "Model openai/gpt-oss-20b does not support embeddings. Use a model with embedding=true in the model registry."
    }
    ```

### 401 Unauthorized

- **原因**: APIキーが無効、または認証ヘッダーが正しくない
- **対処法**:
    - APIキーが正しく設定されているか確認
    - `Authorization: Bearer <api-key>`形式であることを確認

### 422 Unprocessable Entity

- **原因**: 次のいずれか
    - `model` や `input` が無い、または `input` の型が正しくない（`null`、オブジェクト、数値と文字列が混ざった配列など）
    - 許可リストにないパラメータを本文（`extra_body` の中を含む）に入れた（2027 年 1 月の再開以降。エラーメッセージにキー名が入ります）
    - `dimensions` に真偽値（`true`／`false`）を指定した（整数だけを受け付けます）
- **レスポンスの形**: 許可リストの検査で返す 422 の `detail` は文字列です。形式違反（`input` が無い、型が違うなど）の 422 では、`detail` は各エラーの `loc`（JSON 内の位置）・`msg`・`type` だけを並べた配列で、送った値そのものは返しません
- **レスポンス例（形式違反）**:

    ```json
    {
      "detail": [
        {"loc": ["body", "input"], "msg": "Field required", "type": "missing"}
      ]
    }
    ```

- **レスポンス例（許可リストにないパラメータ）**:

    ```json
    {
      "detail": "Unknown parameter(s) in request: foo. Only documented parameters are accepted."
    }
    ```

- **対処法**: `input` を文字列、文字列の配列、トークン ID の配列のいずれかにする。パラメータは [リクエストパラメータ](#parameters) にあるものだけを使う

### 429 Too Many Requests

- **原因**: 1 つの API キーから同時に送っているリクエストの数が上限を超えた（API キー × モデルでは `Retry-After: 10`、サービス全体では `Retry-After: 1`）、または API キーごとのトークン上限（短期・長期ウィンドウ。即時応答 API と共通。`Retry-After: 60`）を超えた。秒あたりのリクエスト数の上限を超えたときはゲートウェイが `{"error": {...}}` 形式の 429 を返す（[リクエスト数の上限](chat-completions.md#gateway-limits)）
- **レスポンス例（トークン上限）**:

    ```json
    {
      "detail": "Chat short-window (3h) token limit exceeded. Current: 2050000, Limit: 2000000"
    }
    ```

- **レスポンス例（同時リクエスト数）**:

    ```json
    {
      "detail": "Too many concurrent requests to google/embeddinggemma-2 from this API key (limit: 20). Please wait for your running requests to finish, then try again."
    }
    ```

- **対処法**: 同時リクエスト数の超過なら、送っているリクエストが終わるのを待ってから再試行する（レスポンスの `Retry-After` ヘッダーに待つ秒数が入っています）。並列に送る数を減らす。トークン上限の超過なら、`GET /v1/usage` で残量を確認し、時間を空けて再試行する（[使用量確認 API](usage.md)）

### 500 Internal Server Error

- **原因**: サーバー内部エラー
- **レスポンス例**:

    ```json
    {
      "detail": "Internal server error (request_id: 123e4567-e89b-12d3-a456-426614174000)"
    }
    ```

- **補足**: API の処理に入る前（認証や本文の大きさの検査の段階）で起きた想定外のエラーでは、`{"detail": "Internal server error"}` だけが返り、`request_id` は付きません
- **対処法**:
    - しばらく待ってから再試行
    - 問題が続く場合は、`request_id`（付いていれば）を添えて管理者に連絡

### 503 Service Unavailable

- **原因**: 使用量の記録・上限の判定に使うデータベースに障害がある（リクエストは受け付けません。`Retry-After: 5`）、または API キーの照合に使うデータベースに一時的に届かない（`Retry-After: 5`。データベースの再起動中など。すべての API で同じ）
- **レスポンス例（API キーの照合に使うデータベースに届かない）**:

    ```json
    {"detail": "Authentication backend temporarily unavailable. Please retry."}
    ```

- **対処法**: `Retry-After` の秒数（無ければ数秒）待ってから再試行

## 制限事項 {#limits}

- **タイムアウト**: サーバー側のリクエストのタイムアウトは1800秒（30分）
- **入力の長さ**: 1 つの入力は 8,192 トークンまで
- **トークン制限（ウィンドウ上限）**: 2027 年 1 月の再開以降、埋め込み API の入力トークン数は、即時応答 API と同じ API キーごとの短期ウィンドウ（直近 3 時間）・長期ウィンドウ（直近 7 日）の上限に計上されます（個別の設定がない API キーには既定値が適用されます）。処理中のリクエストの見積もり分も含めて判定し、超過時は 429 が返ります。現在の使用量・残量は `GET /v1/usage` の `chat` の値で確認できます（[使用量確認 API](usage.md)）
- **受け付けるパラメータ**: 許可リストにあるものだけ（それ以外は 422。[再開後のリクエストの受け付け方](#input-rules)）。本文全体は 32 MiB まで（超えると 413）
- **リクエスト数（ゲートウェイ）**: API キーごとに 60 リクエスト/秒など、すべての API に共通の上限があります（[リクエスト数の上限](chat-completions.md#gateway-limits)）
- **入力の種類**: テキストだけに対応しています（モデル自体は画像・音声にも対応していますが、このサービスでは未対応です）
- **次元数**: 768 次元で返します（`dimensions` には未対応。減らし方は [オプションパラメータ](#options) を参照）

## 関連ドキュメント

- [利用可能なモデル一覧](../models.md) - 埋め込み API で使えるモデルと、その説明
- [即時応答 API（Chat Completions API）](chat-completions.md) - チャット用のモデルで文章を生成する API
- [Batch API（バッチ推論）](batch.md) - 複数のリクエストをまとめて非同期に処理する API
