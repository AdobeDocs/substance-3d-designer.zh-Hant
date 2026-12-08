---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/release-notes/version-13-0.html"
breadcrumb-title: ""
description: 請檢視 Substance 3D Designer 13.0 版本的發行說明，以了解新節點、Substance Engine 9.0 以及入口節點。
helpx_creative_field: ""
helpx_description: Designer > Release Notes > Version 13.0
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 版本 13.0
user-guide-description: ""
user-guide-title: ""
source-git-commit: c430e734c4e1174e6e2be3d59d2eca894de84264
workflow-type: tm+mt
source-wordcount: '1671'
ht-degree: 0%
---

# 版本 13.0

這個 13.0.0 版本的 Substance 3D Designer 為材質美術師帶來了大量愛，新增了大量節點，Substance Engine 9.0 首次引入迴圈，圖表中新增了一個很棒的元素：傳送節點。 為了讓更多用戶滿意，我們引入全新的主畫面並提供更多語言。

如前版本所述，此版本不再支援 Substance 模型圖表：這表示您無法再在 Designer 中開啟、編輯或匯出此類圖表。 你可以在我們社群論壇的這篇文章[&#128279;](https://community.adobe.com/t5/substance-3d-designer-discussions/substance-model-graphs-end-of-life/td-p/13693731)中找到我們做出這個決定的所有原因。

*發行日期：2023 年 6 月 6 日*

![使用路徑](version-13-0.resources/Paths2.png "的材料 使用路徑的材料")

*封面設計：席琳· [達梅隆](https://www.artstation.com/cline)*

## 新內容

這個 13.0 版本帶來了大量新內容。 你主要會找到兩個新的節點集合：樣條工具和路徑工具。

* [樣條工具](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-tools.md) 是一組節點，用於產生和調整樣條曲線，也可用於映射、散射或扭曲影像。
* [路徑工具](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/path-tools.md) 是另一組節點，可以從遮罩中擷取一段線段、輪廓的清單，然後編輯與改善它們。

這些節點將帶來許多可能性，且肯定會帶來許多創意應用。 請參考使用 [路徑與樣條曲線工具](../../learning-tutorials/workflows/working-with-path-and-splines/working-with-path-and-spline-tools.md) 的章節，了解熟悉這些工具組所需的重要概念。

![使用樣條](version-13-0.resources/Splines.png "曲線的材料使用 樣條曲線的材料")

*封面設計： [路易絲·梅林](https://www.artstation.com/troglodette)*

### 花鍵工具

專門用於樣條的新節點可分為四大類：

#### 建立

第一類當然是產生樣條曲線的類別：

* [樣條三次曲線](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-cubic/spline-cubic.md)：從兩個點和兩個切線開始;
* [樣條多方二次曲線](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-poly-quadratic/spline-poly-quadratic.md)：從一組點開始;
* [樣條圓](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-circle/spline-circle.md)：沿著圓形形狀排列。

你也可以在樣條之間建立<b>橋接</b>，讓 2 個樣條[&#128279;](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-bridge-2-splines/spline-bridge-2-splines.md)曲線或 N 個樣條[&#128279;](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-bridge-list/spline-bridge-list.md)曲線之間有完整的樣條組合。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![樣條 立方](version-13-0.resources/SplineCubic-Demo.gif "曲線 三次曲線")

</td>
<td style="border: 0;" valign="top">

![樣條 多邊形 二次](version-13-0.resources/SplinePolyQuadratic-Demo.gif "樣條 多邊形 二次")

</td>
<td style="border: 0;" valign="top">

![樣條曲線](version-13-0.resources/SplineCircle-Demo.gif "樣條曲線")

</td>
<td style="border: 0;" valign="top">

![樣條橋列表](version-13-0.resources/SplineBridge-List_Demo.gif "樣條橋列表")

</td>
</tr>
</table>

#### 組裝

在某些情況下，你必須將多個樣條視為單一實體，因此你需要工具來管理一組樣條曲線。 樣 [條合併清單](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-merge-list/spline-merge-list.md) 允許你將所有樣條線依序連接成一個清單， [而樣條附加](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-append/spline-append.md) 節點則讓你將一個樣條線清單附加到另一個清單，透過 [樣條選擇](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-select/spline-select.md) 節點，你可以篩選並從指定清單中選取特定樣條。

#### 修改

我們也提供工具，讓你能重新加工和微調你的樣條曲線。 你會找到一個節點用來套 [用 2D 變換](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-2d-transform/spline-2d-transform.md)，例如旋轉、平移、縮放，還有另一個用來 [扭曲的節點](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-warp/spline-warp.md)<b> </b>形狀以及另外兩個用來修改厚度的 [節點](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-sample-thickness/spline-sample-thickness.md)<b> </b>或樣 [條曲線的高度](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-sample-height/spline-sample-height.md) 。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![樣條 2D 轉換](version-13-0.resources/Spline2DTransform-Demo1.gif "樣條 2D 轉換")

</td>
<td style="border: 0;" valign="top">

![樣條 變形](version-13-0.resources/SplineWarp-Demo.gif "變形")

</td>
<td style="border: 0;" valign="top">

![花鍵樣品厚度](version-13-0.resources/SplineSampleThickness-Demo.gif "花鍵樣本厚度")

</td>
<td style="border: 0;" valign="top">



</td>
</tr>
</table>

#### 渲染

最後一類是根據你的樣條曲線建立最終形狀或圖案的類別。 你腦海中第一個想到的點子，就是沿著樣條曲線重複某個形狀：散 [佈在樣條](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/scatter-on-spline-color/scatter-on-spline-color.md) 曲線節點上允許你這麼做，並有許多參數來完美控制分布（旋轉、縮放、偏移、顏色、遮色片等）。

感謝樣 [條填充](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-fill/spline-fill.md)<b> </b>節點，您可以輕鬆從封閉樣條建立圖案。 如果你想將任何材質映射到樣條曲線上，且能高度控制且精準，Spline [Mapper](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-mapper-color/spline-mapper-color.md) 節點正是為你量身打造！

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![樣條灰階上的散佈 樣條灰階](version-13-0.resources/ScatterOnSplineGrayscale-Demo.gif "上的散佈")

</td>
<td style="border: 0;" valign="top">

![樣條 填滿](version-13-0.resources/SplineFill-Demo.gif "樣條 填色")

</td>
<td style="border: 0;" valign="top">

![樣條曲線映射器顏色](version-13-0.resources/SplineMapperColor-Demo.gif "樣條曲線映射器顏色")

</td>
<td style="border: 0;" valign="top">

![樣條流映射器](version-13-0.resources/SplineFlowMapper-Demo.gif "樣條流映射器")

</td>
</tr>
</table>

### 路徑工具

[「遮罩到路徑](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/mask-to-paths/mask-to-paths.md)」節點可讓您以區段清單的形式擷取灰階圖案的邊界。

接著你可以用 [Path 2D Transform](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/path-2d-transform/path-2d-transform.md) 或 [Paths Warp](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-warp/paths-warp.md) 節點處理這些路徑，根據需要進行調整。  而且多虧了 [Paths to Spline](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-to-spline/paths-to-spline.md) 節點，你可以把 Path 轉換成 Spline，這樣就能充分利用前面提到的所有專屬於 splazy 的節點，比如散射。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![遮罩到路徑](version-13-0.resources/MaskToPaths-Demo2.gif "遮罩到路徑")

</td>
<td style="border: 0;" valign="top">

![遮罩到路徑 2](version-13-0.resources/MaskToPaths-Demo1.gif "遮罩到路徑 2")

</td>
<td style="border: 0;" valign="top">



</td>
<td style="border: 0;" valign="top">



</td>
</tr>
</table>

為了幫助你學習這些新節點，我們發布了兩個新教學：

* [樣條節簡介](https://www.adobe.com/go/designer-tutorial-splines)
* [路徑節點簡介](https://www.adobe.com/go/designer-tutorial-paths)

## 新物質引擎 v9

上述所有新節點皆基於新的 Substance Engine 版本，並充分利用其主要新功能： <b>循環</b>。

迴圈只設計給 Substance 函數圖[&#128279;](../../function-graphs/function-graphs.md)中使用，你最有可能在[像素處理器](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)、[效果映射](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)或[值處理器](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md)中實作它們。迴圈當然讓你可以輕鬆重複某個函式很多次，直到某個條件被遵守為止。 這會幫助你大幅減輕圖表的負擔，並提升準確度。

這個專門的 [教學](https://www.youtube.com/watch?v=Ggoy8G90oDI)將幫助你開始操作迴圈。

Substance Engine v9 也帶來了以下改進：

* 漸層地圖[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/gradient-map/gradient-map.md)節點漸層編輯器中的全新實體模式（即完全不插值）
* Substance 函數圖中的原子 pow（） 節點
* 在取樣器節點中新增邊框環繞選項（夾緊邊緣，重複此動作）
* 在 Warp[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/warp/warp.md) 與 [Directional Warp](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/directional-warp/directional-warp.md) 節點中的最近取樣

## 入口節點

[Portal](../../interface/the-graph-view/graph-items/graph-items.md) 節點是 Dot[&#128279;](../../interface/the-graph-view/graph-items/graph-items.md) 節點的新擴充，可以隱藏圖形中的連結。

透過此功能，您可以隱藏非常長的連線來提升圖表的可讀性，並能從圖表中任何地方快速存取關鍵節點。

這項新功能在這篇專門 [教學](https://www.adobe.com/go/designer-tutorial-portals)中有完整說明。

![入口節點](version-13-0.resources/PortalNodeFinal.gif "入口節點")

## 主畫面

當你啟動 Designer 時，你就能使用一個全新的 [主畫面](../../interface/home-screen/home-screen.md) ，就像你在其他 Adobe 產品裡一樣。 從此畫面，您可以：

* 快速建立新圖表;
* 查看最近在 Designer 中開啟的所有檔案清單，並附上大小、最後修改日期或完整檔案路徑等詳細資訊;
* 一個學習頁面，你可以找到學習資源的連結，例如介紹新功能或快速獲得技巧的教學;
* 直接連結到「新功能」畫面、關於畫面、Substance 3D 官方網站、支援社群論壇等等。

![主畫面 - 主](version-13-0.resources/HomeScreen.png "畫面 - 首頁")

![首頁 - 學習](version-13-0.resources/LearnPage.png "首頁 - 學習")

## 新語言

此版本附帶三種額外語言：

* 西班牙語（西班牙）;
* 義大利語（義大利）;
* 葡萄牙（巴西）。

提醒一下，如果你想在 Designer 中更改語言，只要前往 [「偏好設定](../../interface/preferences-window/preferences-window.md) 」，就會在「一般」區段找到所有可用語言的清單。

## 發行說明

### 13.0.0

*（2023年6月6日發行）*

### 新增

* [圖表]門戶節點
* [入職中]新主畫面
* [內容]樣條（立方）節點
* [內容]樣條（多方二次）節點
* [內容]樣條圈節點
* [內容]點列表節點
* [內容]樣條橋（2 個樣條）節點
* [內容]樣條橋（清單）節點
* [內容]樣條附加節點
* [內容]樣條選擇節點
* [內容]樣條合併清單節點
* [內容]樣條 2D 轉換節點
* [內容]樣條曲線節點
* [內容]樣條取樣高度節點
* [內容]樣條樣本厚度節點
* [內容]樣條曲線渲染節點
* [內容]樣條曲線顏色節點上的散佈
* [內容]樣條線灰階節點上的散佈
* [內容]樣條貼圖器顏色節點
* [內容]樣條貼圖灰階節點
* [內容]樣條橋接映射器顏色節點
* [內容]樣條橋接映射器灰階節點
* [內容]樣條流映射器節點
* [內容]UV Mapper Color 節點
* [內容]UV Mapper 灰階節點
* [內容]路徑到樣條曲線節點
* [內容]遮罩到路徑節點
* [內容]路徑 2D 轉換節點
* [內容]路徑多邊形節點
* [內容]預覽路徑節點
* [內容]路徑扭曲節點
* [內容]路徑選擇節點
* [內容]路徑頂點處理器節點
* [內容]路徑頂點處理器簡單節點
* [內容]路徑節點上的四邊形轉換
* [內容]光線追蹤環境遮蔽 v2
* [內容]光線追蹤彎曲正常 v2
* [內容]光線追蹤陰影 v2
* [引擎]更新至版本 9
* [引擎]函數圖中的迴圈節點
* [引擎]將實體模式加入漸層模式
* [引擎]函數圖中的原子 pow（） 節點
* [引擎]在取樣器節點中新增邊框環繞選項（夾緊邊緣/重複）
* [引擎]曲速與定向曲速節點的最近取樣
* [引擎]為銳化濾鏡加入「穿透 alpha」模式以進行色彩輸入
* [引擎]FxMap：半球嗎啡子
* [引擎]函數圖中的原子取得/集合操作
* [引擎]功能：精確使用log/log2/exp、2pow功能- 統一爐具與引擎功能
* [引擎]在方向扭曲濾鏡中新增「強度偏移」參數
* [API]支援合成圖表的預設管理
* [函數]變更函數的輸入名稱原子節點
* [本地化]新增葡萄牙語（巴西）、義大利語（義大利）及西班牙語（西班牙語）
* [本地化]在語言列表中請遵守規則「語言（國家）」
* [預設]使用情境內編輯時，請在圖表屬性中停用「預覽」與「預設」面板
* [實體模型圖表]實體模型圖表支援終止

### 修正

* [3D 檢視]場景統計中長字串的顯示會被截斷（僅限 macOS）
* [API]「structure：：Structure」模組仍包含在 API 參考中
* [API]MDL 圖中的點節點沒有定義或屬性
* [API]設定函數節點參數時的錯誤行為
* [內容] 3D Voronoi 與 3D Voronoi 分形節點會產生烹飪警告
* [引擎]「強度地圖偏移」參數對 SSE2 引擎中的灰階資料沒有影響
* [Explorer]圖 i/o 可以刪除
* [圖表]在實例中使用點陣圖時會被忽略
* [圖表]從節點建立節點時，點點位置錯誤
* [圖表]使用 &#39;Enter&#39; 鍵時，「顯示參數」對話框焦點錯誤
* [圖表]在情境編輯中使用位圖掃描時，直方圖結果錯誤
* [本地化]修正各種剪裁問題
* [參數]刪除輸入參數時會當機
* [發佈]資料夾中的圖表會在已發佈套件中移至 root 位址
* [資源]更新磁碟上已載入資源時當機
* [VisibleIf]修正條件可見性評估中的迴歸
