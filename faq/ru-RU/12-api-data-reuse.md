---
title: "{{< fa wrench size=2x >}} API и повторное использование данных"
description: "6 вопросов"
lang: en-gb
order: 12
category-level: 0
icon: wrench
---

{{< fa "wrench" size=3x >}}

## Есть ли в документации рекомендации о том, какой размер загружаемых фотографий считается оптимальным?

Это может зависеть от страны, если сеть медленная или дорогая. Всё, что превышает 5000 пикселей по ширине или высоте, вероятно, не очень полезно. А если вы можете каким-то образом определить, что сеть медленная, то даже изображение размером 2000 пикселей будет отличным вариантом (определённо лучше, чем отсутствие изображения!).

---

## А как быть с продуктами без штрихкодов?

Open Food Facts содержит информацию только об упакованных продуктах питания. Для усреднённых значений по овощам и фруктам (например, помидорам или бананам) и другим продуктам питания можно воспользоваться одной из официальных национальных баз данных о питании.

**Примечание:** В приведённом ниже списке собраны некоторые из наиболее важных национальных баз данных о продуктах питания. Если вы считаете, что в список стоит включить ещё какую-либо базу данных, свяжитесь с нами по адресу: [https://world.openfoodfacts.org/contact](https://world.openfoodfacts.org/contact)

**Список национальных баз данных о продуктах питания**

-

**Австралия** — FSANZ — NUTTAB 2006: [https://www.foodstandards.gov.au/media/documents/FSANZ%20Conf%20PostersNUTTAB.pdf](https://www.foodstandards.gov.au/media/documents/FSANZ%20Conf%20PostersNUTTAB.pdf)

-

**Бельгия** — NUBEL — бельгийские данные о составе продуктов питания: [https://www.internubel.be](https://www.internubel.be/)

-

**Канада** — FCEN: [https://aliments-nutrition.canada.ca/cnf-fce/index-fra.jsp](https://aliments-nutrition.canada.ca/cnf-fce/index-fra.jsp)

-

**Чехия** — база данных о составе продуктов питания при Национальном институте общественного здравоохранения: [http://www.chpr.szu.cz/dbdata/foodcomp/nut2001.asp](http://www.chpr.szu.cz/dbdata/foodcomp/nut2001.asp)

-

**Дания** — Датский банк данных о составе продуктов питания: [https://frida.fooddata.dk/?lang=en](https://frida.fooddata.dk/?lang=en)

-

**Эстония** — Эстонская база данных о составе продуктов питания: [https://tka.nutridata.ee/en/](https://tka.nutridata.ee/en/)

-

**Финляндия** — Финская база данных о составе продуктов питания — FINELI: [https://fineli.fi/fineli/en/index](https://fineli.fi/fineli/en/index)

-

**Франция** — CIQUAL: [https://www.anses.fr/en/search/site/Table%20ciqual](https://www.anses.fr/en/search/site/Table%20ciqual)

-

**Германия** — онлайн-база данных Souci-Fachmann-Kraut: [https://www.sfk.online/#/home](https://www.sfk.online/#/home) или официальная немецкая база данных Bundeslebensmittelschlüssel: [https://blsdb.de/](https://blsdb.de/)

-  **Италия** — база данных о составе продуктов питания CREA: [https://www.crea.gov.it/web/alimenti-e-nutrizione/banche-dati](https://www.crea.gov.it/web/alimenti-e-nutrizione/banche-dati)

-

**Нидерланды** — Нидерландская база данных о составе продуктов питания: [https://www.rivm.nl/en/dutch-food-composition-database](https://www.rivm.nl/en/dutch-food-composition-database)

-

**Норвегия** — Норвежская таблица состава продуктов питания 2006 года: [https://www.matvaretabellen.no/?language=en](https://www.matvaretabellen.no/?language=en)

-

**Польша** — таблицы состава продуктов питания: [http://www.izz.waw.pl/en/?lang=en](http://www.izz.waw.pl/en/?lang=en)

-

**Испания** — Испанская база данных о составе продуктов питания — BEDCA: [https://www.bedca.net/bdpub/index.php](https://www.bedca.net/bdpub/index.php)

-

**Швейцария** — Швейцарская база данных о составе продуктов питания: [https://www.naehrwertdaten.ch/de/](https://www.naehrwertdaten.ch/de/)

-

**Великобритания** — сводный набор данных о составе продуктов питания (CoFID): [https://www.gov.uk/government/publications/composition-of-foods-integrated-dataset-cofid](https://www.gov.uk/government/publications/composition-of-foods-integrated-dataset-cofid)

-

**США** — USDA: [https://ndb.nal.usda.gov/](https://ndb.nal.usda.gov/)

---

## Можно ли искать точное название продукта через API?

К сожалению, пока невозможно легко и точно искать через API только по названию продукта.

Впрочем, фильтр по категории может помочь сделать поиск точнее.

---

## Как получить или собрать данные для своих проектов?

На главной странице Open Food Facts в левом верхнем углу экрана есть прокручиваемое меню. Внизу меню находится пункт «Расширенный поиск», на который можно нажать. Далее вам нужно определить, какие критерии лучше всего подходят для вашего проекта (или проектов). После выбора критериев вы сможете скачать полученные результаты: прокрутите страницу до конца и нажмите «Скачать результаты».

Вы также можете ознакомиться со следующими материалами:

- Наша документация по API: [https://openfoodfacts.github.io/api-documentation/](https://openfoodfacts.github.io/api-documentation/)
- Условия использования Open Food Facts: [ ](https://world.openfoodfacts.org/terms-of-use)[https://world.openfoodfacts.org/terms-of-use](https://world.openfoodfacts.org/terms-of-use)
- О наших данных: [https://world.openfoodfacts.org/data](https://world.openfoodfacts.org/data)

---

## Есть ли условия использования API?

Вся документация об использовании API доступна на [странице документации API](https://openfoodfacts.github.io/openfoodfacts-server/api/), а здесь приведена краткая сводка:

- База данных Open Food Facts доступна как открытые данные под лицензией Open Database License (ODbL); юридические подробности см. здесь: [https://world.openfoodfacts.org/terms-of-use](https://world.openfoodfacts.org/terms-of-use). Два условия — указание авторства и распространение на тех же условиях. Если вы объединяете данные Open Food Facts с другими базами данных, ODbL требует, чтобы полученная база данных также была опубликована как открытые данные. Это также означает, что данные можно объединять только с источниками, допускающими такое распространение.

- При выполнении запросов к API вы **всегда** должны использовать собственный User-Agent, чтобы идентифицировать своё приложение.

- Для каждой конечной точки API действуют ограничения частоты запросов.

---

## Как получить доступ к историческим данным?

Сейчас мы не предоставляем выгрузку исторических данных (JSONL, MongoDB, CSV).

Однако для отдельных продуктов можно получить доступ к предыдущим версиям данных о продукте через API или на странице продукта с помощью ревизий.

Каждый раз при обновлении продукта создаётся новая ревизия (с возрастающим номером, начиная с 1).

Например, чтобы получить первую ревизию (= первую версию) этого продукта, используйте

[https://world.openfoodfacts.org/product/7623186089763/joghurt-baumnuss-migros?rev=1](https://world.openfoodfacts.org/product/7623186089763/joghurt-baumnuss-migros?rev=1).

Аналогично параметр rev можно использовать в API:

[https://world.openfoodfacts.org/api/v2/product/7623186089763?rev=1](https://world.openfoodfacts.org/api/v2/product/7623186089763?rev=1)

---

