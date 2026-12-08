---
title: 旋轉
description: Designer > Substance 合成圖>節點參考 >節點函式庫> SDF 函式> Transform > Rotate
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '289'
ht-degree: 1%
---

# 旋轉

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![旋轉圖示](./3d-sdf-transform-rotate.png "旋轉")

**收錄於：** SDF 函數> 轉換

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

從可調整的樞軸點開始，輪流旋轉 SDF 形狀，繞一個或多個軸旋轉。<br>使用 <b>3D 檢視器的</b> Transform 樞軸</b>輔助工具<b>來視覺化所執行的旋轉。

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
| **角度***浮球* | SDF 形狀旋轉的角度（依序）。<br><br>角度會在 3D 檢視器的</b> Transform pivot</b> 輔助工具<b>中以圓<b>圈來視覺化。將相機對齊，使軸<b></b>線箭頭成為此圓的中心，以清楚看到旋轉角度為轉角的分數。<br><br><i>預設值：0</i> |
| **軸***向浮點3* | 定義 SDF 形狀旋轉軸的標準化向量。<br>例如： （0， 1， 0） 會使 SDF 形狀繞其局部樞軸的 Y 軸旋轉。<br><br>軸線會在 3D 檢視器的</b> Transform pivot</b> 輔助器<b>中以箭頭<b>顯示。箭頭的顏色會映射到此向量的 XYZ 分量上。<br><br><i>預設值：（0， 1， 0）</i> |
| **樞軸位置** *Float3* | SDF 圖形局部樞軸的全球空間位置，其中 （0， 0， 0） 將樞軸置於 SDF 圖形的中心。 定義旋轉的原點。<br><br>樞軸會透過 3D 檢視器</b>中轉換樞軸</b>輔助<b>工具中箭頭<b>的起始來視覺化。 |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
