# AGENTS.md — 資料庫改動規範

這個 repo 管理一個 Supabase 資料庫的所有結構改動。
多個作品共用這個資料庫,每個作品使用自己的 schema。

`PROJECTS.md` 記錄哪個 schema 屬於哪個作品、有誰在讀它。

---

## 兩條不可違反的規則

### 1. 所有資料庫結構改動都在這個 repo

各個作品的 repo 不放任何 migration。在作品 repo 裡發現需要改資料庫時,
到這個 repo 來處理,不要在作品 repo 建立 `supabase/` 目錄。

### 2. 絕對不要自己套用改動

不執行 `supabase db push`,不在 Supabase 後台的 SQL Editor 執行 SQL,
不用 `psql` 或任何方式直接連上資料庫執行 DDL。

改動一律由 GitHub Actions 在 PR 合併後套用。

`--dry-run` 可以執行,它不會改到資料庫。

**你的工作在「PR 已開啟」就結束。** 使用者會在 GitHub 上檢查並按下 merge,
merge 這個動作才會觸發套用。告訴使用者 PR 好了,然後停下來。

---

## 改動流程

1. **先看 `PROJECTS.md`**,確認要動的 schema 有沒有其他作品在讀。
2. **開一個新分支**,不要直接在 `main` 上工作。
3. **建立 migration 檔案**,放在 `supabase/migrations/`,
   檔名格式是 `YYYYMMDDHHMMSS_描述.sql`,時間戳要比現有的都晚。
4. **寫 SQL**。表名一定要包含 schema:`CREATE TABLE todo_app.tasks`,
   不是 `CREATE TABLE tasks`。
5. **如果 `PROJECTS.md` 的內容有變**(例如某個作品多了一張表),一併更新。
6. **開 PR,然後停下來**,告訴使用者 PR 已經好了。

如果這次改動需要搭配作品 repo 的程式碼,那邊也開一個 PR,
並明確告訴使用者**資料庫的 PR 要先 merge**。

---

## 建立新 schema

新作品需要自己的 schema 時,migration 要包含這些內容:

```sql
CREATE SCHEMA IF NOT EXISTS 作品名稱;

GRANT USAGE ON SCHEMA 作品名稱 TO anon, authenticated, service_role;
GRANT ALL ON ALL TABLES IN SCHEMA 作品名稱 TO anon, authenticated, service_role;

-- 讓之後新建的表自動有權限,少了這段會出現「表存在但 API 讀不到」
ALTER DEFAULT PRIVILEGES IN SCHEMA 作品名稱
    GRANT ALL ON TABLES TO anon, authenticated, service_role;
```

建立之後要提醒使用者:**到 Supabase 後台的 Project Settings → API →
Exposed schemas 把新 schema 勾選起來**,否則 API 找不到它。

這一步目前只能在後台介面操作,是這個流程唯一需要使用者手動做的事。

---

## 動到別人的 schema 之前

如果 `PROJECTS.md` 顯示有其他作品在讀:

- **新增** table、欄位、index → 安全,照常進行
- **改名或刪除** → 這會打斷正在使用它的作品。先告訴使用者會影響哪些作品,
  等他決定要不要做,以及要不要同時修改那些作品

---

## 絕對不要做

- 執行任何會實際改動資料庫的指令
- 在 Supabase 後台的 SQL Editor 執行 SQL
- 自己 merge 自己開的 PR
- 直接 commit 到 `main`
- 在預設的 `public` schema 建立任何東西
- 把資料庫連線字串或密碼寫進檔案、印在畫面上、或貼進對話

如果發現 migration 紀錄和資料庫實際狀態對不上,**停下來回報使用者**,
不要嘗試自己修正。

---

## 給使用者的回報方式

使用者是初學者,用自然語言溝通,不寫程式。回報時:

- 說「我開了一個 PR,請你檢查後按 merge」,不要說「請執行 db push」
- 說明這次改了什麼、會不會影響其他作品
- 如果有需要他手動操作的步驟(例如勾選 Exposed schemas),明確列出來
- 不要假設他看得懂 SQL,用白話解釋這次改動的效果
