---
source-git-commit: 47c41fe42fd87d402ccf62160887ac33a1d6395f
workflow-type: tm+mt
source-wordcount: '585'
ht-degree: 0%
---
# TODO


## 一般

### 工具

* [ ] 目錄頁面範本 + 腳本，可依據目前階層更新頁面
* [ ] 將現有節點頁面更新為所提供的範本

### 新增項目

* [ ] 圖例
* [ ] 教學連結（When loop、...）
* [ ] 捷徑：為 macOS 新增觸控板捷徑
* [ ] AdobeDocs 上 Python API 文件的入口
* [ ] 「文件快顯」頁面中的範例
* [ ] 技術問題>應用程式無法啟動：手動在 Windows 上安裝 VC Redist
* [ ] 詞彙表：
  * [ ] HDR
  * [ ] 金屬感 / 金屬感
  * [ ] HDR
  * [ ] 鏡面鏡面
  * [ ] 高度地圖
  * [ ] 不透明度
  * [ ] 視錐體
  * [ ] 切空間
  * [ ] 種子 / 隨機種子
  * [ ] FX-Map
  * [ ] 像素處理器
  * [ ] 預設
  * [ ] 光柵化
* [ ] 更新 AGENTS.md 與管理技能：
  * [ ] 圖片：居中、縮放
  * [ ] 表格：自動/固定版面配置、文字對齊
* [ ] DESIGNER-12465： `Refine level` 當 Height map 缺失或平坦時，參數為惰性
* [ ] DESIGNER-12652：指引使用者使用 OpenGL 渲染器的效能疑難排解指南
* [ ] DESIGNER-11866：音色映射函數
* [ ] DESIGNER-10655：為像素處理器與 FX-Maps 新增範例 + 參考範例

### 變動

* [ ] 重組 [：使用樣條](help/learning-tutorials/workflows/working-with-path-and-splines/working-with-path-and-spline-tools.md) 曲線以優先排序樣條
* [ ] 更新 `values-in-compositing-graphs` 頁面以配合新的常數值節點（並移除黃色輪廓的提及）
* [X] 更新節點連接器視覺化 [inheritance-in-substance-compositing-graphs.md](/help/compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)
* [ ] 決定是否要在 [navigation-pin.md](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.md) 和 [the-graph-view.md](help/interface/the-graph-view/the-graph-view.md) 頁面重複顯示導覽釘圖，或只在其中一頁顯示。
  * [ ]完成後，將舊 GIF[&#128279;](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.resources/graph-pin_jumping.gif) 從釘選頁面移除。
* [ ] 更新 [3d-scene-resource.md](help\resources\3d-scene-resource\3d-scene-resource.md) 頁面（舊 gif、稱為網格的場景、場景 UDIM 狀態的過時資訊）
* [ ] 更新 [working-with-sdf-functions.md](help\learning-tutorials\workflows\working-with-sdf-functions.md) 頁面中的「P」輸入區，GIF 已變更，描述需要相應更新
* [ ] 在節點參考頁面裡，刷新面板的視覺效果（不是節點本身），它們在機制上並不過時，但看起來非常過時（尤其是漸層和等級）。

### 修正

* [ ] 修正 overview.md 圖示 [大小](help/getting-started/overview/overview.md)
* [ ] 修正頁面中 `BnW spots 2` 損壞的影像
* [ ] 在節點頁面中為第一個範例影像修正連結（例如 新聲音）
* [X] 確認欄位是否應該在 manage-parameters.md 末尾 [出現](help/compositing-graphs/manage-parameters/manage-parameters.md)

### 調查

* [ ] 前後對比元件


## 版本 16.1

### 圖形重新設計

* [X] 合成圖表
  * [X] 原子節點
  * [ ] 相關頁面
* [ ] 函數圖：
  * [ ] 原子節點
  * [ ] 類別顏色
* [ ] FX-Maps
* [X] 圖形檢視視覺化
* [X] 圖表項目
* [X] 節點尋找器

### 學習中心（`learning` 分行）

- [X] 了解哪些阻礙下載 SBS 檔案（在此[&#128279;](https://adobe-3di.slack.com/archives/CMF1JGMLY/p1790005804708379)提問）
- [X] 了解我們如何在不公開或納入目錄的情況下，進行頁面即時測試：
  - 頁面：新增至 `hold: true` 前言
  - 目錄：在目錄項目上新增 `{hide-from-toc}` 標籤
- [X] 探索樣本清單的篩選選項：Microsite？ （[範例](https://experienceleague.adobe.com/zh-hant/tools/campaign-error-codes)）
  - 評估是否擁有應用程式內的資料庫
- [ ] 自動化建立範例項目
  - [ ] 從檔案（JSON、YAML 等）導入元資料 --> 使用 SBS 資訊（如有圖形屬性 + 元資料則使用）
  - [ ] 從 SBS 版本填入最小版本
    - [ ] 設定並查詢 SBS 版本的參考，以依 Designer 版本為之
  - [X] 內嵌縮圖（點擊放大）
  - [X] `Beginner-friendly` 標記
- [ ] 為範例作者提供 SBS 驗證工具
- [X] Mention 可從 3D 資產下載的 SBS 檔案（需有效訂閱）

#### 新增項目

* [X] 登陸頁

有沒有用來做詞彙表的微型網站？

### 匯入 `.ai` 檔案

* [X] 新增 `.ai` 資源頁面
* [X] 新增 `.psd` 資源頁面
* [X] 更新 `bitmap-resource` 頁面
* [X] 更新 `vector-graphics` 頁面
* [X] 更新 `resources` 頁面

### MaterialX 匯出

* [X] 新增 `export-materialx` 頁面
* [X] 更新 `exporting-bitmaps` 頁面
* [X] 更新 `glossary` 頁面
* [X] 詳細說明色彩空間的處理方式

### 其他

* [X] 更新 `bitmap` 原子節點頁面以包含新參數
* [] X 更新`frame`頁面，新增修飾符以忽略選框選取中的影格
* [X] 在頁面中新增連結至新內容`version-16-1`
* [X] 在偏好設定中新增隨機框架顏色選項
* [ ] 以新的互動視覺化更新 `vector-editing-tools` 頁面視覺化
* [X] 將「GPU Pathtracer」重新命名為「GPU Path tracer」
