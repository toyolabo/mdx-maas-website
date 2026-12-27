---
layout: home
title: mdx-MaaS ユーザーポータル
description: 生成AIモデルを安全かつ効率的に活用するための推論基盤 mdx-MaaS のユーザーポータルです。
last_modified_at: 2026-12-27
---

<div class="site-notice" markdown="1">

## サービス停止のお知らせ（2027年1月下旬まで） {#service-suspension}

mdx-MaaS は、クラウド基盤 mdx で発生した外部からの不正アクセスを受け、2026年12月9日より全サービス（API および Chat UI）を予防的に停止しています。

mdx の復旧スケジュールに合わせ、mdx-MaaS 側でもセキュリティ対策として構成の見直しと点検を実施するため、2027年1月下旬まで停止を継続する予定です。

ご不便をおかけし、誠に申し訳ございません。

- **停止期間**: 2026年12月9日 〜 2027年1月下旬
- **対象**: 全サービス（API および Chat UI）
- **再開時の提供範囲**: API のみ
- **Chat UI**: 当面の間、休止します。再開は、今後のニーズやセキュリティ対策の状況を踏まえて検討します。

不正アクセスの詳細は、[mdx のお知らせ](https://www.u-tokyo.ac.jp/focus/ja/articles/z0310_00005.html)をご覧ください。

</div>

## mdx-MaaSについて {#about}

研究や教育の場における生成AIモデルの活用ニーズが高まっています。一方で、学術機関において実際に運用するには、一般の商用サービスを利用するには入力データやプロンプトについてのリスクがあり、オープンソースモデルを利用するにはそれを動作させる計算資源の確保が難しく、いずれもハードルが高いのが現状です。

そこで、学術機関が生成AIモデルを安全かつ効率的に活用するための推論基盤として **mdx-MaaS (Model as a Service)** を構築しました。mdx-MaaS では、研究・開発で柔軟に活用できる **API エンドポイント** を主軸に提供しています。GUI が必要な用途向けの **チャットサービス（Chat UI）** は、当面の間、休止しています（[チャットサービス利用案内](chat.md)）。

mdx-MaaS は、[東京大学大学院 情報理工学系研究科/情報基盤センター 鈴村豊太郎研究室](https://sites.google.com/view/toyolab/home) が構築・運用しています。

詳細は、以下の [AXIES2025 発表資料（論文・スライド）](https://axies.secretari.jp/conf2025/) と [データ活用社会創成シンポジウム2025 発表動画](https://sites.google.com/g.ecc.u-tokyo.ac.jp/dp-sympo2025/) をご覧ください。

- [論文](https://drive.google.com/file/d/151shJavtk3e-55UC1fzvgb-XB2l-Db_T/view)
- [スライド](https://drive.google.com/file/d/1cWIeq-XuBai13iGTUC8tzGnkfuxjaYOE/view)
- [動画](https://www.dropbox.com/scl/fi/7dy12dgkwmbnpf69g6xeu/8-2_.mp4?rlkey=876ra71w0m744b62pi7f22qxh&e=2&st=jm78xq7s&dl=0)

> ※ [mdx](https://mdx.jp/mdx1/) は、データ活用社会創成プラットフォーム協働事業体の構成機関が運用し、研究環境を用途に合わせてオンデマンドで短時間に構築・拡張・融合できる、データ収集・集積・解析のためのプラットフォームを提供しています。

---

## API エンドポイントの主な用途 {#use-cases}

mdx-MaaS の API エンドポイントは、次のような用途に適しています。

- プログラムから呼び出したい
- バッチ処理で大量にリクエストを処理したい
- 自前で UI を構築したい

---

## β版テストユーザー登録 {#beta}

mdx-MaaS の β 版のテストユーザーを募集します。

サービスの本提供開始に向けて実環境での機能の検証と改善を目的としたもので、数回に分けて実施します。テスト期間は **無料** です。

### ⚠️ β版利用にあたっての免責事項 {#disclaimer}

本サービスは β 版であり、以下の点を予めご了承のうえご利用ください。

- 同時利用者が多い時間帯は **応答が遅くなる / 一時的に利用できない** ことがあります。
- サービスが予告なく停止・再起動される場合があります。
- 毎日深夜と早朝はメンテナンスのためサービスを停止します。
- β版期間中に発生したいかなる損害についても、運営事務局は責任を負いかねます。

### 申請から利用開始まで {#application-process}

ご希望の方は、下記の申請フォームに記入してください。事務局にて確認の上、ご利用いただける方にはサービスのリリース以降に個別にご連絡します。
なお、申請内容の確認およびアカウント発行には、通常 1 週間〜10 日程度のお時間をいただきます。
アカウント発行時に事務局より API キーをメールでお送りします。
アカウント発行については、サーバーの負荷状況などを鑑みながら **先着順** に随時対応していきますが、もし応募者数が想定発行数の上限を超えた場合、空きが出るまで利用開始をお待ちいただくこともあります。また、できる限り多くの方に β 版テストにご参加いただき実運用での課題を集めるため、**長期間利用されていないアカウントは停止することもあります**。

### 申請フォーム {#application-form}

- [API エンドポイント利用申請フォーム](https://docs.google.com/forms/d/e/1FAIpQLScDqbndNBzXhvyCXLAfqwDvwuAu4z_cnbZ6vo6xxzJz7cwm2A/viewform?usp=dialog)

### 💬 登録後のサポート {#support}

mdx-MaaS では、運営事務局および他のテストユーザーと連絡が取れる **Slack ワークスペース** を運用しています。

参加をご希望の方は、利用申請フォームの「ユーザーコミュニティへの参加希望」で「希望します」を選択してください（申請時に選択いただくのがおすすめです）。すでに申請済みで選択されなかった方は、[問い合わせ先](#contact)までお問い合わせください。

すべてのユーザーは mdx-MaaS の [利用規約](https://drive.google.com/file/d/1Wc6LHwRGLGFkuJ-A_5EnEWv7Alqvd7Ex/view) 及び [個人情報保護方針](https://drive.google.com/file/d/1fc1h7hFzAqRkY8Hnbd-PTBrWWVJI68mX/view) に加え、mdx の [利用規約](https://mdx.jp/wp-content/uploads/2023/04/jp_teams-of-service_20230323.pdf) 及び [個人情報保護方針](https://mdx.jp/wp-content/uploads/2022/12/privacy-policy_20221128.pdf) に同意したものと見なします。

### 利用開始までの流れ {#getting-started}

![API 利用開始までの流れ（申請フォーム記入 → 事務局が確認 → API キーをメール送付）](assets/images/api.png)

1. 利用者: [API エンドポイント利用申請フォーム](#application-form) を記入する
2. mdx-MaaS 運営事務局: 申請内容を確認する
3. mdx-MaaS 運営事務局: API キーをメールで送付する
4. 利用者: API の利用を開始する

---

## API エンドポイント {#api-endpoints}

モデルを API から利用するためのエンドポイントを提供します。提供する API には以下の 3 種類があり、それぞれ対応しているモデルが異なります。

※ API のベース URL や認証方法（API キーの指定方法）は、下記の各ドキュメント内に記載しています。

※ 2027 年 1 月の再開以降、API のリクエストには新しい入力のルール（受け付けるパラメータの許可リストと上限、画像・動画・音声の base64 指定、使用量の計上方法、秒あたりのリクエスト数の上限など）が適用されます。再開前に、下記の各ドキュメントに追記した再開後の変更点（「再開後のリクエストの受け付け方」など）をご確認ください。

### 即時応答 API {#chat-completions-api}

リクエストを送信すると、モデルの推論結果をリアルタイムで返します。**対話的な用途やリアルタイム処理**に適しています。

なお、計算資源を有効に使うため、アクセスがないときはモデルと計算ノードを停止しています。そのため、しばらく利用がなかったモデルへの最初のリクエストは、起動を待つことになり、応答までに **15〜20 分程度** かかることがあります。起動後は通常の応答速度でご利用いただけます。

> ⚠️ **クライアント側のタイムアウトは 30 分程度に設定することを推奨します。** 既定のタイムアウトが短いクライアントでは、起動を待っている間に接続が切れることがあります（例: OpenAI Python ライブラリの既定は 10 分）。

OpenAI Python ライブラリでは、`timeout` を秒で指定します。

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.maas.mdx1.jp/v1",
    api_key="your-api-key-here",
    timeout=1800,  # 30 分
)
```

- 使い方のドキュメント

  [即時応答 API（Chat Completions API）の使い方](docs/chat-completions.md)

- 使い方の解説記事 (Zenn)

  [mdx MaaSのAPIでLLM-jp-4を使う 第0回：準備](https://zenn.dev/suzumura_lab/articles/d56a1805bd7efd)

  [mdx MaaSのAPIでLLM-jp-4を使う 第1回：APIの呼び出しと回答の取り出し](https://zenn.dev/suzumura_lab/articles/50b62687aa9205)

### Batch API {#batch-api}

複数のリクエストをまとめてファイルとして投入し、バックグラウンドで非同期処理します。大量テキストの分類・翻訳・要約など、まとめて処理したい用途に適しています。処理完了後に結果ファイルを取得する形で利用します。しばらく利用がなかったモデルでは、処理の開始までに 15〜20 分程度かかることがあります。

- 使い方のドキュメント

  [Batch API（バッチ推論）の使い方](docs/batch.md)

### 埋め込み API {#embeddings-api}

テキストを、意味の近さを計算できる数値のベクトル（埋め込み）に変換します。**意味検索や RAG（検索拡張生成）、分類・クラスタリング**などに適しています。埋め込み専用のモデルで利用します。しばらく利用がなかったモデルでは、最初の応答までに 15〜20 分程度かかることがあります。

- 使い方のドキュメント

  [埋め込み API（Embeddings API）の使い方](docs/embeddings.md)

### Completions API {#completions-api}

学習時プロンプトの続きを生成します。Mitra 翻訳など、チャット形式ではなくテキスト補完として使うモデル向けです。しばらく利用がなかったモデルでは、最初の応答までに 15〜20 分程度かかることがあります。

- 使い方のドキュメント

  [Completions API の使い方](docs/completions.md)

### 使用量の確認 {#usage-api}

API キーごとのトークンの使用量・上限・残量を、即時応答 API と Batch API のそれぞれについて確認できます。

- 使い方のドキュメント

  [使用量確認 API（Usage API）の使い方](docs/usage.md)

> 環境設定やプログラムの作成など必要な作業はすべてユーザー自身が行うものとし、個別のサポートは行いません。また、公平な利用のため、利用状況により 1 ユーザーあたりのトークン数やコール回数に一定のルールを設ける可能性があります。

---

## 現在利用可能なモデル {#models}

現在、以下のモデルを利用できます。モデルごとの説明は [利用可能なモデル一覧](models.md) をご覧ください。

{% include models-table.html %}

### 利用したいモデルのリクエストについて {#model-requests}

ご利用いただけるモデルは **随時追加していく予定** です。 リストに含まれていないモデルで利用したいものがある場合は、Slack（アカウント発行済みの方）または事務局メールアドレスまでご連絡ください。利用状況・計算資源を踏まえて追加可否を検討いたします。

---

## FAQ {#faq}

<details markdown="1">
<summary>Q. どのようにユーザー登録を申請したらよいですか？</summary>

現在、β 版テストユーザーを募集しています。[β 版テストユーザー登録](#beta) を参照してください。

すべてのユーザーは mdx-MaaS の [利用規約](https://drive.google.com/file/d/1Wc6LHwRGLGFkuJ-A_5EnEWv7Alqvd7Ex/view) 及び [個人情報保護方針](https://drive.google.com/file/d/1fc1h7hFzAqRkY8Hnbd-PTBrWWVJI68mX/view) に加え、mdx の [利用規約](https://mdx.jp/wp-content/uploads/2023/04/jp_teams-of-service_20230323.pdf) 及び [個人情報保護方針](https://mdx.jp/wp-content/uploads/2022/12/privacy-policy_20221128.pdf) に同意したものと見なします。

</details>

<details markdown="1">
<summary>Q. いつから利用できますか？</summary>

サービスの本提供開始の時期は未定です。

</details>

<details markdown="1">
<summary>Q. 利用料金はいくらですか？</summary>

β 版テストユーザーは **無料** です。

サービスの本提供開始後はニーズに合わせた料金体系を検討する予定です。

</details>

<details markdown="1">
<summary>Q. チャットサービス（GUI）を利用したいのですが？</summary>

ブラウザー上で対話的に使えるチャットサービス（Chat UI）は、2026年12月9日より **当面の間、休止しています**。2027年1月下旬に予定しているサービスの再開は API のみが対象で、チャットサービスは再開後も休止を継続します。利用申請の受付も停止しています。

mdx-MaaS のご利用には、プログラムから呼び出す [API エンドポイント](#api-endpoints) をお使いください。利用申請の手順は [β版テストユーザー登録](#beta) をご覧ください。

チャットサービスの再開の可否と時期は、今後のニーズやセキュリティ対策の状況を踏まえて検討し、決まり次第 [アップデート履歴](updates.md) でお知らせします。休止中の案内は [チャットサービス利用案内](chat.md)・[チャットサービス利用案内（学認ユーザー向け）](chat-gakunin.md) に掲載しています。

</details>

<details markdown="1">
<summary>Q. API エンドポイントを利用できません。</summary>

- API キーの値が正しいか確認してください。
- 利用しているネットワークのファイヤーウォールとアンチウイルスソフトの設定で、API エンドポイントへの通信を許可しているか確認してください。
- 利用しているネットワークを管理する IT 担当部門にご相談ください。

</details>

<details markdown="1">
<summary>Q. リクエストの応答が返ってこない / タイムアウトします。</summary>

アクセスがないときはモデルと計算ノードを停止しているため、しばらく利用がなかったモデルは、最初の応答までに **15〜20 分程度** かかることがあります。

クライアント側のタイムアウトを **30 分程度** に設定して、再度お試しください。設定方法は [即時応答 API](#chat-completions-api) を参照してください。

</details>

---

## 問い合わせ先 {#contact}

FAQ 以外の内容については mdx-MaaS 事務局までお問い合わせください。

### アカウント発行済みの方

**Slack** からお問い合わせください。

### アカウント未発行の方 / Slack に未参加の方

以下のメールアドレスまでご連絡ください。

- メール: [mdx-maas-support@mail.mdx.jp](mailto:mdx-maas-support@mail.mdx.jp)

なお、mdx-MaaS 以外に関するお問い合わせには一切対応しません。

※ mdx 本体の事務局では mdx-MaaS に関するお問い合わせには対応できませんので、必ず上記の連絡先にご連絡ください。

### アカウント削除 {#account-deletion}

アカウントの削除をご希望の方は、以下のフォームに記入をお願いいたします。

[アカウント削除申請フォーム](https://docs.google.com/forms/d/e/1FAIpQLSfrO7QXelXHtDJQiqHGImtcww2PkU31Y2l0-n3709DLeUPIGA/viewform?usp=dialog)
