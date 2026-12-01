---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/getting-started/overview.html"
breadcrumb-title: ""
description: 了解 Substance 3D Designer 的概況，並了解其在製作程序化材質與貼圖方面的能力。
helpx_creative_field: ""
helpx_description: Designer > Getting started > Overview
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 概觀
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 9463bc7f8ff0056e1c1b958251f69a70873b2885
workflow-type: tm+mt
source-wordcount: '923'
ht-degree: 0%
---

# 概觀

[Substance 3D Designer](https://www.adobe.com/tw/products/substance3d-designer.html) 是一款用於在節點介面中創建 2D 材質、材質與濾鏡的應用程式，重點放在程序生成、參數化及非破壞性工作流程上。 它是 Substance 3D 生態系統中運行時間最長的應用程式，而用它製作的資源也最具多樣性與動態性。

以下是它與其他應用程式的比較：

|                                          | <div><img alt="Substance 3D 取樣器圖示" class="" data-preserve-html="true" id="root_content_flex_items_position_position-par_dynamic_grid_items_grid-cell_position-par_dx_table_row-r0-column-c1_position_position-par_image_713298714" src="overview.resources/sa-appicon-noshadow-256.png" title="Substance 3D 取樣器圖示" width="64px"/></div>  Substance 3D 取樣器 | <div><img alt="Substance 3D Painter 圖示" class="" data-preserve-html="true" id="root_content_flex_items_position_position-par_dynamic_grid_items_grid-cell_position-par_dx_table_row-r0-column-c2_position_position-par_image" src="overview.resources/pt-appicon-noshadow-256.png" width="64px"/></div>  Substance 3D Painter | <div><img alt="Substance 3D Designer 圖示" class="" data-preserve-html="true" id="root_content_flex_items_position_position-par_dynamic_grid_items_grid-cell_position-par_dx_table_row-r0-column-c3_position_position-par_image" src="overview.resources/ds-appicon-noshadow-256.png" title="Substance 3D Designer 圖示" width="64px"/></div>  Substance 3D Designer |
|------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **學習曲線** | 低 | 中 | 高 |
| **作者資料** | 是的 | 是的 | 是的 |
| **製作 3D 模型** | 不 | 有限\* | 有限\* |
| **作者篩選器、模式與效果** | 不 | 有限 | 是的 |
| **匯出參數化內容** | 不 | 不 | 是的 |

\*：僅限位移，詳見 <b>3D 檢視[&#128279;](../../interface/3d-view/3d-view.md)章節中的場景匯出</b>功能。

簡而言之，Substance 3D Designer 應該被視為目前技術性最高、最先進的貼圖應用程式。

它讓你幾乎可以為任何使用情境或情境撰寫內容。 這代表你不會侷限於單一輸出類型——例如UV映射網格的獨特材質或貼圖組合——而是能為更廣泛的用途創造內容。

例如，Painter 和 Sampler 中大部分的程序化、智慧內容都是從 Designer 撰寫並匯出的。 像是畫筆 Alpha、產生器、濾鏡和基礎材質這類的東西，都可以在 Designer 裡創作。

## 工作流程

Substance 3D Designer 是一款基於節點的編輯器，讓你能以多種不同複雜度的方式建構內容。 [工作流程在專門頁面](../workflow-overview/workflow-overview.md)中有進一步說明，但以下是使用該軟體的好處：

**[非線性](../../compositing-graphs/substance-compositing-graphs.md)：** 你可以同時撰寫大量材質輸出。 編輯一個遮色片或滑桿，所有連接的輸出都會自動重新計算。 再也不需要另外為基底顏色、粗糙度、法線等地圖另行撰寫。

**[非破壞](../../learning-tutorials/essentials/key-concepts/substance-graph-key-concepts.md)性：** 你可以逆轉任何動作 *，而不會* 失去任何成果。 迭代與實驗變得更快，找到更有效率的工作流程。

**[整合烘焙：](../../bakers/bakers.md)**&#x200B;軟體內建先進且極速的網格烘焙工具。您不再需要在獨立軟體中進行烘焙，也不用進行冗長的匯入與匯出流程。

**[參數化](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)：** 你可以透過單一滑桿或下拉選單，設定幾乎控制材質的任何部分。 這讓你能為單一資產增添無限的控制與變化。

## 檔案類型

該應用程式及其生態系統使用 4 種不同的檔案類型。 先說明一下：這些是從 <b>Substance 3D Designer</b> 匯出的檔案類型，可以匯入部分或所有其他 Substance 3D 應用程式。

<table>
<tr style="border: 0;">
<td style="border: 0;">

![](overview.resources/ds-sbs-48.png)

**Substance 3D 檔案**\
（包裹）

`\*.sbs`

Substance 檔案是 **Designer 的主要原始檔案** 。 當您開啟 Substance 檔案時，可以 **檢視並編輯圖表**&#x200B;中的所有節點。 它們以套件形式呈現，可以包含任意數量的資源，例如圖表、函數、點陣圖、網格等等。它們較難分享，計算速度較慢。 它們只能在 Substance 3D Designer 和 Substance Player 中開啟。

</td>
<td style="border: 0;">

![](overview.resources/sbsar-48.png)

**Substance 3D 檔案庫**

`\*.sbsar`

Substance Archives 是<b> 經過彙整、優化的</b> Substance 檔案。 它們計算起來快得多，而且可以輕鬆分享，不會有參考問題。 參數仍可調整，但編輯圖表的權限是 <b>鎖定</b>的。 Substance Archives 可用於所有 Substance 3D 應用程式，以及任何具備 [Substance 3D 整合（部分與外部外掛）的](https://experienceleague.adobe.com/zh-hant/docs/substance-3d/ecosystem/home) 應用程式，例如 Autodesk 3DS Max &amp; Maya、Unreal Engine 或 Unity Engine。

</td>
<td style="border: 0;">

![](overview.resources/bmp-96.png){width="48px"}

**靜態檔案**

`\*.tga, \*.bmp, \*.png, \*.fbx, \*.obj , ...`

Substance 3D Designer 始終支援匯出為靜態檔案格式。 2D 影像可以匯出成點陣圖檔案，3D 模型則可以匯出成常見的 3D 檔案類型。 當匯出為靜態檔案時， **所有動態功能都會喪失**。 影像解析度被鎖定，3D 模型則鎖定多邊形數。

</td>
</tr>
</table>

這通常表示在 Designer 內工作時，你會保持作品為 SBS 格式，若目標支援（例如 Painter）則匯出至 SBSAR，若不需要或完全不支援 SBSAR，則使用靜態點陣圖檔案。

## 資源類型

Substance 3D 檔案可以包含各種不同的資源，這些資源各有不同用途。 有些資源只能在 Designer 內撰寫，有些則來自外部應用程式。

<table>
<tr style="border: 0;">
<td width="16.67%" style="border: 0;">

[![](overview.resources/graph-5.png){width="150px"}](../../compositing-graphs/substance-compositing-graphs.md)

</td>
<td width="100.00%" style="border: 0;">

### 實質圖表

Substance 圖表允許你產生並處理 *2D 影像資料* ，然後輸出成一個或多個貼圖輸出。 在許多使用情境中，專案會圍繞一個或多個 Substance 圖表展開。

[請前往專門討論 Substance 圖表的區塊。](../../compositing-graphs/substance-compositing-graphs.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="16.67%" style="border: 0;">

[![](overview.resources/function-1.png){width="150px"}](../../function-graphs/function-graphs.md)

</td>
<td width="100.00%" style="border: 0;">

### Substance 函數圖

<b>函數</b> 則是更高層次的抽象與複雜度：你 *不是處理影像資料（像素值的集合），而是處理單一值* （整數、浮點數、向量）。 當您想執行較複雜的操作，或想微調特定行為時，會使用函數。 函數通常無法獨立運作，且不會在 Substance 圖表以外的情境中使用。

[請前往專門介紹 Substance 函數圖表的章節。](../../function-graphs/function-graphs.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="16.67%" style="border: 0;">

[![](overview.resources/folder-4.png){width="150px"}](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)

</td>
<td width="100.00%" style="border: 0;">

### 非圖資源

非圖形資源可以來自外部應用程式（例如 Photoshop 或 Autodesk Maya），有些也可以 *在 Designer* 內建立。 主要的差異在於它們不是基於節點的圖;它們大多是用於前述圖類型內或與之並用的元素。

存在以下資源類型：

* [點陣圖](../../resources/bitmap-resource/bitmap-resource.md)
* [向量圖形（SVG）](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)
* [3D 場景](../../resources/3d-scene-resource/3d-scene-resource.md)
* [字體](../../resources/font-resource/font-resource.md)
* [AxF 檔案](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)

</td>
</tr>
</table>
