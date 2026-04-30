# Google Contacts Importer — Claude Skill

[English](README.md) | [正體中文 (zh-TW)](README.zh-TW.md) | [简体中文 (zh-CN)](README.zh-CN.md)

一個 **Claude Skill（技能）**，將名片照片自動轉換為 Google 聯絡人，無需手動輸入任何資料。

## 🎯 功能概述

拍下名片、上傳給 Claude，這個 Skill 會處理所有事情：讀取名片上的每個欄位、顯示預覽讓你確認，並產生可直接匯入的 CSV 檔案。如果你完成一次性的 Google Cloud 設定，也可以透過 People API 直接將聯絡人推送到你的 Google 帳號——免去上傳 CSV 的步驟。

支援中英雙語名片、雙面名片，以及多張名片的批次處理。

## ⚙️ 運作方式

Skill 會依序執行五個階段：

| 階段 | 名稱 | 內容 |
|------|------|------|
| **第 1 階段** | OCR 辨識與合併 | Claude 讀取所有上傳的名片圖片，提取姓名、公司、職稱、Email、電話等欄位。擁有相同 Email（或姓名＋公司）的名片會合併為一筆記錄，雙面名片則自動合併正反面。 |
| **第 2 階段** | 預覽與確認 | 以 Markdown 表格顯示所有辨識結果，並以你使用的語言請你確認或修正，確認後才繼續。 |
| **第 3 階段** | CSV 輸出 | 產生符合 Google 聯絡人格式的 CSV 檔案，可直接上傳至 [contacts.google.com](https://contacts.google.com) → 匯入。 |
| **第 4 階段** | OAuth 授權 *（選用）* | 若想跳過手動上傳步驟，提供 Google Cloud OAuth 2.0 Client ID 即可。Claude 會產生授權連結，你登入後將瀏覽器的重導向 URL 貼回即可完成授權。 |
| **第 5 階段** | People API 匯入 *（選用）* | 透過 `batchCreateContacts` 批次建立聯絡人，並自動建立以日期命名的標籤（例如 `Apr 30 imported`），方便日後查找。 |

**欄位提取規則：**

| 欄位 | 說明 |
|------|------|
| 名（Given Name） | 英文 First name 或中文名 |
| 姓（Family Name） | 英文 Last name 或中文姓 |
| 歸檔名稱（File As） | `英文名 (中文姓名)`——若兩者皆有則一起呈現，否則使用其中一種 |
| 公司（Organization） | 公司名稱 |
| 部門（Department） | 部門，若名片上有的話 |
| 職稱（Title） | 工作職稱 |
| Email | 原樣保留，不做任何標準化 |
| 電話（Phone） | 轉換為 E.164 國際格式（例如 `+886 2-1234-5678`）；若無法判斷國碼，則原樣保留 |

模糊或部分無法辨識的欄位會標記 `[?]`，不會猜測或捏造內容。

## 🚀 使用方式

### 安裝 Skill

1. 在 [claude.ai](https://claude.ai) 開啟任一對話
2. 點選左側欄的 **Skills（技能）**
3. 新增 Skill，將 [`SKILL.md`](SKILL.md) 的內容貼入

### 日常使用

1. 說「幫我匯入這張名片」、「掃描名片」或「加入聯絡人」，並上傳一張或多張名片圖片
2. 確認預覽表格中辨識出的聯絡資訊
3. 下載 CSV，前往 [contacts.google.com](https://contacts.google.com) → **匯入**

### 直接匯入設定 *（一次性，選用）*

若想省去手動上傳 CSV 的步驟，需要一次性設定 Google Cloud OAuth：

1. 前往 [console.cloud.google.com](https://console.cloud.google.com)
2. 建立專案（或選擇既有專案）
3. **APIs & Services → Library** → 搜尋 **People API** → 啟用
4. **APIs & Services → Credentials** → **建立憑證 → OAuth 2.0 用戶端 ID**
5. 應用程式類型選 **Desktop app（桌面應用程式）**
6. 複製 Client ID，在 Claude 提示時貼上即可

> Access token 有效期為 1 小時。若出現 401 錯誤，重新授權以取得新的 token。

## 💡 觸發語句

上傳名片圖片，並搭配以下語句即可啟動 Skill：

- 「幫我匯入這張名片」／「掃描名片」／「加入聯絡人」
- "scan this card" / "add to contacts" / "import business card"
- 任何上傳名片圖片並明確表示要儲存聯絡資訊的操作
