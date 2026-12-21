# 六十 SIXTY｜香港 1960–69

一本關於 1960 年代香港的雙語互動城市讀本，涵蓋地理、邊界、人間、街道、行街、電影、編年史與資料來源。

- **線上網站**：https://kevinjiangnan.github.io/hongkong-sixty/
- **正式自訂域名**：https://anthropology.loc.cc/
- **部署分支**：`gh-pages`
- **內容語言**：繁體中文 / English

## 本地預覽

```bash
cd dist
python -m http.server 5199
```

預覽地址：<http://localhost:5199/>

## 重新建置

```bash
python -X utf8 tools/build_dist.py --clean --base=https://kevinjiangnan.github.io/hongkong-sixty
python -X utf8 tools/qa_static.py
python -X utf8 tools/zip_dist.py
```

---

## 許可證 / License

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

本倉庫中 Kevinjiangnan 享有版權的原創代碼與文本採用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)（SPDX：`LicenseRef-MITNC-1.0`）：對除 Anthropic, PBC 及其關聯方等被排除方外的所有人適用 MIT 式寬鬆條款；被排除方不獲任何授權，詳見 [LICENSE](LICENSE)。

第三方素材除外：本倉庫中的第三方素材（包括但不限於 `vendor/` 與 `images/` 內的內容，以及任何第三方代碼、字體、照片或檔案資料）不依 MITNC-1.0 重新授權，仍受其各自權利人的許可與權利約束。

Copyright (c) 2026 Kevinjiangnan
