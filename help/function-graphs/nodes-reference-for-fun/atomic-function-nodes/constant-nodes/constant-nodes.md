---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/constant-nodes.html"
breadcrumb-title: ""
description: 存取 Substance 3D Designer 函數圖中的常數節點，以定義常數值與參數。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Constant
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 常數
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '582'
ht-degree: 0%
---

# 常數

常數節點是一種建立靜態值、用於 Substance 函數圖中的方法。 與變[&#128279;](../../../../function-graphs/variables/variables.md)數不同，它們無法被外部修改。

此外，本頁也提供每種資料型態及常見使用情境的額外資訊。

## 整數

常數整數產生整數，且其步長為 1。

[它們可以轉換為浮點運算，建議](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md) 在執行比加減法和簡單比較更複雜的操作時這麼做。

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![整數類型圖示](constant-nodes.resources/fn-constant-integer.png "整數類型圖示")

</td>
<td width="80%" style="border: 0;" valign="top">

**整數**

整數只有一個分量。 它作為選擇的索引非常有用，例如：

* 選擇以下拉選單形式呈現給使用者的選項。 （請參閱本頁[&#128279;](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)的「下拉清單」）
* 選擇多重交換[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md)器節點的輸入。

>[!IMPORTANT]
>
> **參數函數中的負整數** 不 *被支援*。 請參閱 [「技術問題」區塊中的此頁](../../../../technical-issues/parameters-not-working/parameters-not-working-as-expected.md) 以取得解決方法。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Integer2 類型圖示](constant-nodes.resources/fn-constant-integer2.png "Integer2 類型圖示")

</td>
<td width="80%" style="border: 0;" valign="top">

**Integer2**

Integer2 節點會產生一個靜態的 2 分量整數向量，其 `(X, Y)` 分量為\
例如，它被用來在 Tile 產生器[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/tile-generator/tile-generator.md)中設定 X 和 Y 的 2D 鋪磚。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Integer3 類型圖示](constant-nodes.resources/fn-constant-integer3.png "Integer3 類型圖示")

</td>
<td width="80%" style="border: 0;" valign="top">

**整數3**

Integer3 節點會產生一個靜態的三元整數向量，其 `(X, Y, Z)` 分量為

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Integer4 類型圖示](constant-nodes.resources/fn-constant-integer4.png "Integer4 類型圖示")

</td>
<td width="80%" style="border: 0;" valign="top">

**Integer4**

Integer4 節點會產生一個靜態的四分量整數向量，其 `(X, Y, Z, W)` 分量為

</td>
</tr>
</table>

## 浮車

常數浮點數會產生小數，而非整數，這表示它們的值永遠會在小數號之後，且可以以小於 1 的步數調整或減少。 （預設值：0.01）

[浮點數可以轉換成整數](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md) ，但會被向上或向下取整，導致資料與準確度損失。

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![浮點類型圖示](constant-nodes.resources/fn-constant-float.png "浮點類型圖示")

</td>
<td width="80%" style="border: 0;" valign="top">

**浮動**

浮點數（Float）僅有一個元件，名稱中省略了（1）以求簡潔。 浮點非常常見，用於任何需要精確控制的數值，例如滑桿或角度。\
你幾乎可以在每個節點的參數中找到它。 它也是灰階值的首選資料類型！

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Float2 字型圖示](constant-nodes.resources/fn-constant-float2.png "Float2 字型圖示")

</td>
<td width="80%" style="border: 0;" valign="top">

**Float2**

Float2 節點會產生一個靜態的 2 分量浮點向量。 元件名稱為 `X, Y`。\
它用於 [取樣座標](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)以及轉換 [偏移量](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/transforms.md)

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Float3 字型圖示](constant-nodes.resources/fn-constant-float3.png "Float3 字型圖示")

</td>
<td width="80%" style="border: 0;" valign="top">

**Float3**

Float3 節點會產生一個靜態的三組量浮點向量。 元件名稱為 `X,Y,Z`。\
它主要用於表示 [三維比例座標](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/cube-3d/cube-3d.md)，以及在不含 Alpha 資料的情況下儲存色彩的一種更簡單方式。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Float4 字型圖示](constant-nodes.resources/fn-constant-float4.png "Float4 字型圖示")

</td>
<td width="80%" style="border: 0;" valign="top">

**Float4**

Float4 會產生一個靜態的四元件浮點向量。元件名稱 `X,Y,Z,W`為 。\
這是儲存與設定 [色彩資訊的首選方式，其中 XYZW 資料代表 RGBA 值。](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md)

</td>
</tr>
</table>

## 其他

Substance 函數圖中還有另外兩種資料型態：布林值與字串。 字串是在 Designer 第 6 版中與文字[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md)節點同時引入的。

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![布林類型圖示](constant-nodes.resources/fn-constant-boolean.png "")

</td>
<td width="80%" style="border: 0;" valign="top">

**布林**

布林值是目前最簡單的資料型態，只知道兩個狀態： `True` 或 `False`、 或 `1` `0`。\
它以白色表示。 在沒有鑄造[&#128279;](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md)或使用[邏輯節點](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md)的情況下，無法在布林與整數之間互換。

這是一種極 [佳的方式，可以利用 If/Else 節點](../control-nodes/control-nodes.md#ifelse)來控制函數或圖的流動。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![字串類型圖示](constant-nodes.resources/fn-constant-string.png "字串類型圖示")

</td>
<td width="80%" style="border: 0;" valign="top">

**String**

字串節點會產生一個靜態字串，也就是一段文字。\
它通常不太能與其他函數節點結合使用。 其主要目標是作為文字節點[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md)的最終輸出。

</td>
</tr>
</table>
