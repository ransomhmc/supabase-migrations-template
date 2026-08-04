---
name: database-change
description: "需要新增或修改資料表、增減欄位、建立索引、調整資料結構,或使用者提到「存起來」「記錄下來」「加一個欄位」但目前沒有對應的資料表時使用。也在需要為新作品建立 schema、或評估某個資料庫改動會不會影響其他作品時使用。"
---

# 資料庫改動流程

這個資料庫由多個作品共用,每個作品使用自己的 schema。
改動一律走 PR,由 CI 套用,任何人都不在本機直接改資料庫。

## 動手之前

先看 `PROJECTS.md`,確認要動的 schema 屬於哪個作品、有沒有其他作品在讀它。

- 只有自己的作品在用 → 照常進行
- 有其他作品在讀,而這次是新增 → 安全,照常進行
- 有其他作品在讀,而這次是改名或刪除 → **先停下來**,
  告訴使用者會影響哪些作品,等他決定

## 步驟

1. 開一個新分支,不要在 `main` 上工作。
2. 在 `supabase/migrations/` 建立檔案,檔名是
   `YYYYMMDDHHMMSS_簡短描述.sql`,時間戳要比現有檔案都晚。
3. 寫 SQL。**表名一定要包含 schema 名稱**。
4. 如果 `PROJECTS.md` 的內容有變,一併更新。
5. 開 PR,告訴使用者可以檢查了,然後停下來。

## 寫 SQL 時

表名一定要完整:

```sql
CREATE TABLE todo_app.tasks (...);   -- 正確
CREATE TABLE tasks (...);            -- 錯誤,會建到 public
```

一般情況**不需要**寫 `GRANT` —— schema 建立時已經設定過
`ALTER DEFAULT PRIVILEGES`,新表會自動繼承權限。

刪除類的操作不要加 `IF EXISTS`。如果目標不存在,代表資料庫狀態與紀錄
不一致,應該讓它明確失敗並停下來,而不是安靜略過。

## 建立新 schema

新作品要用自己的 schema 時,migration 內容:

```sql
CREATE SCHEMA IF NOT EXISTS 作品名稱;

GRANT USAGE ON SCHEMA 作品名稱 TO anon, authenticated, service_role;
GRANT ALL ON ALL TABLES IN SCHEMA 作品名稱 TO anon, authenticated, service_role;

ALTER DEFAULT PRIVILEGES IN SCHEMA 作品名稱
    GRANT ALL ON TABLES TO anon, authenticated, service_role;
```

最後那段 `ALTER DEFAULT PRIVILEGES` 不能省。少了它,之後新建的表
不會繼承權限,會出現「表明明存在,但 API 回權限錯誤」這種很難查的狀況。

建完之後要提醒使用者手動到 Supabase 後台
**Project Settings → API → Exposed schemas** 勾選新 schema,
否則 API 看不到它。這是整個流程唯一需要手動操作的一步。

## 前端怎麼指定 schema

用 supabase-js 時在建立 client 時指定,之後的查詢都不用再管:

```js
const supabase = createClient(url, key, { db: { schema: 'todo_app' } })
```

如果是用其他方式直接呼叫 REST API,schema **不能寫在網址裡**,
要用 header:讀取用 `Accept-Profile`,寫入用 `Content-Profile`。

## 絕對不要做

- 執行 `supabase db push` 或任何會實際改動資料庫的指令
- 在 Supabase 後台的 SQL Editor 執行 SQL
- 自己 merge 自己開的 PR
- 直接 commit 到 `main`
- 在 `public` schema 建立任何東西

如果發現 migration 紀錄和資料庫實際狀態對不上,停下來回報,不要自己修。

## 回報時

使用者是初學者,不寫程式。用白話說明這次改了什麼、會不會影響其他作品,
以及有沒有需要他手動做的步驟。不要叫他執行指令。
