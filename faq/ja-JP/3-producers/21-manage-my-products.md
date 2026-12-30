---
title: "{{< fa box size=2x >}} 製品の管理"
description: "16件の質問"
lang: en-gb
order: 21
category-level: 1
icon: box
---

{{< fa "box" size=3x >}}

## Open Food Facts のデータ品質はどのように保証されていますか？

**データの品質を継続的に高めるため、次の4つの柱に基づいて取り組んでいます：**

1. コミュニティは日々データや写真を追加しており、レビュアーたちが常に目を光らせています。

2. 製品情報の誤りを検出するため、論理ルールを設定しています。例：原材料の重量の合計が製品の総重量を上回る場合、異常として検出されます。ほかにも約50種類の品質チェックを用意しています。

3. 機械学習により、入力ミスのリスクを抑えています。当プロジェクトの技術により、コントリビューターが撮影した写真からテキストデータを抽出しています。

4. Santé Publique France の支援を受けて、生産者が自社製品のデータをまとめてアップロードし、コミュニティのコントリビューションを修正・補完できるポータルを開発しました。

---

## 製品を追加するにはどうすればよいですか？

製品をプラットフォームに追加するには、まずどの方法で進めるかを決める必要があります。方法は4つあります：

- **手動**：製品数が少ない場合は、Proプラットフォーム上で製品情報を1件ずつ手作業で作成することもできます。

- **スプレッドシートのインポート**：Open Food Facts が提供するスプレッドシートの[テンプレート](https://world.pro.openfoodfacts.org/cgi/generate_sample_import_file.pl)をダウンロードしたり、自社のITシステムから抽出したデータを Proプラットフォームに直接インポートしたりできます。

- **製品カタログのコネクター経由**。 EQUADIS、AGENA3000、BAYARD のサービスをご利用中であれば、ワンクリックで Open Food Facts にデータをアップロードできます。その他の PIM（Product Information Management）をご利用の場合は、producers@openfoodfacts.org までご連絡ください。

- **貴社と Open Food Facts の専用接続経由**。製品ポートフォリオが1000点を超える場合は、データ移行をスムーズにする専用コネクターの構築についてご相談いただけます。

詳しくは、[ユーザーガイド](https://blog.openfoodfacts.org/en/EN-Pro-Plateform-User-Guide.pdf) をダウンロードするか、[動画チュートリアル](https://www.youtube.com/playlist?list=PLjAH-USadsF3xgSVfUUBS4we3XBr-1r55) をご覧ください :-)

---

## 公開データベースへの製品情報の更新を自動化する方法はありますか？

はい。EQUADIS、AGENA3000、BAYARD の製品カタログを利用し、適切に設定すれば、インポートが自動的に行われ、Open Food Facts の製品データが更新されます。

→ 詳しくは、[ユーザーガイド](https://blog.openfoodfacts.org/en/EN-Pro-Plateform-User-Guide.pdf)をダウンロードするか、[動画チュートリアル](https://www.youtube.com/playlist?list=PLjAH-USadsF3xgSVfUUBS4we3XBr-1r55)をご覧ください :-)

---

## 追加できる製品数に上限はありますか？

上限はありません。プラットフォームには、ご希望の数の製品をアップロードできます。

---

## 販売終了した商品を削除することは可能ですか？

市場で販売されなくなった製品を削除したい場合は、製品情報の編集画面で「この製品は販売終了しました」にチェックを入れてください。

複数の製品を削除したい場合は、[ユーザーガイド](https://blog.openfoodfacts.org/en/EN-Pro-Platform-User-Guide.pdf) の18ページに記載されている手順に従うことをおすすめします。

また、ご不明な点がございましたら、producers@openfoodfacts.org までお問い合わせください。

製品がアーカイブされると、Open Food Facts には表示されなくなります。ただし、過去に販売された製品の履歴を残すため、データベースには引き続き保存されます。

---

## 企業からの情報は、プラットフォームにすでに掲載されている情報より優先されますか？

生産者が生産者アカウントで製品を登録すると、すでに製品情報が存在する場合は、既存の製品情報が補完されます。

生産者が登録した情報は常に優先されます。また、情報が入力されると、その製品を編集できるのは生産者本人のみになります。

プラットフォーム経由で送信されたデータが断片的な場合は、コミュニティがパッケージの記載から追加した情報で補完されることがあります。

---

## データはどのような形式で送信すればよいですか？

Open Food Facts では[テンプレート](https://world.pro.openfoodfacts.org/cgi/generate_sample_import_file.pl)を用意しています。

ただし、xlsx や csv など、どのスプレッドシート形式でもプラットフォームにインポートできます。  
アルゴリズムは、ファイル内の属性を Open Food Facts に存在する属性と自動で照合するように設計されています。照合の段階では、一部の項目を手動で調整する必要がある場合があるため、必ずダブルチェックしてください。

情報が複数のスプレッドシートに分かれている場合は、続けてインポートできます。形式が変わる場合は、照合を忘れないでください。

データがまだ社内の情報システムにない場合は、EQUADIS や AGENA3000 からのインポートに加えて、Excel ファイルもインポートできます。その場合は、画面から公開データベースへのエクスポートをリクエストするのを忘れないでください。

→ 詳しくは、[ユーザーガイド](https://blog.openfoodfacts.org/en/EN-Pro-Plateform-User-Guide.pdf)をダウンロードするか、[動画チュートリアル](https://www.youtube.com/playlist?list=PLjAH-USadsF3xgSVfUUBS4we3XBr-1r55)をご覧ください :-)

---

## どの製品カタログと連携していますか？

メーカーは現在、**Equadis**、**AGENA3000、BAYARD consulting** から、製品データや写真をリアルタイムで Open Food Facts に送信できます。

もちろん、配合見直しの提案をはじめ、プラットフォームのすべての機能もご利用いただけます。

EQUADIS の顧客の方は、[ブログ記事](https://blog.openfoodfacts.org/en/news/real-time-product-data-from-producers-on-open-food-facts-thanks-to-the-new-equadis-integration) で手順を確認できます。

AGENA3000（Product A3 PIM INDUSTRY）の顧客の方は、製品情報を送信する際に送信先として「Open Food Facts」を選択するだけです。詳しくはこちらの[ブログ記事](https://blog.openfoodfacts.org/en/news/share-your-product-data-in-1-click-with-the-new-agena3000-connector)をご覧ください。

その他の製品データカタログ（Salsify - 旧Alkemics、ConsoTrust、1worldSync、Akeneo、PIMWorks など）をご利用の場合は、 [producers@openfoodfacts.org](mailto:producers@openfoodfacts.org) までお知らせください。

→ 詳しくは、[ユーザーガイド](https://blog.openfoodfacts.org/en/EN-Pro-Plateform-User-Guide.pdf)をダウンロードするか、[動画チュートリアル](https://www.youtube.com/playlist?list=PLjAH-USadsF3xgSVfUUBS4we3XBr-1r55)をご覧ください :-)

---

## バーコードのない製品を Proプラットフォームから追加するにはどうすればよいですか？

バーコードのない製品は、サイトまたは生産者向けプラットフォームの左側の列にある「バーコードのない製品」ボタンから追加できます。その際、識別子が自動的に生成されます。

---

## 動物性製品、食品以外の製品、化粧品、その他の製品を Open Food Facts に統合できますか?

化粧品、動物用飼料、その他の製品向けに専用のプロジェクトも作成しています。それぞれ Open Beauty Facts、Open Pet Food Facts、Open Products Facts です。したがって、当社はお客様の製品を適切なプロジェクトにインポートできることを嬉しく思っています。

---

## 自社の製品データが Open Food Facts に掲載されている場合関連付けられている生産者アカウントを引き継いで管理することはできますか？

はい、もちろんです！会社のメールアドレスで Open Food Facts のアカウントを作成すると、紐付けられた生産者アカウントの管理権限を取得できます。登録の際に、フォームに記載されている組織名を明記すると、対応する生産者スペースにアクセスできるようになります。

本当に生産者であることを確認するため、簡単な認証の手続きが必要になります。

データを補完したり、画像を追加したり、Nutri-Score を改善するための自動提案を受け取ったりと、さまざまなことができます。これらはすべて、もちろん完全に無料です。 EQUADIS、AGENA3000、Bayard consulting などの外部の製品データ管理システムと連携することもできます。

→ 詳しくは、[ユーザーガイド](https://blog.openfoodfacts.org/en/EN-Pro-Plateform-User-Guide.pdf)をダウンロードするか、[動画チュートリアル](https://www.youtube.com/playlist?list=PLjAH-USadsF3xgSVfUUBS4we3XBr-1r55)をご覧いただくことをおすすめします :-)

---

## Open Food Facts のデータベースを利用している他のアプリに、生産者のデータが反映されるまでどのくらいかかりますか？

アプリによって異なります。大半のアプリは当プロジェクトの API を利用しているため、即時に反映されます。  
毎日のエクスポートを利用しているアプリでは、アプリ側で更新していれば翌日（D+1）に反映されます。

---

## 製品レコードからデータをインポートすると、既存の製品レコードは補完されますか、それとも上書きされますか？

製品はバーコードで識別しています。既存のレコードと同じバーコードのレコードをインポートすると、情報は統合されます。

原材料リストや栄養成分値（正しい値は1つだけ）などのデータは、生産者プラットフォームから送信されたデータで既存のデータが上書きされます。

ラベル・カテゴリー・ブランドなど（正しい値が複数あり得る）のデータは、情報が統合されます。公開プラットフォーム上のデータに誤りがある場合は、公開プラットフォームで製品シートを編集して、誤った値を削除できます。

→ 詳しくは、[ユーザーガイド](https://blog.openfoodfacts.org/en/EN-Pro-Plateform-User-Guide.pdf)をダウンロードするか、[動画チュートリアル](https://www.youtube.com/playlist?list=PLjAH-USadsF3xgSVfUUBS4we3XBr-1r55)をご覧いただくことをおすすめします :-)

---

## 原材料の順番は重要ですか？

原材料の順番は重要です。配合量の多い順に記載されています。原材料は、パッケージに記載されているとおりに入力するのが最適です。そのため、原材料の記載部分を撮影した写真を用意することもとても重要です。

---

## AGENA3000 からも画像を送信できますか？

画像は送信できますが、実際に自動で選択されるのはメイン画像のみです。ほかの画像は送信されても、原材料や栄養成分など向けに切り抜き・選択されることはありません。

---

## Proプラットフォームのチュートリアルはどこで見られますか？

Proプラットフォームのチュートリアルは、次の方法でご覧いただけます。

- Proプラットフォームから：[https://world.pro.openfoodfacts.org/](https://world.pro.openfoodfacts.org/)

- [YouTube](https://www.youtube.com/playlist?list=PLjAH-USadsF3xgSVfUUBS4we3XBr-1r55)で直接ご覧いただけます

→ [ユーザーガイド](https://blog.openfoodfacts.org/en/EN-Pro-Plateform-User-Guide.pdf)のダウンロードも可能です

---

