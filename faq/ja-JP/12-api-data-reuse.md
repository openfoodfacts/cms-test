---
title: "{{< fa wrench size=2x >}} APIとデータの再利用"
description: "6件の質問"
lang: en-gb
order: 12
category-level: 0
icon: wrench
---

{{< fa "wrench" size=3x >}}

## アップロードする写真の適切なサイズについて、ドキュメントのどこかに推奨事項はありますか？

ネットワークが遅い、または通信費が高い国では、状況が異なる場合があります。幅または高さが5000ピクセルを超える画像は、おそらくあまり有用ではありません。また、何らかの方法でネットワークが遅いと検知できる場合は、2000ピクセルの画像でも十分役立ちます（画像がないよりは確実に良いです！）。

---

## バーコードのない食品についてはどうですか？

Open Food Factsには、パッケージ入り食品の情報しか含まれていません。農産物（トマトやバナナなど）やその他の食品の平均値については、各国の公式な栄養成分データベースのいずれかを代わりに利用できます。

**注：** 以下のリストには、各国の主要な食品データベースをいくつか掲載しています。リストに加えるべきデータベースがあれば、[https://world.openfoodfacts.org/contact](https://world.openfoodfacts.org/contact) までお知らせください。

**各国の食品データベース一覧**

-

**オーストラリア** - FSANZ - NUTTAB 2006：[https://www.foodstandards.gov.au/media/documents/FSANZ%20Conf%20PostersNUTTAB.pdf](https://www.foodstandards.gov.au/media/documents/FSANZ%20Conf%20PostersNUTTAB.pdf)

-

**ベルギー** - NUBEL - ベルギー食品成分データ：[https://www.internubel.be](https://www.internubel.be/)

-

**カナダ** - FCEN：[https://aliments-nutrition.canada.ca/cnf-fce/index-fra.jsp](https://aliments-nutrition.canada.ca/cnf-fce/index-fra.jsp)

-

**チェコ共和国** - 国立公衆衛生研究所の食品成分データベース：[http://www.chpr.szu.cz/dbdata/foodcomp/nut2001.asp](http://www.chpr.szu.cz/dbdata/foodcomp/nut2001.asp)

-

**デンマーク** - デンマーク食品成分データバンク：[https://frida.fooddata.dk/?lang=en](https://frida.fooddata.dk/?lang=en)

-

**エストニア** - エストニア食品成分データベース：[https://tka.nutridata.ee/en/](https://tka.nutridata.ee/en/)

-

**フィンランド** - フィンランド食品成分データベース - FINELI：[https://fineli.fi/fineli/en/index](https://fineli.fi/fineli/en/index)

-

**フランス** - CIQUAL：[https://www.anses.fr/en/search/site/Table%20ciqual](https://www.anses.fr/en/search/site/Table%20ciqual)

-

**ドイツ** - Souci-Fachmann-Kraut オンラインデータベース：[https://www.sfk.online/#/home](https://www.sfk.online/#/home)、またはドイツの公式データベース Bundeslebensmittelschlüssel：[https://blsdb.de/](https://blsdb.de/)

- **イタリア** - CREA 食品成分データバンク（Banca Dati di Composizione degli Alimenti）：[https://www.crea.gov.it/web/alimenti-e-nutrizione/banche-dati](https://www.crea.gov.it/web/alimenti-e-nutrizione/banche-dati)

-

**オランダ** - オランダ食品成分データベース：[https://www.rivm.nl/en/dutch-food-composition-database](https://www.rivm.nl/en/dutch-food-composition-database)

-

**ノルウェー** - ノルウェー食品成分表 2006：[https://www.matvaretabellen.no/?language=en](https://www.matvaretabellen.no/?language=en)

-

**ポーランド** - 食品成分表：[http://www.izz.waw.pl/en/?lang=en](http://www.izz.waw.pl/en/?lang=en)

-

**スペイン** - スペイン食品成分データベース - BEDCA：[https://www.bedca.net/bdpub/index.php](https://www.bedca.net/bdpub/index.php)

-

**スイス** - スイス食品成分データベース：[https://www.naehrwertdaten.ch/de/](https://www.naehrwertdaten.ch/de/)

-

**イギリス** - 食品成分統合データセット（CoFID）：[https://www.gov.uk/government/publications/composition-of-foods-integrated-dataset-cofid](https://www.gov.uk/government/publications/composition-of-foods-integrated-dataset-cofid)

-

**アメリカ** - USDA：[https://ndb.nal.usda.gov/](https://ndb.nal.usda.gov/)

---

## API で製品名を正確に検索できますか？

残念ながら、現時点では API で製品名だけを対象に正確に検索するのはまだ簡単ではありません。

ただし、カテゴリーで絞り込むと、検索の精度を高められる場合があります。

---

## プロジェクトで使うデータにアクセスしたり収集したりするにはどうすればよいですか？

Open Food Facts のメインページでは、画面左上にスクロール式のメニューがあります。その一番下に「高度な検索」オプションがあるので、クリックしてください。あとは、プロジェクトに最も適した条件を選んでください。条件を選んだら、ページの一番下までスクロールして「結果をダウンロード」をクリックすると、検索結果をダウンロードできます。

以下もあわせてご覧ください：

- API ドキュメント：[ https://openfoodfacts.github.io/api-documentation/](https://openfoodfacts.github.io/api-documentation/)
- Open Food Facts の利用規約：[ ](https://world.openfoodfacts.org/terms-of-use)[https://world.openfoodfacts.org/terms-of-use](https://world.openfoodfacts.org/terms-of-use)
- データについて：[ https://world.openfoodfacts.org/data](https://world.openfoodfacts.org/data)

---

## API を利用する際の条件はありますか？

API の利用方法に関するドキュメントはすべて [API ドキュメントのページ](https://openfoodfacts.github.io/openfoodfacts-server/api/) にまとまっていますが、ここでは要点を簡単に紹介します：

- Open Food Facts のデータベースは、オープンデータベース・ライセンス（ODbL）に基づくオープンデータとして公開されています。法的な詳細は [https://world.openfoodfacts.org/terms-of-use](https://world.openfoodfacts.org/terms-of-use) をご覧ください。条件は2つ、「出典の明記（attribution）」と「同一条件での共有（share-alike）」です。 Open Food Facts のデータを他のデータベースと組み合わせる場合、ODbL の定めにより、その結果できあがるデータベースもオープンデータとして公開する必要があります。また、そのような再配布が認められているデータソースとしか組み合わせられないという意味でもあります。

- API を呼び出す際は、アプリを識別するために **必ず** 独自の User-Agent を使用してください。

- API エンドポイントごとにレート制限が設けられています。

---

## 履歴データにはどうすればアクセスできますか？

現在、履歴データのダンプ（JSONL、MongoDB、CSV）は提供していません。

ただし、個々の製品については、API を使うか、製品ページのリビジョンから、過去のバージョンの製品データにアクセスできます。

製品が更新されるたびに、新しいリビジョン（1から始まる増加する番号）が作成されます。

たとえば、この製品の最初のリビジョン（＝最初の製品バージョン）を取得するには、次の URL を使用します：

[https://world.openfoodfacts.org/product/7623186089763/joghurt-baumnuss-migros?rev=1](https://world.openfoodfacts.org/product/7623186089763/joghurt-baumnuss-migros?rev=1).

同様に、API でも rev パラメーターを使用できます：

[https://world.openfoodfacts.org/api/v2/product/7623186089763?rev=1](https://world.openfoodfacts.org/api/v2/product/7623186089763?rev=1)

---

