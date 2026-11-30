---
title: "{{< fa edit size=2x >}} Frivilligt arbejde / Bidrag"
description: "3 spørgsmål"
lang: en-gb
order: 13
category-level: 0
icon: rediger
---

{{< fa "rediger" size=3x >}}

## Er der en måde at fjerne uploadede billeder af produkter?

Kun moderatorer kan fjerne billeder for at undgå potentiel hærværk.

Bare spørg på Slack eller på **contact@openfoodfacts.org** for at få fjernet dine dubletter eller upassende fotos (du bør forsøge at oplyse stregkodenummeret eller URL'en for at få det gjort).

Vi har også en ny billedrapport API, hvis du er programmør.

---

## Jeg er designer. Hvordan kan jeg hjælpe?

We coordinate all design related activities on [https://github.com/openfoodfacts/openfoodfacts-design](https://github.com/openfoodfacts/openfoodfacts-design) and on a dedicated chat channel. We regularly do team meetings and brainjams on specific challenges.

---

## In some cases the same product can have different nutritional values for each country, how is this handled in Open Food Facts ?

99% of the time, producers will create different barcodes for different versions of their products. A famous example is the difference between French and German Nutella in terms of thickness, due to difference in bread across countries. 2 different formulas, 2 different barcodes.

Barcode clash can however happen on shorter codes (EAN-8) that are typically reused by some stores across Europe and the US. We don't currently handle those barcode clashes, but it should be doable to do so by getting the user's general location (it's even more rare to have barcode clashes within a country).

In the long term, we encourage producers to move to EAN-13 to avoid those barcode clashes.

---

