---
layout: page
title: Batch API（バッチ推論）
description: mdx-MaaS の Batch API（バッチ推論）の使い方です。入力ファイル（JSONL）の形式と 2027 年 1 月の再開以降の検査、Web 検索（web_search ツール）の使い方、ファイルの上限と削除（DELETE /v1/files）、Python と curl の使用例、ステータス、トークン上限を説明します。
last_modified_at: 2026-12-27
---

mdx-MaaS の **Batch API**（バッチ推論）の使い方です。API キーをお持ちでない方は、[ユーザーポータル](../index.md#application-process) から利用を申請してください。

## はじめに

### バッチ推論とは

バッチ推論は、大量のリクエストを非同期で処理する機能である。通常の Chat Completions API は 1 リクエストごとに同期的に応答を返すが、バッチ推論では複数リクエストをまとめて投入し、バックグラウンドで順次処理される。処理完了後に結果ファイルを取得する形で利用する。

### OpenAI Batch API との互換性

本 API は [OpenAI Batch API](https://platform.openai.com/docs/api-reference/batch) と互換のインターフェースを提供する。OpenAI 公式の Python SDK（`openai` パッケージ）をそのまま利用できる。

### 利用シーン

- 大量のテキストの分類・タグ付け
- 複数ドキュメントの要約
- 一括翻訳
- バルクでの感情分析・キーワード抽出
- 非同期で長時間かかる推論の一括実行

---

## 前提条件

- **API キー**: 管理者から発行された API キーを取得していること
- **利用可能モデル**: バッチ推論で利用できるモデルは [利用可能なモデル一覧](../models.md) の「Batch API」の列を確認すること（Chat Completions で利用できるモデルとは異なる場合がある）。
- **ベース URL**: プロキシのベース URL（`https://api.maas.mdx1.jp/v1`）を確認すること

---

## 認証

すべてのリクエストには API キーによる認証が必要である。HTTP ヘッダーに Bearer トークン形式で指定する。

```
Authorization: Bearer <your-api-key>
```

### OpenAI Python SDK での設定

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",  # プロキシのベース URL
    api_key="your-api-key",
)
```

---

## 利用フロー

バッチ推論は以下の 4 ステップで行う。

| ステップ | 内容 |
|----------|------|
| 1. ファイルアップロード | 入力 JSONL をアップロードし、`file_id` を取得する |
| 2. バッチ作成 | `file_id` を指定してバッチジョブを作成し、`batch_id` を取得する |
| 3. 状態確認 | `batch_id` でステータスをポーリングし、`completed` になるまで待つ |
| 4. 結果取得 | `output_file_id` と `error_file_id` から結果をダウンロードする |
| 5. 後始末（任意） | 不要になった入力・結果のファイルを `DELETE /v1/files/{file_id}` で削除する（[ファイルの削除](#delete-file)） |

**注意**: アクセスがないときはモデルと計算ノードを停止しているため、しばらく利用がなかったモデルでは、処理の開始までに **15〜20 分程度** かかることがある。その間、ステータスは `in_progress` のまま進まないように見える。ファイルのアップロードやステータスの確認はモデルの起動を待たないので、クライアント側のタイムアウトを変更する必要はない。

---

## 入力ファイル形式（JSONL）

入力ファイルは JSONL（1 行 1 JSON）形式である。1 行が 1 リクエストに対応する。

### 必須フィールド

| フィールド | 説明 | 値 |
|------------|------|-----|
| `custom_id` | 一意の ID。結果の行と対応づけるために必須。各行で重複不可 | 任意の文字列 |
| `method` | HTTP メソッド | `"POST"` 固定 |
| `url` | エンドポイント | `"/v1/chat/completions"` 固定 |
| `body` | Chat Completions のリクエストボディ | `model` と `messages` が必須 |

### body の必須項目

- **model**: バッチ用に設定されたモデル名（例: `openai/gpt-oss-20b`）
- **messages**: チャットメッセージの配列（`role` と `content` を持つオブジェクトの配列）

### body の検査（2027 年 1 月〜） {#body-validation}

2027 年 1 月に予定しているサービスの再開以降、各行の `body` は **即時応答 API と同じ規則**で検査する（[即時応答 API の「再開後のリクエストの受け付け方」](chat-completions.md#input-rules)）。

- 検査は **アップロード（`POST /v1/files`）のときに全行に対して行う**。不正な行があると、**最初の不正な行の行番号と理由**を `detail` に入れた **400** を返し、ファイルは保存されない（保存量の上限にも数えない）。バッチ作成（`POST /v1/batches`）のときにも同じ検査をもう一度行う（アップロード後にモデルの設定や上限が変わることがあるため）。不合格ならバッチは作成されない。
- 検査の内容: `body` のキーは許可リストにあるものだけ（`top_k`・`min_p`・`repetition_penalty`・`chat_template_kwargs`・`response_format`・`tools` などは可。それ以外は不可）、禁止パラメータ（`prompt_logprobs`・`best_of`・`ignore_eos`・`guided_*`・`structural_tag`・`mm_processor_kwargs`）は不可、数値の上限（`n` ≤ 1、`min_tokens` ≤ 16、`logprobs`・`top_logprobs` ≤ 20、`stop` ≤ 4 件、`logit_bias` ≤ 300 件、`tools` ≤ 64 件・全体 256 KiB、`chat_template_kwargs` は 16 キーまでのスカラーだけ。詳細は即時応答 API の説明を参照）、`max_tokens` は上限（65,536 またはモデルの上限）に切り詰め、画像・動画・音声は base64 の data URL だけ（1 行あたり、OCR 向けモデルは 1 個・その他の画像入力モデルは 4 個まで、1 個 10 MiB まで。URL は不可）。
- そのほか、各行は JSON オブジェクトで、`custom_id` は空でない文字列で **ファイル内で一意**（別の行と重複していると **400** `line N: duplicate custom_id ...`）、`method` は `POST`、`url` は `/v1/chat/completions`、`body.model` は文字列、`body.messages` は配列で、その要素はオブジェクトであること。JSON の入れ子は 100 段まで（超えると 400）。
- ファイルは **UTF-8** で保存すること。UTF-8 として読めないバイトがあると **400**（`line N: invalid UTF-8 ...`）。先頭の BOM は付いていても受け付け、取り除いて保存する。空のファイル（空行・空白だけのファイルを含む）は **400**。
- 各行の終わりは **LF**（`\n`）または **CRLF**（`\r\n`）であること。CR（`\r`）だけで区切られたファイルは **400**（`line 1: lines must end with \n (LF or CRLF)`）。
- 行の中のどの文字列にも NUL 文字（`\u0000`）や不正なサロゲート文字（UTF-8 にできない片割れの文字）を含んではならない。含んでいると、行番号と JSON 内の位置を示した **400** になる（例: `line 2: body.messages[0].content: contains a NUL or an invalid surrogate character (NUL)`）。
- 行を実行するときにも同じ検査を行う。実行時に不合格になった行は、その行だけが error ファイルに `Request rejected: ...` として出力される。

レスポンス例（`POST /v1/files` または `POST /v1/batches` の 400）:

```json
{
  "detail": "line 3: Unknown parameter(s) in request: guided_regex. Only documented parameters are accepted."
}
```

### 入力例

```jsonl
{"custom_id": "req-001", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "openai/gpt-oss-20b", "messages": [{"role": "user", "content": "プランク定数について教えてください。"}]}}
{"custom_id": "req-002", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "openai/gpt-oss-20b", "messages": [{"role": "user", "content": "オイラーの公式について教えてください。"}]}}
{"custom_id": "req-003", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "openai/gpt-oss-20b", "messages": [{"role": "system", "content": "あなたは専門家です。"}, {"role": "user", "content": "量子力学の基礎を簡潔に説明してください。"}]}}
```

### Web 検索を使う {#web-search}

`body.tools` に `web_search` を入れると、Web 検索を行い、結果を踏まえた回答が返る。指定は次のどちらでもよい（即時応答 API の [Web 検索](chat-completions.md#web-search) と同じ仕組み）。

```jsonl
{"custom_id": "ws-001", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "llm-jp/llm-jp-4.1-8b-thinking", "messages": [{"role": "user", "content": "今週発表された国内の経済ニュースを 3 つ挙げてください。"}], "tools": [{"type": "web_search_20250305", "name": "web_search", "max_uses": 3}]}}
{"custom_id": "ws-002", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "llm-jp/llm-jp-4.1-8b-thinking", "messages": [{"role": "user", "content": "今週発表された国内の経済ニュースを 3 つ挙げてください。"}], "tools": [{"type": "function", "function": {"name": "web_search"}}]}}
```

- 対応モデル（2026 年 12 月時点）: `openai/gpt-oss-20b`、`google/gemma-4-31B-it-qat-w4a16-ct`、`llm-jp/llm-jp-4.1-8b-thinking`、`llm-jp/llm-jp-4.1-32b-a3b-thinking`、`llm-jp/llm-jp-4.1-33b-thinking`、`llm-jp/llm-jp-4.1-33b-thinking-64k`。対応していないモデルの行はエラーにならず、`web_search` を外した通常の回答になる。
- **検索はバッチ全体で同時 2 件まで**。`web_search` 付きの行は検索の順番待ちの間もそのモデルの処理枠を使うので、検索付きの行が多いバッチは完了までに時間がかかり、同じモデルの他の行も待つ。1 行あたりの上限は 4 時間で、超えた行は `failed` になる。**検索が必要な行は、検索しない行とは別のバッチに分けることを推奨する。**
- `max_tokens` は付けないか十分大きくする。思考（reasoning）も `max_tokens` に数えるため、小さいと検索の前に打ち切られ（`finish_reason: "length"`）、検索せずに終わる。
- 結果の `usage` は検索の往復を含む全ターンの合算。処理中トークン上限は投入時の本文でしか数えないため、実消費は見積りより大きくなりうる。
- モデルが出した検索語と、モデルに渡した検索結果（URL・タイトル・抜粋）は、プロンプトや回答と同じく運営側の記録に残る（チャット履歴のオプトアウトと同じ扱い）。

---

## ファイルの上限と保存期間 {#file-limits}

`POST /v1/files` でアップロードするファイルと、サーバーに保存されるファイル（入力・結果）には次の上限がある。

| 項目 | 上限 | 超えたとき |
|---|---|---|
| 入力ファイル 1 つの大きさ | 50 MiB | 413（`File too large. ...`） |
| 入力ファイル 1 つの行数（空行は数えない。1 行 = 1 リクエスト） | 50,000 行 | 400（`Too many requests in the file: ...`） |
| 1 つの API キーが保存しているファイルの合計（入力ファイルと、バッチの結果の output・error ファイルを合わせた大きさ） | 1 GiB | 413（`Total stored file bytes for this API key would exceed the limit ...`。2027 年 1 月〜） |

- これより大きい入力は、ファイルを分けて複数のバッチにする。
- アップロード時には各行の `body` の検査も行い、不合格なら 400 でファイルは保存されない（上記「[body の検査](#body-validation)」）。
- アップロード時とバッチ作成時のトークン数の計算は裏で順番に行うため、大きなファイルでは 1 分程度かかることがある。計算が混み合っているときは **503**（`Token counting busy, retry`）を返すので、少し待ってから同じリクエストを再送する。
- 合計の上限に当たったときは、不要になったファイルを [ファイルの削除](#delete-file)（`DELETE /v1/files/{file_id}`）で消してから再度アップロードする。結果ファイルはダウンロードしたら削除することを推奨する。
- **アップロードしたままどのバッチにも使われていないファイルは、アップロードから 30 日を過ぎると自動的に削除される**（2027 年 1 月〜）。バッチが参照しているファイル（入力・結果）は、この自動削除の対象にならない。

---

## コード例

### OpenAI Python SDK 使用例

```python
import io
import json
import time
from openai import OpenAI

BASE_URL = "https://api.maas.mdx1.jp/v1"
API_KEY = "your-api-key"
MODEL = "openai/gpt-oss-20b"

client = OpenAI(base_url=BASE_URL, api_key=API_KEY)

# 1. 入力 JSONL を生成してアップロード
requests = [
    {
        "custom_id": "req-001",
        "method": "POST",
        "url": "/v1/chat/completions",
        "body": {
            "model": MODEL,
            "messages": [{"role": "user", "content": "こんにちは"}],
        },
    },
]
jsonl_content = "\n".join(json.dumps(r, ensure_ascii=False) for r in requests)

file_obj = client.files.create(
    file=("batch_input.jsonl", io.BytesIO(jsonl_content.encode("utf-8")), "application/jsonl"),
    purpose="batch",
)
file_id = file_obj.id

# 2. バッチ作成
batch = client.batches.create(
    input_file_id=file_id,
    endpoint="/v1/chat/completions",
    completion_window="24h",
)
batch_id = batch.id

# 3. 完了までポーリング
while True:
    batch = client.batches.retrieve(batch_id)
    if batch.status == "completed":
        break
    if batch.status in ("failed", "cancelled", "expired"):
        raise RuntimeError(f"Batch ended with status: {batch.status}")
    time.sleep(10)

# 4. 結果取得
output_content = client.files.content(batch.output_file_id).read().decode("utf-8")
for line in output_content.strip().split("\n"):
    if line:
        obj = json.loads(line)
        custom_id = obj["custom_id"]
        body = obj["response"]["body"]
        content = body["choices"][0]["message"]["content"]
        print(f"{custom_id}: {content}")

# 5. 後始末: 結果を保存したら、入力・結果のファイルを削除する（保存量の上限を空ける）
for fid in (file_id, batch.output_file_id, batch.error_file_id):
    if fid:
        client.files.delete(fid)
```

### curl 使用例

```bash
# 環境変数
BASE_URL="https://api.maas.mdx1.jp/v1"
API_KEY="your-api-key"

# 1. ファイルアップロード
FILE_ID=$(curl -s -X POST "${BASE_URL}/files" \
  -H "Authorization: Bearer ${API_KEY}" \
  -F "file=@batch_input.jsonl" \
  -F "purpose=batch" | jq -r '.id')

# 2. バッチ作成
BATCH_ID=$(curl -s -X POST "${BASE_URL}/batches" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d "{\"input_file_id\": \"${FILE_ID}\", \"endpoint\": \"/v1/chat/completions\", \"completion_window\": \"24h\"}" | jq -r '.id')

# 3. 状態確認（ポーリング）
# GET ${BASE_URL}/batches/${BATCH_ID}

# 4. 結果取得（status が completed になったら）
# GET ${BASE_URL}/files/${OUTPUT_FILE_ID}/content

# 5. 後始末（任意）: 結果を保存したら、入力・結果のファイルを削除する
# curl -X DELETE "${BASE_URL}/files/${FILE_ID}" -H "Authorization: Bearer ${API_KEY}"
```

---

## バッチのステータス一覧

| ステータス | 説明 |
|------------|------|
| validating | 入力ファイルの検証中 |
| in_progress | 推論処理中 |
| completed | 完了。`output_file_id` と `error_file_id` が返る |
| failed | 失敗（入力形式エラー、モデル未定義など） |
| cancelled | ユーザーによりキャンセル済み |
| expired | 有効期限（24 時間）切れ |

`request_counts` で `total`、`completed`、`failed` の件数を確認できる。

---

## 出力形式

### 成功時（output ファイル）

各行は以下の形式の JSON である。

```json
{
  "id": "batch_req_xxx",
  "custom_id": "req-001",
  "response": {
    "status_code": 200,
    "request_id": "batch_req_xxx",
    "body": {
      "id": "chatcmpl-xxx",
      "object": "chat.completion",
      "choices": [{"message": {"role": "assistant", "content": "応答テキスト"}}],
      "usage": {"prompt_tokens": 10, "completion_tokens": 20, "total_tokens": 30}
    }
  },
  "error": null
}
```

`response.body` が Chat Completions API のレスポンス形式である。

### 失敗時（error ファイル）

失敗したリクエストは error ファイルに出力される。

```json
{
  "id": "batch_req_xxx",
  "custom_id": "req-002",
  "response": null,
  "error": {
    "code": "request_failed",
    "message": "エラーメッセージ"
  }
}
```

`error.message` には、モデル側が返したエラーはそのまま、`body` が検査に通らなかった行は `Request rejected: ...`（理由付き）、サーバー内部の想定外のエラーは汎用的な文言と行の ID だけが入る（2027 年 1 月〜。内部の例外の文言は含まない）。

---

## バッチのキャンセル

処理中のバッチをキャンセルするには、以下の API を呼ぶ。

```
POST /v1/batches/{batch_id}/cancel
```

`validating` または `in_progress` のときのみキャンセル可能である。`completed`、`failed`、`cancelled`、`expired` の状態ではキャンセルできない。

---

## ファイルの削除（DELETE /v1/files/{file_id}） {#delete-file}

アップロードした入力ファイルと、バッチの結果の output・error ファイルを削除する（2027 年 1 月〜。OpenAI Files API 互換）。

```
DELETE /v1/files/{file_id}
```

- 自分の API キーでアップロード・生成されたファイルだけを削除できる。他の API キーのファイルや存在しない ID は **404**。
- 終わっていないバッチ（`validating`・`in_progress`・`finalizing`・`cancelling`）が入力または結果として参照しているファイルは削除できず、**409** を返す（`detail` に参照しているバッチの ID が入る）。バッチが `completed`・`failed`・`cancelled`・`expired` になってから削除する。
- 削除すると、そのファイルは `GET /v1/files/{file_id}/content` で取得できなくなる。結果ファイルは、ダウンロードを済ませてから削除すること。
- 成功時のレスポンス:

    ```json
    {"id": "file-xxx", "object": "file", "deleted": true}
    ```

OpenAI Python SDK では `client.files.delete(file_id)`、curl では `curl -X DELETE "${BASE_URL}/files/${FILE_ID}" -H "Authorization: Bearer ${API_KEY}"` で呼び出す。

---

## 処理中トークン上限（batch_pending_token_limit）

API キーごとに「処理中・処理待ちの入力トークン数の合計」の上限を設けている場合がある。この上限は**バッチ用ウィンドウ上限（後述）や Chat 用ウィンドウ上限とは別**の設定である。

### 仕様

- **対象**: ある時点で、その API キーが「処理中」または「処理待ち」で占有している**入力（プロンプト）トークン数**の合計。
- **カウント対象**: ステータスが `validating`・`in_progress`・`cancelling` のバッチに含まれるリクエストの入力トークン合計。
- **解放**: バッチが `completed`・`failed`・`cancelled`・`expired` になると、そのバッチのトークンは合計から外れる（1 件ずつ完了するごとに占有は減っていく）。
- **チェックタイミング**: バッチ作成（`POST /v1/batches`）時に、「現在の使用量 ＋ 新規バッチの入力トークン合計」が上限を超えていないか判定する。超えている場合は **429 Too Many Requests** が返る。
- **上限の設定**: 管理者が API キーごとに `batch_pending_token_limit` を設定する。未設定の場合、この「処理中トークン上限」の判定は行われない（ただし、後述の「バッチ用ウィンドウ上限」には、未設定でも既定値が適用される）。

### 429 が返った場合

レスポンスの `detail` に、現在の使用量・新規バッチのトークン数・上限値が含まれる。対処例は次のとおり。

- 既存バッチの完了を待ってから再度バッチを作成する
- 入力ファイルの行数や 1 リクエストあたりのトークン数を減らし、新規バッチのトークン数を抑える

---

## バッチ用ウィンドウ上限（短期 / 長期）

「処理中トークン上限」とは別に、API キーごとに**直近一定期間のバッチ推論で消費したトークン合計**に対する上限が設定されている場合がある。これは Chat Completions API 側の同種の上限とは独立に管理される。

### 仕様

- **対象**: バッチ推論ワーカーがリクエストごとに記録する `total_tokens`（input + output）の合計。
- **集計期間**: 以下の 2 つのスライディングウィンドウを同時に判定する。
  - **短期ウィンドウ**: 直近 N 時間（既定 3 時間）
  - **長期ウィンドウ**: 直近 N 日（既定 7 日）
- **チェックタイミング**: バッチ作成（`POST /v1/batches`）時に、認証 API キーの「これまでのバッチ推論使用量」が短期 / 長期それぞれの上限を超えていないか判定する。どちらか一方でも上限以上に達していれば、その時点で **429 Too Many Requests** が返り、バッチは作成されない。
- **対象のリクエスト**: バッチ推論ワーカーが完了させたリクエストの `total_tokens` のみが集計される。Chat Completions API の使用量は含まれない。
- **判定の性質**: 既存使用量で判定するリアクティブ方式（新規バッチのトークン数は加算しない）。Chat 側のウィンドウ上限と同じ挙動である。
- **上限の設定**: 管理者が API キーごとに `batch_short_window_token_limit` / `batch_long_window_token_limit` を設定する。2027 年 1 月の再開以降、未設定の API キーには **既定値**（2026 年 12 月時点: 短期 2,000,000 トークン / 3 時間、長期 20,000,000 トークン / 7 日。運用の状況で見直すことがある）が適用される（以前は未設定 = 無制限だった）。ウィンドウ幅（既定 3 時間 / 7 日）は管理者の設定に依存する。現在効いている上限は `GET /v1/usage` の `batch` の `limit_tokens` で確認できる。

### 429 が返った場合

レスポンスの `detail` に、どちらのウィンドウを超過したかと現在の使用量・上限値が含まれる。

- **短期ウィンドウ超過**:

    ```json
    {
      "detail": "Batch short-window (3h) token limit exceeded. Current: 250000, Limit: 200000"
    }
    ```

- **長期ウィンドウ超過**:

    ```json
    {
      "detail": "Batch long-window (7d) token limit exceeded. Current: 2500000, Limit: 2000000"
    }
    ```

対処例:

- 短期ウィンドウ超過の場合、時間が経つほど古い使用量がウィンドウから外れるため、数時間待ってから再投入する
- バッチ投入前に `GET /v1/usage` で `batch.short_window` / `batch.long_window` の `remaining_tokens` を確認し、余裕があるタイミングで投入する。詳細は [使用量確認 API](usage.md) を参照
- 上限の引き上げが必要な場合は管理者に依頼する

---

## 制限事項・注意事項

- **endpoint**: `/v1/chat/completions` のみ対応
- **completion_window**: `24h` のみ対応
- **custom_id**: 入力ファイルの各行で一意であること。重複があるとアップロード時に **400**（`line N: duplicate custom_id ...`）になり、ファイルは保存されない（2027 年 1 月〜。上記「[body の検査](#body-validation)」）
- **ストリーミング**: 非対応。`body` に `stream: true` を指定しても無視され、常に非ストリーミングで実行される
- **バッチ用モデル**: 即時応答 API で使えるモデルとは別にサーバー側の設定で管理されている。利用できるモデルは [利用可能なモデル一覧](../models.md) の「Batch API」の列を確認すること
- **ファイル・バッチのスコープ**: 自分がアップロードしたファイル／作成したバッチのみ取得可能。別の API キーで作成したリソースは 404 になる
- **処理中トークン上限**: API キーごとに「処理中・処理待ち」の入力トークン合計の上限が設定されている場合がある。超過時はバッチ作成時に 429 が返る（上記「処理中トークン上限」を参照）
- **バッチ用ウィンドウ上限**: API キーごとに「直近 N 時間 / N 日のバッチ推論使用トークン合計」の上限が設定されている場合がある。超過時はバッチ作成時に 429 が返る（上記「バッチ用ウィンドウ上限」を参照）。`GET /v1/usage` で現在の使用量を確認できる
- **Web 検索**: 行ごとのオプトイン（上記「[Web 検索を使う](#web-search)」）。検索はバッチ全体で同時 2 件までで、検索付きの行は順番待ちの間もモデルの処理枠を使う（1 行あたりの上限は 4 時間）。検索付きの行は別のバッチに分けるとよい
- **body の検査**（2027 年 1 月〜）: 各行の `body` は即時応答 API と同じ許可リスト・上限・base64 の規則で検査する。不正な行があるとアップロード時に 400（行番号付き）になり、ファイルは保存されない。バッチ作成時にも同じ検査を行う（上記「[body の検査](#body-validation)」）
- **ファイルの上限**: 入力ファイル 1 つは 50 MiB・50,000 行まで。API キーごとの保存合計は 1 GiB まで（2027 年 1 月〜。超えると 413）。どのバッチにも使われていないファイルは 30 日で自動削除（上記「[ファイルの上限と保存期間](#file-limits)」）
- **ファイルの削除**: `DELETE /v1/files/{file_id}`（2027 年 1 月〜）。終わっていないバッチが参照しているファイルは 409（上記「[ファイルの削除](#delete-file)」）

---

## よくある質問・トラブルシューティング

### 429 Too Many Requests（Batch pending token limit exceeded）

処理中・処理待ちの入力トークン合計が、API キーに設定された上限を超えている。バッチ作成（`POST /v1/batches`）時に「現在の使用量 ＋ 新規バッチのトークン数」が上限を超えると返る。対処: 既存バッチの完了を待つ、入力のトークン数を減らす、または管理者に上限の確認・引き上げを依頼する。詳細は「処理中トークン上限」を参照。

### 429 Too Many Requests（Batch short-window / long-window token limit exceeded）

直近一定期間（既定: 短期 3 時間 / 長期 7 日）のバッチ推論使用トークン合計が、API キーに設定された上限を超えている。対処: 短期ウィンドウは時間経過で古い使用量が外れるため数時間待つ、`GET /v1/usage` で残量を確認してから投入する、または管理者に上限引き上げを依頼する。詳細は「バッチ用ウィンドウ上限」を参照。

### 429 Too Many Requests（`{"error": ...}` 形式）

秒あたりのリクエスト数の上限（API キーごとに 60 リクエスト/秒など）をゲートウェイで超えた。`Retry-After: 1` を待ってから再送し、ポーリングの間隔を空ける。詳細は [即時応答 API の「リクエスト数の上限」](chat-completions.md#gateway-limits) を参照。

### 400 Bad Request（line N: ...。アップロード時／バッチ作成時）

アップロード（`POST /v1/files`）時、またはバッチ作成（`POST /v1/batches`）時に、入力ファイルの N 行目が検査に通らなかった（2027 年 1 月〜）。アップロード時に返った場合、ファイルは保存されていない。`detail` の理由（`custom_id` の重複（`duplicate custom_id`）、UTF-8 でないバイト（`invalid UTF-8`）、CR だけの改行（`lines must end with \n (LF or CRLF)`）、空のファイル、許可リストにないキー、禁止パラメータ、上限超過、数値の型違い、URL での画像指定、NUL 文字や不正なサロゲート文字（JSON 内の位置付き）、100 段を超える入れ子など）を直して、ファイルをアップロードし直す。詳細は「[body の検査](#body-validation)」を参照。

### 413 Payload Too Large（アップロード時）

入力ファイル 1 つが 50 MiB を超えている（`File too large. ...`）か、この API キーが保存しているファイルの合計が 1 GiB を超える（`Total stored file bytes for this API key would exceed the limit ...`。2027 年 1 月〜）。前者はファイルを分ける。後者は不要なファイルを `DELETE /v1/files/{file_id}` で削除してから再度アップロードする。詳細は「[ファイルの上限と保存期間](#file-limits)」を参照。

### 409 Conflict（ファイル削除時）

削除しようとしたファイルを、終わっていないバッチが参照している。バッチの完了・失敗・キャンセルを待つか、`POST /v1/batches/{batch_id}/cancel` でキャンセルしてから削除する。詳細は「[ファイルの削除](#delete-file)」を参照。

### 503 Service Unavailable

`detail` が `Token counting busy, retry` なら、アップロード・バッチ作成時のトークン数の計算が混み合っている。少し待ってから同じリクエストを再送する（2027 年 1 月〜。大きなファイルでは計算に 1 分程度かかることがある）。API キーの照合や上限の判定に使うデータベースに一時的に届かないときも 503 になる（`Retry-After: 5`。本文は `{"detail": "Authentication backend temporarily unavailable. Please retry."}` など。データベースの再起動中など）。`Retry-After` の秒数を待ってから再試行する。それ以外は、バッチ API が無効になっている。しばらく待ってから再試行し、続く場合は管理者に確認する。

### 404 File not found / Batch not found

- 指定した `file_id` または `batch_id` が存在しない
- 別の API キーで作成したファイル／バッチを取得しようとしている（API キーごとにスコープされる）

### バッチが failed で終了する

以下を確認する。

- 入力 JSONL の形式が正しいか（1 行 1 JSON、LF または CRLF で区切る。CR だけの改行・`custom_id` の重複・形式違反はアップロード時の 400 で弾かれるため、2027 年 1 月以降は `failed` の原因にはならない）
- `method` が `POST`、`url` が `/v1/chat/completions` か
- `body.model` にバッチ用に設定されたモデル名を指定しているか
- `body.messages` が存在し、正しい形式か

### 一部のリクエストだけ error ファイルに出力される

個別リクエストの推論に失敗した場合、その行のみ error ファイルに出力される。output ファイルには成功したリクエストのみ含まれる。

---

## 参考リンク

- [使用量確認 API](usage.md) - `GET /v1/usage`
- [即時応答 API](chat-completions.md) - Chat Completions API
- [OpenAI Batch API 公式ドキュメント](https://platform.openai.com/docs/api-reference/batch)
