# ER 圖速寫

用文字描述資料表，即時畫出資料庫關聯圖（ER 圖）的單頁工具。整個工具就是一個 `index.html`，所有運算都在瀏覽器內完成。

## 功能

- 左邊用簡單語法輸入資料表、欄位與關聯，右邊即時畫出可拖曳的資料表與鴉爪符號連線
- 自動排列、縮放平移、復原／重做，也可以直接在圖上點擊編輯
- 點選資料表時，相連的資料表、關聯線與兩端欄位會一起強調
- 可切換深淺色，並用色盤更換整個網頁和圖的強調色
- 點關聯線顯示兩端的多重性（`0..1`、`1..1`、`0..*`、`1..*`），再點一次開啟編輯
- 匯出 PostgreSQL、MySQL、SQL Server、SQLite 建表 SQL
- 資料表與欄位可加中文註解：顯示在圖上（可在設定關閉），並匯出到 SQL
- 下載 PNG／JPG／SVG 圖片，下載或開啟專案檔（.json）
- 內容自動保存在瀏覽器的 localStorage（key：`erd.v1`）
- 復原／重做的步驟也會保存（key：`erd.hist`），重新整理後仍可使用；預設 50 步，可在「設定 → 編輯」調整（10–500）。瀏覽器空間不足時會顯示通知

## 語法

```
Customer
-
CustomerID PK integer IDENTITY
Name varchar(100)
Email varchar(200) UNIQUE

Order as o
-
OrderID PK integer IDENTITY
CustomerID integer FK >- Customer.CustomerID
Status varchar(20) default='pending' INDEX
```

- 資料表名稱下一行放 `-`，接著每行一個欄位：`名稱 型別 [PK] [FK] [NULL] [UNIQUE] [INDEX] [IDENTITY] [default=值]`
- 關聯：`>-` 多對一、`-<` 一對多、`-` 一對一、`>-<` 多對多，加 `0` 表示可選（例如 `>-0`）
- 註解可以寫成 `-- 註解`、`# 註解`（`#` 前要空一格）或 `/* 註解 */`。寫在資料表名稱或欄位後面的註解會顯示在圖上，也會匯出到 SQL；單獨寫的註解只留在文字裡，其中 `/* */` 可以跨多行

```
Customer -- 客戶資料表
-
CustomerID PK integer IDENTITY -- 客戶編號
```

切換資料庫時，左側的註解會自動換成該資料庫支援的寫法：

| 切換到 | 處理方式 |
|---|---|
| PostgreSQL、SQL Server、SQLite | 不支援 `#`，改成 `--` |
| MySQL | 三種都支援，不更動；只有 `--註解` 會補上空格，變成 `-- 註解` |

| 資料庫 | SQL 匯出的註解寫法 |
|---|---|
| PostgreSQL | `COMMENT ON TABLE`／`COMMENT ON COLUMN` |
| MySQL | 建表語句內的 `COMMENT` |
| SQL Server | `sp_addextendedproperty`（`MS_Description`，schema 固定為 `dbo`） |
| SQLite | 建表語句內的 `--`（SQLite 沒有註解功能） |

左側編輯區是本工具自己的語法，不論用哪種註解寫法，匯出 SQL 時都會轉成上表的寫法。

匯出 SQL 時也會處理這些差異：

- 預設值：`now()`、`true`／`false`、UUID 函式會換成各資料庫的寫法；沒加引號的文字和日期視為字串
- MySQL 的 `text` 和 SQL Server 的 `nvarchar(max)` 不能當主鍵、外鍵、唯一值或索引，會改用 `varchar(255)`／`nvarchar(255)`
- MySQL 的 `text`、`json`、`blob` 預設值與函式預設值需要 8.0.13 以上

## 注意事項

- 字型從 Google Fonts 載入；離線時改用系統字型，功能不受影響。
- 瀏覽器只在 HTTPS 或 `localhost` 開放剪貼簿 API。以 `http://` 存取時，文字複製會改用相容做法，「複製圖片」無法使用，請改用下載。
- 切換資料庫種類會一併轉換欄位型別（可用 Ctrl+Z 復原）。

## 來源

原始碼與開發紀錄：`xthybot/sql_edit`。
