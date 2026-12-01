---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/blur.html"
breadcrumb-title: ""
description: 使用模糊節點對貼圖套用模糊效果，以平滑細節並創造柔焦效果。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Blur
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 模糊
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '172'
ht-degree: 2%
---

# 模糊

<table>
<tr style="border: 0;">
<td width="41.60%" style="border: 0;" valign="top">

![原子節點：模糊](../atomic-nodes.resources/comp_blur.png "原子節點：模糊"){width="200px"}

**收錄於：** 原子節點

**很簡單**

</td>
<td width="58.30%" style="border: 0;" valign="top">

## 說明

模糊節點執行「框模糊」操作：將像素值在一定距離內取平均，導致畫面模糊且不銳利。 它提供 Substance 3D Designer[&#128279;](https://www.adobe.com/tw/products/substance3d-designer.html) 中最簡單、最快且最基本的模糊操作。

雖然模糊適合快速且簡單的操作，例如稍微柔化邊緣，但在要求較高的環境 [下，Blur HQ](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/blur-hq/blur-hq.md) 會是更好的選擇，以犧牲效能換取品質。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%"></td>
<td style="border: 0; text-align: center"><img src="blur.resources/blur-tooltip.gif" alt="模糊工具提示" /></td>
<td style="border: 0; width: 15%"></td>
</tr>
</table>

## 參數

* **強度**：0-無限\
  設定模糊的強度或距離。 這個數值沒有被封頂，但在數值較高時，整張影像會變成平均顏色。

以下範例顯示該節點在使用高值（此例為 50）時，左邊顯示模糊值，而 [右側則顯示模糊 HQ](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/blur-hq/blur-hq.md) 。 在大約 1-2 的數值下，差異不明顯。

| Blur（Atomic） | Blur HQ |
| --- | --- |
| <div><img class="" data-preserve-html="true" id="root_content_flex_items_position_position-par_dx_table_row-r1-column-c0_dynamic_grid_items_grid-cell_position-par_image" src="blur.resources/blur-example.png"/></div> | <div><img class="" data-preserve-html="true" id="root_content_flex_items_position_position-par_dx_table_row-r1-column-c1_dynamic_grid_items_grid-cell_position-par_image" src="blur.resources/blur-hq.png"/></div> |
