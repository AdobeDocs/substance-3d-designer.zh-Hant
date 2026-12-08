---
title: 縮放
description: Designer > Substance compositing graphs > Nodes 參考 Substance compositing graphs >Node 函式庫> SDF 函式> Transform > Scale
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '130'
ht-degree: 3%
---

# 縮放

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![縮放圖示](./3d-sdf-transform-scale.png "縮放")

**收錄於：** SDF 函數> 轉換

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

均勻縮放 SDF 形狀。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **SDF** *浮動* | 輸入的 SDF 形狀。 |
| **比例***浮點* | 均勻縮放因子。<br><br><i>預設值：1</i> |
| **樞軸位置** *Float3* | SDF 圖形局部樞軸的全球空間位置，其中 （0， 0， 0） 將樞軸置於 SDF 圖形的中心。 <br>定義縮放的起點。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
