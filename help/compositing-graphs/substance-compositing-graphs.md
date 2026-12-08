---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs.html"
breadcrumb-title: ""
description: 了解 Substance 3D Designer 中的 Substance 合成圖表，以建立程序化材質貼圖與材質工作流程。
helpx_creative_field: ""
helpx_description: Designer > Substance graphs
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 實質圖表
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '347'
ht-degree: 0%
---

# 實質圖表

<table>
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

[![](substance-compositing-graphs.resources/graph-5.png){width="120px"}](https://substance3d.adobe.com/)

</td>
<td width="80%" style="border: 0;" valign="top">

Substance 圖表是 Substance 3D Designer 中建立的主要圖形類型。 它們的目的是產生 **並處理不受特定解析度、顏色或形狀限制的二維影像資料** 。 它們設計為極具功能性的影像處理與生成工具，而非僅僅是靜態預設結果。

結果可以是簡單的黑白圖案、只在其他圖片上運行且不會自行產生內容的濾鏡，甚至是擁有多個通道的完整程序化材質。

Substance 圖是最 [廣泛支援的圖形](../before-you-start/overview/overview.md)類型，可以匯出並在各種不同的工作流程中使用。

</td>
</tr>
</table>

## 範例

以下是一些常見使用案例的典型範例。

+++ 簡單的形狀

![Substance 圖表](substance-compositing-graphs.resources/simpleshape.png "中的簡單形狀 Substance 圖表中的簡單形狀"){width="80%" zoomable="yes" align="center"}

貼紙的簡單遮罩形狀是透過產生 [一段文字](../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md) 和 [一個圓盤形狀](../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape/shape.md)， [從光碟中擷取邊緣](../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/edge-detect/edge-detect.md) ，最後 [將它們混合在一起](../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md) ，然後設定為最終 [輸出](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)。

帶有邊長或邊緣厚度的文字可以外部曝光，使圖表更具動態性。

+++

+++ 調整濾鏡

![Substance 圖表](substance-compositing-graphs.resources/simplefilter.png "中的調整篩選器Substance 圖表中的調整篩選器"){width="80%" zoomable="yes" align="center"}

濾鏡圖會將法線貼圖作為 [輸入](../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md) （並附有自訂預覽）， [將其轉換為曲率，](../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/curvature-smooth/curvature-smooth.md) 然後 [調整對比](../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/histogram-scan/histogram-scan.md) 度，以產生凸邊緣遮罩作為最終 [輸出](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)。

直方圖中設定的對比值可以被曝光，使得這個濾波器與動態輸入槽結合使用時，是一個簡單但實用的濾波器。

+++

+++ 完整內容

![Substance 圖表](substance-compositing-graphs.resources/simplematerial.png "中的完整內容 Substance 圖表中的完整內容"){width="80%" zoomable="yes" align="center"}

較複雜的圖表 [則結合了兩種基底材質](../compositing-graphs/nodes-reference-for-com/node-library/material-filters/blending-material/material-blend/material-blend.md)。 一個 [基底材質](../compositing-graphs/nodes-reference-for-com/node-library/material-filters/pbr-utilities/base-material/base-material.md) 保持簡潔，另一個則使用一些自訂輸入來增加趣味。 遮罩用於判斷兩種材料中哪一種出現在何處，然後再設定為最終 [輸出](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)。

此範例利用 [連結建立模式](../interface/the-graph-view/link-creation-modes/link-creation-modes.md) 來簡化使用多重連結。

+++
