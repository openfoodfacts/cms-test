---
title: "{{< fa wrench size=2x >}} API 及資料重用"
description: "6 個問題"
lang: en-gb
order: 12
category-level: 0
icon: wrench
---

{{< fa "wrench" size=3x >}}

## 說明中有否建議上載相片的理想尺寸？

這可能因國家而異，視乎網絡是否緩慢或費用高昂。寬度或高度超過 5000 像素的圖片大概不太有用。而如果你能以某種方式偵測到網絡緩慢，那麼即使是 2000 像素的圖片也很不錯（肯定比沒有圖片好！）

---

## 沒有條碼的食品怎麼辦？

Open Food Facts 只包含包裝食品的資訊。至於農產品（例如番茄或香蕉）及其他食品的平均數值，你可以改用官方的國家營養資料庫。

**注意：** 以下清單列出一些最重要的國家食品資料庫。如果你認為應把其他資料庫加入清單，請透過以下網址聯絡我們：[https://world.openfoodfacts.org/contact](https://world.openfoodfacts.org/contact)

**國家食品資料庫清單**

-

**澳洲** - FSANZ - NUTTAB 2006: [https://www.foodstandards.gov.au/media/documents/FSANZ%20Conf%20PostersNUTTAB.pdf](https://www.foodstandards.gov.au/media/documents/FSANZ%20Conf%20PostersNUTTAB.pdf)

-

**比利時** - NUBEL - 比利時食品成分資料: [https://www.internubel.be](https://www.internubel.be/)

-

**加拿大** - FCEN: [https://aliments-nutrition.canada.ca/cnf-fce/index-fra.jsp](https://aliments-nutrition.canada.ca/cnf-fce/index-fra.jsp)

-

**捷克** - 國家公共衞生研究所食品成分資料庫: [http://www.chpr.szu.cz/dbdata/foodcomp/nut2001.asp](http://www.chpr.szu.cz/dbdata/foodcomp/nut2001.asp)

-

**丹麥** - 丹麥食品成分資料庫: [https://frida.fooddata.dk/?lang=en](https://frida.fooddata.dk/?lang=en)

-

**愛沙尼亞** - 愛沙尼亞食品成分資料庫: [https://tka.nutridata.ee/en/](https://tka.nutridata.ee/en/)

-

**芬蘭** - 芬蘭食品成分資料庫 - FINELI: [https://fineli.fi/fineli/en/index](https://fineli.fi/fineli/en/index)

-

**法國** - CIQUAL: [https://www.anses.fr/en/search/site/Table%20ciqual](https://www.anses.fr/en/search/site/Table%20ciqual)

-

**德國** - Souci-Fachmann-Kraut 網上資料庫: [https://www.sfk.online/#/home](https://www.sfk.online/#/home) 或德國官方資料庫：Bundeslebensmittelschlüssel: [https://blsdb.de/](https://blsdb.de/)

-  **意大利** - Banca Dati di Composizione degli Alimenti CREA: [https://www.crea.gov.it/web/alimenti-e-nutrizione/banche-dati](https://www.crea.gov.it/web/alimenti-e-nutrizione/banche-dati)

-

**荷蘭** - 荷蘭食品成分資料庫: [https://www.rivm.nl/en/dutch-food-composition-database](https://www.rivm.nl/en/dutch-food-composition-database)

-

**挪威** - 挪威食品成分表 2006: [https://www.matvaretabellen.no/?language=en](https://www.matvaretabellen.no/?language=en)

-

**波蘭** - 食品成分表: [http://www.izz.waw.pl/en/?lang=en](http://www.izz.waw.pl/en/?lang=en)

-

**西班牙** - 西班牙食品成分資料庫 - BEDCA: [https://www.bedca.net/bdpub/index.php](https://www.bedca.net/bdpub/index.php)

-

**瑞士** - 瑞士食品成分資料庫: [https://www.naehrwertdaten.ch/de/](https://www.naehrwertdaten.ch/de/)

-

**英國** - 食品成分綜合資料集（CoFID）: [https://www.gov.uk/government/publications/composition-of-foods-integrated-dataset-cofid](https://www.gov.uk/government/publications/composition-of-foods-integrated-dataset-cofid)

-

**美國** - USDA: [https://ndb.nal.usda.gov/](https://ndb.nal.usda.gov/)

---

## 我可以用 API 搜尋準確的產品名稱嗎？

很遺憾，目前仍無法單憑產品名稱，透過 API 輕鬆而準確地搜尋。

不過，使用類別篩選可能有助令你的搜尋更精準。

---

## 我如何為我的項目存取／收集資料？

在 Open Food Facts 主頁的螢幕左上角，有一個捲動式選單。在選單底部，你會找到「進階搜尋」選項，可以點擊它。接下來就由你決定哪些準則對你的項目最相關。選好之後，捲動至頁面底部並點擊「下載結果」，即可下載所得的結果。

你也可以參閱：

- 我們的 API 說明：[ https://openfoodfacts.github.io/api-documentation/](https://openfoodfacts.github.io/api-documentation/)
- Open Food Facts 使用條款：[ ](https://world.openfoodfacts.org/terms-of-use)[https://world.openfoodfacts.org/terms-of-use](https://world.openfoodfacts.org/terms-of-use)
- 關於我們的資料：[ https://world.openfoodfacts.org/data](https://world.openfoodfacts.org/data)

---

## 使用 API 有條件限制嗎？

有關 API 使用的所有說明，都可在 [API 說明頁面](https://openfoodfacts.github.io/openfoodfacts-server/api/), 以下是簡要概述：

- Open Food Facts 資料庫以開放資料形式提供，採用 Open Database License（ODbL），法律詳情請參閱 [https://world.openfoodfacts.org/terms-of-use](https://world.openfoodfacts.org/terms-of-use) 兩項條件是署名及相同方式分享。如果你將 Open Food Facts 的資料與其他資料庫合併，ODbL 要求所得的資料庫亦必須以開放資料形式發佈。這亦意味著你只能將資料與允許此類再分發的來源合併。

- 進行 API 呼叫時，你必須**經常**使用自訂的 User-Agent 以識別你的應用程式。

- 每個 API 端點均設有速率限制。

---

## 我如何存取歷史資料？

目前我們不提供歷史資料傾印（JSONL、MongoDB、CSV）。

不過，對於個別產品，可以透過 API 或在產品頁面使用修訂版本，存取產品資料的舊版本。

每次更新產品時，都會建立一個新修訂版本（數字由 1 起遞增）。

例如，要取得此產品的第一個修訂版本（即第一個產品版本），請使用

[https://world.openfoodfacts.org/product/7623186089763/joghurt-baumnuss-migros?rev=1](https://world.openfoodfacts.org/product/7623186089763/joghurt-baumnuss-migros?rev=1).

同樣地，rev 參數亦可與 API 一起使用：

[https://world.openfoodfacts.org/api/v2/product/7623186089763?rev=1](https://world.openfoodfacts.org/api/v2/product/7623186089763?rev=1)

---

