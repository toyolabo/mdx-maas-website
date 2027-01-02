---
layout: page
title: 使用量確認 API（Usage API）
description: mdx-MaaS の使用量確認 API（GET /v1/usage）の使い方です。API キーごとのトークン使用量・上限・残量を確認できます。2027 年 1 月の再開以降の計上方法（処理中の分の仮計上、埋め込み API の計上、既定の上限）も説明します。
last_modified_at: 2026-12-27
---

mdx-MaaS の **使用量確認 API** の使い方です。即時応答 API（Completions API・埋め込み API を含む）と Batch API のトークン使用量・上限・残量を確認できます。

> 2027 年 1 月の再開以降、使用量の数え方が変わります。処理中のリクエストの見積もり分を含めること、埋め込み API・Completions API の使用量が `chat` に入ること、上限が未設定の API キーにも既定の上限が適用されること（`limit_tokens` が `null` にならないこと）が主な変更です。詳しくは本ページの「[ウィンドウの仕様](#windows)」と [即時応答 API の「使用量の計上」](chat-completions.md#accounting) をご覧ください。

## 概要

使用量確認 API は、認証 API キーの現在のトークン使用量・上限・残量を取得するためのエンドポイントである。Chat 枠（Chat Completions API・Completions API・Embeddings API）と Batch 推論 API のそれぞれについて、短期ウィンドウ（直近 N 時間）と長期ウィンドウ（直近 N 日）のスライディング合計を返す。

**エンドポイント**: `GET /v1/usage`

**ベース URL**: [https://api.maas.mdx1.jp](https://api.maas.mdx1.jp)

### ユースケース

- レートリミット（429 Too Many Requests）に達する前に、現在の使用量を確認して投入ペースを調整する
- ダッシュボードやモニタリングツールで API キーごとの利用状況を可視化する
- バッチ投入前に「長期ウィンドウに余裕があるか」を確認する

---

## 認証

すべてのリクエストには API キーによる認証が必要である。HTTP ヘッダーに Bearer トークン形式で指定する。

```
Authorization: Bearer <your-api-key>
```

返ってくる使用量は、**そのリクエストで認証された API キー単独の集計**である。他の API キーの使用量は取得できない。

---

## リクエスト

リクエストパラメータはなく、認証ヘッダーのみで呼び出す。

```http
GET /v1/usage HTTP/1.1
Host: api.maas.mdx1.jp
Authorization: Bearer <your-api-key>
```

---

## レスポンス形式

レスポンスは JSON 形式で、`chat`（Chat Completions API・Completions API・Embeddings API の使用量）と `batch`（Batch 推論 API の使用量）の 2 つのセクションに分かれる。それぞれが「短期ウィンドウ」と「長期ウィンドウ」を持つ。

### レスポンス例

```json
{
  "api_key_id": 1,
  "chat": {
    "short_window": {
      "window_hours": 3,
      "used_tokens": 12345,
      "limit_tokens": 100000,
      "remaining_tokens": 87655
    },
    "long_window": {
      "window_days": 7,
      "used_tokens": 234567,
      "limit_tokens": 1000000,
      "remaining_tokens": 765433
    }
  },
  "batch": {
    "short_window": {
      "window_hours": 3,
      "used_tokens": 50000,
      "limit_tokens": 200000,
      "remaining_tokens": 150000
    },
    "long_window": {
      "window_days": 7,
      "used_tokens": 500000,
      "limit_tokens": 2000000,
      "remaining_tokens": 1500000
    }
  }
}
```

### 上限が個別に設定されていない API キー

2027 年 1 月の再開以降、API キーに個別の上限が設定されていない場合は、既定の上限（2026 年 12 月時点: Chat 枠・Batch 枠とも短期 2,000,000 トークン / 3 時間、長期 20,000,000 トークン / 7 日。運用の状況で見直すことがある）が適用され、`limit_tokens` と `remaining_tokens` にはその値が入る。`limit_tokens` が `null`（無制限）になることはない。

### フィールド説明

| フィールド | 型 | 説明 |
|------------|------|------|
| `api_key_id` | integer | 認証 API キーの内部 ID |
| `chat.short_window` | object | Chat の短期ウィンドウ集計 |
| `chat.long_window` | object | Chat の長期ウィンドウ集計 |
| `batch.short_window` | object | Batch 推論の短期ウィンドウ集計 |
| `batch.long_window` | object | Batch 推論の長期ウィンドウ集計 |

各 `*_window` オブジェクトの中身:

| フィールド | 型 | 説明 |
|------------|------|------|
| `window_hours` | integer | 短期ウィンドウの長さ（時間単位、`short_window` のみ） |
| `window_days` | integer | 長期ウィンドウの長さ（日数単位、`long_window` のみ） |
| `used_tokens` | integer | このウィンドウ内で消費された合計トークン数（input + output）。処理中のリクエストの見積もり分（仮計上）を含む |
| `limit_tokens` | integer | このウィンドウの上限トークン数。個別の設定がない API キーには既定値が入る |
| `remaining_tokens` | integer | 残量（`limit_tokens - used_tokens`、最小 0） |

### ウィンドウの仕様 {#windows}

- **スライディングウィンドウ**: 「ちょうど直近 N 時間 / N 日」を基準とした移動集計である。固定の暦時間（毎日 0 時リセット等）ではない。
- **集計値**: 完了したリクエストの応答に含まれた `total_tokens`（input + output）の合計に、処理中のリクエストの入力量の見積もり（仮計上）を足した値。仮計上は、リクエストの完了（成功・失敗・クライアントによる切断のいずれでも）時に実際の値に置き換わる。レート制限（429）の判定もこの値で行う。
- **Chat / Batch の分離**: `chat` には Chat Completions API・Completions API・Embeddings API の使用量が、`batch` には Batch 推論 API の使用量だけが含まれる。両者は独立に上限判定される。Web 検索（`web_search`）を使ったリクエストは、検索の往復を含む全ターンのトークンが計上される。
- **ウィンドウ幅の既定値**: 短期 3 時間、長期 7 日。実際の値はレスポンスの `window_hours` / `window_days` を参照すること（管理者の設定により変わる可能性がある）。

---

## 使用例

### curl

```bash
curl -s -H "Authorization: Bearer ${API_KEY}" \
  https://api.maas.mdx1.jp/v1/usage | jq .
```

### Python

```python
import os
import httpx

API_KEY = os.environ["API_KEY"]
BASE_URL = "https://api.maas.mdx1.jp"

resp = httpx.get(
    f"{BASE_URL}/v1/usage",
    headers={"Authorization": f"Bearer {API_KEY}"},
    timeout=10.0,
)
resp.raise_for_status()
data = resp.json()

chat_short = data["chat"]["short_window"]
print(
    f"Chat short ({chat_short['window_hours']}h): "
    f"{chat_short['used_tokens']} / {chat_short['limit_tokens']}"
)

batch_long = data["batch"]["long_window"]
print(
    f"Batch long ({batch_long['window_days']}d): "
    f"{batch_long['used_tokens']} / {batch_long['limit_tokens']}"
)
```

### バッチ投入前のチェック例

長期ウィンドウの残量が一定以上ある場合のみバッチを投入する、といった制御に利用できる。

```python
data = httpx.get(f"{BASE_URL}/v1/usage", headers=headers).json()
remaining = data["batch"]["long_window"]["remaining_tokens"]

if remaining >= 500_000:
    # バッチを投入する
    ...
else:
    print(f"Batch の長期ウィンドウ残量が不足: {remaining}")
```

---

## エラーレスポンス

### 401 Unauthorized

- **原因**: API キーが未指定、形式不正、または無効
- **レスポンス例**:

    ```json
    {
      "detail": "Invalid API key"
    }
    ```

- **対処法**:
    - `Authorization: Bearer <api-key>` ヘッダーが指定されているか確認する
    - API キーが有効か管理者に確認する

---

## 制限事項・注意事項

- **取得できるのは自分の API キーの使用量のみ**。他ユーザーの使用量は取得できない。
- **集計はリアルタイム**である。処理中のリクエストは入力量の見積もりで仮計上され、完了後（ストリーミングはストリーム終了後。クライアントが途中で切断した場合も含む）に実際のトークン数に置き換わる。
- **`used_tokens` の単位**: モデルごとの tokenizer で算出された値である。クライアント側で再計算した値とは多少ずれる可能性がある。
- **レートリミット超過時の挙動**: `/v1/usage` 自体にはトークンのウィンドウ上限はかからない（軽量な参照 API のため）。ただし、秒あたりのリクエスト数の上限（API キーごとに 60 リクエスト/秒など。[リクエスト数の上限](chat-completions.md#gateway-limits)）は他の API と共通にかかるので、短い間隔でのポーリングは避けること。Chat / Batch 側のレートリミット超過時は 429 が返る点に注意。詳細は以下を参照。
- **データベース障害時**: 使用量の記録・上限の判定に使うデータベースに障害があるときは、Chat / Batch 側のリクエストは受け付けずに 503 を返す（`Retry-After: 5`）。API キーの照合に使うデータベースに一時的に届かないときは、`/v1/usage` を含むすべての API が 503 と `Retry-After: 5`、本文 `{"detail": "Authentication backend temporarily unavailable. Please retry."}` を返す。

---

## 関連ドキュメント

- [即時応答 API](chat-completions.md) - Chat Completions API（Chat 用ウィンドウ上限超過時の挙動、[使用量の計上](chat-completions.md#accounting)）
- [埋め込み API](embeddings.md) - Embeddings API（使用量は `chat` に計上）
- [Completions API](completions.md) - テキスト補完（使用量は `chat` に計上）
- [Batch API](batch.md) - バッチ推論 API（Batch 用ウィンドウ上限超過時の挙動）
