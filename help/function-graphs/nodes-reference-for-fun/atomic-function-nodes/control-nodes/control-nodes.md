---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/control-nodes.html"
breadcrumb-title: ""
description: Substance 3D Designer 功能圖中的存取控制節點，用以控制流程與執行邏輯。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Control
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 控制
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '502'
ht-degree: 0%
---

# 控制節點

本頁說明功能圖[&#128279;](../../../../function-graphs/the-function-graph/the-function-graph.md)的節點，其目的是控制&#x200B;*執行*&#x200B;流程。

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![如果...Else 節點](../../../../assets/IfElse_Node.jpg "如果...Else 節點")

</td>
<td width="75%" style="border: 0;" valign="top">

## 如果...否則

與程式語言類似，If...Else 節點引入了根據預先定義條件篩選結果的可能性。

</td>
</tr>
</table>

您將此節點與 [邏輯節點](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md) 及 [比較節點](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/comparison-nodes/comparison-nodes.md) 結合使用，以協助您建立檢查條件。

+++ 輸入連接器

**條件布***林*\
控制節點輸出的條件。

**若***變數類型*\
若條件為 *True ***，**&#x200B;節點輸出的值。

**Else** *變數類型*\
若 **Condition** 為 *False*，節點輸出的值。

+++

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![序列節點](../../../../assets/Sequence_Node.jpg "序列節點")

</td>
<td width="75%" style="border: 0;" valign="top">

## 序列

確保圖形的某部分會先被計算，然後再計算另一部分。

</td>
</tr>
</table>

這對於控制變數的狀態至關重要，無論是在建立、讀取還是更新時。

您可以在本文件中的「使用集合/序列節點」[&#128279;](../../../../function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence/using-the-set-sequence-nodes.md)頁面中了解更多關於序列節點的資訊。

+++ 輸入連接器

**在變數類型中** **\
圖表中應先計算的部分

**最後***變數類型*\
圖表中應最後計算的部分

+++

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Whle Loop 節點](../../../../assets/WhileLoop-Node.jpg "Whle Loop 節點")

</td>
<td width="75%" style="border: 0;" valign="top">

## While Loop

執行 **一次 Init** 分支，然後對 Exit Condition 進行 **迭代。** 環 **形車身** 則分支至 **出口條件。** 分支回傳 *True*。

迴圈完成後，節點會輸出迴圈本體&#x200B;**最後一次迭代的**&#x200B;結果。

</td>
</tr>
</table>

迴圈有隱含的最大迭代次數，可透過設定為 -1 來停用。

變數在迭代中會保留其值，且可在退出條件（Exit Cond.）中存取。\
這表示你可以在每次迭代中加入索引值，並在退出條件下檢查其值，以控制所需的迴圈數量。

>[!IMPORTANT]
>
> 連接到 **出口指令的節點。** 而 **迴圈體** 分支則無法連接到圖中其他分支。

+++ 輸入連接器

**開始。** *變數類型*\
圖中在第一次迭代之前計算出來的部分——也就是循環的起點。

**指揮部退場。** *布林*\
這個條件必須成立，才能讓迴圈停止。 每次迭代都會重新計算。\
*注意：* 最大迭代次數仍限制於 **「最大迭代次數** 」參數。

**迴圈體***變數類型*\
這個循環帶來的好處。 每次迭代都會重新計算。

+++

+++ 參數

**Max。 整數迭代** **\
節點執行的最大迭代次數。\
當以下條件中任一先被滿足時，節點停止迭代：達到最大數值或退出條件成立。\
可透過將值設定為 *-1* 來停用此最大值。 此時，只有退出條件能停止迭代。

設定「最大值」。 迭代到 -1 能提升小迴圈中的效能，因為少了一個需要追蹤和更新的計數器。

不過，要注意節點的設定，因為有可能產生 **無限迴圈** ，導致 Designer 變得無反應。

+++
