# ESG Newsletter Generator

一個自動蒐集全球 ESG 法規與永續動態、進行重點摘要與整理，並產出電子報內容的自動化工具。本專案支援直接在 **Google Colab** 執行，無需在本機安裝複雜環境。

## 專案特色
- **多來源資訊蒐集**：整合 RSS 訂閱源／新聞來源，追蹤氣候法規、供應鏈規範與永續議題。
- **重點摘要與分類**：透過 LLM 自動萃取關鍵重點、影響範圍與重點摘要，降低人工閱讀與整理成本。
- **Colab 友善設計**：提供 Notebook 與模組化腳本，任何使用者只要有 Google 帳號與 API 金鑰即可快速運行。

## 如何在 Google Colab 中使用
### 方式一：直接從 GitHub 開啟 Notebook
- 在 GitHub 專案中找到 esg_newsletter.ipynb 並點擊進入。
- 點擊檔案上方或右上角的 Open in Colab 按鈕（或開啟 Colab 後選擇 檔案 → 開啟 Notebook → GitHub，貼上本專案網址）。

### 方式二：在 Colab 中 Clone 完整專案並執行
- 開啟任一份空白 Google Colab 筆記本
- 執行以下指令：

```bash
    !git clone https://github.com/gwendolyntsao25-cyber/esg-newsletter.git
    %cd esg-newsletter
```
