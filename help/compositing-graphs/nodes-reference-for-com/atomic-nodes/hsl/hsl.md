---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/hsl.html"
breadcrumb-title: ""
description: 使用 HSL 節點調整紋理的色相、飽和度與明度，以進行色彩操作與校正。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > HSL
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: HSL
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '152'
ht-degree: 1%
---

# HSL

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：HSL](../atomic-nodes.resources/comp_hsl.png "原子節點：HSL"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

調整彩色影像的色調、飽和度與明度。

這是一個基本且易於使用的節點，在處理色彩資料時非常有用。

如果你想用其他方式編輯影像的色調，可以參考曲線、色階[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/levels/levels.md)和[對比度/亮度](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/contrast-luminosity/contrast-luminosity.md)。 [&#128279;](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/curve/curve.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="hsl.resources/hsl-tooltip.gif" alt="HSL 工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>



## 參數

|  |  |
| --- | --- |
| <b>色調</b> *浮動* | 決定輸入影像的顏色。   數值低於 0.5 會讓色相呈負向移動，高於 0.5 則會呈正向移動。 |
| <b>飽和度</b> *浮動* | 決定輸入影像色彩的飽和度。   數值低於 0.5 會降低飽和度，高於 0.5 則會增加飽和度。 |
| <b>輕盈</b> *浮動* | 決定輸入影像的亮度：數值低於 0.5 會降低亮度，高於 0.5 則增加亮度。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *顏色：* PRIMARY | 待處理的影像。 |


## 範例

*即將推出。*
