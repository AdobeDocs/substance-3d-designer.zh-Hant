---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence-nodes.html"
breadcrumb-title: ""
description: 了解如何在 FXMaps 中使用 SetSequence 節點來建立序列模式與程序變化。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > FXMaps > Using Functions in FXMaps > Using the SetSequence nodes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 使用 SetSequence 節點
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '775'
ht-degree: 0%
---

# 使用 Set/Sequence 節點

本頁說明 **Set** 與 **Sequence** 節點，並提供 FX-Maps **情境**&#x200B;下的範例使用情境。

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## 概觀

在使用 FX-Maps **函數**&#x200B;時，偶爾會遇到想從某參數的 [Substance 函數圖](../../../../function-graphs/the-function-graph/the-function-graph.md)輸出某個值的情況，以便&#x200B;*將它用於另一個參數。* 但預設情況下，Substance 函數圖只會輸出 *一個* 值：驅動相關參數的那個值。

</td>
<td width="40%" style="border: 0;" valign="top">

![Set 與 Sequence 節點](using-the-set-sequence-nodes.resources/image2017-3-17-15-5-5.png "Set 與 Sequence 節點")

</td>
</tr>
</table>

在此情況下，您可以使用集合&#x200B;**與**&#x200B;序列&#x200B;**節點的組合**，讓您能控制單一或多個函數的變數。

此過程包含兩個步驟：

1. **Set** 節點會讓你建立一個新變數，這樣你就可以在別的地方呼叫它並賦予它值。
1. **序列**&#x200B;節點用於在步驟 1 中完整執行該邏輯，*然後再執行圖的另一個分支*——例如實際輸出當前圖的期望值的邏輯

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## 集合節點

**Set** 節點讓你設定一個新變數，並為其指派與該節點&#x200B;**&#x200B;輸入相關的類型與值。

*變數的名稱*&#x200B;由使用者輸入到節點的屬性中。

預設情況下，由此節點設定的變數僅&#x200B;*能*&#x200B;在此 Substance 函數圖的父&#x200B;*函數範圍內*&#x200B;存取——例如承載該函數定義參數的節點。

</td>
<td width="25%" style="border: 0;" valign="top">

![設定節點](using-the-set-sequence-nodes.resources/image2017-3-17-15-12-52.png "設定節點")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

在此範例中，變數名稱已設定為 ， `myVariable` 其值為 **1**。

</td>
<td width="40%" style="border: 0;" valign="top">

![設定節點範例](using-the-set-sequence-nodes.resources/image2018-8-30-17-45-35.png "設定節點範例"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## 序列節點

**Sequence** 節點讓您掌控 *Substance 函數圖的執行流程*，確保&#x200B;*第一個分支在第二個分支*&#x200B;之前完成執行。

第二個分支&#x200B;*的*&#x200B;輸出接著會傳遞給節點的輸出。

</td>
<td width="25%" style="border: 0;" valign="top">

![序列節點](using-the-set-sequence-nodes.resources/image2017-3-17-15-17-38.png "序列節點")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

在此範例中， **序列** 節點被設定為圖形的輸出。 因此&#x200B;**，函數的輸出就是 Float** 節點輸出的 0.5 **值**。

不過，在此之前， **myVariable** 變數會先設定為 **float 值 1.0**。 此變數隨後可在節點上下文的其他處&#x200B;*使用*。

</td>
<td width="40%" style="border: 0;" valign="top">

![序列節點範例](using-the-set-sequence-nodes.resources/image2018-8-30-17-49-41.png "序列節點範例"){zoomable="yes"}

</td>
</tr>
</table>

**&#x200B;**&#x200B;序列節點可以&#x200B;*串連*&#x200B;起來，以控制圖形的執行流程。

例如，您可以&#x200B;*先設定*&#x200B;一個變數，之後&#x200B;**&#x200B;更新其值，然後&#x200B;*讀取*&#x200B;最終值，同時確保這些動作按特定順序&#x200B;*執行*。

![序列節點](using-the-set-sequence-nodes.resources/image2018-8-30-17-52-27.png "鏈結序列節點鏈化"){width="80%" zoomable="yes" align="center"}

## 可變可見性

請注意，宣告的變數 *無法* 從任何地方存取！\
雖然在父層級宣告的變數可以在子層級存取，但事實 *並非*&#x200B;如此。

因此，節點中設定 *的變數無法* 在圖層級存取，而設定在圖層級 *的變數則可在* 節點的參數函數中存取。

例如，這條規則是暴露參數&#x200B;*的核心*，因為揭露實際上包含以下步驟：

1. 建立圖形輸入參數
1. 在參數的 Substance 函數圖中存取它
1. 將其值設定為函式輸出

### 範例

讓我們舉個小例子：假設我們希望象 <b>限</b> 節點的 <b>旋轉</b> 值受 **色彩/亮度** 值影響：亮度越亮，旋轉越頻繁。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

我們要做的是把所有計算都寫進 **色彩/亮度** 參數函數。 此參數將先&#x200B;*被計算*，因此該參數中設定的任何變數將可供其他節點參數使用。

</td>
<td width="50%" style="border: 0;" valign="top">

![象限屬性象限屬性](using-the-set-sequence-nodes.resources/image2018-8-30-18-1-6.png ""){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

我們的函數會很簡單：亮度會是介於 0 到 1 **之間的**&#x200B;隨機值，這個值會儲存在變數中`myRotation`，然後我們將這個值設為函&#x200B;**數的輸出。**

這表示 **Color/Luminosity** 參數的值將是隨機 *的，並* 儲存在變數中 `myRotation` 。

請注意， **Position** 屬性已經由一個隨機值定義，而 **迭代** 節點則用來取得多個隨機放置的模式。

</td>
<td width="50%" style="border: 0;" valign="top">

![象限的顏色/亮度函數](using-the-set-sequence-nodes.resources/image2018-8-30-18-4-46.png "象限的色彩/亮度函數"){zoomable="yes"}

</td>
</tr>
</table>

![圖案散落](using-the-set-sequence-nodes.resources/image2018-8-30-18-5-30.png "圖案散落"){align="center"}

<table style="border: 0; table-layout: fixed;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

既然`myRotation`變數已存在且有值，讓我們進入 Pattern Rotation **屬性的** Substance 函數圖。

</td>
<td width="50%" style="border: 0;" valign="top">

![圖案旋轉的參數函數選單](using-the-set-sequence-nodes.resources/image2018-8-30-18-7-57.png "圖案旋轉的參數函數選單")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

在函數中，我們使用 **Get Float** 節點讀取參數值`myRotation`——我們知道變數包含浮點數值——並將其設為函式的輸出。

亮度現在也控制旋轉。

</td>
<td width="25%" style="border: 0;" valign="top">

![模式旋轉的 Get float 輸出](using-the-set-sequence-nodes.resources/image2018-8-30-18-10-58.png "模式旋轉的取得浮點輸出")

</td>
</tr>
</table>


![旋轉](using-the-set-sequence-nodes.resources/image2018-8-30-18-12-25.png "圖案 旋轉圖案已旋轉"){align="center"}
