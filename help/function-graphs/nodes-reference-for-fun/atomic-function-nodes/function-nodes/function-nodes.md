---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/function-nodes.html"
breadcrumb-title: ""
description: 存取 Substance 3D Designer 函數圖中的函數節點，以呼叫並執行自訂函數圖。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Function
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 功能
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '408'
ht-degree: 0%
---

# 函數節點

函數節點會根據其所代表的數學函數轉換輸入值。

雖然它們的輸入連接器通常沒有型別，但並不支援所有值類型。

## 節點列表

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Pow 節點圖示](function-nodes.resources/Pow_Node.jpg "Pow 節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**砰**

回傳第一個輸入，將其提升至第二個輸入的冪次方： `X^Y`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![2Pow 節點圖示](function-nodes.resources/2Pow_Node.jpg "2Pow 節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**2Pow**

回傳 2 的輸入值冪次方： `2^X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![平方根節點圖示](function-nodes.resources/SquareRoot_Node.jpg "平方根節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**平方根**

回傳其輸入值的平方根： `√X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![指數節點圖示](function-nodes.resources/Exponential_Node.jpg "指數節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**指數式**

回傳其輸入值的指數值： `e^X`\
`e` 大約等於 2.7182818。

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![對數節點圖示](function-nodes.resources/Logarithm_Node.jpg "對數節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**對數**

回傳其輸入值的自然對數值： `ln(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![對數 base-2 節點圖示](function-nodes.resources/LogarithmBase2_Node.jpg "對數 base-2 節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**對數進制 2**

回傳其輸入值的以 2 為底的對數： `log2(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![絕對節點圖示](function-nodes.resources/Absolute_Node.jpg "絕對節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**絕對**

回傳其輸入的絕對值： `abs(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ceil 節點圖示](function-nodes.resources/Ceil_Node.jpg "Ceil 節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**Ceil**

將其輸入值向上取整。 它回傳最小整數值，且不小於 X： `ceil(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![樓層節點圖示](function-nodes.resources/Floor_Node.jpg "樓層節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**樓層**

將其輸入值向下取整。 它會傳回最大且不大於 X 的整數值： `floor(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![線性插值節點圖示](function-nodes.resources/LinearInterpolation_Node.jpg "線性插值節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**線性插值**

回傳浮動值函數下兩個值之間的線性插值： `(1 - X) * A + X * B`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![最小節點圖示最小節點圖示](function-nodes.resources/Minimum_Node.jpg "")

</td>
<td width="75%" style="border: 0;" valign="top">

**最低**

回傳兩個輸入值中最低的一個： `min(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![最大節點圖示最大節點圖示](function-nodes.resources/Maximum_Node.jpg "")

</td>
<td width="75%" style="border: 0;" valign="top">

**最大值**

回傳兩個輸入值中最高的一個： `max(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![餘弦節點圖示](function-nodes.resources/Cosine_Node.jpg "餘弦節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**餘弦**

回傳其輸入值的餘弦值（以弧度為單位）： `cos(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![正弦節圖示](function-nodes.resources/Sine_Node.jpg "正弦節圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**正弦**

回傳其輸入值的正弦值（以弧度為單位）： `sin(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![切線節點圖示](function-nodes.resources/Tangent_Node.jpg "切線節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**切線**

回傳其輸入值的正切值（以弧度為單位）： `tan(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![弧切線 2 節點圖示](function-nodes.resources/ArcTangent2_Node.jpg "弧切線 2 切線節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**弧切線 2**

回傳輸入 2D 向量與水平向量之間的角度。

它是笛卡兒&#x200B;**函數的**&#x200B;倒數。\
不需要像一般 `atan2` 函數那樣切換輸入向量的 X 與 Y 分量。

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![絕對節點圖示](function-nodes.resources/Absolute_Node.jpg "絕對節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**笛卡兒式**

將極座標轉換為笛卡兒座標。

它是弧切函數 2 **的倒數**：`Length * Float2(cos(Angle), sin(Angle))`\
極座標是距離原點的距離以及與水平線的弧度角。

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![隨機節點圖示](function-nodes.resources/Random_Node.jpg "隨機節點圖示")

</td>
<td width="75%" style="border: 0;" valign="top">

**隨機**

回傳介於 0 與輸入值之間的隨機值 `X`

</td>
</tr>
</table>
