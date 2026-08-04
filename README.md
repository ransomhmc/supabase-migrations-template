# 資料庫改動管理範本

這個 repo 用來管理你**所有作品**的資料庫結構。

你的每個作品各自有自己的 repo,但它們共用同一個 Supabase 資料庫。
資料庫要怎麼改,全部集中在這裡決定。

```
你的專案資料夾/
├── supabase-migrations/    ← 這個 repo,只管資料庫結構
├── my-todo-app/            ← 作品一
└── my-blog/                ← 作品二
```

**作品那一側請用 `supabase-app-template` 建立**,它已經內建對應的規範。
兩個範本要搭配使用,只用其中一個會少掉一半的規矩。

---

## 為什麼需要這個

Supabase 免費方案總共只能開 2 個資料庫,所以多個作品必須共用一個。

共用會帶來兩個問題,這個 repo 各解決一個:

- **東西混在一起** → 一個作品一個 schema(資料夾),互不干擾
- **不知道改過什麼** → 每次改動都留下紀錄,集中在這裡

> 為什麼紀錄不能放在各個作品裡?因為「哪些改動已經執行過」是記在
> **資料庫本身**的。如果每個作品各自保管清單,它們會看到彼此的紀錄卻認不得,
> 清單就會分裂。所以管理的地方必須跟資料庫一樣,只有一個。

---

## 一次性設定

### 1. 準備一個 Supabase 專案

到 [supabase.com](https://supabase.com) 建立一個專案。等它建好(約兩分鐘)。

### 2. 把這個 repo 變成你自己的

按右上角 **Use this template** 建立你自己的 repo,然後 clone 下來。

> **Windows 使用者請注意**:這個 repo 裡有一個捷徑檔(`.claude/skills`)。
> 如果 clone 之後那個位置是一個內容為文字的檔案而不是資料夾捷徑,
> 請在 clone 前先執行一次 `git config --global core.symlinks true`,再重新 clone。

### 3. 取得資料庫連線字串

在 Supabase 專案裡:

1. 點左下角 **Project Settings**
2. 選 **Database**
3. 找到 **Connection string**,選 **URI** 那一個
4. 複製整段,把裡面的 `[YOUR-PASSWORD]` 換成你建立專案時設定的密碼

它看起來像這樣(這是範例,不是真的):

```
postgresql://postgres.abcdefg:你的密碼@aws-0-ap-northeast-1.pooler.supabase.com:5432/postgres
```

> 密碼如果含有 `@` `:` `/` `?` `#` 這類符號,要先做**百分比編碼**。
> 最簡單的做法是重設一組只有英文字母和數字的密碼。

### 4. 把連線字串存進 GitHub

在你的 repo 頁面:

1. **Settings** → **Secrets and variables** → **Actions**
2. 按 **New repository secret**
3. Name 填 `DATABASE_URL`
4. Secret 貼上剛才的連線字串
5. 存檔

**這一步做完,設定就結束了。**

> 這個連線字串等於資料庫的鑰匙。存進 GitHub Secret 之後它會被加密,
> 也不會出現在執行紀錄裡。**不要**把它貼在對話裡、寫進檔案、或傳給任何人。

---

## 開始一個新作品

跟你的 AI agent 說:

> 我要開始一個新作品叫「待辦清單」,幫我在資料庫建立對應的 schema。

agent 會照這個 repo 的規範,開一個 PR 給你。你檢查後按 merge,就完成了。

作品那一側,用 `supabase-app-template` 建立一個新 repo,
把裡面 `AGENTS.md` 最上面的作品名稱和 schema 名稱改成這個作品的。
這樣那個作品的 agent 就知道規矩了。

---

## 日常怎麼用

你只需要做兩件事:

### 一、描述你要什麼

在作品的 repo 裡,跟 agent 說你想做的功能就好:

> 幫我加一個功能,可以記錄每個任務的完成時間。

不需要提到資料庫、schema 或 migration。agent 會判斷需不需要改資料庫,
需要的話它會來這個 repo 開一個 PR,然後告訴你。

### 二、檢查並同意

到 GitHub 上看那個 PR。不需要看懂技術細節,看三件事:

| 看什麼 | 判斷 |
|---|---|
| 是新增,還是改既有的東西? | 新增幾乎都安全 |
| 有沒有「刪除」或「改名」? | 有的話要特別小心,可能弄壞其他作品 |
| 動到的是哪個作品的 schema? | 如果不是你正在做的那個,先問清楚 |

沒問題就按 **Merge**。按下去之後,自動化流程會幫你把改動套用到資料庫。

**在你按下 merge 之前,資料庫不會有任何變化。**

---

## 規則

這些規則寫在 `AGENTS.md` 裡,agent 會自動遵守。你不需要背,
但知道有這些規則,才能在 agent 做錯時發現:

- 不在預設位置(`public`)建立任何東西
- 不自己動手改資料庫,一律開 PR
- 不自己同意自己開的 PR
- 不在 Supabase 後台介面直接執行 SQL
- 改動別人的 schema 之前,先確認有誰在用

**看到 agent 說要「直接改資料庫」或「去 Supabase 後台執行」,打斷它。**

---

## 檔案說明

| 檔案 | 用途 |
|---|---|
| `AGENTS.md` | 這個 repo 的規範,agent 會自動讀取 |
| `PROJECTS.md` | 記錄哪個 schema 屬於哪個作品 |
| `.agents/skills/database-change/` | 改資料庫的完整流程 |
| `.claude/skills` | 捷徑,指向上面那個資料夾 |
| `supabase/migrations/` | 所有改動紀錄,按時間排序 |
| `.github/workflows/migrations.yml` | 自動化流程的設定 |

---

## 常見問題

**Q:agent 沒有照規範做怎麼辦?**

先確認 `AGENTS.md` 在 repo 的根目錄,而不是子資料夾。
如果是作品那邊出問題,確認那個 repo 是用 `supabase-app-template` 建立的,
而且它的 `AGENTS.md` 裡「migration repo 的位置」那一行指得到這個 repo。

**Q:PR 上的檢查失敗了怎麼辦?**

點進去看錯誤訊息。最常見的原因是 `DATABASE_URL` 沒設定,或連線字串打錯。
把整段錯誤訊息貼給 agent,請它幫你看。

**Q:可以直接在 Supabase 後台改嗎?**

技術上可以,但**不要**。這樣改完之後,這裡的紀錄就跟實際的資料庫對不上了,
之後所有的自動化都會出問題,而且很難修回來。

**Q:我有第二個 Supabase 專案怎麼辦?**

再從這個範本建立一個 repo,一個 repo 管一個資料庫。
不要在同一個 repo 裡混兩個資料庫的紀錄。

**Q:作品做完了想清掉怎麼辦?**

跟 agent 說要移除那個 schema,它會開一個 PR。
因為每個作品都在自己的 schema 裡,刪掉不會影響其他作品。
