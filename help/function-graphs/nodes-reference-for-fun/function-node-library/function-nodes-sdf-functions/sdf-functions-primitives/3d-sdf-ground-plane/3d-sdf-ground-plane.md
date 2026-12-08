---
title: 無限接地平面
description: Designer > Substance 合成圖 > Nodes 參考 >Node 函式庫> SDF 函式 > Primitive > Infinite Ground Plane
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '104'
ht-degree: 2%
---

# 無限接地平面

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![無限地面平面圖示](./3d-sdf-ground-plane.png "無限地面平面")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

一個適用於無限接地平面且高度可調的 SDF 函數。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **高度***浮點* | Z-up 平面高度。<br><br><i>預設值：0</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
