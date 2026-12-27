---
layout: page
title: アップデート履歴
description: mdx-MaaS のサービスおよび本サイトの更新情報を掲載します。
last_modified_at: 2026-12-27
---

mdx-MaaS のサービスおよび本サイトの更新情報を掲載します。

<!--
  新しい項目は一番上に追加してください。書式:

  ## YYYY年M月D日
  - 更新内容を書く
-->

## 2026年12月27日

- チャットサービス（Chat UI）の休止にともない、[チャットサービス利用案内](chat.md) と [チャットサービス利用案内（学認ユーザー向け）](chat-gakunin.md) を休止のお知らせに変更しました。チャットサービスの利用申請の受付は停止しています。
- 2027 年 1 月の再開以降に API へ適用される入力のルール（受け付けるパラメータの許可リストと上限、画像・動画・音声の base64 指定、使用量の計上方法、秒あたりのリクエスト数の上限、Batch API のファイル削除と保存量の上限、Anthropic Messages API 互換エンドポイントの制限）を、[即時応答 API](docs/chat-completions.md)、[Completions API](docs/completions.md)、[埋め込み API](docs/embeddings.md)、[Batch API](docs/batch.md) の使い方のドキュメントに追記しました。[使用量確認 API](docs/usage.md) の説明も、計上方法の変更に合わせて更新しました。

## 2026年12月25日

- クラウド基盤 mdx で発生した外部からの不正アクセスを受け、2026年12月9日より全サービス（API および Chat UI）を予防的に停止しています。mdx の復旧スケジュールに合わせ、2027年1月下旬まで停止を継続する予定です。再開時の提供範囲は API のみで、Chat UI は当面の間休止します。詳細は [サービス停止のお知らせ](index.md#service-suspension) をご覧ください。
- [即時応答 API](docs/chat-completions.md) と [Batch API](docs/batch.md) の使い方のドキュメントに、Web 検索（`web_search` ツール）の使い方と、API キーごとの同時リクエスト数の上限を追記しました。

## 2026年12月2日

- [利用可能なモデル一覧](models.md) に、各モデルの利用条件（ライセンス）を掲示しました。利用規約第3条第3項の掲示です。Mitra 翻訳モデルには [Gemma Terms of Use](https://gemma.ai/resources/terms/) と [Gemma Prohibited Use Policy](https://gemma.ai/resources/prohibited-use/) を明示しています。
- サンスクリット翻訳向けモデルを追加しました。ベースの **gemma-2-mitra-it**（`buddhist-nlp/gemma-2-mitra-it`）と、LoRA の **mitra-samhita-translation**（`yzk/mitra-samhita-translation`）、**gemma-2-mitra-it-rigveda-translation-jb-commentary**（`yzk/gemma-2-mitra-it-rigveda-translation-jb-commentary`）です。いずれも **Completions API**（`POST /v1/completions`）専用で、学習時プロンプト全文を `prompt` に入れます。即時応答 API・チャットサービスでは使えません。使い方は [Completions API の使い方](docs/completions.md) を、モデルの説明は [利用可能なモデル一覧](models.md) をご覧ください。

## 2026年11月28日

- 新しいモデル **Qwen3-VL-8B-Instruct** を追加しました。即時応答 API とチャットサービスで利用できます。API でモデル名に `Qwen/Qwen3-VL-8B-Instruct` を指定してください。テキスト・画像・動画入力に対応しています。詳細は [利用可能なモデル一覧](models.md) と [Qwen3-VL-8B-Instruct（Hugging Face）](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct) をご覧ください。
- 新しく **埋め込み API**（OpenAI 互換の Embeddings API、`POST /v1/embeddings`）と、埋め込みモデル **EmbeddingGemma 2**（`google/embeddinggemma-2`）を追加しました。テキストをベクトルに変換して、意味検索・RAG・分類などに使えます。使い方は [埋め込み API（Embeddings API）の使い方](docs/embeddings.md) を、モデルの説明は [利用可能なモデル一覧](models.md) をご覧ください。

## 2026年11月27日

- 学認（GakuNin）のアカウントでチャットサービスを利用する方向けの案内を、Google Sites の「学認ユーザー向けポータルサイト」から本サイトの [チャットサービス利用案内（学認ユーザー向け）](chat-gakunin.md) に移しました。

## 2026年11月21日

- 新しいモデル **Qwen3.8-27B** を追加しました。即時応答 API とチャットサービスで利用できます。API でモデル名に `Qwen/Qwen3.8-27B` または `Qwen/Qwen3.8-27B-FP8`（FP8 量子化版）を指定してください。いずれもツール呼び出し（function calling）に対応しています。詳細は [利用可能なモデル一覧](models.md) と [Qwen3.8-27B（Hugging Face）](https://huggingface.co/Qwen/Qwen3.8-27B) をご覧ください。

## 2026年11月19日

- API の使い方のドキュメント（[即時応答 API](docs/chat-completions.md)、[Batch API](docs/batch.md)、[使用量確認 API](docs/usage.md)）を、本サイトで公開しました。
- 利用可能なモデルの一覧を、Google スプレッドシートから本サイトの [利用可能なモデル一覧](models.md) に移しました。

## 2026年10月31日

- アクセスがないときはモデルと計算ノードを停止する運用に変更しました。しばらく利用がなかったモデルは、最初の応答までに 15〜20 分程度かかることがあります。API をご利用の方は、クライアント側のタイムアウトを 30 分程度に設定することを推奨します。

## 2026年10月16日

- 提供モデルを llm-jp-4 から llm-jp-4.1 にアップグレードしました。llm-jp-4 は利用できなくなりましたので、API でモデル名に `llm-jp-4` を指定している場合は `llm-jp-4.1` に変更してください。モデルの詳細は [LLM-jp-4.1 モデルの公開（LLM-jp ブログ）](https://llm-jp.nii.ac.jp/blog/llm-jp-4-1/) をご覧ください。

## 2026年8月3日

- mdx-MaaS ユーザーポータルを公開しました。
