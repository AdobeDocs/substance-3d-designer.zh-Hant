---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/pixel-processor.html"
breadcrumb-title: ""
description: 使用像素處理器節點，利用自訂表達式處理單一像素，進行進階紋理操作。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Pixel processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 像素處理器
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '359'
ht-degree: 0%
---

# 像素處理器

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：像素處理器](../atomic-nodes.resources/comp_pixelprocessor.png "原子節點：像素處理器"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

產生一張影像，其中每個像素的值都是指定 [Substance 函數圖形](../../../../function-graphs/the-function-graph/the-function-graph.md)的結果。

像素處理器允許您對每個輸出回傳的像素執行自訂函式，並設定在可選輸入上。

它是迄今為止最萬用的節點，因為它允許執行任何數學運算，並在你的圖表中返回結果。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="pixel-processor.resources/pixel-processor-tooltip.gif" alt="像素處理器工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

跟 FX-Map[&#128279;](../../../../function-graphs/fxmaps/fxmaps.md) 類似，它需要設定內部功能才能執行任何操作。Pixel 處理器與 FX-Map 的不同之處在於，它不專注於放置圖案，而是有多項功能控制圖案形狀與位置。 取而代之的是，每個像素都同時執行一個函數，且每個像素都不知道鄰近像素的計算結果。

Pixel 處理器與 Value 處理器[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md)類似，後者僅支援單一值，且相較於 Pixel 處理器，能提供良好的最佳化。

對於習慣在節點式編輯器中建立 [著色器](../../../../learning-tutorials/essentials/glossary/glossary.md#s) 函數的人來說，Pixel 處理器應該能提供一個熟悉的環境。

>[!TIP]
>
> 請參閱 [下方範例專案](#sample-projects) 區段，了解如何開始使用 Pixel 處理器與 [Substance 函數圖表](../../../../function-graphs/the-function-graph/the-function-graph.md)。
> 使用這類圖並執行數學運算是從此節點取得任何結果的必要條件。
>
> [Value 處理器](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md)節點也是學習 的良好起點。
> 
> 我們也建議熟悉 UV、[&#128279;](../../../../learning-tutorials/essentials/glossary/glossary.md#u) [材質取樣](../../../../learning-tutorials/essentials/glossary/glossary.md#t)與向量的概念。


## 參數

|  |  |
| --- | --- |
| <b>色彩模式</b> *布林* | 可在灰階與彩色輸出影像之間切換。 |
| <b>每像素函數</b> *Float/Float4* | [輸出影像中每像素計算的物質函數圖](../../../../function-graphs/the-function-graph/the-function-graph.md) 。   使用 [Get Float2](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md) 節點設定為 <b>$pos</b> 變數，以存取 [目前像素的正規化](../../../../learning-tutorials/essentials/glossary/glossary.md#n) 位置。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入影像#</b> *灰階/彩色* | 使用 [範例顏色](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) 或 [範例灰階](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) 節點來存取指定索引輸入中的值。 |


## 範例

*即將推出。*


## 範例專案

<table style="border: 0">{{sample-pixel-processor}}{{sample-pixel-processor-convolution}}{{sample-pixel-processor-loop}}{{sample-functions-in-sbs-graphs}}
</table>
