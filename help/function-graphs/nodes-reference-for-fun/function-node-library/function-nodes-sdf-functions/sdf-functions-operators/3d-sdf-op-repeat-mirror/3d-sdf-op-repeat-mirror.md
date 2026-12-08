---
title: 重複鏡像範圍
description: Designer > Substance 合成圖>節點參考 >Node 函式庫> SDF 函式> Operator > Repeat 鏡像範圍
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '248'
ht-degree: 1%
---

# 重複鏡像範圍

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![重複鏡像範圍圖示](./3d-sdf-op-repeat-mirror.png "重複鏡像範圍")

**分類：** SDF 函數>運算元

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

在 X、Y 和 Z 軸的正軸或負軸上，以規則間距鏡像並複製 SDF 形狀，可以任意次數。<br>每次這個運算子重複一個形狀時，它也會鏡像該形狀。 這在視覺上會導致形狀的原始方向與翻轉的複製品之間交替呈現。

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
| **金額 +** *整數3* | 沿著正 X、Y、Z 軸的重複數量。<br><br><i>預設值：（2， 0， 0）</i> |
| **金額 -** *整數3* | 沿負 X、Y、Z 軸的重複數量。<br><br><i>預設值：（2， 0， 0）</i> |
| **間距</b> *Float3* | 每個複製體之間的世界空間。<br><br>間距由一個立方輔助工具視覺化，大小是 X、Y 和 Z 方向重複件之間的間距。 間距從原點位置開始 <b>**，並從原點位置對稱地增加。<br><br><i>預設值：（2， 2， 2）</i> |
| **原點位置** *Float3* | 定義將被複製的 SDF 圖形中心。<br><br>原點位置由三方輔助器的中心位置來視覺化。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
