---
title: "{{< fa brands github size=2x >}} 技術 FAQ"
description: "1件の質問"
lang: en-gb
order: 16
category-level: 0
icon: brands github
---

{{< fa "ブランド" "github" size=3x >}}

## ソース文字列を変更したとき、すべての言語ファイルを更新する必要がありますか？

いいえ、必要ありません。英語のファイルだけを更新すれば十分です。

- PR を作成する

マージされたら、crowdin-trigger を手動でリベースします。その後は、GitHub Actions によって起動する Crowdin の翻訳システムが、他の言語向けの残りの処理をすべて行います。

その後、GitHub のボットが自動的に新しい PR を作成し、それをレビューします。

---

