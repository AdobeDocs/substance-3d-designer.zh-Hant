---
name: write-experience-league-markdown
description: |
  撰寫 Adobe Experience League 上發佈的 Markdown 內容時，相關語法規則、自訂擴充功能與陷阱。 在此儲存庫（或其他 Experience League 內容庫）中建立或編輯任何說明/頁面時，請使用此技能——包括標題、連結、圖片、表格、備註/警示區塊、UICONTROL/DNL 標籤、影片嵌入、錨點，以及已知的渲染陷阱。 資料來源：https://experienceleague.adobe.com/zh-hant/docs/contributor/contributor-guide/writing-essentials/markdown
source-git-commit: e704973ca22166966ce2b9036f60f7770be4dbed
workflow-type: tm+mt
source-wordcount: '1265'
ht-degree: 5%
---

# 寫作體驗聯盟折扣

Experience League 透過自訂流程呈現帶有 GitHub 風味的 Markdown還有自己的延伸功能和渲染上的怪癖。 標準的 GFM 大致上是可以運作的，但以下物品是 Experience League 專屬的——如果弄錯了，內容就算是內容要麼 lint/link-check CI 失敗，要麼在 Live Site 上呈現錯誤。

## 標題

* `#` 通過 `#####` （等級 1–5）。 該頁面 `title` 的前言是實際上為 0 級;正文中的第一個 Markdown 標題應該是單一 `# Level 1` 標題與頁面標題相符（或接近）。
* 不要隨意跳過關卡;迷你目錄是從標題產生的。

## 文字格式

* `**bold**`, `*italic*`, `***bold and italic***`.
* 以反斜線`\*`&#x200B;`\_`（、、等）跳脫字面特殊字元。
* **標題/標題中的&amp;符號** 必須以（）或`and`編碼為
  `&amp;` — 標題中的 raw `&` 可能會破壞解析。
* **用作字面文字（非真實 HTML）的角括號** 必須編碼：
  `<placeholder>` → `&lt;placeholder&gt;`。
* **從文字處理器貼上的智慧引號** 必須編碼，不能保持字面捲字：左雙、`&#8220;`右雙、`&#8221;`撇號/右單。`&#8217;`

## 列表

* 編號清單：每個項目都以 `1.` （或 `1)`）開頭 — GitHub/Experience聯盟自動編號，不管實際輸入的數字是什麼。
* 項目符號清單：使用 `*`、 `-`、 或 `+`，但 **不要混用項目符號字元在同一清單/文件**&#x200B;內。
* `TOC.md` 清單巢狀使用 `+` 一致 — 遵循現有檔案的採用子彈式設計，而不是引入另一種方式。

## 連結

* 內部交叉參照必須是 **相對** 的 Markdown 連結，指向目標 `.md` 檔案： `[Overview](../../overview.md)`。
* 外部參照必須為 **絕對** URL。
* 錨點至另一頁標題/跨度：附加 `#anchor-id`，例如
  `[loading 3D scenes](../../working-with-3d-scenes/working-with-3d-scenes.md#loading-a-scene)`.
* 頁面內錨點會以標題（自動重複）或緊接在術語前的 explicit `<span id="anchor-id"></span>` （HTML） / `{: #anchor-id}` （Markdown）。
* `TOC.md` 區段錨點在標題/清單之後使用 `{#section-id}` 語法標籤，例如 `Getting started{#getting-started}`。

## 圖片

盡可能使用 Markdown 影像語法：

```markdown
![Alt text](path/to/image.png "Optional hover text")
```

* `![...]`文字為必填的無障礙替代文字。保持簡潔，然後去做不要使用底線;改用空格或連字號。
* 影像路徑可以相對於 Markdown 檔案，也可以是根相對於的，例如作為 `/help/assets/shared-image.png`。 頁面專屬圖片應屬於兄弟資料夾 `<page-name>.resources/` （例如，
  `<page-name>.resources/image.png`). `help/assets/` 是一個舊有的共用資料夾;請勿在那裡新增專屬頁面圖片。
* 可選的影像查詢參數可控制 CDN 處理：
  `?width=750&format=png&optimize=medium`. 將這些參數保留在影像上網址，在任何屬性區塊之前。
* 關閉 `)`後立即新增影像屬性：
  `![Alt text](image.png "Hover text"){width="300" align="center"}`.
  `width` 是像素值或檢視區域的百分比;影像縮放按比例來說。 支援的對齊值為 `center` `right`和 。
  `valign` 不支援。
* 使用 `modal="regular"` 或 `zoomable="yes"` 讓圖片點擊縮放：
  `![Alt text](image.png){width="100" zoomable="yes"}`. 不要合併點擊縮放並附有圖片連結;超連結優先。
* 若要將圖片連結到另一個頁面，請將圖片包裹成 Markdown 連結：
  `[![Alt text](image.png)](../target/target.md)`.
* 對於大型影像，盡可能提供至少 640 像素的來源寬度，除非必要，否則不要使用超過約 2000 像素，且影像檔案應保持在以下在可能的情況下，請使用5 MB。 管線可接受最高 100 MB 的檔案，但可超過20 MB 失敗驗證與文章通常不應超過100 張圖片（有些舊指引說 200 張;請使用更嚴格的限制）。

僅在 Markdown 無法表達所需版面配置時使用 HTML，例如特殊表格或自訂內嵌簡報。 支援的 HTML 影像表單是：

```html
<img src="image.png" alt="Alt text" />
```

* 請務必提供有意義的 `alt` 屬性，並使用相對或根相對 `src` ，與 Markdown 影像一致。
* 對於保留的內嵌 HTML 內的 HTML 影像，請新增
  `data-preserve-html="true"` 當需要時，輸入包含標籤周邊的加價。 例如：

  ```html
  <div data-preserve-html="true" align="center">
    <img src="my-page.resources/preview.gif" alt="Preview" />
  </div>
  ```

* 若要啟用 HTML 影像的點擊縮放功能，請使用
  `class="modal-image"` 在標籤上 `<img>` 。
* 請勿使用不支援的 HTML 屬性或依賴 `valign`;建議使用 Markdown寬度與對齊屬性。

## 表格

偏好使用原生 Markdown 表格來處理一般表格內容：

```markdown
| Header | Another header | Yet another header |
|--- |--- |--- |
| row 1 | column 2 | column 3 |
| row 2 | row 2 column 2 | row 2 column 3 |
```

* 在桌前劃一條空白線。 Markdown 表格至少需要一個頁首列與一內體列;使用 HTML 表格表示單列或無標頭桌子。
* 每個標頭分隔符儲存格至少使用三個連字號，並保持相同每列的管道字元數。 以 or 的方式從字面管 `\|` 子中逃逸
  `&vert;`.
* 在需要時，在分隔列使用對齊標記：
  `|---|:---:|---:|` 用於左、中、右對齊。
* 在 Markdown 表格儲存格中，支援內嵌 HTML 用於段落分隔，以及基本清單。 用於 `<p>` 獨立段落、 `<br>` 換行，以及
  `<ul>`/`<ol>` 搭配 `<li>` 清單項目。 新增
  `data-preserve-html="true"` 在需要時將 HTML 元素內嵌相關儲存庫標記。

  ```markdown
  | Header | Details |
  |---|---|
  | Text | First paragraph.<p>Second paragraph.<br>New line.<ul><li>Item</li></ul> |
  ```

* 避免使用過寬且非常高的桌子;它們很難操作。
在表格中使用內嵌程式碼時要小心，因為長程式碼會強行執行欄位寬度不成比例。
* 若要選擇 Markdown 表格的表格配置，請在表格，中間以空白行分隔：

  ```markdown
  {style="table-layout:fixed"}
  ```

  當需要較長文字或程式碼需要彈性時，請使用 `table-layout:auto` （預設）欄位寬度。 用於 `fixed` 平衡欄位，例如包含的資料表尺寸相近的影像。

當 Markdown 無法表達所需的結構時，請使用 HTML 表格，例如省略標頭、合併帶有跨度的儲存格、平衡欄位或對齊儲存格內的內容：

```html
<table style="table-layout:fixed">
  <tr>
    <th>Property</th>
    <th>Value</th>
  </tr>
  <tr>
    <td align="center">Example</td>
    <td>Details</td>
  </tr>
</table>
```

* 支援的資料表元素包括 `<table>`、 `<tbody>`、 `<thead>`&#x200B;`<tfoot>`、
  `<tr>`、、`<th>`&#x200B;`<td>`、`<col>`、以及 `<colgroup>`，以及 supported內嵌元素如 `<p>`、 `<br>`、 `<ol>`&#x200B;`<b>`&#x200B;`<i>`&#x200B;`<ul>`及
  `<li>`.
* 請勿在 HTML 表格中使用 Markdown 語法。 例如，Markdown註解、圖片和連結可能會直接呈現;請改用 HTML 語法。
  `UICONTROL` 而 `DNL` 本地化標籤則是例外。
* 在儲存格上使用 `align="left"`、 `align="center"`，或 `align="right"` 在儲存格上使用需要。 HTML 表格不能包含巢狀表格。
* 在 opening 標籤上設定 HTML 表格配置：
  `<table style="table-layout:auto">` 或
  `<table style="table-layout:fixed">`.
* 對於無邊框單列 HTML 表格，請使用
  `<tr style="border: 0;">`.

## 程式碼

* 內嵌程式碼：單次反向程式碼。
* 有圍欄的區塊：三重反向引號，並可選擇語法語言高亮標示（` `&#x200B;``python `、 ` ``&#x200B;`javascript `，等等）。

## 備註/警示區塊

自訂 blockquote 語法，每個區塊一種類型，空白 blockquote 行之間標籤與正文：

```markdown
>[!NOTE]
>
>This is a standard NOTE block.

>[!TIP]
>
>This is a standard TIP.

>[!IMPORTANT]
>
>This is an IMPORTANT note.
```

支援類型：`NOTE`、、、 `IMPORTANT`&#x200B;`CAUTION`&#x200B;`WARNING`&#x200B;`TIP`
`ADMINISTRATION`, `AVAILABILITY`, `PREREQUISITES`, `ERROR`, `INFO`, `SUCCESS`.

## 影片嵌入

Experience League 不支援直接嵌入 MP4 或 YouTube 影片於 `[!VIDEO]` 區塊中。 如果你需要動畫預覽，請改用頁面兄弟 `.resources` 資料夾中的 GIF，並在需要時用內嵌 HTML 將其置中。

```markdown
<div data-preserve-html="true" align="center">
  <img src="my-page.resources/my-preview.gif" alt="My preview" />
</div>
```

請勿用於 `[!VIDEO]` 本地 MP4 檔案、遠端 MP4 檔案或 YouTube 網址——發佈管線會拒絕這些檔案，CI 會失敗。

## UICONTROL 標籤

將 UI 元素名稱（按鈕標籤、選單項目、欄位名稱）換行成內嵌本地化管線知道要檢查已轉換的字串，並且會如果沒有英文標籤，請回到該標籤：

```markdown
Click [!UICONTROL Save] to apply changes.
Go to [!UICONTROL Tools] > [!UICONTROL Settings].
```

在教學文字中（選單）中，請對每個字面 UI 標籤使用它項目、按鈕名稱、對話框標題、面板名稱）。

## DNL 標籤（「請勿定位」）

包裹產品名稱、第三方功能名稱，或任何必須的片語絕不被機器翻譯：

```markdown
Use [!DNL Adobe Analytics] to track metrics.
The [!DNL Target] implementation requires configuration.
```

在這個儲存庫中，可用於產品名稱，例如 `[!DNL Substance 3D Designer]`，
`[!DNL Substance 3D Sampler]`，等等，針對每頁的首次/顯著提及，與現有頁面一致。

## 內嵌 HTML

允許原始 HTML（此倉庫 `markdownlint_custom.json` 會停用 MD033正因如此），但只有透過標籤攜帶 `data-preserve-html="true"`時的管線 。 保留內嵌 HTML對於 Markdown 無法直接表達的 （表格儲存格內的圖片/清單，
`<span id="...">` 錨點）而非作為 Markdown 的通用替代品。

## 前言

請參閱 AGENTS.md 的「頁面前言」章節，了解所使用的具體區塊此儲存庫中的一般內容頁面，以及 `metadata.md` 儲存庫層級的頁面繼承的田地。