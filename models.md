---
layout: page
title: 利用可能なモデル一覧
description: mdx-MaaS で利用できる生成AIモデル（LLM-jp-4.1、gpt-oss、Gemma 4、Qwen3.6、Qwen3.8、Qwen3-VL、DeepSeek-OCR-2、Mitra 翻訳）と埋め込みモデル（EmbeddingGemma 2）の一覧です。モデルごとの説明と、対応している API を掲載しています。
last_modified_at: 2026-11-29
---

mdx-MaaS の [即時応答 API](docs/chat-completions.md)、[Batch API](docs/batch.md)、[埋め込み API](docs/embeddings.md)、[Completions API](docs/completions.md) で利用できるモデルの一覧です。API を呼び出すときは、「モデル名」の値をそのまま `model` パラメータに指定してください。

{% include models-table.html %}

リストに含まれていないモデルで利用したいものがある場合は、[ユーザーポータル](index.md#model-requests) をご覧ください。

## モデルの説明 {#details}

{% include models-details.html %}
