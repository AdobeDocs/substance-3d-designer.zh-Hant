---
title: 無限平面
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> SDF 函式>Primitive > Infinite 平面
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '138'
ht-degree: 2%
---

# 無限平面

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![無限平面圖示](./3d-sdf-infinite-plane.png "無限平面")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

一個用於無限可調整方向與位置平面的 SDF 函數。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **Normal** *Float3* | 無限平面的世界空間法向量，用以控制其方向。<br>向量已正規化。<br><br><i>預設值：（0， 0， 1）</i> |
| **中心位置***浮點* | 平面樞軸在世界空間中的位置，以平面法線距離世界原點的距離表示。<br><br><i>預設值：0</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
