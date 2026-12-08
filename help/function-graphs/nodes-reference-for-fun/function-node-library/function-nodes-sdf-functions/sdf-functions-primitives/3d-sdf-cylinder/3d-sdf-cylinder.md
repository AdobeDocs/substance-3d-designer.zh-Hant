---
title: 圓柱體
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> SDF 函式 > Primitive > Cylinder
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 2%
---

# 圓柱體

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![圓柱圖示](./3d-sdf-cylinder.png "圓柱")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

適用於可調整高度、半徑及邊緣圓角的圓柱體的 SDF 函數。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **高度***浮點* | 圓柱體從底部起的 Z-up 高度。<br><br><i>預設值：1</i> |
| **半徑***浮點* | 圓柱體的半徑。<br><br><i>預設值：0.5</i> |
| **圓滑***浮子* | 套用在圓柱邊緣上的圓弧半徑。<br><br><i>注意：</i> 在圓弧半徑交會處可能會出現硬邊。<br><br><i>預設值：0</i> |
| **樞軸位置（本地）***Float3* | 圓柱體局部樞軸的世界空間位置，其中 （0， 0， 0） 將樞軸置於圓柱中心。<br><br><i>預設值：（0， 0， -0.5）</i> |
| **中心位置** *Float3* | 圓柱體樞軸在世界空間的位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
