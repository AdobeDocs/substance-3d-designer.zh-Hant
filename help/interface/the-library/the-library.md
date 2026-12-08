---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/the-library.html"
breadcrumb-title: ""
description: 使用 Substance 3D Designer 中的函式庫來存取和管理節點預設、材質及自訂內容。
helpx_creative_field: ""
helpx_description: Designer > Interface > Library
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 圖書館
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# 圖書館

本頁介紹 **Substance 3D Designer 的「資料庫** 」面板、其版面配置，以及提供用於搜尋與篩選內容的工具。

![圖書館圖書館](the-library.resources/library-main.png ""){width="80%" zoomable="yes" align="center"}

## 概觀

**資料庫**&#x200B;面板是一個分割視圖&#x200B;*的資源管理器*，您可以在其中找到並收集所有&#x200B;*需要在圖表中使用的資產*。

它會&#x200B;*監控您硬碟上或網路上新增至專案設定[&#128279;](../../interface/preferences-window/project-settings/project-settings.md)中「資料庫監控路徑[&#128279;](https://docs.substance3d.com/display/SDDOC/Project+Settings#ProjectSettings-proj-libraryLibrary)」清單的資料夾*。這些資料夾中發生的任何變更——新增、移除與更新內容——都會 *帶* 入 **資料庫**。

>[!WARNING]
>
> **關於自訂內容**
> 
> 雖然您的自訂資源會被加入資料庫&#x200B;**，**&#x200B;但由於現有分類的篩選規則，這些資源可能無法顯示。我們建議建立自己的篩選器，並整理在資料夾中，以確保在專案進行時能可靠找到你的內容。\
> 請參閱 [文件中的「管理自訂內容與篩選器](./managing-custom-content/managing-custom-content-and-filters.md) 」章節以取得更多資訊。

本 **函式庫** 可監控所有支援 [的資源](../../resources/resources.md)：

* 來自 [Substance Packages](../../before-you-start/overview/overview.md) （SBS）與 [Substance Archives](../../before-you-start/overview/overview.md) （SBSAR）的圖表
* [點陣圖影像](../../resources/bitmap-resource/bitmap-resource.md)
* [向量圖](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)
* [函數圖](../../function-graphs/function-graphs.md)
* [AxF 檔案](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)
* [字體](../../resources/font-resource/font-resource.md)
* [3D 場景](../../resources/3d-scene-resource/3d-scene-resource.md)

面板分為兩大部分：

* **左側的分類**&#x200B;區段
* 右側的內容&#x200B;**&#x200B;**&#x200B;區塊

## 類別

位於資料庫面板左側&#x200B;**的**&#x200B;分類&#x200B;**區段以樹狀視圖形式包含所有資產&#x200B;*分類*（即資料夾）與&#x200B;*篩選條件*。**\
您可以點擊此樹狀檢視中的任何項目，以顯示其內容以及所有子項目&#x200B;*的內容*。

### 分類

預設類別與篩選器包含所有隨 Designer 出貨的資產。 它們無法被編輯或刪除。\
預設類別包括：

* 收藏：收集您標記為「最愛」的所有資產
* [圖表項目](../../interface/the-graph-view/graph-items/graph-items.md)：列出用於組織圖表的特殊物件
* [原子節點](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)：列出 Substance 圖的 [原子節點](../../compositing-graphs/substance-compositing-graphs.md)
* [FX-Map 節點](../../function-graphs/fxmaps/fxmaps.md)：包含由 FX-Map[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md) 節點計算出的圖形特有節點
* [函數節點](../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/atomic-function-nodes.md)：列出函數圖的 [原子節點](../../function-graphs/function-graphs.md)
* [紋理產生器](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/texture-generators.md)：包含代表 [Substance 圖](../../compositing-graphs/substance-compositing-graphs.md) 譜的節點，能自主產生內容
* [篩選器](../../compositing-graphs/nodes-reference-for-com/node-library/filters/filters.md)：包含代表 [修改輸入的實體圖](../../compositing-graphs/substance-compositing-graphs.md) 的節點
* [樣條與路徑工具](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-paths-tools.md)：樣條[&#128279;](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-tools.md)與[路徑](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/path-tools.md)節點目錄
* [SDF 函數](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md#sdf-functions)：包含用於撰寫 3D SDF 函數的節點，供 [Shape splatter v2](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) 及 [3D 檢視器](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md) 節點使用
* [函數](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md)：包含代表 [函數圖的節點](../../function-graphs/the-function-graph/the-function-graph.md)
* [3D 視圖](../3d-view/3d-view.md)：提供與用於 3D 場景中基於影像照明的地圖相關的內容——例如 [3D 視圖](../../interface/3d-view/3d-view.md)中環境地圖及用於製作環境地圖的節點
* PBR 材質：可作為佔位符使用，用來測試其他節點、「配方」或自訂工作區設定的預製材質。 若想了解如何撰寫教材，我們建議參考我們專門提供的[&#128279;](../../compositing-graphs/creating-compositing-gra/material-samples/material-samples.md)教材範例。
* [數值](../../compositing-graphs/nodes-reference-for-com/node-library/values/constant.md)：用於在 Substance 圖表中產生簡單值的節點。

## 內容

資料庫的內容&#x200B;**以標示縮圖&#x200B;*的形式顯示*。**&#x200B;這些縮圖會根據以下因素呈現不同的外觀：

* [SBS 與 SBSAR](../../before-you-start/overview/overview.md) 檔案中的 [Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md)會以其&#x200B;*第一個輸出*&#x200B;來表示，若圖示由圖譜作者設定，則以自訂&#x200B;*圖示*&#x200B;表示[&#128279;](../../before-you-start/overview/overview.md)
* [&#128279;](../../resources/bitmap-resource/bitmap-resource.md)點陣圖與[向量圖形（SVG）](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)則以&#x200B;*點陣圖本身的微型渲染*&#x200B;呈現
* [3D 場景](../../resources/3d-scene-resource/3d-scene-resource.md)、 [功能圖](../../function-graphs/the-function-graph/the-function-graph.md)、 [字型](../../resources/font-resource/font-resource.md) 與 [AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md) 檔案皆以 *每種類型的通用圖示* 表示

>[!WARNING]
>
> **在縮圖問題發生時**
> 
> 我們建議針對任何與資料庫縮圖相關的問題（圖片錯誤、渲染卡在重新整理圖示等）的故障排除步驟。 就是手動觸發 *縮圖刷新*。\
> 為此，請使用&#x200B;**偏好設定視窗[&#128279;](../../interface/preferences-window/preferences-window.md)中「資料庫[&#128279;](../../interface/preferences-window/preferences-window.md)」區段中的「重建縮圖」**&#x200B;按鈕。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### 使用資料庫中的資產

若要使用資料庫中的資產，請 *將其拖曳* 到所需位置。\
您可以在「內容&#x200B;**」區段按住** Ctrl **鍵同時點擊項目，選取&#x200B;*多個*項目**。在這種情況下，拖放操作會在整個選取&#x200B;*過程中將節點置入圖表*&#x200B;中。

</td>
<td width="50%" style="border: 0;" valign="top">

![從函式庫](the-library.resources/library-create-node.gif "中刪除節點從庫中刪除節點"){zoomable="yes"}

</td>
</tr>
</table>

### 以名稱搜尋資產

位於「內容&#x200B;**」區段左**&#x200B;上角的&#x200B;**搜尋**&#x200B;列可讓您依名稱&#x200B;*搜尋*&#x200B;任何資產。以這種方式搜尋內容時，會忽略「類別&#x200B;**」區段目前的選取**，並&#x200B;*搜尋整個*&#x200B;資料庫&#x200B;**中**&#x200B;的內容。\
您可以使用搜尋&#x200B;**列旁的「篩選...**」圖示，依圖表類型&#x200B;***![](the-library.resources/library-icon-search-filter.png)篩選搜尋結果*。**

>[!NOTE]
>
> 搜尋欄會考慮你尋找的資產名稱，也會 *考慮該資產可能包含的標籤* ，或 *它所屬的分類* 。\
> 例如，輸入「*Normal*」會列出所有可用來產生或修改法線貼圖的資產。 這是發現新節點、進而發現新可能性的好方法！

![資料庫](the-library.resources/library-search-2.png "中的資產搜尋資料庫中的資產搜尋"){width="80%" zoomable="yes" align="center"}

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

### 視覺化資料庫資產

使用「顯示模式&#x200B;**」![](the-library.resources/library-icon-view-mode.png)**&#x200B;下拉式按鈕，您可以選擇內容項目的顯示大小。

</td>
<td width="25%" style="border: 0;" valign="top">

![資料庫資產檢視模式](the-library.resources/library-display-modes.png "資料庫資產檢視模式")

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

![](the-library.resources/library-icon-toggle-label.png) **「切換標籤**」按鈕可讓您顯示或隱藏節點的標籤。

</td>
<td width="50%" style="border: 0;" valign="top">

![標籤切換](the-library.resources/library-toggle-label.png "標籤切換"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

當將游標放在內容項目上時，若作者提供說明，短時間後會出現提示，並 *顯示該項目的描述* 。\
*在該項目上按* 右鍵以顯示更多資訊，包括該項目來源檔案的路徑。

</td>
<td width="40%" style="border: 0;" valign="top">

![資產資訊工具提示](the-library.resources/library-item-tooltip.png "資產資訊工具提示"){zoomable="yes"}

</td>
</tr>
</table>

>[!NOTE]
>
> 例如[&#128279;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)節點——也就是非原子節點——這條路徑是一個&#x200B;*超連結*，會在系統的檔案瀏覽器中顯示該檔案。\
> 原子節點使用特殊的混疊路徑（例如 `graphatomic://`， `structure://`...） 該資料夾無法點擊，因為它指向內部函式庫。

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### 我的最愛

您可以使用「新增至最愛」按鈕，將內容</b>區段中<b>的任何項目加入您的&#x200B;**最愛**&#x200B;清單![](the-library.resources/library-icon-favoritepng.png)**。**&#x200B;這個按鈕也可讓您 *從清單中移除* 已新增的內容。

當內容加入此清單時，它會在資料庫&#x200B;**的「最愛**」類別中可用&#x200B;**，且在搜尋圖表中節點時，該清單會顯示&#x200B;*在節點**&#x200B;選單列表的最上方&#x200B;***，前提是搜尋詞與該節點相**&#x200B;符。

</td>
<td width="30%" style="border: 0;" valign="top">

![圖書館](the-library.resources/library-favourites.png "中的最愛 圖書館中的最愛"){zoomable="yes"}

</td>
</tr>
</table>
