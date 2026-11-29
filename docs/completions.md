---
layout: page
title: Completions API
description: mdx-MaaS の Completions API（OpenAI 互換のテキスト補完）の使い方です。Mitra 翻訳など、学習時プロンプトの続きを生成するモデル向けです。認証、リクエストパラメータ、Python と curl の使用例を説明します。
last_modified_at: 2026-11-29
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

> Completions 専用モデルは、即時応答 API（`/v1/chat/completions`）とチャットサービスでは使えません。反対に、チャット用のモデルを Completions API で指定することもできません。どちらも `400 Bad Request` が返ります。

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

## リクエストパラメータ

### 必須パラメータ

| パラメータ | 型 | 説明 |
|---|---|---|
| `model` | string | モデル名（上表のいずれか） |
| `prompt` | string | 学習時形式のプロンプト全文（単一の文字列） |

### 推奨パラメータ

| パラメータ | 型 | 説明 |
|---|---|---|
| `max_tokens` | integer | 生成するトークン数の上限。省略時はサーバ側で 512 になります。用途に合わせて明示指定を推奨します |
| `stop` | string または string[] | 生成を止める文字列（最大 4 本） |

### オプションパラメータ

| パラメータ | 型 | 説明 |
|---|---|---|
| `temperature` | number | サンプリング温度 |
| `top_p` | number | nucleus sampling |
| `stream` | boolean | `true` のとき Server-Sent Events で逐次返す |
| `user` | string | エンドユーザーの識別子（任意） |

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

## 使用量

Completions API のトークン使用量は、即時応答 API と同じ使用量の枠（Chat 枠）に計上されます。確認方法は [使用量確認 API](usage.md) をご覧ください。
