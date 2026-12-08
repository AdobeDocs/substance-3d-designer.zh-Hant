---
title: 翻轉
description: Designer > Substance 合成圖>節點參考 Substance 合成圖>節點函式庫> SDF 函數> Transform > Flip
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '121'
ht-degree: 2%
---

# 翻轉

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![翻轉圖示](./3d-sdf-transform-flip.png "翻轉")

**收錄於：** SDF 函數> 轉換

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

對輸入的 SDF 形狀套用鏡像變換。<br>基本上是在所選軸上執行負比例。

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
| **鏡像軸整***數3* | 使用 Integer3 來設定所需的鏡像軸。<br>例如： （1， 0， 0） 將鏡像 X 軸。<br><br><i>預設值：（1， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
