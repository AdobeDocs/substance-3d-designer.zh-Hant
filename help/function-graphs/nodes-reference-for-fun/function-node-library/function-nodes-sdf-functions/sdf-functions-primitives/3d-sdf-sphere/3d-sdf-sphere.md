---
title: 球體
description: Designer > Substance 合成圖>節點 參考 Node 函式庫> SDF 函式>Primitive > Sphere > Substance compositing graphs
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '105'
ht-degree: 4%
---

# 球體

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![球體圖示](./3d-sdf-sphere.png "球體")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

一個用於簡單球體的 SDF 函數。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **半徑***浮點* | 球體的半徑。<br><br><i>預設值：0.5</i> |
| **中心位置** *Float3* | 球體樞軸的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
