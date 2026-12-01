---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/warp.html"
breadcrumb-title: ""
description: 使用 Warp 節點對材質套用扭曲效果，以創造變形與位移效果。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Warp
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Warp
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '260'
ht-degree: 0%
---

# Warp

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：曲速](../atomic-nodes.resources/comp_warp.png "原子節點：曲速"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

根據由獨立梯度輸入計算出的斜率，將輸入影像中的像素值位移，導致變形。

與定向扭曲不同，此節點會均勻地從白色區域推開，方向由漸層輸入的斜率或漸變所定義。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="warp.resources/warp-tooltip.gif" alt="曲速工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

這個節點操作起來有點麻煩，因為效果非常依賴漸層輸入：對漸層做些微調，在相同的強度值下，視覺效果可能有很大差異。 記得在這個節點上調整漸層輸入的對比度、亮度和縮放，以及強度滑桿。

如果你熟悉法線貼圖，可以想像這個節點的運作類似於將漸層輸入轉換為 [法線貼圖](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/normal/normal.md)，然後沿著法線貼圖向量定義的方向扭曲基底輸入。 事實上，這同樣的效果也可以用 [向量扭曲](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/vector-warp/vector-warp.md)來實現。 類似的效果也可以在 [「斜坡模糊](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/slope-blur/slope-blur.md)」中找到。



## 參數

|  |  |
| --- | --- |
| <b>強度</b> *浮動* | 設定扭曲強度。 |
| <b>輸入濾波模式</b> *布林* | 控制輸入取樣時使用最近或雙線性濾波。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *灰階/色彩 PRIMARY（原色）* | 彩色或灰階影像。 |
| <b>漸層輸入</b> *灰階* | 灰階輸入影像漸層的斜率決定輸出影像中的變形效果。 |


## 範例

*即將推出。*
