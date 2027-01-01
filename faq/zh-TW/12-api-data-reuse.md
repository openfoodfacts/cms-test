---
title: "{{< fa wrench size=2x >}} API 與資料再利用"
description: "6 個問題"
lang: en-gb
order: 12
category-level: 0
icon: wrench
---

{{< fa "wrench" size=3x >}}

## 文件中是否有任何建議，說明上傳照片的理想尺寸是多少？

這可能因國家而異，例如網路速度較慢或費用較高。寬度或高度超過 5000 像素的圖片，大概不太實用。如果你能以某種方式偵測到網路很慢，那麼即使是 2000 像素的圖片也很棒（絕對比沒有圖片好！）

---

## 沒有條碼的食品怎麼辦？

Open Food Facts 只收錄包裝食品的資訊。至於農產品（例如番茄或香蕉）和其他食品的平均數值，則可以改用各國的官方營養資料庫。

**注意：** 以下清單列出一些最重要的國家食品資料庫。如果你認為清單中應加入其他資料庫，請透過以下方式聯絡我們：[https://world.openfoodfacts.org/contact](https://world.openfoodfacts.org/contact)

**國家食品資料庫清單**

-

**澳洲** - FSANZ - NUTTAB 2006：[https://www.foodstandards.gov.au/media/documents/FSANZ%20Conf%20PostersNUTTAB.pdf](https://www.foodstandards.gov.au/media/documents/FSANZ%20Conf%20PostersNUTTAB.pdf)

-

**比利時** - NUBEL - 比利時食品成分資料：[https://www.internubel.be](https://www.internubel.be/)

-

**加拿大** - FCEN：[https://aliments-nutrition.canada.ca/cnf-fce/index-fra.jsp](https://aliments-nutrition.canada.ca/cnf-fce/index-fra.jsp)

-

**捷克** - 國家公共衛生研究所食品成分資料庫：[http://www.chpr.szu.cz/dbdata/foodcomp/nut2001.asp](http://www.chpr.szu.cz/dbdata/foodcomp/nut2001.asp)

-

**丹麥** - 丹麥食品成分資料庫：[https://frida.fooddata.dk/?lang=en](https://frida.fooddata.dk/?lang=en)

-

**愛沙尼亞** - 愛沙尼亞食品成分資料庫：[https://tka.nutridata.ee/en/](https://tka.nutridata.ee/en/)

-

**芬蘭** - 芬蘭食品成分資料庫 - FINELI：[https://fineli.fi/fineli/en/index](https://fineli.fi/fineli/en/index)

-

**法國** - CIQUAL：[https://www.anses.fr/en/search/site/Table%20ciqual](https://www.anses.fr/en/search/site/Table%20ciqual)

-

**德國** - Souci-Fachmann-Kraut 線上資料庫：[https://www.sfk.online/#/home](https://www.sfk.online/#/home)，或德國官方資料庫 Bundeslebensmittelschlüssel：[https://blsdb.de/](https://blsdb.de/)

-  **義大利** - Banca Dati di Composizione degli Alimenti CREA：[https://www.crea.gov.it/web/alimenti-e-nutrizione/banche-dati](https://www.crea.gov.it/web/alimenti-e-nutrizione/banche-dati)

-

**荷蘭** - 荷蘭食品成分資料庫：[https://www.rivm.nl/en/dutch-food-composition-database](https://www.rivm.nl/en/dutch-food-composition-database)

-

**挪威** - 挪威食品成分表 2006：[https://www.matvaretabellen.no/?language=en](https://www.matvaretabellen.no/?language=en)

-

**波蘭** - 食品成分表：[http://www.izz.waw.pl/en/?lang=en](http://www.izz.waw.pl/en/?lang=en)

-

**西班牙** - 西班牙食品成分資料庫 - BEDCA：[https://www.bedca.net/bdpub/index.php](https://www.bedca.net/bdpub/index.php)

-

**瑞士** - 瑞士食品成分資料庫：[https://www.naehrwertdaten.ch/de/](https://www.naehrwertdaten.ch/de/)

-

**英國** - 食品成分整合資料集（CoFID）：[https://www.gov.uk/government/publications/composition-of-foods-integrated-dataset-cofid](https://www.gov.uk/government/publications/composition-of-foods-integrated-dataset-cofid)

-

**美國** - USDA：[https://ndb.nal.usda.gov/](https://ndb.nal.usda.gov/)

---

## 我可以透過 API 搜尋精確的產品名稱嗎？

很遺憾，目前還無法透過 API 輕鬆又精確地只依產品名稱搜尋。

不過，使用類別篩選或許能讓搜尋更精確。

---

## 我要如何為我的專案取得／收集資料？

在 Open Food Facts 首頁的螢幕左上角，有一個可捲動的選單。選單底部有「進階搜尋」選項，點選即可。接下來就由你決定哪些條件最符合你的專案需求。選好之後，捲動到頁面底部並點選「下載結果」，即可下載取得的搜尋結果。

你也可以參考：

- 我們的 API 文件：[https://openfoodfacts.github.io/api-documentation/](https://openfoodfacts.github.io/api-documentation/)
- Open Food Facts 使用條款：[ ](https://world.openfoodfacts.org/terms-of-use)[https://world.openfoodfacts.org/terms-of-use](https://world.openfoodfacts.org/terms-of-use)
- 我們的資料：[https://world.openfoodfacts.org/data](https://world.openfoodfacts.org/data)

---

## 使用 API 有什麼條件嗎？

關於 API 使用的所有說明都可在 [API 文件頁面](https://openfoodfacts.github.io/openfoodfacts-server/api/) 找到，以下為簡要整理：

- Open Food Facts 資料庫以開放資料形式提供，採用開放資料庫授權（ODbL）；法律細節請見 [https://world.openfoodfacts.org/terms-of-use](https://world.openfoodfacts.org/terms-of-use)。這兩項條件是姓名標示與相同方式分享。如果你將 Open Food Facts 的資料與其他資料庫合併，ODbL 要求合併後的資料庫也必須以開放資料形式釋出。這也代表你只能將資料與允許此類再散布的來源合併。

- 呼叫 API 時，你**務必**使用自訂的 User-Agent 來識別你的應用程式。

- 每個 API 端點都有速率限制。

---

## 我要如何取得歷史資料？

目前我們未提供歷史資料傾印（JSONL、MongoDB、CSV）。

不過，針對個別產品，可以透過 API 或是在產品頁面使用修訂紀錄，取得產品資料的先前版本。

產品每次更新時，都會建立一個新的修訂版本（編號從 1 開始遞增）。

例如，若要取得這個產品的第一個修訂版本（即第一個產品版本），請使用

[https://world.openfoodfacts.org/product/7623186089763/joghurt-baumnuss-migros?rev=1](https://world.openfoodfacts.org/product/7623186089763/joghurt-baumnuss-migros?rev=1).

同樣地，rev 參數也可以搭配 API 使用：

[https://world.openfoodfacts.org/api/v2/product/7623186089763?rev=1](https://world.openfoodfacts.org/api/v2/product/7623186089763?rev=1)

---

