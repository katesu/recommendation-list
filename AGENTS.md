# Agent 與開發工作規則

## 開始工作前

1. 先閱讀 `README.md`。
2. 依工作類型閱讀相關文件：
   - 產品與需求：`PRODUCT.md`、`REQUIREMENTS.md`
   - 技術實作：`ARCHITECTURE.md`
   - 推薦資料：`CONTENT_RULES.md`
   - 直播摘要驗證：`REVIEW_WORKFLOW.md`
   - 公開內容或購買連結：`PUBLICATION_POLICY.md`
   - 任務範圍：`TODO.md`
3. 檢查 Git 工作樹，保留使用者既有變更。

## 文件權威順序

```text
PRODUCT.md
→ REQUIREMENTS.md
→ ARCHITECTURE.md
→ CONTENT_RULES.md
→ PUBLICATION_POLICY.md
→ TODO.md
```

文件衝突時不得自行選擇；應先指出衝突並請求決定。

## 變更分級

### 小型變更

文字修正、拼字修正或失效連結更新。可直接修改，但仍要檢查是否影響其他文件。

### 中型變更

新增欄位、調整功能或改變資料整理方式。必須檢查並同步相關需求、架構、資料或公開政策文件。

### 重大變更

產品方向、資料模型、公開政策、版權處理或部署架構變更。修改前先說明影響範圍與方案，修改後必須檢查全部相關文件，必要時執行對抗審查。

## 資料與公開內容

- 不捏造來源、作品資訊、推薦理由或購買連結。
- 不把未確認資料標記為已發布。
- AI 產生的摘要必須人工確認。
- 不公開完整直播逐字稿或大量複製第三方內容。
- 不把網站描述成沈伯洋本人或其團隊的官方網站。
- 書籍購買連結必須標示平台、版本與檢查日期（若可取得）。
- 每次收到 Gemini 直播摘要後，必須依 `REVIEW_WORKFLOW.md` 完成格式、影片來源、作品資料、所有 URL 與 Schema 驗證。
- 未完成驗證的資料只能保留在 draft 或 `needs_review`，不得標記為 `published`。

## 實作與驗證

- 修改程式前先確認對應需求與驗收條件。
- 不以刪除測試、關閉驗證或隱藏錯誤作為修復方式。
- 完成後執行與變更相稱的測試或 smoke check。
- 不在文件、程式碼或提交紀錄中寫入秘密值。
- 保持變更範圍小而可審查，並使用清楚的 Git commit 訊息。

## 文件同步檢查

完成工作前確認：

- 新功能是否需要更新 `REQUIREMENTS.md`。
- 技術方案是否需要更新 `ARCHITECTURE.md`。
- 資料或公開規則是否需要更新 `CONTENT_RULES.md` 或 `PUBLICATION_POLICY.md`。
- `TODO.md` 的任務狀態是否正確。
- 若已形成正式版本或重大變更，是否需要建立或更新 `CHANGELOG.md`。
