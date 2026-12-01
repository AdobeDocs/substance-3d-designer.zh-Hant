---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/uniform-color.html"
breadcrumb-title: ""
description: 使用「均勻色彩」節點產生均勻色彩貼圖，以建立純色填色與基底圖層。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Uniform color
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 制服顏色
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 1%
---

# 制服顏色

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：均勻顏色](../atomic-nodes.resources/comp_uniform.png "原子節點：均勻顏色"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

產生平面灰階或色彩值。

這是一個簡單的節點，經常被用作加入顏色或建立特定值的起點。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="uniform-color.resources/uniform-color-tooltip.gif" alt="統一顏色工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>



>[!TIP]
>
> 效能優化
> 
> 這兩項調整都能降低節點的計算時間與記憶體佔用量：
> 
> * 如果需要灰階值，請確保將節點 [的色彩模式](#parameters) 切換為「灰階」。
> * 由於節點輸出為純色，您可以使用最低解析度。 將節點的「[輸出大小](../../../../compositing-graphs/output-size/output-size.md)」參數設定為使用「絕對」 [繼承方法](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) ，解析度為 16x16 像素。


## 參數

|  |  |
| --- | --- |
| <b>色彩模式</b> *布林* | 可在灰階與彩色輸出影像之間切換。 |
| <b>輸出顏色</b> *Float/Float4* | 選取輸出影像中使用的純色。   在使用「色彩」色彩模式時，Alpha 通道用於不透明度，其中 0 表示完全透明，1 表示完全不透明。 |


## 範例

*即將推出。*
