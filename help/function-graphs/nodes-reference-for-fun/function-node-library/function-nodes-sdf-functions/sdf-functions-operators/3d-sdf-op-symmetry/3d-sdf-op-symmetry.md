---
title: 對稱性
description: Designer > Substance compositing graphs > Nodes 參考 > Node 函式庫> SDF 函式 > Operator > Symmetry
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '184'
ht-degree: 1%
---

# 對稱性

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![對稱圖示](./3d-sdf-op-symmetry.png "Symmetry")

**分類：** SDF 函數>運算元

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

將 SDF 形狀翻轉並複製到鏡面平面上，然後回傳基底 SDF 形狀與其複製件的聯集。<br>對稱性可同時套用於任意軸。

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
| **鏡面平面位置** *Float3* | 鏡面平面中心的世界空間位置。<br>若將對稱性套用在多個軸上，所有鏡面都會共享此位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **鏡像軸整***數3* | 設定所需的鏡像軸。<br><br>例如，（1， 0， 0） 會在 X 軸上套用對稱性。<br><br><i>預設值：（1， 0， 0）</i> |
| **Flip 軸** *Integer3* | 設定哪些軸要翻轉。<br><br>例如，（1， 0， 0） 會翻轉 X 軸上的對稱方向。<br><br><i>預設值：（0， 0， 0）</i> |
| **預偏移***浮點3* | 在套用對稱運算符之前，X、Y、Z 軸上的偏移量套用在形狀上。 |
