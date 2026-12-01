---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/getting-started/workflow-overview.html"
breadcrumb-title: ""
description: 從頭到尾學習在 Substance 3D Designer 中建立程序化材質的基本工作流程。
helpx_creative_field: ""
helpx_description: Designer > Getting started > Workflow overview
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 工作流程概覽
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 9463bc7f8ff0056e1c1b958251f69a70873b2885
workflow-type: tm+mt
source-wordcount: '1117'
ht-degree: 0%
---

# 工作流程概覽

Substance 3D Designer 是一款基於節點的編輯器。 這表示幾乎所有類型的專案或資源都會涉及放置節點（建構方塊），並將它們連接起來，形成一連串操作鏈（圖）。\
本頁說明基於節點的工作流程概念，並提供可在 Designer 中撰寫的三種主要圖表類型摘要。

![資料流程簡化](workflow-overview.resources/graph-direction.png "資料流程簡化"){zoomable="yes"}

## 基於節點的工作流程

在 Designer 中工作與其他 2D 影像編輯軟體（如 Photoshop）不同。 你不需要手動執行動作（例如透過選單選項調整飽和度並調整滑桿），而是自行構建編輯或建立影像的邏輯步驟。 這是透過建立一個稱為「節點」的小積木網絡來實現的。 影像資料會從<b> 左向右</b> 穿過各個組件，這些組件之間由連結連結，決定資訊的路徑。 每個節點如果連接起來，都會對最終結果做出貢獻。

主要優點是你的工作流程變得 **非線性**：與手動執行的操作放入歷史堆疊不同，你可以隨時替換或修改節點。
如果你覺得第一次調整對最終效果太強烈，那你仍然可以回頭調整，甚至完全刪除，而不會失去後續所做的所有工作。

![圖形實例簡化](workflow-overview.resources/sub-graph.png "圖實例")

## 圖形實例工作流程

實例化圖表是 Designer 中的一個關鍵流程。 它允許你透過將圖或圖的一部分打包成可重複使用的節點來建立自己的節點。 這些稱為 [實例節點](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) ，透過重複使用圖形，讓你能更有效率地工作。\
舉例來說：你有沒有發展出一套很棒的邊緣磨損技巧？ 把它拆成獨立的圖表，在其他專案中重複使用！

關於圖實例的更多資訊，請參閱[&#128279;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)專門介紹其在 [Substance 圖](../../compositing-graphs/substance-compositing-graphs.md)中的應用的章節。

![圖表參數簡化](workflow-overview.resources/parameters-5.png "圖形參數簡化"){zoomable="yes"}

## 自訂參數

操作鏈中的任何節點都會有某種控制方式：按鈕、滑桿、可調整的設定，這些都會影響最終結果。\
如果你建立子圖或想將 Substance 檔案匯出到其他應用程式，你可以為圖表建立自己的「控制面板」，讓其他使用者能透過完全獨特的控制面板調整和修改圖表。

在這裡[&#128279;](../../learning-tutorials/essentials/key-concepts/substance-graph-key-concepts.md)了解自訂參數的一般概念，或更深入[地開始暴露參數](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)。

## 圖類型

以下您可以找到在 Substance 3D Designer 中可編輯的三種圖表類型的摘要，以及文件中相關章節的連結。

<table>
<tr style="border: 0;">
<td style="border: 0;">

![](workflow-overview.resources/graph-5.png){width="120px"}

</td>
<td style="border: 0;">

### 實質圖表

</td>
</tr>
</table>

[Substance 圖表](https://substance3d.adobe.com/) 是 Substance 3D Designer 中建立的主要圖形類型。 它們的目的是產生 <b>並處理不受特定解析度、顏色或形狀限制的二維影像資料</b> 。 它們設計為極具功能性的影像處理與生成工具，而非僅僅是靜態預設結果。

結果可以是簡單的黑白圖案、只在其他圖片上運行且不會自行產生內容的濾鏡，甚至是擁有多個通道的完整程序化材質。

Substance 圖是最 [廣泛支援的圖形](../overview/overview.md)類型，可以匯出並在各種不同的工作流程中使用。

#### 範例

以下是一些常見使用案例的典型範例。

+++ 簡單的形狀

![Substance 圖表](workflow-overview.resources/simpleshape.png "中的簡單形狀 Substance 圖表中的簡單形狀"){width="512px" zoomable="yes"}

貼紙的簡單遮罩形狀是透過產生[一段文字](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md) 和 [一個圓盤形狀](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape/shape.md)， [從光碟中擷取邊緣](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/edge-detect/edge-detect.md) ，最後 [將它們混合在一起](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md) ，然後設定為最終 [輸出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)。

帶有邊長或邊緣厚度的文字可以外部曝光，使圖表更具動態性。

+++

+++ 調整濾鏡

![Substance 圖表](workflow-overview.resources/simplefilter.png "中的調整篩選器Substance 圖表中的調整篩選器"){width="512px" zoomable="yes"}

濾鏡圖會將法線貼圖作為 [輸入](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md) （並附有自訂預覽）， [將其轉換為曲率，](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/curvature-smooth/curvature-smooth.md) 然後 [調整對比](../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/histogram-scan/histogram-scan.md) 度，以產生凸邊緣遮罩作為最終 [輸出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)。

直方圖中設定的對比值可以被曝光，使得這個濾波器與動態輸入槽結合使用時，是一個簡單但實用的濾波器。

+++

+++ 完整內容

![Substance 圖表](workflow-overview.resources/simplematerial.png "中的完整內容 Substance 圖表中的完整內容"){width="512px" zoomable="yes"}

較複雜的圖表 [則結合了兩種基底材質](../../compositing-graphs/nodes-reference-for-com/node-library/material-filters/blending-material/material-blend/material-blend.md)。 一個 [基底材質](../../compositing-graphs/nodes-reference-for-com/node-library/material-filters/pbr-utilities/base-material/base-material.md) 保持簡潔，另一個則使用一些自訂輸入來增加趣味。 遮罩用於判斷兩種材料中哪一種出現在何處，然後再設定為最終 [輸出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)。

此範例利用 [連結建立模式](../../interface/the-graph-view/link-creation-modes/link-creation-modes.md) 來簡化使用多重連結。

+++

<table>
<tr style="border: 0;">
<td style="border: 0;">

![](workflow-overview.resources/function-1.png){width="120px"}

</td>
<td style="border: 0;">

### Substance 函數圖

</td>
</tr>
</table>

函數 **處理的是單一值** （整數、浮點數、向量），而非像素集合（影像）。 函數也是節點圖，但 [涉及](../../function-graphs/nodes-reference-for-fun/function-nodes-overview/function-nodes-overview.md) 的節點及其介面與實體圖不同。

事實上，其工作流程是以數學與邏輯運算&#x200B;**為基礎**，使它們成為在 Designer 中工作更進階的方式。

函數可以在許多不同的情境中使用，主要包括：
* 修改暴露參數的 [行為](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)
* 撰寫像素處理器[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)或 FX-Maps 的[行為](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)
* 在 Substance 圖表中，針對特定目的使用 [數值](../../compositing-graphs/values-compositing-graphs/values-in-substance-compositing-graphs.md) 而非影像

#### 範例

以下是 Substance 函數圖常見使用情境中的幾個範例。

+++ 簡單函數

![簡單函數圖 簡單函數圖](workflow-overview.resources/lerpfunction.png ""){width="256px" zoomable="yes"}

在暴露參數情境下的一個簡單函數。 它會取得一個名為「Intensity」的輸入浮點值，該值被判定為從 0 到 1（一個容易理解的範圍），並將其重新映射到 0.1 - 0.8 的設定範圍。 這表示如果使用者將強度設為 0，內部會使用 0.1;如果介面設為 1，則使用 0.8，中間的值則會線性插值。 這種函式在暴露參數[&#128279;](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)時很常用，但使用自訂函數。

這個函數也可以寫 `lerp(0.1, 0.8, Intensity)` 成類似 HLSL 或 GLSL 的偽程式碼。

+++

+++ 進階功能

![進階功能](workflow-overview.resources/pixel-function.png "進階功能"){width="512px" zoomable="yes"}

這個進階函數展示了像素處理器的內部運作 [，該處理器](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md) 旨在根據第二個灰階遮罩輸入的強度調整色彩貼圖輸入的色調。

它會用系統的「$pos」變數取樣兩個輸入，然後剝除 Alpha，將色彩值轉換為 HSL，並透過與取樣後的灰階值相乘來修改色相成分。 接著它會重新組合向量，將 HSL 轉回 RGB，並重新加入 Alpha 作為最終輸出。

在偽程式碼中，這會是一個複雜得多的函式，無法容納在一行中。

+++
