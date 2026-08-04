# AGENTS.md

<!--
把這個檔案複製到你「作品」的 repo 根目錄,然後改掉下面的兩個地方:

  1. 作品名稱
  2. schema 名稱(通常跟作品名稱一樣)

這樣那個作品的 agent 就會知道資料庫的規矩。
-->

## 資料庫規範

- 這個作品使用的 schema 是 **`todo_app`**。
- 不要在預設位置(`public`)建立任何資料表。
- 提到資料表時要寫完整名稱,例如 `todo_app.tasks`。
- 前端建立 Supabase client 時要指定 schema:
  `createClient(url, key, { db: { schema: 'todo_app' } })`

## 需要改資料庫結構時

- **不要在這個 repo 建立 `supabase/` 目錄或任何 migration。**
- **不要自己執行任何會改動資料庫的指令。**
- 改動要到 migration 專用的 repo 處理,在那裡開一個 PR。
- 開完 PR 就停下來告訴我,由我檢查後 merge,再由自動化流程套用。
- 不要自己 merge 自己開的 PR。
- 不要在 Supabase 後台的 SQL Editor 直接執行 SQL。

## 動到共用的東西之前

- 這個資料庫有多個作品共用。改動之前先看 migration repo 的 `PROJECTS.md`,
  確認要動的 schema 有沒有其他作品在讀。
- 如果是改名或刪除,先告訴我會影響哪些作品,等我決定。

## 回報方式

我是初學者,不寫程式。請用白話說明你做了什麼,
需要我操作的步驟請明確列出來,不要叫我執行指令。
