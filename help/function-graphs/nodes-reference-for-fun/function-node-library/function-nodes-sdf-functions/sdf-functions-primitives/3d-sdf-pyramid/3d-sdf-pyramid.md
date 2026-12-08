---
title: 金字塔
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫 > SDF 函式 > Primitive > Pyramid
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '131'
ht-degree: 2%
---

# 金字塔

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![金字塔圖示](./3d-sdf-pyramid.png "金字塔")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

SDF 功能，適用於可調整高度、基座大小與基座位置的金字塔。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **高度***浮點* | 金字塔頂點自底部起的 Z-up 高度。<br><br><i>預設值：1</i> |
| **底座尺寸** *Float2* | 金字塔底面的大小（X與Y）。<br><br><i>預設值：（1， 1）</i> |
| **基位** *Float3* | 金字塔底座的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
