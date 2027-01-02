---
layout: page
title: 利用可能なモデル一覧
description: mdx-MaaS で利用できる生成AIモデル（LLM-jp-4.1、gpt-oss、Gemma 4、Qwen3.6、Qwen3.8、Qwen3-VL、DeepSeek-OCR-2、Mitra 翻訳）と埋め込みモデル（EmbeddingGemma 2）の一覧です。モデルごとの説明と、対応している API を掲載しています。
last_modified_at: 2026-12-27
---

mdx-MaaS の [即時応答 API](docs/chat-completions.md)、[Batch API](docs/batch.md)、[埋め込み API](docs/embeddings.md)、[Completions API](docs/completions.md) で利用できるモデルの一覧です。API を呼び出すときは、「モデル名」の値をそのまま `model` パラメータに指定してください。

{% include models-table.html %}

画像・動画入力に対応したモデル（Gemma 4、Qwen3.6、Qwen3.8、Qwen3-VL、DeepSeek-OCR-2）に画像や動画を送るときは、URL ではなく **base64 の data URL**（`data:image/png;base64,...`）で本文に含めてください。2027 年 1 月の再開以降、`http://`・`https://` の URL は受け付けません。1 リクエストに添付できる画像の数は、OCR 向けのモデル（DeepSeek-OCR-2）は 1 個、その他は 4 個までで、1 個あたりデコード後 10 MiB までです。送り方は [即時応答 API の「画像を送る」](docs/chat-completions.md#images) をご覧ください。

リストに含まれていないモデルで利用したいものがある場合は、[ユーザーポータル](index.md#model-requests) をご覧ください。

## 第三者AIモデルの利用条件 {#model-terms}

各モデルの利用条件（ライセンスおよび利用禁止事項）は、下の「モデルの説明」に掲示します。mdx-MaaS の[利用規約](https://drive.google.com/file/d/1Wc6LHwRGLGFkuJ-A_5EnEWv7Alqvd7Ex/view)第3条第3項により、利用者は掲示された条件にしたがって本サービスを利用するものとします。Gemma Terms of Use が適用されるモデルでは、同 Terms と [Gemma Prohibited Use Policy](https://gemma.ai/resources/prohibited-use/) へのリンクが、Agreement の写しおよび利用制限の通知に相当します。

## モデルの説明 {#details}

{% include models-details.html %}
