---
layout: page
title: Completions API
description: mdx-MaaS の Completions API（OpenAI 互換のテキスト補完）の使い方です。Mitra 翻訳など、学習時プロンプトの続きを生成するモデル向けです。認証、2027 年 1 月の再開以降に受け付けるリクエストパラメータ（許可リスト・上限）、Python と curl の使用例、使用量の計上を説明します。
last_modified_at: 2026-12-27
---

mdx-MaaS の **Completions API**（OpenAI 互換のテキスト補完）の使い方です。API キーをお持ちでない方は、[ユーザーポータル](../index.md#application-process) から利用を申請してください。

## 概要

学習時のプロンプト形式のまま続きを生成します。チャット用のメッセージ配列（Chat Completions）とは別の経路です。Mitra 翻訳モデルなど、chat template を使わないモデル向けです。

**エンドポイント**: `POST /v1/completions`

**ベースURL**: [https://api.maas.mdx1.jp](https://api.maas.mdx1.jp)

**利用できるモデル**:

| モデル名 | 用途の目安 |
|---|---|
| `buddhist-nlp/gemma-2-mitra-it` | Mitra ベース翻訳 |
| `yzk/mitra-samhita-translation` | Saṃhitā 英訳 LoRA |
| `yzk/gemma-2-mitra-it-rigveda-translation-jb-commentary` | リグ・ヴェーダ英訳 LoRA |

モデルごとのプロンプト例と推奨 `stop` は [利用可能なモデル一覧](../models.md) をご覧ください。

> Completions 専用モデルは、即時応答 API（`/v1/chat/completions`）では使えません。反対に、チャット用のモデルを Completions API で指定することもできません。どちらも `400 Bad Request` が返ります。

## 認証

すべてのリクエストには、APIキーによる認証が必要です。APIキーはHTTPヘッダーの`Authorization`フィールドにBearer Token形式で指定します。即時応答 API と同じ API キーを使えます。

```
Authorization: Bearer <your-api-key>
```

## 最初のリクエストの待ち時間 {#cold-start}

計算資源を有効に使うため、アクセスがないときはモデルと計算ノードを停止しています。しばらく利用がなかったモデルへの最初のリクエストは起動を待つことになり、応答までに **15〜20 分程度** かかることがあります。起動後は通常の応答速度で利用できます。

**クライアント側のタイムアウトは 30 分程度（1800 秒）に設定することを推奨します。**

| クライアント | 既定のタイムアウト | 設定方法 |
|---|---|---|
| OpenAI Python SDK | 10 分 | `OpenAI(timeout=1800)` |
| curl | なし | `--max-time 1800` |

## 再開後のリクエストの受け付け方（2027 年 1 月〜） {#input-rules}

2027 年 1 月に予定しているサービスの再開以降、Completions API はリクエストの本文を次のとおり検査します（[即時応答 API](chat-completions.md#input-rules) と同じ仕組みです）。これまでは下表にないフィールドもそのままモデルに渡していましたが、再開以降は **許可リストにあるものだけ** を受け付けます。

- 本文のトップレベルのキーは、下の [リクエストパラメータ](#parameters) に挙げたものだけを受け付けます。それ以外のキーがあると **422** を返し、エラーメッセージにそのキー名を示します。OpenAI Python SDK の `extra_body` に入れた値も、本文に展開して同じ許可リストで検査します。
- `extra_headers`・`extra_query`・`timeout` は SDK の通信の設定であり、本文のキーではありません。本文（`extra_body` の中を含む）に入れると **400** です。
- 次のパラメータは受け付けません（**400**）: `prompt_logprobs`、`best_of`、`ignore_eos`、`guided_json`・`guided_regex`・`guided_grammar`・`guided_choice`・`guided_decoding_backend`・`guided_whitespace_pattern`、`structural_tag`、`mm_processor_kwargs`。構造化出力が必要なときは `response_format` の `json_schema`（スキーマ全体は 64 KiB まで、入れ子の深さは 16 まで、`pattern` は 1 つ 256 文字まで。`$ref`・`$defs` は可）をお使いください。
- 数値の上限: `n` は 1 まで、`min_tokens` は 16 まで、`logprobs` は 20 まで、`stop` は 4 件まで、`logit_bias` は 300 件まで（値は -100〜100）、`stop_token_ids`・`bad_words` は 64 件まで。超えると **400** です。
- 数値のパラメータは、正しい型で有限の値であることが必要です。数値のパラメータに真偽値（`true`／`false`）を渡すとエラーになります（基本項目の `max_tokens`・`temperature`・`top_p` は **422**、そのほかの許可されたパラメータは **400**。どちらもエラー本文に項目名が入ります）。許可されたパラメータの型違い（文字列での指定など）や、`NaN`・無限大・`1e400` のように数として扱えない値は **400** です（`<キー> must be a finite number` / `<キー> must be an integer`）。`tools[].function` はオブジェクトであること、JSON の入れ子は **100 段まで** であることも検査します（どちらも超えると 400）。
- `max_tokens` に生成トークン数の上限（**65,536**。モデルの上限がそれより低いときはモデルの上限）を超える値を指定しても、エラーにはならず **上限の値に切り詰めて** 実行します。切り詰めたときは、レスポンスに `X-MaaS-Max-Tokens-Clamped: <適用した値>` ヘッダーが付きます。
- `cache_salt` はサーバーが API キーごとに設定します。クライアントが指定した値は使われません。
- リクエスト本文全体の大きさは **32 MiB まで** です（超えると 413）。
- 本文のどの文字列（`prompt` など）にも NUL 文字（`\u0000`）や不正なサロゲート文字を含めることはできません。含んでいると、JSON 内の位置を示した **400** を返します。

## リクエストパラメータ {#parameters}

### 必須パラメータ

| パラメータ | 型 | 説明 |
|---|---|---|
| `model` | string | モデル名（上表のいずれか） |
| `prompt` | string | 学習時形式のプロンプト全文（単一の文字列。配列や `null` は 422） |

### 推奨パラメータ

| パラメータ | 型 | 説明 |
|---|---|---|
| `max_tokens` | integer | 生成するトークン数の上限。省略時はサーバ側で 512 になります。用途に合わせて明示指定を推奨します。上限（65,536、またはモデルの上限）を超える値は切り詰めます（`X-MaaS-Max-Tokens-Clamped` ヘッダーが付きます） |
| `stop` | string または string[] | 生成を止める文字列（**最大 4 件**） |

### オプションパラメータ（OpenAI 標準）

| パラメータ | 型 | 説明 |
|---|---|---|
| `temperature` | number | サンプリング温度 |
| `top_p` | number | nucleus sampling |
| `presence_penalty`、`frequency_penalty` | number | 繰り返しの抑制 |
| `seed` | integer | 乱数のシード |
| `n` | integer | 生成する候補の数。**1 のみ** |
| `stream` | boolean | `true` のとき Server-Sent Events で逐次返す |
| `stream_options` | object | 受け付けますが、サーバーが `{"include_usage": true}` に設定し直します |
| `logprobs` | integer | 対数確率の出力（**20 まで**） |
| `logit_bias` | object | トークンごとのバイアス（**300 件まで**、値は **-100〜100**） |
| `echo` | boolean | プロンプトを出力に含める |
| `suffix` | string | 補完の後ろに続く文字列 |
| `response_format` | object | `text`・`json_object`・`json_schema`（スキーマは 64 KiB まで、入れ子の深さ 16 まで、`pattern` は 256 文字まで） |
| `user` | string | エンドユーザーの識別子（任意） |

### オプションパラメータ（vLLM 拡張）

OpenAI Python SDK では `extra_body={"top_k": 20}` のように指定します。

| パラメータ | 型 | 説明 |
|---|---|---|
| `top_k` | integer | 上位 k 個からサンプリング |
| `min_p` | number | 最小確率によるサンプリングの足切り |
| `repetition_penalty` | number | 繰り返しのペナルティ |
| `min_tokens` | integer | 最小生成トークン数（**16 まで**） |
| `add_special_tokens` | boolean | プロンプトの先頭に特殊トークンを付けるか |
| `length_penalty`、`skip_special_tokens`、`spaces_between_special_tokens`、`include_stop_str_in_output`、`stop_token_ids`、`bad_words`、`truncate_prompt_tokens`、`return_tokens_as_token_ids` | — | その他の vLLM 拡張。許可リストに含まれ、そのままモデルに渡されます（通常は指定不要です）。`stop_token_ids`・`bad_words` は **64 件まで** |

許可リストに **無いキー** を本文に入れると 422 になります（許可リストは上の表のキーと `cache_salt` です。`cache_salt` はサーバーが設定し直します）。

## 使用例

### curl

```bash
curl --max-time 1800 https://api.maas.mdx1.jp/v1/completions \
  -H "Authorization: Bearer <your-api-key>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "buddhist-nlp/gemma-2-mitra-it",
    "prompt": "Please translate into English: agnim īḷe purohitaṃ 🔽 Translation::",
    "max_tokens": 256,
    "temperature": 0,
    "stop": ["#"]
  }'
```

### Python（OpenAI SDK）

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",
    api_key="<your-api-key>",
    timeout=1800,
)

resp = client.completions.create(
    model="buddhist-nlp/gemma-2-mitra-it",
    prompt="Please translate into English: agnim īḷe purohitaṃ 🔽 Translation::",
    max_tokens=256,
    temperature=0,
    stop=["#"],
)
print(resp.choices[0].text)
```

## 使用量 {#usage}

Completions API のトークン使用量は、即時応答 API と同じ使用量の枠（Chat 枠。短期・長期ウィンドウ）に計上されます。2027 年 1 月の再開以降は、処理中のリクエストの見積もり分も含めて上限を判定し、ストリーミングの途中でクライアント側から接続を切ったリクエストの使用量も計上されます。詳しくは [即時応答 API の「使用量の計上」](chat-completions.md#accounting) を、確認方法は [使用量確認 API](usage.md) をご覧ください。

## エラー

- **400 Bad Request**: モデルが Completions API に対応していない、受け付けないパラメータ（`best_of` など）を指定した、数値の上限を超えた、許可リストのパラメータ（`top_k` など）の型が違う・有限の値でない（文字列・真偽値・`NaN`・無限大。`max_tokens`・`temperature`・`top_p` への真偽値は 422）、JSON の入れ子が 100 段を超えている、文字列に NUL 文字や不正なサロゲート文字が含まれている（[再開後のリクエストの受け付け方](#input-rules)）
- **413 Payload Too Large**: リクエスト本文が 32 MiB を超えた
- **422 Unprocessable Entity**: 許可リストにないパラメータを本文（`extra_body` の中を含む）に入れた（エラーメッセージにキー名が入ります）、`prompt` が文字列でない、`model`・`prompt` が無い、`max_tokens`・`temperature`・`top_p` に真偽値（`true`／`false`）を指定した。形式違反の 422 では `detail` は各エラーの `loc`・`msg`・`type` だけを並べた配列で、送った値は返しません（[即時応答 API の 422](chat-completions.md#error-422)）
- **429 Too Many Requests**: トークンのウィンドウ上限（`Retry-After: 60`）、サービス全体の同時リクエスト数（`Retry-After: 1`）、または API キー × モデルの同時リクエスト数（`Retry-After: 10`）の上限を超えた（[即時応答 API のエラーハンドリング](chat-completions.md#error-429)）。秒あたりのリクエスト数の上限を超えたときはゲートウェイが `{"error": {...}}` 形式の 429 を返す（[リクエスト数の上限](chat-completions.md#gateway-limits)）
- **503 Service Unavailable**: 使用量の記録・上限の判定に使うデータベースに障害がある（`Retry-After: 5`）、または API キーの照合に使うデータベースに一時的に届かない（`Retry-After: 5`、本文 `{"detail": "Authentication backend temporarily unavailable. Please retry."}`。すべての API で同じ）。`Retry-After` の秒数を待ってから再試行してください
