---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/directional-blur.html"
breadcrumb-title: ""
description: 使用「方向模糊」節點在特定方向套用模糊效果，以創造動態模糊與條紋效果。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Directional blur
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 方向模糊
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '200'
ht-degree: 1%
---

# 方向模糊

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：方向模糊](../atomic-nodes.resources/comp_dirmotionblur.png "原子節點：方向模糊"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

依照強度貼圖在指定方向套用模糊。

此節點對輸入執行類似動態模糊的操作。 與一般[「模糊](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blur/blur.md)」節點不同，後者會在所有方向均勻模糊，「方向模糊」則沿使用者定義的角度運作。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="directional-blur.resources/directional-blur-tooltip.gif" alt="方向模糊工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

與「模糊」類似，它同樣是較快且品質較低的操作。 Anisotropic Blur[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/anisotropic-blur/anisotropic-blur.md) 提供了一個更長且品質更高的替代方案，但需在性能上做出取捨


## 方向性與各向異性模糊

下方圖片顯示在同一輸入形狀上，方向模糊與[各向異性模糊](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/anisotropic-blur/anisotropic-blur.md) 的效果，且參數相似。 各向異性模糊已設定為全各向異性且高品質。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>方向模糊</b>

![方向模糊比較](directional-blur.resources/dirblur-01.png "方向模糊比較"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

<b>各向異性模糊</b>

![各向異性模糊比較](directional-blur.resources/aniso-01.png "各向性模糊比較"){zoomable="yes"}

</td>
</tr>
</table>


## 參數

|  |  |
| --- | --- |
| <b>強度</b> *浮動* | 設定模糊半徑（以像素為單位）。 |
| <b>角度</b> *浮動* | 模糊效果的方向，以順時針方向（從水平開始）的圈數表示——即方向向量（1， 0）。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *灰階/色彩 PRIMARY（原色）* [&#128279;](../../../../learning-tutorials/essentials/glossary/glossary.md#p) | 要處理的影像。 |


## 範例

*即將推出。*
