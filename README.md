# Google Contacts Importer — Claude Skill

[English](README.md) | [正體中文 (zh-TW)](README.zh-TW.md) | [简体中文 (zh-CN)](README.zh-CN.md)

A **Claude Skill** that turns business card photos into Google Contacts — no manual data entry required.

## 🎯 What It Does

Snap a photo of a business card, upload it to Claude, and this skill handles the rest: it reads every field off the card, shows you a preview for confirmation, and produces a ready-to-import CSV file. If you complete a one-time Google Cloud setup, it can also push contacts directly into your Google account via the People API — no CSV upload needed.

Supports bilingual (English + Chinese) cards, double-sided cards, and batch processing of multiple cards at once.

## ⚙️ How It Works

The skill runs through five phases:

| Phase | Name | What Happens |
|-------|------|--------------|
| **Phase 1** | OCR & Merge | Claude reads every uploaded card image and extracts name, company, title, email, and phone. Cards sharing the same email (or name + company) are merged into one record. Double-sided cards are combined automatically. |
| **Phase 2** | Preview & Confirm | A Markdown table of all extracted contacts is shown. Claude asks you (in your language) to confirm or correct the data before proceeding. |
| **Phase 3** | CSV Export | A CSV is produced in the exact format Google Contacts expects. You can import it at [contacts.google.com](https://contacts.google.com) → Import. |
| **Phase 4** | OAuth Authorization *(optional)* | If you want to skip the manual upload, provide a Google Cloud OAuth 2.0 Client ID. Claude generates the authorization link, you sign in, and paste back the redirect URL to complete the flow. |
| **Phase 5** | People API Import *(optional)* | Contacts are batch-created via `batchCreateContacts`. A date-stamped label (e.g. `Apr 30 imported`) is created automatically so you can find your new contacts easily. |

**Field extraction details:**

| Field | Notes |
|-------|-------|
| Given Name | First name (Western) or given name |
| Family Name | Last name (Western) or family name |
| File As | `English Name (中文姓名)` — both if present, otherwise whichever appears |
| Organization | Company name |
| Department | Department, if present |
| Title | Job title |
| Email | Preserved exactly as printed |
| Phone | Normalized to E.164 international format (e.g. `+886 2-1234-5678`). If country cannot be determined, preserved as printed. |

Ambiguous or partially illegible fields are flagged with `[?]` rather than guessed.

## 🚀 How to Use

### Install the Skill

1. Open any conversation on [claude.ai](https://claude.ai)
2. Click **Skills** in the left sidebar
3. Add a new Skill and paste in the contents of [`SKILL.md`](SKILL.md)

### Everyday Use

1. Say "scan this card", "add to contacts", or "import business card" and upload one or more card photos
2. Review and confirm the extracted data in the preview table
3. Download the CSV and go to [contacts.google.com](https://contacts.google.com) → **Import**

### Direct Import Setup *(one-time, optional)*

To skip the manual CSV upload step, set up Google Cloud OAuth once:

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a project (or select an existing one)
3. **APIs & Services → Library** → search **People API** → Enable
4. **APIs & Services → Credentials** → **Create Credentials → OAuth 2.0 Client ID**
5. Application type: **Desktop app**
6. Copy the Client ID and paste it into Claude when prompted

> Access tokens are valid for 1 hour. If a request returns a 401 error, re-authorize to get a new token.

## 💡 Trigger Phrases

The skill activates when you upload card images alongside phrases like:

- "scan this card" / "add to contacts" / "import business card"
- "幫我匯入這張名片" / "掃描名片" / "加入聯絡人"
- Any upload of card images with clear intent to save contact information
