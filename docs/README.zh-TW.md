# n8n i18n

[English](../README.md) | [简体中文](README.zh-CN.md) | **繁體中文** | [Español](README.es.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [日本語](README.ja.md) | [Tiếng Việt](README.vi.md) | [한국어](README.ko.md) | [ไทย](README.th.md)

[n8n](https://github.com/n8n-io/n8n) 的容器映像檔，編輯器介面額外支援 12 種語言。每個映像檔都以 n8n 官方穩定版的原始碼建置，因此執行方式與同版本的官方映像檔完全一致。

> [!NOTE]
> 這是非官方的社群專案，與 n8n GmbH 沒有任何關聯，也未獲其認可。所有介面譯文皆由大型語言模型機器翻譯產生，未經母語人士校對，部分用語可能不夠精確。本說明文件的譯文同樣由機器產生，如與英文版不一致，以英文版為準。

## 支援的語言

| 語言 | 代碼 |
| --- | --- |
| 简体中文 | `zh-CN` |
| 繁體中文 | `zh-TW` |
| Español | `es` |
| العربية | `ar` |
| Français | `fr` |
| Português | `pt` |
| Русский | `ru` |
| Deutsch | `de` |
| 日本語 | `ja` |
| Tiếng Việt | `vi` |
| 한국어 | `ko` |
| ไทย | `th` |

> [!NOTE]
> 語言依 [Ethnologue](https://www.ethnologue.com/) 統計的全球總使用人數（母語加第二語言）由多到少排列，頁面頂端的語言連結也依此順序。

英文（`en`）內建於 n8n，仍是預設語言。

## 使用映像檔

透過 `N8N_DEFAULT_LOCALE` 指定語言代碼來啟動 n8n：

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_DEFAULT_LOCALE=zh-TW \
  -v n8n_data:/home/node/.n8n \
  ghcr.io/malonzhao/n8n-i18n:latest
```

接著開啟 <http://localhost:5678>。使用 Docker Compose 時，設定相同的映像檔與變數：

```yaml
services:
  n8n:
    image: ghcr.io/malonzhao/n8n-i18n:latest
    environment:
      - N8N_DEFAULT_LOCALE=zh-TW
```

- 未設定 `N8N_DEFAULT_LOCALE`，或設定的代碼不在上表中時，編輯器介面為英文。
- 連接埠、執行使用者、進入點與資料目錄都與官方映像檔相同。要切換既有部署，把官方映像檔名稱換成 `ghcr.io/malonzhao/n8n-i18n`，其他設定維持不變。並非每個上游版本都會在此發布，請選用 [Releases](https://github.com/malonzhao/n8n-i18n/releases) 頁面列出的版本標籤。
- 譯文涵蓋編輯器介面。來自節點定義的文字，例如節點與參數的說明，仍為英文。

## 映像檔標籤

| 標籤 | 意義 |
| --- | --- |
| `X.Y.Z` | n8n 的 `n8n@X.Y.Z` 版本。標籤是去掉 `n8n@` 前綴後的上游版本號。 |
| `latest` | 本儲存庫已發布的最新上游穩定版。 |

- 每個標籤都提供 `linux/amd64` 與 `linux/arm64` 映像檔。
- 只發布上游穩定版。預先發布版本與舊版本線不會自動建置。
- [Releases](https://github.com/malonzhao/n8n-i18n/releases) 頁面列出已發布的版本。正式環境請固定版本標籤，讓升級只在你決定時發生。

## 運作原理

一條 GitHub Actions 流水線每 6 小時執行一次，依序經過四個階段：

1. **同步**：讀取 n8n 的最新穩定版，將本儲存庫的 `n8n` 子模組移到該 release tag 的提交。子模組是後續各階段的版本基準。
2. **翻譯**：擷取該版本的英文介面文字，只將新增或變更的文字翻譯成各語言。上游刪除的文字也會從譯文中移除。結果提交到 `locales/`。
3. **發布**：建立與上游同名的 tag（例如 `n8n@X.Y.Z`）及一個 GitHub Release。
4. **建置**：檢出該版本的上游原始碼並套用 i18n overlay。overlay 會在編輯器中加入一個小型啟動腳本與一個語言載入模組，並將譯文作為靜態檔案隨附。接著完整編譯 n8n，並以上游的 Docker 建置流程封裝出兩種架構的映像檔。

最新版本已發布時，流水線在第一階段後即結束。執行時，編輯器會從伺服器設定讀取預設語言，並在啟動前載入對應的譯文。

儲存庫結構：

- `config.json`：語言、各語言的術語表與翻譯設定。
- `scripts/`：產生翻譯來源、翻譯、合併結果與套用 overlay 的腳本。
- `overlay/`：overlay 加入編輯器的檔案。
- `locales/` 與 `state/`：各語言的譯文與翻譯狀態。
- `n8n/`：以子模組形式引入的上游 n8n 儲存庫。
- `.github/workflows/`：流水線及其各階段，每個階段也可以單獨手動執行。

## 授權

n8n 由 n8n GmbH 開發。其原始碼以及以其建置的映像檔皆受上游授權約束：[Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) 與 [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md)。請依與官方 n8n 映像檔相同的條款使用這些映像檔。「n8n」是 n8n GmbH 的商標，本專案僅以該名稱指稱上游軟體。
