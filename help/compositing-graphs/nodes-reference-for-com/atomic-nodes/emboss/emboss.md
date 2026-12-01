---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/emboss.html"
breadcrumb-title: ""
description: 使用凸紋節點在材質上製作浮雕效果，為表面細節增添深度與浮雕效果。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Emboss
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 壓印
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '258'
ht-degree: 0%
---

# 壓印

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：壓印](../atomic-nodes.resources/comp_emboss.png "原子節點：壓印"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

依照指定的光源方向，為影像中形狀的側面打光，套用浮雕效果。

也就是說，節點會根據兩個輸入執行簡單的二維著色，模擬光線落在具有高度與深度變化的表面上。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="emboss.resources/emboss-tooltip.gif" alt="壓印提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

這個節點在類似 PBR 的專案中並不常用，但在某些情況下，當你想要在貼圖中做簡單烘焙光照時，它確實有用。 另外， [Emboss With Gloss](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/emboss-with-gloss/emboss-with-gloss.md) 和 [Uber Emboss](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/uber-emboss/uber-emboss.md) 則提供類似但更完整的功能。



## 參數

|  |  |
| --- | --- |
| <b>強度</b> *浮動* | 調整全域照明強度效果。   設定「高度」地圖的強度，從而設定光影效果的強度 |
| <b>光線角度</b> *浮動* | 設定模擬光線的角度。   定義浮雕影像高光的照明角度 |
| <b>高亮顏色</b> *Float/Float4* | 設定面向光線角度的區域顏色。   如果輸入影像為彩色，則設定高光的顏色。 |
| <b>陰影顏色</b> *Float/Float4* | 設定面向遠離光線角度的區域的顏色。   設定壓印影像陰影區域的顏色。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *灰階/色彩 PRIMARY（原色）* | 提供基底、未著色的色彩。 把它當作一種漫反射或底色質感來看。 |
| <b>強度輸入</b> *灰階* | 代表用於計算表面光照的高度圖。 黑色代表低，白色代表高。 |


## 範例

*即將推出。*
