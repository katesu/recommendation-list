# 推薦清單

## 專案簡介

「推薦清單」是第三方整理的公開網站，將沈伯洋每週二晚間直播中提到或推薦的作品，整理成可搜尋、瀏覽與追蹤的資料庫。

目前涵蓋的作品類型包括：

- 兒童繪本
- 青少年與成人書籍
- 遊戲
- 漫畫
- 動畫
- 小說

網站也會在適用時提供書籍的實體書店與電子書購買連結。

本網站不是沈伯洋本人或其團隊經營的官方網站。推薦理由以整理者摘要為主，應以原始直播內容為最終依據。

## 文件導覽

- [PRODUCT.md](PRODUCT.md)：產品定位與原則
- [REQUIREMENTS.md](REQUIREMENTS.md)：目前版本的需求與驗收條件
- [ARCHITECTURE.md](ARCHITECTURE.md)：系統架構與技術決策
- [CONTENT_RULES.md](CONTENT_RULES.md)：推薦資料的欄位、整理與品質規則
- [PUBLICATION_POLICY.md](PUBLICATION_POLICY.md)：公開內容、來源、購買連結與更正政策
- [TODO.md](TODO.md)：近期可執行任務
- [AGENTS.md](AGENTS.md)：Codex 與開發者的工作規則
- [REVIEW_WORKFLOW.md](REVIEW_WORKFLOW.md)：每次直播摘要的固定驗證流程
- [Gemini 直播整理 Prompt](prompts/gemini-youtube-recommendation-extraction.md)：將 YouTube 直播整理成 Markdown 摘要
- [Gemini 時間點核對 Prompt](prompts/gemini-youtube-timestamp-verification.md)：核對既有摘要的影片內容與時間戳

## 文件優先順序

若文件內容發生衝突，依下列順序判斷：

1. `PRODUCT.md`：產品原則
2. `REQUIREMENTS.md`：目前需求
3. `ARCHITECTURE.md`：技術方案
4. `CONTENT_RULES.md`：資料整理規則
5. `PUBLICATION_POLICY.md`：公開內容政策
6. `TODO.md`：執行順序

遇到無法自行判斷的衝突，先停止相關實作並提出問題。
