---
title: "{{< fa brands github size=2x >}} 技術常見問題"
description: "1 個問題"
lang: en-gb
order: 16
category-level: 0
icon: brands github
---

{{< fa "品牌" "GitHub" size=3x >}}

## 我變更原始字串時，需要更新所有語言檔案嗎？

不需要。你只需要更新英文檔案即可

- 建立你的 PR

合併後，我們會手動對 crowdin-trigger 執行 rebase，接著由 GitHub Actions 觸發的 Crowdin 翻譯系統會處理其他語言的後續作業。

接著 GitHub 機器人會自動建立新的 PR，再由我們審核。

---

