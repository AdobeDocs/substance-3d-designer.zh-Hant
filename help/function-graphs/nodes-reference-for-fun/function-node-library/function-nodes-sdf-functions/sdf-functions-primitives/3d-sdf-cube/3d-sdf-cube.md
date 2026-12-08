---
title: 立方體
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> Primitive > Cube  SDF 函式>
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '173'
ht-degree: 2%
---

# 立方體

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![立方體圖示](./3d-sdf-cube.png "立方體")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

一個用於立方體的 SDF 功能，可調整 XYZ 大小與邊緣圓角。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **尺寸** *浮點3* | 方塊在 X、Y 和 Z 上的大小。<br><br><i>預設值：（1， 1， 1）</i> |
| **圓滑***浮子* | 套用在立方體邊緣上的圓弧半徑。<br><br><i>注意：</i> 在圓角半徑交點處可能會出現硬邊。<br><br><i>預設值：0</i> |
| **樞軸位置（本地）***Float3* | 立方體局部樞軸的世界空間位置，其中 （0， 0， 0） 將樞軸置於立方體中心。<br><br><i>預設值：（0， 0， -0.5）</i> |
| **中心位置** *Float3* | 立方體樞軸的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
