---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/release-notes/version-12-3.html"
breadcrumb-title: ""
description: 檢視 Substance 3D Designer 12.3 版本的發行說明，了解新功能、改進與錯誤修正。
helpx_creative_field: ""
helpx_description: Designer > Release Notes > Version 12.3
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 版本 12.3
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1098'
ht-degree: 0%
---

# 版本 12.3

<b>Substance 3D Designer 12.3</b> 透過子圖</b>（或圖形實例）的支援，將 Substance 模型圖表提升到新層次<b>，並結合<b> 「若可</b>看」控制，用於外露參數，並新增</b>一些<b>專門用於曲線編輯的新節點。此版本還新增了兩個面板（歡迎</b>面板與<b><b>新功能</b>），以提升使用者新手操作，並加入以下說明的其他小功能或錯誤修正。

發行日期： *2022 年 10 月 6 日*

![](version-12-3.resources/largef.png){width="1111px"}

## 主要特色

### 在 Substance 模型圖中支援圖形實例

如果你習慣建立圖表，你會希望能夠製作子圖（或圖形實例），以便重複使用你的作品，讓圖表更不雜亂，並提高效率。\
現在這對 Substance 模型圖也一樣：只要把子圖從 Explorer 拖放到主圖上，就可以把它當作實例節點使用。

![](version-12-3.resources/subgraph.gif){width="600px"}

我們也引入了 Substance 模型圖（例如 Output scene）的輸出節點概念。 現在，你的圖中可以有一個或多個輸出。\
當你的圖形被實例化到另一個圖中時，每個輸出都會對應一個輸出腳位。

![](version-12-3.resources/image2022-10-4-15-31-27.png){width="600px"}

當你在實例節點上按右鍵時，當然可以存取其參考的子圖來檢視或編輯它。

![](version-12-3.resources/image2022-10-4-16-28-36.png){width="600px"}

透過子圖與外顯參數，您可以建立複雜資產並套用無限變化，如下圖所示。

![](version-12-3.resources/seasons.gif){width="600px"}

### Substance 模型圖表的其他改進

* <b>若為暴露參數則顯示</b>\
  在公開參數時，您可能希望根據其他參數的狀態隱藏或顯示參數。 例如，只有在按鈕開啟時才顯示滑桿。\
  使用 <b>Visible If</b>，您可以為參數可見性加入條件，保持介面乾淨且功能完整。 這個已適用於 Substance 圖的機制現在被擴展到實質模型圖，當然，語法仍相同。 <b>\
  </b>

  ![](version-12-3.resources/visibleif.gif){width="600px"}

* <b>新增專屬曲線編輯節點</b>此版本新增了一些專門用於曲線編輯的新節點： <b>反向曲線</b> 會交換曲線的兩端， <b>曲線細分</b> 會依兩種方法在線段上增加更多頂點， <b>平滑曲線 </b>會平滑二維曲線上的所有角度，最後 <b>則是偏移曲線</b> 會膨脹或縮小二維曲線，如下所示。<b>



  ![](version-12-3.resources/curve-offset-4.gif){width="600px"}
* <b>新增圖表視窗</b>\
  <b>「新實體模型圖表</b>」視窗現在也適用於實體模型圖表。您可以自行新增範本或選擇預設範本，然後直接輸入圖表名稱並選擇該圖表要加入的套件。

  ![](version-12-3.resources/image2022-10-5-15-25-42.png){width="600px"}

### 歡迎與最新消息座談會

我們推出了兩個全新面板，幫助你開始使用 Designer：

首先， <b>歡迎 </b>面板——在你 *第一次啟動* Designer 時會顯示——提供軟體及其在 Substance 3D 生態系統中角色的整體概覽。 接著， <b>「新功能」 </b>面板——在你第一次執行 *新版本* Designer 時會顯示——快速介紹本版本引入的主要功能。

這兩個面板也可從說明選單存取。

![](version-12-3.resources/image2022-10-3-15-47-28.png)

![](version-12-3.resources/image2022-10-3-15-47-55.png)

### 其他

* <b>兩個按鈕元件用於外露布林參數</b>\
  您現在有一種新方式可以在 Substance 圖中揭露布林參數。 除了切換按鈕外，您還可以使用 <b>與自訂文字搭配的並排按鈕</b> ，讓由布林參數驅動的兩種不同模式更明顯。
* <b>解決高 DPI 螢幕的縮放問題 </b>\
  在先前版本中，Designer 無法正確處理作業系統中設定的縮放因子。 如你在下方插圖中所見，所有內容都完美管理在 4K 螢幕上，並以 125% 縮放率呈現，所有字型與按鈕都以一致的大小顯示。\
  請注意，在這個新版本中，偏好設定中的「停用高 DPI」選項已重設為 *False* ，因為此選項不再需要使用介面。

  ![](version-12-3.resources/highdpi-fix.gif){width="600px"}

* **Apple Silicon 原生支援（M1 / M2）支援 Steam 版本**\
  12.2 版 Designer 是首個全面支援基於 M1 或 M2 晶片的新蘋果機種，但 Steam 版本卻缺失了這項支援。 從現在起，所有 Designer 使用者都能在這些機器上享受更快速、更高效的使用體驗。

## 發行說明

### 12.3.0

*（2022年10月6日發行）*

**補充：**

* [一般]歡迎新用戶的入門面板
* [一般]新增面板功能提升可探索性
* [實體模型]支援子圖與實例
* [物質模型]支援：如果對暴露參數可見
* [Substance 模型]新增輸出節點的支援
* [實體模型]曲線偏移節點
* [Substance 模型]曲線還原節點
* [Substance 模型]曲線平滑節點
* [Substance 模型]曲線細分節點
* [物質模型]移植節點
* [Substance 模型]更新「Filter Scene」節點
* [Substance 模型]在節點選單中讓非原子節點可被發現
* [Substance 模型]在實例節點的情境選單中新增「開啟參考」動作
* [Substance 模型]在可傳送至 3DView 的節點情境選單中新增「在 3DView 中檢視」動作
* [Substance 模型]在節點曝光後自動顯示其屬性
* [Substance model]建立「新Substance model graph」視窗，包含範本清單
* [UI]提升 2D 檢視與 3D 檢視中影像儲存選項的一致性
* [UI]在檔案總管的情境選單中，將「連結 3D 網格」重新命名為「連結 >> 3D 場景」
* [UI]重設版面配置現套用於所有浮動視窗
* [UI]在圖表的情境選單中使用「以 3D 檢視檢視輸出」標籤
* [資料庫]支援非原子實體模型圖表
* [SBSAR]SBSAR 中支援圖譜輸出的說明
* [著色器]將所有著色器的預設 Tessellation Factor（分區因子）值設為 1
* [UI]顯示布林參數的雙按鈕元件
* [引擎]更新至版本 8.6.4
* [Steam]針對 Apple Silicon 晶片組（Apple M1 / M2）優化的組裝版本

**已修正：**

* [UI]解決高 DPI 螢幕的縮放問題
* [UI]烘焙視窗中缺少「$（udim）」範本
* [UI]在螢幕右側邊框顯示節點選單時當機（僅限 macOS）
* [UI]3D 檢視選單中的擴充按鈕無法顯示
* [UI]圖表工具列的擴充功能表不完整
* [UI]取消硬範圍啟用後參數元件值錯誤
* [3D 視圖]非預設著色器設定在 Iray 上從一個工作階段移到另一個工作階段時遺失
* [Bakers]載入沒有網格場景的烘焙視窗時當機
* [函數]將實例複製到其參考圖時當機
* [功能]修正操作節點時可能發生的當機問題
* [全球化]在日文、韓文、中文中，斜體並不總是被正確禁用
* [圖表]新 MDL 與 Substance 模型圖表的備援識別碼錯誤
* [圖表]由數值驅動的繼承參數有時計算錯誤
* [GraphRender]在計算高解析度圖表時切換引擎時會當機（僅限 macOS）
