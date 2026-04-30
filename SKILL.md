---
name: google-contacts-importer
description: Import business cards into Google Contacts. Use this skill whenever the user uploads one or more business card photos and wants to save contacts, create contacts from business cards, scan cards, or import card info to Google. Triggers on phrases like "scan this card", "add to contacts", "import business card", or any upload of card images with intent to save contact info.
---

# Google Contacts Importer

Converts business card photos into Google Contacts via OCR. Always produces a CSV for immediate use. Optionally imports directly via Google People API if the user has completed the one-time setup.

---

## Phase 1 — OCR and Merge

Examine all uploaded images and extract contact fields. Apply these rules:

**Identity and merging**
- Same email address across images → same person; merge all fields
- No email present → use `name + company` as the merge key
- Double-sided cards → merge front and back into one record

**Field extraction rules**

| Field | Notes |
|---|---|
| `givenName` | First name (Western) or given name |
| `familyName` | Last name (Western) or family name |
| `fileAs` | `English Name (中文姓名)` — include both if present; otherwise use whichever appears. This value maps directly to the `File As` column in CSV output. |
| `organization` | Company name |
| `department` | Department if present |
| `title` | Job title |
| `email` | Preserve exactly as printed; do not normalize |
| `phone` | Normalize to E.164-style international format: `+[country code] [area code]-[number]`. Infer the country code from the card's country, company address, or dialling prefix if visible. If the country cannot be determined, preserve the number exactly as printed. |

**Confidence handling**
- Mark ambiguous or partially illegible fields with `[?]`
- Do not guess or hallucinate field values

---

## Phase 2 — Preview

Display a Markdown table of all extracted contacts for user review:

```
| # | File As | Given | Family | Company | Title | Email | Phone 1 | Phone 2 |
|---|---------|-------|--------|---------|-------|-------|---------|---------|
| 1 | ...     | ...   | ...    | ...     | ...   | ...   | ...     | ...     |
```

Then ask the user (in the same language they are using) whether the data looks correct, and tell them to reply to confirm or to describe any corrections needed.

Do not proceed until the user confirms.

---

## Phase 3 — CSV Output

Produce a CSV using the standard Google Contacts import format.

**Header row (use exactly, including hyphens and capitalisation):**

```
Given Name,Family Name,File As,Organization 1 - Name,Organization 1 - Department,Organization 1 - Title,E-mail 1 - Type,E-mail 1 - Value,Phone 1 - Type,Phone 1 - Value,Phone 2 - Type,Phone 2 - Value
```

**CSV formatting rules:**
- `File As` column: use the `fileAs` value from Phase 1 directly
- Wrap any field value containing a comma in double quotes, e.g. `"Acme, Inc."`
- Empty fields leave the column blank but keep the comma delimiter
- `E-mail 1 - Type` value: `Work`
- `Phone 1 - Type` value: `Work`, `Phone 2 - Type` value: `Mobile`

Output the CSV as a downloadable file, then prompt the user in the same language they are using with the following information:

- The CSV is ready and they can go to contacts.google.com → Import to upload it
- If they have set up a Google Cloud API Client ID, they can ask to import directly and skip the manual step; otherwise the conversation ends here

Stop and wait for user response. If the user does not ask to proceed with direct import, end the conversation here.

---

## Phase 4 — OAuth Authorisation

### Step 1: Get Client ID

Ask the user (in the same language they are using) whether they already have a Google Cloud OAuth 2.0 Client ID.

- **Yes:** ask them to paste it. A Client ID looks like: `XXXXXXXXXXXX-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com`
- **No:** provide the following setup steps:
  1. Go to [console.cloud.google.com](https://console.cloud.google.com)
  2. Create a project (or select an existing one)
  3. Go to **APIs & Services → Library** → search **People API** → Enable
  4. Go to **APIs & Services → Credentials** → **Create Credentials → OAuth 2.0 Client ID**
  5. Application type: **Desktop app**
  6. Copy the Client ID and paste it here

### Step 2: Generate authorisation link

Once the Client ID is received, construct and display the authorisation link using the loopback redirect URI:

```
https://accounts.google.com/o/oauth2/auth?client_id=CLIENT_ID&redirect_uri=http://localhost&scope=https://www.googleapis.com/auth/contacts&response_type=token
```

Replace `CLIENT_ID` with the value provided by the user. Then instruct the user (in the same language they are using):

- Click the link and sign in with their Google account
- After authorising, the browser will redirect to a `localhost` URL that won't load — this is expected
- Copy the full URL from the browser address bar and paste it here

### Step 3: Extract token from redirect URL

Parse the access token from the URL the user pastes. The token appears in the URL fragment after `access_token=` and before the next `&`, for example:

```
http://localhost/#access_token=ya29.xxxxxx&token_type=Bearer&expires_in=3600
```

Extract the value of `access_token`. If the URL does not contain `access_token=`, ask the user to try the authorisation link again.

---

## Phase 5 — Import via People API

### Step 1: Prepare date label

Determine today's date and format the label as `MMM DD imported` (e.g., `Apr 20 imported`). Use this label throughout this phase — do not use the example value literally.

First, attempt to create the contact group directly:

```bash
curl -s -X POST \
  "https://people.googleapis.com/v1/contactGroups" \
  -H "Authorization: Bearer ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "contactGroup": { "name": "TODAY_LABEL" } }'
```

- **Success (2xx):** record the `resourceName` from the response (e.g., `contactGroups/abc123`)
- **409 conflict:** the group already exists — fetch it:

```bash
curl -s -X GET \
  "https://people.googleapis.com/v1/contactGroups?pageSize=1000" \
  -H "Authorization: Bearer ACCESS_TOKEN"
```

Search the response for a group whose `name` exactly matches today's label and record its `resourceName`.

### Step 2: Batch create contacts

Send all contacts in a single `batchCreateContacts` request (supports up to 200 contacts per call).

```bash
curl -s -X POST \
  "https://people.googleapis.com/v1/people:batchCreateContacts?readMask=names,emailAddresses,phoneNumbers,organizations,memberships" \
  -H "Authorization: Bearer ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "contacts": [
      {
        "contactPerson": {
          "names": [{ "givenName": "GIVEN", "familyName": "FAMILY", "displayName": "FILE_AS" }],
          "emailAddresses": [{ "value": "EMAIL", "type": "work" }],
          "phoneNumbers": [
            { "value": "PHONE1", "type": "work" },
            { "value": "PHONE2", "type": "mobile" }
          ],
          "organizations": [{ "name": "COMPANY", "title": "TITLE", "department": "DEPARTMENT" }],
          "memberships": [
            { "contactGroupMembership": { "contactGroupResourceName": "contactGroups/GROUP_ID" } }
          ]
        }
      }
    ]
  }'
```

**Field mapping rules:**
- Include one `contactPerson` object per contact inside the `contacts` array
- Replace `contactGroups/GROUP_ID` with the `resourceName` from Step 1
- Omit any key whose value is empty — do not send `""` or `null`
- `phoneNumbers`: omit the array entirely if no phone was extracted
- `emailAddresses`: omit the array entirely if no email was extracted
- `organizations`: omit `department` key if not present on the card
- `memberships`: always include

**Reading the response:**
- Successful contacts appear in the `createdPeople` array in the response
- Failed contacts appear in `error` entries within a `BatchCreateContactsErrorDetails` body — extract the `requestedResourceName` (maps to `displayName`) and the `status.message` for each failure
- Count successes and failures from the response before producing the summary

### Step 3: Summary

Produce the summary in the same language the user is using. Include:

- Count of successfully imported contacts
- Count of failed contacts (omit if zero)
- The date label applied (today's actual label, not the example)
- A note that they can find the contacts in Google Contacts under Labels → [today's label]
- For each failed contact: its `File As` name and the error message from the API response

---

## Edge Cases

| Situation | Handling |
|---|---|
| Card is blank or unreadable | Skip and notify the user which image could not be read |
| Only Chinese name, no English | Use Chinese name directly in `givenName`/`familyName` and `fileAs` |
| Only English name, no Chinese | Use English name; no parentheses in `fileAs` |
| Phone country cannot be determined | Preserve number exactly as printed |
| Multiple emails on one card | Include all as separate `emailAddresses` entries (API) or additional `E-mail` columns (CSV) |
| Token expired (401 response) | Inform user the token has expired (1-hour limit) and restart from Phase 4 Step 2 |
| Contact group create returns 409 | Group already exists — list with `pageSize=1000` and match by name |
