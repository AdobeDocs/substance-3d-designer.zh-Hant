---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/directional-warp.html"
breadcrumb-title: ""
description: 使用「方向扭曲」節點對材質施加方向扭曲，以創造流動與動態效果。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Directional warp
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 定向曲速
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '231'
ht-degree: 0%
---

# 定向曲速

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：定向曲速](../atomic-nodes.resources/comp_directionalwarp.png "原子節點：定向曲速"){width="200px"}

**<b>收錄於：</b> 原子節點**

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

依照強度圖將像素沿指定方向移動，可能導致變形。

將輸入按使用者設定的方向扭曲，再乘以使用者設定的強度地圖。 它的運作方式類似 Warp，但只在特定方向上。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="directional-warp.resources/directional-warp-tooltip.gif" alt="方向扭曲工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Warp 節點是一個相當簡單但實用的節點，是其他更進階效果的良好基礎。 還有更進階的替代方案，例如其他相關節點，例如 [斜率模糊](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/slope-blur/slope-blur.md) 與 [向量扭曲](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/vector-warp/vector-warp.md)。



## 參數

|  |  |
| --- | --- |
| <b>強度</b> *浮動* | 設定扭曲強度。 |
| <b>曲速角</b> *浮動* | 設定扭曲效果的角度，以圈數為單位...... |
| <b>輸入濾波模式</b> *布林* | 控制輸入取樣<b></b>時使用最近或雙線性濾波。 |
| <b>強度圖偏移</b> *浮動* | 此值會從 <b>強度輸入</b> 影像值中扣除。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *灰階/色彩 PRIMARY（原色）* | 應套用扭曲效果的灰階或色彩輸入影像。 |
| <b>強度輸入</b> *灰階* | 灰階影像定義應套用在 <b>輸入</b> 影像上的變形程度。 |


## 範例

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![定向扭曲 - 範例 1](directional-warp.resources/dir-warp.gif "方向扭曲 - 範例 1"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![定向扭曲 - 範例 2](directional-warp.resources/dir-warp02.gif "方向扭曲 - 範例 2"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![定向扭曲 - 範例 3](directional-warp.resources/dir-warp03.gif "方向扭曲 - 範例 3"){zoomable="yes"}

</td>
</tr>
</table>
