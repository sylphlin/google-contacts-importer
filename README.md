# Google Contacts Importer — Claude Skill

一個 Claude Skill，讓你上傳名片照片後，自動辨識聯絡資訊並匯入 Google 聯絡人。

---

## 這是什麼

這是一個安裝在 Claude 上的 Skill（技能），核心功能是：

1. **OCR 辨識名片照片**，提取姓名、公司、職稱、Email、電話等欄位
2. **輸出 CSV 檔**，格式符合 Google 聯絡人匯入標準，可直接上傳至 contacts.google.com
3. **（可選）透過 Google People API 直接匯入**，省去手動上傳步驟

支援中英文雙語名片、雙面名片、多張名片批次處理。

---

## 運作邏輯

整個流程分為五個階段：

### Phase 1 — OCR 與合併

Claude 讀取所有上傳的名片圖片，提取以下欄位：

| 欄位 | 說明 |
|---|---|
| `givenName` | 名（英文 First name 或中文名） |
| `familyName` | 姓（英文 Last name 或中文姓） |
| `fileAs` | 顯示名稱，格式為 `English Name (中文姓名)` |
| `organization` | 公司名稱 |
| `department` | 部門 |
| `title` | 職稱 |
| `email` | Email，原樣保留 |
| `phone` | 電話，轉換為 E.164 國際格式（如 `+886 2-1234-5678`） |

合併規則：
- 同一 Email → 視為同一人，合併所有欄位
- 沒有 Email → 用 `姓名 + 公司` 作為合併鍵
- 雙面名片 → 正反面合併為一筆聯絡人

### Phase 2 — 預覽確認

Claude 以 Markdown 表格顯示所有辨識結果，並用**你使用的語言**請你確認或修正。確認後才繼續。

### Phase 3 — CSV 輸出

產生符合 Google 聯絡人匯入格式的 CSV 檔，可直接上傳至 [contacts.google.com](https://contacts.google.com)。

CSV 欄位對應：

```
Given Name, Family Name, File As, Organization 1 - Name, Organization 1 - Department,
Organization 1 - Title, E-mail 1 - Type, E-mail 1 - Value,
Phone 1 - Type, Phone 1 - Value, Phone 2 - Type, Phone 2 - Value
```

### Phase 4 — OAuth 授權（選用）

如果你想跳過手動上傳，可以提供 Google Cloud OAuth 2.0 Client ID 進行授權。Claude 會：
1. 產生授權連結，請你登入 Google 帳號
2. 從瀏覽器重導向的 URL 中提取 access token

### Phase 5 — 直接匯入（選用）

透過 Google People API 的 `batchCreateContacts` 批次建立聯絡人，並自動建立一個以日期命名的標籤（如 `Apr 30 imported`），方便日後查找。

---

## 如何使用

### 安裝 Skill

1. 在 [claude.ai](https://claude.ai) 開啟任一對話
2. 點選左側欄的 **Skills**（技能）
3. 新增 Skill，將 [`SKILL.md`](SKILL.md) 的內容貼入

### 日常使用

1. 對 Claude 說「幫我匯入這些名片」或「scan this card」，並上傳名片圖片
2. 確認 Claude 辨識出的聯絡資訊
3. 下載 CSV 後，前往 [contacts.google.com](https://contacts.google.com) → **匯入** 上傳

### 直接匯入（一次性設定）

如果想跳過手動上傳步驟，需要一次性設定 Google Cloud OAuth：

1. 前往 [console.cloud.google.com](https://console.cloud.google.com)
2. 建立專案（或選擇既有專案）
3. **APIs & Services → Library** → 搜尋 **People API** → 啟用
4. **APIs & Services → Credentials** → **建立憑證 → OAuth 2.0 用戶端 ID**
5. 應用程式類型選 **Desktop app**
6. 複製 Client ID，在 Claude 對話中回覆即可完成設定

> 授權 token 有效期為 1 小時，過期後重新授權即可。

---

## 注意事項

- 辨識無法確定的欄位會標記 `[?]`，請在確認步驟中修正
- 電話號碼若無法判斷國碼，會原樣保留
- 單次 API 匯入最多支援 200 筆聯絡人
- token 過期（收到 401 錯誤）時，重新執行 Phase 4 Step 2 取得新 token
