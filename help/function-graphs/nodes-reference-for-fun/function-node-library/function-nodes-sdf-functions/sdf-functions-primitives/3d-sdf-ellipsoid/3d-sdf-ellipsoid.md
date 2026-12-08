---
title: 橢球體
description: Designer > Substance compositing graphs > Nodes 參考：Substance compositing graphs >Node library > SDF function >Primitive > Ellipsoid
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '120'
ht-degree: 2%
---

# 橢球體

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![橢球體圖示](./3d-sdf-ellipsoid.png "橢球體")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

一個用於橢球體的 SDF 函數，橢球體是一種可調整三維半徑的圓滑形狀。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **半徑***浮點3* | 橢球體在 X、Y 和 Z 中的半徑。<br><br><i>預設值：（0.35， 0.35， 0.5）</i> |
| **中心位置** *Float3* | 橢球體樞軸的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
