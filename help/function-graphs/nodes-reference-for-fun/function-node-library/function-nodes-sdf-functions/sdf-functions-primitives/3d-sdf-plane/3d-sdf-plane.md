---
title: 平面
description: Designer > Substance 合成圖>節點參考 >節點函式庫 > SDF 函式>原始>平面
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '156'
ht-degree: 3%
---

# 平面

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![平面圖示](./3d-sdf-plane.png "平面")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

一個可調整方向、位置與大小平面的 SDF 函數。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **Normal** *Float3* | 平面的世界空間法向量，用來控制其方向。<br>向量已正規化。<br><br><i>預設值：（0， 0， 1）</i> |
| **尺寸***浮點2* | 平面的尺寸（X與Y）。<br><br><i>預設值：（1， 1）</i> |
| **厚度***浮子* | 平面的厚度，適用於所有方向。<br>當厚度增加時，平面會呈現圓滑。<br><br><i>預設值：0</i> |
| **中心位置** *Float3* | 平面樞軸的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
