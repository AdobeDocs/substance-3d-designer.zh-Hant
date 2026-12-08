---
source-git-commit: cf20f309f28927258bf28a9cef3123650eb55c4a
workflow-type: tm+mt
source-wordcount: '795'
ht-degree: 0%
---
# AGENTS.md

此檔案是 AI 代理程式與程式碼助理的共享資料庫指引來源。

## Substance 3D Designer 文件

此儲存庫包含以 Markdown 撰寫並發布於 [Adobe Experience League](https://experienceleague.adobe.com/docs/substance3d-designer.html?lang=en) 的 Substance 3D Designer 文件。 沒有應用程式建置步驟。 內容中還包含小型 Python 創作工具及其單元測試。

## 儲存庫結構

* `help/` — 文件頁、可重複使用的包含內容及媒體。
* `help/guide/TOC.md` — 目錄。 頁面條目使用儲存庫根相對連結（）`/help/...`;分組條目可以是帶有區段錨點的純標籤。 `TOC.md`同時也攜帶頁面樹元資料（`user-guide-title`， ， `breadcrumb-title`&#x200B;`nudge`）。
* `help/assets/` — 共享資產，包括圖示與範本，以及舊有圖片。 請將新的頁面專屬媒體放入使用頁面的 `.resources` 資料夾，而非此處;保留共用資產及其參考資料。
* `help/learning-tutorials/essentials/glossary/glossary.md` — 詞彙表，按字母順序排列，並以字母標頭錨點（如 `#a` 和 `#m`）排列。
* `help/_includes/snippets.md` — 可重複使用的片段，包括以 `{{sample-<slug>}}`為參考的範例目錄列。
* `metadata.md` — 倉庫層級前言（雲端/解決方案/產品 ID 等 `git-repo`） 這是由每個 `TOC.md`繼承的。 只有在整個倉庫的元資料變更時才會編輯此處;頁面專屬的元資料應放在頁面本身的前言中。
* `redirects.csv`， `linkcheckexclude.json`， ， `markdownlint_custom.json`， — `pipeline.opts` 發佈管線設定（重新導向、連結檢查例外、lint 規則覆寫、管線選項）。
* `.agents/skills/` — Experience League Markdown 及節點參考頁面的儲存庫-本地撰寫技能。
* `scripts/generate-sample.py` — Python 工具，可新增或替換範例片段，插入其目錄參考，並將下載與插圖複製至目錄的資源資料夾。
* `tests/test_generate_sample.py` — 樣本產生器的單元測試。
* `fix-image-names.py` — 一次性工具，可重新命名帶有括號後綴的影像（ `help/assets` 例如 `foo(1).png` → `foo_1.png`），並將所有 Markdown 參考重寫以符合。 不屬於任何一般工作流程;僅在這些檔名再次出現時手動執行。

## 資料夾/目錄慣例

請依照現有區段的資料夾配置，而非從目錄標籤推導路徑。 有些現有目錄使用縮短或歷史名稱，有些頁面則直接存放在分區資料夾中。

* 新的獨立頁面通常會使用 `<page-name>/<page-name>.md`，並搭配類似串燒的名稱。
* 節點參考頁面採用較嚴格的每節點資料夾慣例，如下所述。
* 頁面專屬媒體（圖片、GIF 、影片）位於 Markdown 檔案 `<md-file-name>.resources/`旁。

新增或移動可導覽頁面時，請同時更新 `help/guide/TOC.md` 與受影響的內部連結。 可重複使用的包含內容並非導覽頁面。 變更既有已發佈頁面路徑時請檢查 `redirects.csv` 。

## 節點參考頁面

節點函式庫樹（例如 `help/compositing-graphs/nodes-reference-for-com/node-library/<category>/<node>/<node>.md`）是一種獨特的頁面類型，擁有其一致的版面配置：圖示/描述型 HTML 表格，後接錨定的 `## Inputs` / `## Outputs` / `## Parameters` 表格（`#inputs`/`#outputs`/`#parameters`）和 `## Examples` 圖庫。 它們使用 **最簡的** 前言（僅 `title` + `description`），而非下方一般的內容頁面區塊——以 `.../texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md`為模型。 嵌入媒體（圖示、範例圖片/GIF）位於頁面旁的同 `<node-name>.resources/` 檔資料夾中，並以相對方式被引用。 使用 `generate-node-documentation` 該技能（如有）來製作完整創作範本。

## 頁面前言

除非任務需要更改元資料，否則保留現有頁面的前置內容。 較新的頁面僅可使用 `title` 和 `description`;許多一般內容頁面仍保留此舊有區塊：

```yaml
---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/<section>/<page>.html"
breadcrumb-title: ""
description: <one/two sentence SEO description>
helpx_creative_field: ""
helpx_description: Designer > <Section> > <Page>
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: <Page title>
user-guide-description: ""
user-guide-title: ""
---
```

保持 `description` 準確與簡潔——用於 SEO/搜尋摘要。

## 內容創作規則

* 英語是真實的來源;其他所有語言都是從英語翻譯而來。
* 所有指向其他文件頁面的連結必須為 **相對** 連結;所有指向外部資源的連結必須為 **絕對** 連結。
* 內容以 GitHub 風格的 Markdown 撰寫，並搭配 Experience League 自訂擴充功能/陷阱，詳見 [此](https://experienceleague.adobe.com/zh-hant/docs/contributor/contributor-guide/writing-essentials/markdown)處。 在編輯頁面`help/`前先閱讀`.agents/skills/write-experience-league-markdown/SKILL.md`;同時也閱讀`.agents/skills/generate-node-documentation/SKILL.md`節點參考變更。
* 每一次提交的變更都會經過自動化的 lint 檢查和 CI 中的連結驗證（見下文）——在判斷規則適用或連結需要修正之前，先檢查`markdownlint_custom.json`&#x200B;`linkcheckexclude.json`並確認。

## 驗證/配置範圍

* `.github/workflows/validate-articles.yml` 可在 PR 上執行，針對 `main`、推送至 `main`、手動派遣，以及包含 `retest`、 的 PR 註解，呼叫共用 `Adobe-Enterprise-Docs/workflows` 可重用工作流程以 Lint Markdown 並驗證連結。 此儲存庫中沒有本地對應的驗證發佈腳本——CI 是這些檢查的真實來源。
* 若要變更範例產生器，請從資料庫根目錄執行 `python3 -m unittest discover -s tests -p 'test_generate_sample.py'` 。 產生器及其測試需要 PyYAML （`import yaml`;;沒有依賴清單。 這些測試與文章驗證工作流程是分開的。
* `.github/workflows/mirror.yml` 在 Push 上鏡 `main` 像到公共儲存庫;這是基礎建設，不是內容變更必須觸及的東西。
* `markdownlint_custom.json` 擴充共用 `markdownlint.json` 規則集，並停用與 Experience League 自訂 Markdown 擴充（例如內嵌 HTML、非標準強調）相衝突的規則（MD005、MD007、MD018、MD032、MD033、MD034、MD037、MD040）。 不要為了符合這些被禁用的規則而「修正」內容。
* `linkcheckexclude.json` 將連結模式（目前 `example.com`為 /`example-end.com`）列為白名單，連結檢查器應跳過的模式。

## 工作慣例

* 這是大量發佈說明的文件——發佈說明可存放於 `help/release-notes/`、 每個版本一個資料夾（例如 `version-16-0`）、plus `all-changes` 及 `old-versions` 彙總頁面下。 新增新版本時，請依照現有版本資料夾作為範本使用。
* 若要使用工具新增範例，請執行 `python3 scripts/generate-sample.py <sample.yml>`。 YAML 需要非空字串欄位 、 （ 或 ）、 、 `Illustration` `Description`（`.png`、 或 `.jpeg`）、 （`Minimum version`&#x200B;`<int>.<int>.<int>`）。 `.jpg`&#x200B;`.zip`&#x200B;`.sbs` `File` `Title`資產路徑是相對於 YAML 檔案來解析的。 在替換現有範例或資產前，此工具會提示。
* 保持範例定義在 `help/_includes/snippets.md`、 中`help/learning-tutorials/all-samples/all-samples.md`&#x200B;`all-samples.resources/`、且資產在其目錄中保持同步。保留 `<!-- sample-item -->` 插入標記。
