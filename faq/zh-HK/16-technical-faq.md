---
title: "{{< fa brands github size=2x >}} 技術常見問題"
description: "1 個問題"
lang: en-gb
order: 16
category-level: 0
icon: brands github
---

{{< fa "品牌" "github" size=3x >}}

## 更改來源字串時，我需要更新所有語言檔案嗎？

不需要。你只需更新英文版本

- 建立你的 PR

合併後，我們會手動重新整理 crowdin-trigger，而由 GitHub Actions 觸發的 Crowdin 翻譯系統會為其他語言完成餘下工作。

GitHub 機械人隨後會自動建立新的 PR，再由我們審核。

---

