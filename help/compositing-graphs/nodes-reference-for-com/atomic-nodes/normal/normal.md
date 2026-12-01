---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/normal.html"
breadcrumb-title: ""
description: 使用法線節點處理與操作法線貼圖貼圖，以控制表面細節與光照。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Normal
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 正常
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 1%
---

# 正常

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：正常](../atomic-nodes.resources/comp_normal.png "原子節點：正常"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

從灰階影像（解讀為高度圖）計算法線貼圖。

該節點會將輸入的灰階貼圖轉換為切線空間法線貼圖輸出。 它有幾個使用者選項可以設定強度和編碼。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="normal.resources/normal-tooltip.gif" alt="一般工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

這是一個非常有用的節點，經常用於將高度貼圖輸入轉換為即時準備材料的法線貼圖。 在正常索貝[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/normal-map/normal-sobel/normal-sobel.md)爾單位和身高到正常世界單位中，還有其他替代方案。



## 參數

|  |  |
| --- | --- |
| <b>強度</b> *浮動* | 修改高度地圖的強度。   設定輸入高度圖在轉換為法線時的強度。 根據輸入地圖的不同，數值高於 100 的影響也沒多大一點。 |
| <b>標準格式</b> *布林* | 反轉高度圖（OpenGL）的 Y 座標。   設定綠色（Y）通道的編碼方式。 基本上就是「Flip Green/Y」開關。 |
| <b>Alpha 通道內容</b> *布林* | 用輸入材質填滿法線貼圖的 alpha 通道。   以輸入填充 Alpha/強制 Alpha 為 1：此功能允許將 Alpha 通道設為實心，而非將輸入作為額外 Alpha。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *灰階 PRIMARY（主要灰階* ） | 輸入影像被解讀為高度圖。 |


## 範例

*即將推出。*
