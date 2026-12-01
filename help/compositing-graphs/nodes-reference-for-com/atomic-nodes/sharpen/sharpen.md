---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/sharpen.html"
breadcrumb-title: ""
description: 使用銳化節點來強化紋理細節與邊緣，創造清晰且明確的表面細節。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Sharpen
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 磨利
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '143'
ht-degree: 2%
---

# 磨利

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：銳利](../atomic-nodes.resources/comp_sharpen.png "化 原子節點：銳化"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

## 說明

銳化節點會對輸入執行銳化操作。 它是為影像加上最後銳利感的一個實用節點。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="sharpen.resources/sharpen-tooltip.gif" alt="銳利化工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

它在數學上與 Photoshop 的 Unsharp Mask 非常相似，儘管名稱不同。 它對像是 Basecolor 地圖這類的東西效果不錯，但在像法線貼圖和金屬貼圖這類貼圖上應該避免使用。

## 輸入

<b>輸入</b> *色彩/灰階* （原色）\
應該銳化的影像。

## 參數

<b>強度</b> *浮動*\
設定銳化效果的強度。

<b>Punchthrough Alpha</b> *布林值*（當彩色影像連接到輸入</b>時<b>可用）\
決定影像的 alpha 通道是否應銳化或保持不動。

## 範例

![銳利化節點 - 範例 1](sharpen.resources/sharpen-ex.png "銳化節點 - 範例 1")
