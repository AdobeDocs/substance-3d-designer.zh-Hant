---
title: 旋轉 P
description: Designer > Substance 合成圖 > 節點參考 >節點函式庫 SDF 函式> Transform > Rotate P >
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '304'
ht-degree: 0%
---

# 旋轉 P

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![旋轉 P 圖示](./3d-sdf-transform-rotate-p.png "旋轉 P")

**收錄於：** SDF 函數> 轉換

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

以可調整的角度旋轉世界空間繞軸。<br>輸出變換後的世界位置可連接至 <b>大多數 SDF 函數的 P</b> 輸入，以定義其在此轉換後的世界空間中。<br><br>使用 <b>3D 檢視器的</b> Transform 樞軸</b>輔助工具<b>來視覺化所執行的旋轉。<br><br><i>提示：</i>P 變換可以串接，但請記得結果取決於操作順序。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **角度***浮球* | 世界空間旋轉的角度依序而定。<br><br>角度會在 3D 檢視器的</b> Transform pivot</b> 輔助工具<b>中以圓<b>圈來視覺化。將相機對齊，使軸<b></b>向箭頭成為圓圈中心，這樣才能清楚看到旋轉角度以轉彎的比例呈現。 |
| **軸***向浮點3* | 定義世界空間旋轉軸的正規化向量。<br>例如： （0， 1， 0） 將繞樞軸點的 Y 軸旋轉世界空間。<br><br>軸線會在 3D 檢視器的</b> Transform pivot</b> 輔助器<b>中以箭頭<b>顯示。箭頭的顏色會映射到此向量的 XYZ 分量上。<br><br><i>預設值：（0， 1， 0）</i> |
| **樞軸位置** *Float3* | 定義旋轉原點的樞軸在世界空間中的位置。<br><br>樞軸點會透過 3D 檢視</b>器中變換樞軸</b>輔助<b>工具中箭頭<b>的起始點來視覺化。 |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
