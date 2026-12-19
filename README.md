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
