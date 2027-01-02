---
layout: page
title: 即時応答 API（Chat Completions API）
description: mdx-MaaS の即時応答 API（OpenAI 互換の Chat Completions API）の使い方です。認証、2027 年 1 月の再開以降に受け付けるリクエストパラメータ（許可リスト・上限・画像の base64 指定）、Web 検索（web_search ツール）の使い方と同時に投げてよい数、使用量の計上方法、秒あたりのリクエスト数の上限、Python と curl の使用例、エラーへの対応を説明します。
last_modified_at: 2026-12-27
---

mdx-MaaS の **即時応答 API**（OpenAI 互換の Chat Completions API）の使い方です。API キーをお持ちでない方は、[ユーザーポータル](../index.md#application-process) から利用を申請してください。

## 概要

Chat Completions APIは、OpenAI互換のチャット完了エンドポイントを提供します。複数のLLMモデルに対して統一されたインターフェースでアクセスできます。

**エンドポイント**: `POST /v1/chat/completions`

**ベースURL**: [https://api.maas.mdx1.jp](https://api.maas.mdx1.jp)

## 認証

すべてのリクエストには、APIキーによる認証が必要です。APIキーはHTTPヘッダーの`Authorization`フィールドにBearer Token形式で指定します。

```
Authorization: Bearer <your-api-key>
```

### APIキーの取得方法

APIキーは管理者から提供されます。APIキーが無効または期限切れの場合、`401 Unauthorized`エラーが返されます。

## 最初のリクエストの待ち時間 {#cold-start}

計算資源を有効に使うため、アクセスがないときはモデルと計算ノードを停止しています。しばらく利用がなかったモデルへの最初のリクエストは起動を待つことになり、応答までに **15〜20 分程度** かかることがあります。起動後は通常の応答速度で利用できます。ストリーミングでも、起動が終わるまで最初のデータは届きません。

**クライアント側のタイムアウトは 30 分程度（1800 秒）に設定することを推奨します。** 既定のタイムアウトが短いクライアントでは、起動を待っている間に接続が切れることがあります。

| クライアント | 既定のタイムアウト | 設定方法 |
|---|---|---|
| OpenAI Python SDK | 10 分 | `OpenAI(timeout=1800)` |
| curl | なし | `--max-time 1800` |

本ドキュメントの使用例には、この設定を入れています。

## 再開後のリクエストの受け付け方（2027 年 1 月〜） {#input-rules}

2027 年 1 月に予定しているサービスの再開以降、即時応答 API はリクエストの本文を次のとおり検査します。これまで通っていた一部の指定（許可リストにないパラメータ、URL での画像指定など）がエラーになりますので、再開前にクライアントのコードをご確認ください。

- 本文のトップレベルのキーは、[リクエストパラメータ](#parameters) に挙げた **許可リストにあるものだけ** を受け付けます。それ以外のキーがあると **422** を返し、エラーメッセージにそのキー名を示します。
- OpenAI Python SDK の `extra_body` に入れた値は、本文のトップレベルに展開して同じ許可リストで検査します（SDK は `extra_body` の中身を本文に混ぜて送るためです）。`extra_body` の中とトップレベルに同じキーがあると **400** です。
- `extra_headers`・`extra_query`・`timeout` は SDK の通信の設定であり、本文のキーではありません。本文（`extra_body` の中を含む）に入れると **400** です。
- 次のパラメータは受け付けません（**400**）: `prompt_logprobs`、`best_of`、`ignore_eos`、`guided_json`・`guided_regex`・`guided_grammar`・`guided_choice`・`guided_decoding_backend`・`guided_whitespace_pattern`、`structural_tag`、`mm_processor_kwargs`。構造化出力（JSON での出力）が必要なときは、代わりに `response_format` の `json_schema` をお使いください（スキーマ全体は 64 KiB まで、入れ子の深さは 16 まで、`pattern` は 1 つ 256 文字まで。`$ref`・`$defs` は使えます）。
- 数値の上限: `n` は 1 まで、`min_tokens` は 16 まで、`logprobs`（整数で指定した場合）と `top_logprobs` は 20 まで、`stop` は 4 件まで、`logit_bias` は 300 件まで。超えると **400** です。
- そのほかの上限: `logit_bias` の値は -100〜100、`stop_token_ids`・`bad_words` は 64 件まで。`tools`（旧 `functions` も同じ）は 64 件まで、各ツールの `parameters` スキーマは 64 KiB まで、全体で 256 KiB まで。`chat_template_kwargs` は 16 キーまでの平らなオブジェクトで、値は真偽値・数値・256 文字までの文字列だけ（全体で 4 KiB まで）。テンプレートの入力を差し替えるキー（`chat_template`・`tools`・`messages`・`conversation`・`documents`・`add_generation_prompt`・`continue_final_message`・`bos_token`・`eos_token`）は指定できません。いずれも超えたり違反したりすると **400** です。
- 数値のパラメータは、正しい型で有限の値であることが必要です。数値のパラメータに真偽値（`true`／`false`）を渡すとエラーになります（基本項目の `max_tokens`・`temperature` は **422**、`max_completion_tokens`・`n`・`top_p`・`top_k` などそのほかの許可されたパラメータは **400**。どちらもエラー本文に項目名が入ります）。許可されたパラメータの型違い（文字列での指定など）や、`NaN`・無限大・`1e400` のように数として扱えない値は **400** です（`<キー> must be a finite number` / `<キー> must be an integer`）。`tools[].function` はオブジェクトであること、JSON の入れ子は **100 段まで** であることも検査します（どちらも超えると 400）。
- `max_tokens`（`max_completion_tokens` も同じ）に、生成トークン数の上限（**65,536**。モデルの上限がそれより低いときはモデルの上限）を超える値を指定しても、エラーにはならず **上限の値に切り詰めて** 実行します。切り詰めたときは、レスポンスに `X-MaaS-Max-Tokens-Clamped: <適用した値>` ヘッダーが付きます。
- `cache_salt` はサーバーが API キーごとに設定します。クライアントが指定した値は使われません。
- 画像・動画・音声の添付（`image_url`・`video_url`・`audio_url`・`input_audio`）は、`data:<MIME タイプ>;base64,<データ>` 形式の **base64 の data URL だけ** を受け付けます（`data:` と `;base64,` は大文字・小文字を区別しません）。`http://`・`https://` などの URL を指定すると **422** です。添付は 1 リクエストあたり、OCR 向けのモデル（`deepseek-ai/DeepSeek-OCR-2` など）では **1 個**、その他の画像入力モデルでは **4 個** までです（超えると 422。エラーメッセージにそのモデルの上限が入ります）。1 個あたりの大きさはデコード後で **10 MiB まで**（超えると 413）です。スキャンした文書の画像は、PNG より小さくなる JPEG で送ることを推奨します。`messages[].content` を配列で書くときの要素の `type` は、`text`・`image_url`・`video_url`・`audio_url`・`input_audio`・`refusal` だけを受け付けます（それ以外は 422）。送り方は [画像を送る](#images) をご覧ください。
- リクエスト本文全体の大きさは **32 MiB まで** です（超えると 413）。
- 本文のどの文字列にも NUL 文字（`\u0000`）や不正なサロゲート文字（UTF-8 にできない片割れの文字）を含めることはできません。含んでいると、JSON 内の位置を示した **400** を返します（例: `messages[2].content: contains a NUL or an invalid surrogate character (NUL)`）。
- 使用量の数え方も変わります。[使用量の計上](#accounting) をご覧ください。

## リクエストパラメータ {#parameters}

### 必須パラメータ

- **model** (string): 使用するLLMモデルの名前
    - 例: `"llm-jp/llm-jp-4.1-33b-thinking"`, `"openai/gpt-oss-20b"`
    - 利用できるモデルは [利用可能なモデル一覧](../models.md) を参照してください
- **messages** (array): チャットメッセージの配列。各要素はオブジェクトです（文字列などオブジェクト以外の要素があると 422）
    - 各メッセージは以下の形式:
        
        ```json
        {
          "role": "user" | "assistant" | "system",
          "content": "メッセージ内容"
        }
        ```
        
    - 画像などを添付するときは `content` を配列にします（[画像を送る](#images)）

### オプションパラメータ（OpenAI 標準） {#openai-params}

| パラメータ | 型 | 説明 |
|---|---|---|
| `temperature` | number | 生成テキストのランダム性（既定 0.7） |
| `top_p` | number | nucleus sampling |
| `presence_penalty`、`frequency_penalty` | number | 繰り返しの抑制 |
| `seed` | integer | 乱数のシード |
| `max_tokens`、`max_completion_tokens` | integer | 生成する最大トークン数。上限（65,536、またはモデルの上限）を超える値は切り詰めます（切り詰めたときは `X-MaaS-Max-Tokens-Clamped` ヘッダーが付きます） |
| `n` | integer | 生成する候補の数。**1 のみ** |
| `stop` | string または string[] | 生成を止める文字列（**4 件まで**） |
| `stream` | boolean | ストリーミング（Server-Sent Events）で返す |
| `stream_options` | object | 受け付けますが、サーバーが `{"include_usage": true}` に設定し直します（ストリーミングの最後に `usage` が届きます） |
| `logprobs`、`top_logprobs` | boolean / integer | 対数確率の出力。`top_logprobs` は **20 まで** |
| `logit_bias` | object | トークンごとのバイアス（**300 件まで**、値は **-100〜100**） |
| `response_format` | object | `{"type": "text"}`、`{"type": "json_object"}`、`{"type": "json_schema", "json_schema": {...}}` のいずれか（スキーマは **64 KiB まで**、入れ子の深さ **16 まで**、`pattern` は **256 文字まで**。`$ref`・`$defs` は可）。それ以外の `type` は 400 |
| `tools`、`tool_choice`、`parallel_tool_calls` | array / string または object / boolean | ツール呼び出し（function calling）。対応モデルではそのままモデルに渡されます。`web_search` という名前のツールを入れると、サーバー側で Web 検索を行います（[Web 検索](#web-search)）。`tools` は配列で指定し（配列以外は 400）、**64 件まで**・各ツールの `parameters` は **64 KiB まで**・全体で **256 KiB まで** |
| `functions`、`function_call` | array / string または object | 旧形式のツール呼び出し（`tools`・`tool_choice` の利用を推奨。上限は `tools` と同じ） |
| `reasoning_effort` | string | 推論（reasoning）の深さ（対応モデルのみ。例: `"low"`、`"medium"`、`"high"`） |
| `user` | string | エンドユーザーの識別子（任意） |
| `metadata`、`store`、`service_tier` | object / boolean / string | OpenAI 互換のため受け付けます（`metadata` はオブジェクトで指定。それ以外の型は 400） |

### オプションパラメータ（vLLM 拡張） {#vllm-params}

OpenAI Python SDK では、`create()` の引数にない vLLM 拡張のパラメータは `extra_body={"top_k": 20}` のように指定します。`extra_body` の中身にも同じ許可リストの検査が掛かります。

| パラメータ | 型 | 説明 |
|---|---|---|
| `top_k` | integer | 上位 k 個からサンプリング |
| `min_p` | number | 最小確率によるサンプリングの足切り |
| `repetition_penalty` | number | 繰り返しのペナルティ |
| `min_tokens` | integer | 最小生成トークン数（**16 まで**） |
| `reasoning` | object | `{"exclude": true}` を指定すると、**ストリーミング出力**から推論（reasoning）を除外し、通常の応答テキストのみを返します。サーバー側で解釈し、モデルには渡しません。Python SDK では `extra_body={"reasoning": {"exclude": True}}` で指定します |
| `chat_template_kwargs` | object | chat template への追加引数（例: `{"enable_thinking": false}`。モデルにより対応が異なります）。**16 キーまで**、値は真偽値・数値・256 文字までの文字列だけ、全体で 4 KiB まで。`chat_template`・`tools`・`messages`・`conversation`・`documents`・`add_generation_prompt`・`continue_final_message`・`bos_token`・`eos_token` は指定不可（違反は 400） |
| `length_penalty`、`skip_special_tokens`、`spaces_between_special_tokens`、`include_stop_str_in_output`、`stop_token_ids`、`bad_words`、`truncate_prompt_tokens`、`return_tokens_as_token_ids`、`add_generation_prompt`、`continue_final_message`、`add_special_tokens`、`echo` | — | その他の vLLM 拡張。許可リストに含まれ、そのままモデルに渡されます（通常は指定不要です）。`stop_token_ids`（整数の配列）・`bad_words`（文字列の配列）は **64 件まで** |

許可リストに **無いキー** を本文に入れると 422 になります。許可リストには上の 3 つの表のキーのほか、OpenAI 標準の `prompt_cache_key`・`safety_identifier`・`verbosity`・`modalities`・`audio`・`prediction` も含まれます（SDK との互換のために受け付けますが、モデルには渡されません）。`cache_salt` はサーバーが設定し直します（[再開後のリクエストの受け付け方](#input-rules)）。

## Web 検索（`web_search`） {#web-search}

`tools` に `web_search` を入れると、サーバ側が Web 検索を行い、結果をモデルに渡して回答させます。利用者側で検索ツールを実装したり、ツール呼び出しの結果を返したりする必要はありません。指定は次のどちらでも同じ意味になります。

```json
{"tools": [{"type": "function", "function": {"name": "web_search"}}]}
```

```json
{"tools": [{"type": "web_search_20250305", "name": "web_search", "max_uses": 3}]}
```

### 対応モデル

Web 検索に対応しているのは、ツール呼び出しに対応した次のモデルです（2026 年 12 月時点。[利用可能なモデル一覧](../models.md) も参照）。

- `openai/gpt-oss-20b`
- `llm-jp/llm-jp-4.1-8b-thinking`、`llm-jp/llm-jp-4.1-32b-a3b-thinking`、`llm-jp/llm-jp-4.1-33b-thinking`、`llm-jp/llm-jp-4.1-33b-thinking-64k`
- `Qwen/Qwen3.8-27B`、`Qwen/Qwen3.8-27B-FP8`
- `google/gemma-4-31B-it-qat-w4a16-ct`

対応していないモデルに `web_search` を付けてもエラーにはならず、`web_search` を外した通常の回答が返ります。

### 動作

- モデルが検索語を決め、サーバが社内の検索エンジンで検索して、上位 5 件（タイトル・URL・抜粋）をモデルに渡します。モデルはそれを読んで回答します。
- 検索結果が 0 件のことがあります。
- 検索から回答までの全体で 120 秒 を超えると 504 を返します。

### 同時に投げてよい数（並列） {#concurrency}

- 1 つの API キーがモデルごとに同時に投げられるリクエスト数には上限があります（Web 検索を使わないリクエストも同じ上限です）。超えた分は 429 を返します（`Retry-After: 10` ヘッダー付き）。

| モデル | 同時リクエスト数の上限（API キーごと） |
|---|---|
| `openai/gpt-oss-20b`、`llm-jp/llm-jp-4.1-8b-thinking`、`google/gemma-4-31B-it-qat-w4a16-ct`、`Qwen/Qwen3-VL-8B-Instruct`、`deepseek-ai/DeepSeek-OCR-2` | 10 |
| `llm-jp/llm-jp-4.1-32b-a3b-thinking` | 8 |
| `llm-jp/llm-jp-4.1-33b-thinking`、`llm-jp/llm-jp-4.1-33b-thinking-64k`、`Qwen/Qwen3.6-27B-FP8`、`Qwen/Qwen3.8-27B`、`Qwen/Qwen3.8-27B-FP8` | 4 |

（2026 年 12 月時点。上限は運用の状況で変わることがあります。）

### 使用例（Python）

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",
    api_key="your-api-key-here",
    timeout=1800,  # 30 分
)

completion = client.chat.completions.create(
    model="openai/gpt-oss-20b",
    messages=[
        {"role": "user", "content": "今週発表された国内の経済ニュースを 3 つ挙げてください。"}
    ],
    tools=[{"type": "function", "function": {"name": "web_search"}}],
)

print(completion.choices[0].message.content)
```

### 使用例（curl）

```bash
curl -X POST "https://api.maas.mdx1.jp/v1/chat/completions" \
  --max-time 1800 \
  -H "Authorization: Bearer your-api-key-here" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai/gpt-oss-20b",
    "messages": [{"role": "user", "content": "今日の東京の天気を調べて一言で教えてください。"}],
    "tools": [{"type": "function", "function": {"name": "web_search"}}]
  }'
```

## レスポンス形式

### 非ストリーミングレスポンス

`stream=false`の場合、通常のJSONレスポンスが返されます。

```json
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "openai/gpt-oss-20b",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "こんにちは！どのようにお手伝いできますか？"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 9,
    "completion_tokens": 12,
    "total_tokens": 21
  }
}
```

### ストリーミングレスポンス

`stream=true`の場合、Server-Sent Events (SSE)形式でストリーミングレスポンスが返されます。

各チャンクは以下の形式:

```
data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1677652288,"model":"openai/gpt-oss-20b","choices":[{"index":0,"delta":{"content":"こ"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1677652288,"model":"openai/gpt-oss-20b","choices":[{"index":0,"delta":{"content":"ん"},"finish_reason":null}]}

data: [DONE]
```

## 使用例

### 必要なライブラリのインストール

PythonでAPIを呼び出すには、OpenAIライブラリが必要です。以下のコマンドでインストールできます:

```bash
pip install openai
```

### 1. 非ストリーミング呼び出し（Python）

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",
    api_key="your-api-key-here",
    timeout=1800,  # 30 分
)

completion = client.chat.completions.create(
    model="openai/gpt-oss-20b",
    messages=[
        {"role": "user", "content": "こんにちは、自己紹介をお願いします。"}
    ],
    temperature=0.7,
    max_tokens=100,
    stream=False,
)

# アシスタントの返答を取得
print(completion.choices[0].message.content)

# トークン使用量
if completion.usage:
    print(f"\nトークン使用量:")
    print(f"  プロンプト:{completion.usage.prompt_tokens}")
    print(f"  生成:{completion.usage.completion_tokens}")
    print(f"  合計:{completion.usage.total_tokens}")
```

**出力例:**

```
こんにちは！私はAIアシスタントです。自然言語処理や質問応答などのタスクをお手伝いできます。何かお手伝いできることはありますか？

トークン使用量:
  プロンプト: 15
  生成: 45
  合計: 60
```

### 2. 非ストリーミング呼び出し（curl）

```bash
curl -X POST "https://api.maas.mdx1.jp/v1/chat/completions" \
  --max-time 1800 \
  -H "Authorization: Bearer your-api-key-here" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai/gpt-oss-20b",
    "messages": [
      {
        "role": "user",
        "content": "こんにちは、自己紹介をお願いします。"
      }
    ],
    "temperature": 0.7,
    "max_tokens": 100,
    "stream": false
  }'
```

**出力例:**

```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "openai/gpt-oss-20b",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "こんにちは！私はAIアシスタントです。自然言語処理や質問応答などのタスクをお手伝いできます。何かお手伝いできることはありますか？"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 15,
    "completion_tokens": 45,
    "total_tokens": 60
  }
}
```

### 3. ストリーミング呼び出し（Python）

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",
    api_key="your-api-key-here",
    timeout=1800,  # 30 分
)

completion = client.chat.completions.create(
    model="openai/gpt-oss-20b",
    messages=[
        {"role": "user", "content": "こんにちは、自己紹介をお願いします。"}
    ],
    temperature=0.7,
    max_tokens=100,
    stream=True,
)

for chunk in completion:
    if chunk.choices and len(chunk.choices) > 0 and chunk.choices[0].delta:
        content = chunk.choices[0].delta.content
        if content:
            print(content, end="", flush=True)
```

**出力例:**

```
こんにちは！私はAIアシスタントです。自然言語処理や質問応答などのタスクをお手伝いできます。何かお手伝いできることはありますか？
```

**注意**: ストリーミングレスポンスでは、各チャンクが順次到着するため、リアルタイムでテキストが表示されます。

### 4. 会話履歴を含むより高度な使用例

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",
    api_key="your-api-key-here",
    timeout=1800,  # 30 分
)

completion = client.chat.completions.create(
    model="llm-jp/llm-jp-4.1-33b-thinking",
    messages=[
        {
            "role": "system",
            "content": "あなたは親切で知識豊富なアシスタントです。"
        },
        {
            "role": "user",
            "content": "Pythonでリストをソートする方法を教えてください。"
        },
        {
            "role": "assistant",
            "content": "Pythonでリストをソートするには、`sorted()`関数または`list.sort()`メソッドを使用します。"
        },
        {
            "role": "user",
            "content": "降順にするにはどうすればいいですか？"
        }
    ],
    temperature=0.7,
    stream=False,
)

print(completion.choices[0].message.content)
```

### 5. ストリーミングで reasoning を出力しない（Python）

ストリーミング出力時、`extra_body` に `reasoning: { "exclude": True }` を指定すると、思考過程（reasoning）を出力せず、応答テキストのみをストリームできます。**このオプションはストリーミング出力時のみ有効です。** 2027 年 1 月の再開以降、`extra_body` の中身は本文に展開して [許可リスト](#parameters) で検査されるため、`extra_body` に入れられるのは許可リストにあるキーだけです（`reasoning` は許可リストにあるので、この例はそのまま動きます。許可リストにないキーを入れると 422 になります）。

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",
    api_key="your-api-key-here",
    timeout=1800,  # 30 分
)

completion = client.chat.completions.create(
    model="openai/gpt-oss-20b",
    temperature=0,
    messages=[
        {"role": "user", "content": "フーリエ変換について教えてください"}
    ],
    stream=True,
    extra_body={
        "reasoning": { "exclude": True }
    }
)

for chunk in completion:
    if chunk.choices and len(chunk.choices) > 0 and chunk.choices[0].delta:
        content = chunk.choices[0].delta.content
        if content:
            print(content, flush=True, end="")
```

### 6. 画像を送る（Python） {#images}

画像・動画入力に対応したモデル（[利用可能なモデル一覧](../models.md) を参照）に画像を送るときは、ファイルを base64 にして `data:<MIME タイプ>;base64,<データ>` 形式の data URL を `image_url.url` に入れます（`data:` と `;base64,` は大文字・小文字を区別しません）。**`http://`・`https://` の URL は受け付けません（422）。** 添付は 1 リクエストあたり、OCR 向けのモデル（`deepseek-ai/DeepSeek-OCR-2` など）は 1 個、その他の画像入力モデルは 4 個まで（超えると 422）、1 個あたりデコード後 10 MiB まで（超えると 413）です。スキャンした文書は JPEG で送ると小さくなります。

```python
import base64
from pathlib import Path

from openai import OpenAI

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",
    api_key="your-api-key-here",
    timeout=1800,  # 30 分
)

image_path = Path("sample.png")  # デコード後 10 MiB 以下（スキャン画像は JPEG 推奨）
image_b64 = base64.b64encode(image_path.read_bytes()).decode("ascii")

completion = client.chat.completions.create(
    model="Qwen/Qwen3-VL-8B-Instruct",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "この画像に写っているものを説明してください。"},
                {
                    "type": "image_url",
                    "image_url": {"url": f"data:image/png;base64,{image_b64}"},
                },
            ],
        }
    ],
)

print(completion.choices[0].message.content)
```

MIME タイプは画像の形式に合わせます（PNG は `image/png`、JPEG は `image/jpeg`）。動画・音声も同じく `video_url`・`audio_url`（または `input_audio`）に base64 の data URL（音声は base64 のデータ）で入れます。

## 使用量の計上 {#accounting}

2027 年 1 月の再開以降、API キーごとのトークン使用量は次のように数えます。

- 使用量は API キーごとに、短期ウィンドウ（直近 3 時間）と長期ウィンドウ（直近 7 日）のスライディング合計で集計し、上限に達すると **429** を返します。上限が個別に設定されていない API キーには既定値（短期 200 万トークン / 3 時間、長期 2000 万トークン / 7 日。2026 年 12 月時点の値で、運用の状況で見直すことがあります）が適用されます。
- **処理中のリクエストも数えます。** リクエストを受け付けた時点で入力量の見積もりをウィンドウに仮に計上し、完了後に実際のトークン数に置き換えます。そのため、上限の近くで多数のリクエストを同時に投げると、先のリクエストが完了する前に 429 になることがあります。
- **ストリーミングの途中でクライアント側から接続を切っても、そのリクエストの使用量は計上されます**（切断までに受け取った分を基に、サーバー側で見積もります）。
- 即時応答 API のほか、**Completions API と埋め込み API の使用量も同じウィンドウに計上**されます。Batch API の使用量は別のウィンドウです。
- Web 検索（`web_search`）を使うリクエストは、検索の往復を含む全ターンのトークンが計上されます。
- 現在の使用量・上限・残量は `GET /v1/usage` で確認できます（[使用量確認 API](usage.md)）。
- 使用量の記録や上限の判定に使うデータベースに障害があるときは、リクエストを受け付けずに **503** を返します（`Retry-After: 5`）。API キーの照合に使うデータベースに一時的に届かないときも、すべての API が **503** と `Retry-After: 5`、本文 `{"detail": "Authentication backend temporarily unavailable. Please retry."}` を返します。`Retry-After` の秒数を待ってから再試行してください。

## リクエスト数の上限（ゲートウェイ） {#gateway-limits}

2027 年 1 月の再開以降、API の入口（ゲートウェイ）で、秒あたりのリクエスト数にも上限を設けます。トークンの上限（[使用量の計上](#accounting)）やモデルごとの同時リクエスト数（[同時に投げてよい数](#concurrency)）とは別の、短い時間の集中を抑えるための上限で、すべての API（即時応答・Batch・埋め込み・Completions・使用量確認）に共通です。

| 対象 | 上限 |
|---|---|
| API キーごと | 60 リクエスト/秒（瞬間的には 120 リクエストまで許容） |
| 送信元 IP アドレスごと | 100 リクエスト/秒、同時接続 200 |

超えたリクエストには、ゲートウェイが **429** を返します。この 429 は、API 本体（プロキシ）が返す 429 とは本文とヘッダーの形が違います。

| 返すところ | 本文 | ヘッダー |
|---|---|---|
| ゲートウェイ（秒あたりのリクエスト数の上限） | `{"error":{"message":"Too many requests","type":"rate_limit_error","code":"rate_limit_exceeded"}}` | `Retry-After: 1` |
| API 本体（トークンのウィンドウ上限、同時リクエスト数） | `{"detail": "Chat short-window (3h) token limit exceeded. ..."}`、`{"detail": "Too many concurrent requests to ..."}` など（[429 Too Many Requests](#error-429)） | トークンのウィンドウ上限（3 時間 / 7 日）では `Retry-After: 60`、サービス全体の同時リクエスト数では `Retry-After: 1`、API キー × モデルの同時リクエスト数では `Retry-After: 10` |

どちらの 429 でも、`Retry-After` の秒数を待ってから再送し、続けて 429 になるときは待ち時間を倍々に延ばす（指数バックオフ）ことを推奨します。並列に送る数は、上の上限とモデルごとの同時リクエスト数の両方に収めてください。

## Anthropic Messages API 互換エンドポイント {#messages-api}

Anthropic の Messages API と互換の `POST /v1/messages` と、トークン数を数える `POST /v1/messages/count_tokens` も提供しています。Anthropic 形式のクライアントから、即時応答 API と同じ API キー・同じモデルを使えます。2027 年 1 月の再開以降の扱いは次のとおりです。

- 本文の検査（許可リスト、上限、画像は base64 の data URL だけ、NUL 文字の禁止など）は、即時応答 API と同じ考え方で行います。エラーは Anthropic 形式の本文（`{"type": "error", "error": {"type": ..., "message": ...}}`）で返り、`Retry-After` などのヘッダーは即時応答 API と同じです。
- `max_tokens`・`temperature`・`top_p`・`top_k` に真偽値（`true`／`false`）を指定すると **422** です（数値だけを受け付けます）。
- `stop_sequences` は **4 件まで** です（超えると 400）。
- データベースに一時的に届かないときの **503**（`Retry-After: 5`）など、サーバー側の一時的なエラーは、Anthropic 形式の `error.type` が `overloaded_error` になります（`api_error` ではありません）。
- `POST /v1/messages/count_tokens` は、API キーごとに **同時 2 件まで** です。超えているときは **503** を返しますので、少し待ってから再試行してください。
- 使用量は即時応答 API と同じウィンドウに計上されます（[使用量の計上](#accounting)）。秒あたりのリクエスト数の上限（[リクエスト数の上限](#gateway-limits)）も同じです。

## エラーハンドリング

APIは以下のHTTPステータスコードを返す可能性があります:

### 400 Bad Request {#error-400}

- **原因**: 次のいずれか
    - 指定したモデルが存在しない、または即時応答 API に対応していない（埋め込みモデル・Completions 専用モデルを指定した）
    - 受け付けないパラメータを指定した（`prompt_logprobs`、`best_of`、`ignore_eos`、`guided_*`、`structural_tag`、`mm_processor_kwargs`。[再開後のリクエストの受け付け方](#input-rules)）
    - 数値の上限を超えた（`n` > 1、`min_tokens` > 16、`logprobs`・`top_logprobs` > 20、`stop` が 5 件以上、`logit_bias` が 301 件以上または値が -100〜100 の外、`stop_token_ids`・`bad_words` が 65 件以上、`tools` が 65 件以上・`parameters` が 64 KiB 超・全体 256 KiB 超、`chat_template_kwargs` が 17 キー以上・スカラー以外の値・4 KiB 超・指定不可のキー）、または型が違う（`tools` が配列でない、`metadata`・`chat_template_kwargs` がオブジェクトでない、`response_format.type` が `text`・`json_object`・`json_schema` 以外、`json_schema` が 64 KiB 超）
    - `extra_headers`・`extra_query`・`timeout` を本文に入れた、`extra_body` の中とトップレベルに同じキーを入れた
    - 本文の文字列に NUL 文字や不正なサロゲート文字が含まれている（`detail` に JSON 内の位置が入ります）
    - 許可リストのパラメータ（`max_completion_tokens`・`n`・`top_p`・`top_k` など）の型が違う、または有限の値でない（文字列・真偽値・`NaN`・無限大。`detail` は `<キー> must be a finite number` / `must be an integer`。基本項目の `max_tokens`・`temperature` への真偽値は [422](#error-422)）、`tools[].function` がオブジェクトでない、JSON の入れ子が 100 段を超えている
- **レスポンス例**:
    
    ```json
    {
      "detail": "Model openai/invalid-model not found"
    }
    ```
    
    ```json
    {
      "detail": "Parameter(s) not allowed: guided_regex. Use response_format (json_schema) for structured output."
    }
    ```
    

### 401 Unauthorized

- **原因**: APIキーが無効、または認証ヘッダーが正しくない
- **レスポンス例**:
    
    ```json
    {
      "detail": "Invalid API key"
    }
    ```
    
- **対処法**:
    - APIキーが正しく設定されているか確認
    - `Authorization: Bearer <api-key>`形式であることを確認

### 413 Payload Too Large {#error-413}

- **原因**: 添付 1 個のデコード後の大きさが 10 MiB を超えた、またはリクエスト本文全体が 32 MiB を超えた
- **レスポンス例**:

    ```json
    {
      "detail": "messages[0].content[1]: attachment too large (12582912 bytes > 10485760)"
    }
    ```

- **対処法**: 画像を縮小・再圧縮する。添付を分けて複数のリクエストにする

### 422 Unprocessable Entity {#error-422}

- **原因**: 次のいずれか
    - 許可リストにないパラメータを本文（`extra_body` の中を含む）に入れた。エラーメッセージにキー名が入ります
    - 画像・動画・音声を `http://`・`https://` などの URL で指定した（base64 の data URL だけを受け付けます。[画像を送る](#images)）
    - 添付の数が 1 リクエストあたりの上限（OCR 向けのモデルは 1 個、その他の画像入力モデルは 4 個）を超えた。エラーメッセージにそのモデルの上限が入ります（[画像を送る](#images)）
    - `messages[].content` の要素の `type` が `text`・`image_url`・`video_url`・`audio_url`・`input_audio`・`refusal` 以外
    - リクエストの形式が仕様と違う（`model`・`messages` が無い、`messages` の要素がオブジェクトでない、型の不一致）
    - `max_tokens`・`temperature` に真偽値（`true`／`false`）を指定した（数値だけを受け付けます。そのほかの数値パラメータへの真偽値は [400](#error-400)）
- **レスポンスの形**: 許可リスト・添付の検査で返す 422 の `detail` は文字列です。形式違反（`model`・`messages` が無いなど）の 422 では、`detail` は各エラーの `loc`（JSON 内の位置）・`msg`・`type` だけを並べた配列で、送った値そのものは返しません
- **レスポンス例**:

    ```json
    {
      "detail": "Unknown parameter(s) in request: foo. Only documented parameters are accepted."
    }
    ```

    ```json
    {
      "detail": "messages[0].content[1].image_url.url must be a base64 data: URI. Remote URLs (http/https/file/...) are not accepted; embed the content as base64."
    }
    ```

    ```json
    {
      "detail": [
        {"loc": ["body", "messages"], "msg": "Field required", "type": "missing"}
      ]
    }
    ```

- **対処法**: メッセージに示されたキーや位置を直す。vLLM 拡張のパラメータは [許可リスト](#vllm-params) にあるものだけを使う

### 429 Too Many Requests {#error-429}

- **原因**: 短期ウィンドウまたは長期ウィンドウのトークン上限を超えた（処理中のリクエストの見積もり分も含めて判定します。[使用量の計上](#accounting)）、もしくは同時リクエスト数が上限を超えた（API キー × モデルの上限は [同時に投げてよい数](#concurrency)）。秒あたりのリクエスト数の上限を超えたときはゲートウェイが 429 を返しますが、本文は `{"error": {...}}` の形で `Retry-After: 1` が付きます（[リクエスト数の上限](#gateway-limits)）
- **レスポンス例（短期ウィンドウ超過。`Retry-After: 60` ヘッダーが付く）**:

    ```json
    {
      "detail": "Chat short-window (3h) token limit exceeded. Current: 105000, Limit: 100000"
    }
    ```

- **レスポンス例（長期ウィンドウ超過。`Retry-After: 60` ヘッダーが付く）**:

    ```json
    {
      "detail": "Chat long-window (7d) token limit exceeded. Current: 1050000, Limit: 1000000"
    }
    ```

- **レスポンス例（サービス全体の同時リクエスト数超過。`Retry-After: 1` ヘッダーが付く）**:

    ```json
    {
      "detail": "Too many concurrent requests. Please try again later."
    }
    ```

- **レスポンス例（API キー × モデルの同時リクエスト数超過。`Retry-After: 10` ヘッダーが付く）**:

    ```json
    {
      "detail": "Too many concurrent requests to llm-jp/llm-jp-4.1-33b-thinking from this API key (limit: 4). Please wait for your running requests to finish, then try again."
    }
    ```

- **対処法**:
    - `Retry-After` の秒数（ウィンドウ上限では 60 秒）を待ってから再試行する（短期ウィンドウは時間が経つほど古い使用量がウィンドウから外れる）
    - 同時リクエスト数の超過なら、実行中のリクエストが終わるのを待つか `Retry-After` の秒数を空けて再送する。並列数を上限より少なくする（[同時に投げてよい数](#concurrency)）
    - 投入前に `GET /v1/usage` で現在の使用量・残量を確認する。詳細は [使用量確認 API](usage.md) を参照
    - 上限の引き上げが必要な場合は管理者に依頼する

### 500 Internal Server Error

- **原因**: サーバー内部の想定外のエラー。モデル側のエラーは別で、`detail` が `Upstream LLM error (<モデル側のコード>): <モデル側のメッセージ>` の形になります。モデル側が 4xx を返したときはそのコードのまま、5xx や標準外のコードを返したときは **502** で返ります（下の「502 / 503 / 504」）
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

### 502 / 503 / 504

- **原因**: 上流のモデルへの接続に失敗した、またはモデル側が 5xx（標準外のコードを含む）を返した（502。後者は `detail` が `Upstream LLM error (<モデル側のコード>): <モデル側のメッセージ>`）、モデルからの応答がタイムアウトした（504）、使用量の記録・上限の判定に使うデータベースに障害がある（503。`Retry-After: 5`。この場合はリクエストを受け付けません）、または API キーの照合に使うデータベースに一時的に届かない（503。`Retry-After: 5`。データベースの再起動中など。すべての API で同じ）
- **レスポンス例（API キーの照合に使うデータベースに届かない。`Retry-After: 5` ヘッダーが付く）**:

    ```json
    {"detail": "Authentication backend temporarily unavailable. Please retry."}
    ```

- **対処法**: `Retry-After` の秒数（無ければ数秒）待ってから再試行。問題が続く場合は管理者に連絡

### エラーハンドリングの実装例

```python
from openai import OpenAI, APIConnectionError, APIStatusError, APITimeoutError

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",
    api_key="your-api-key-here",
    timeout=1800,  # 30 分
)

try:
    completion = client.chat.completions.create(
        model="openai/gpt-oss-20b",
        messages=[
            {"role": "user", "content": "こんにちは"}
        ],
        stream=False,
    )
    print(completion.choices[0].message.content)

except APITimeoutError:
    print("タイムアウトエラー: リクエストがタイムアウトしました")

except APIConnectionError as e:
    print(f"接続エラー:{e}")

except APIStatusError as e:
    if e.status_code == 401:
        print("認証エラー: APIキーを確認してください")
    elif e.status_code == 429:
        print("レート制限エラー: しばらく待ってから再試行してください")
    elif e.status_code == 400:
        print(f"リクエストエラー:{e.message}")
    else:
        print(f"APIエラー{e.status_code}:{e.message}")

except Exception as e:
    print(f"予期しないエラー:{e}")
```

## 制限事項

- **タイムアウト**: サーバー側のリクエストのタイムアウトは1800秒（30分）。Web 検索（`web_search` ツール）を使うリクエストは、検索から回答までの全体で 120 秒
- **同時リクエスト数**: API キーごとに、モデル別の同時リクエスト数の上限があります（4〜10。超えると 429 と `Retry-After`）。Web 検索付きのリクエストは検索が終わるまで枠を使い続けるため、並列数は上限より少なめにしてください（[同時に投げてよい数](#concurrency)）
- **トークン制限（ウィンドウ上限）**: API キーごとに「短期ウィンドウ（直近 N 時間、既定 3 時間）」「長期ウィンドウ（直近 N 日、既定 7 日）」のスライディング合計トークン上限があります（個別の設定がない API キーには既定値が適用されます）。超過時は **429 Too Many Requests** が返り、レスポンスの `detail` に `"Chat short-window"` または `"Chat long-window"` を含みます。処理中のリクエストの見積もり分も含めて判定し、Completions API・埋め込み API の使用量も同じウィンドウに入ります（[使用量の計上](#accounting)）。バッチ推論側の上限とは別管理です。現在の使用量・残量は `GET /v1/usage` で確認できます（[使用量確認 API](usage.md)）。
- **入力の検査**: 本文のキーは許可リストにあるものだけ（それ以外は 422）、禁止パラメータと数値の上限超過は 400、`max_tokens` はモデルごとの上限に切り詰め、画像・動画・音声は base64 の data URL だけ（モデルごとに 1 個または 4 個まで、1 個 10 MiB まで）、本文全体は 32 MiB まで（[再開後のリクエストの受け付け方](#input-rules)）
- **リクエスト数（ゲートウェイ）**: API キーごとに 60 リクエスト/秒（瞬間的に 120 まで）、送信元 IP ごとに 100 リクエスト/秒・同時接続 200。超えると `{"error": ...}` 形式の 429 と `Retry-After: 1`（[リクエスト数の上限](#gateway-limits)）

## ベストプラクティス

1. **エラーハンドリング**: すべてのAPI呼び出しで適切なエラーハンドリングを実装してください
2. **タイムアウト設定**: モデルの起動を待つことがあるため、クライアント側のタイムアウトは30分程度（1800秒）に設定してください（[最初のリクエストの待ち時間](#cold-start)）
3. **ストリーミングの使用**: 長いレスポンスが期待される場合は、ストリーミングモードを使用してユーザー体験を向上させてください
4. **リトライロジック**: 429エラーや一時的なエラーに対しては、`Retry-After` を待ったうえで指数バックオフを使用したリトライロジックを実装することを推奨します（[リクエスト数の上限](#gateway-limits)）

## 関連ドキュメント

- [Batch API（バッチ推論）](batch.md) - 複数のリクエストをまとめて非同期に処理する API
- [使用量確認 API](usage.md) - トークンの使用量・上限・残量の確認（`GET /v1/usage`）
