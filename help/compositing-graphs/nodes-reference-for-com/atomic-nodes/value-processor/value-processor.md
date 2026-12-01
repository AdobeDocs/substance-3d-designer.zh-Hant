---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/value-processor.html"
breadcrumb-title: ""
description: 使用值處理器節點，透過數學運算處理並操作材質值，進行自訂調整。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Value processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 價值處理器
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '170'
ht-degree: 1%
---

# 價值處理器

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：值處理器](../atomic-nodes.resources/comp_valueprocessor.png "原子節點：值處理器"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

計算一個 [Substance 函數圖](../../../../function-graphs/the-function-graph/the-function-graph.md) 並輸出其結果。

它類似 [於 Pixel 處理器](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)，不同的是它不會為每個像素計算一個函數，而是計算單一值，並將其呈現 [在 Substance 圖](../../../../compositing-graphs/values-compositing-graphs/values-in-substance-compositing-graphs.md)中。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="value-processor.resources/value-processor-tooltip.gif" alt="值處理器工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>


>[!TIP]
>
> 這個節點是學習 [Substance 函數圖](../../../../function-graphs/the-function-graph/the-function-graph.md)的一個不錯的起點。
> 另外要考慮，要從這個節點取得任何東西，必須必須使用這類圖並執行數學運算。
> 
> [Pixel 處理器](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)節點頁面提供有用的範例專案，方便使用函數圖表。


## 參數

|  |  |
| --- | --- |
| <b>值處理器函數</b> *任何可用的值類型* | [評估物質函數圖](../../../../function-graphs/the-function-graph/the-function-graph.md) 以計算輸出值。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入影像#</b> *灰階/彩色* | 使用 [範例顏色](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) 或 [範例灰階](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) 節點來存取指定索引輸入中的值。 |


## 範例

*即將推出。*
