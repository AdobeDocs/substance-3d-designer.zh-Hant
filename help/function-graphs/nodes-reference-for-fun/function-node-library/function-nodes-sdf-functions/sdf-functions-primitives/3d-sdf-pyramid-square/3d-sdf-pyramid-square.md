---
title: 金字塔正方形
description: Designer > Substance 合成圖>節點參考 >Node 函式庫> SDF 函式 > Primitive > Pyramid square
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '140'
ht-degree: 2%
---

# 金字塔正方形

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![金字塔方形圖示](./3d-sdf-pyramid-square.png "金字塔方形")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

SDF 功能適用於方形底座的金字塔，可調整高度與底座位置。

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
| **基底尺寸***浮點* | 金字塔底邊的長度。<br>所有邊長度相等。<br><br><i>預設值：1</i> |
| **基位** *Float3* | 金字塔底座的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
