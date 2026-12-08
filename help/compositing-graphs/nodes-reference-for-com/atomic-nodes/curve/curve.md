---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/curve.html"
breadcrumb-title: ""
description: 使用曲線節點調整材質值，使用可自訂曲線以精確控制色彩與亮度。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Curve
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 曲線
user-guide-description: ""
user-guide-title: ""
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '608'
ht-degree: 0%
---

# 曲線

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：曲線](../atomic-nodes.resources/comp_curve.png "原子節點：曲線"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

使用自訂曲線重新映射影像中的數值。

此節點提供影像色調重映射介面，類似其他 2D 影像編輯應用程式。 使用者可以放置點並調整貝茲曲線，以重新映射輸入，輸入可以是灰階或彩色。它在與漸變過渡搭配使用時特別有用，能將其重新映射到特定高度輪廓，能非常精確地建模斜角輪廓等。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="curve.resources/curve-tooltip.gif" alt="曲線工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

與大多數其他節點不同，曲線節點沒有典型的標準滑桿與參數介面，而是呈現完整的曲線編輯器。 請參閱下方可展開的使用說明。

[然而，這也意味著曲線節點的所有參數都不能暴露在子圖](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)之下。 這裡唯一的選擇是使用 [多重切換](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md) 器來切換不同的曲線曲線。



## 參數

|  |  |
| --- | --- |
| <b>套用/顯示曲線</b> *布林* | 允許將使用者曲線複製到輸出，而非套用到輸入影像 |
| <b>曲線尋址</b> *布林* | 此參數決定輸入中 [0， 1] 範圍外的 HDR 像素如何處理：是夾緊還是摺疊至 [0， 1]。 |
| <b>曲線</b> *曲線鍵陣列* | 用於映射輸入灰階值的自訂曲線。   可使用 [曲線編輯器](#curve-editor)進行編輯。 |

## 曲線編輯器

### 建立並移動一個點

若要建立一個點，只需在曲線檢視中任意位置按兩下：

![](curve.resources/createmovepoint.gif)

### 控制點影響

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

為了獲得精確結果，曲線節點為每個點提供不同的模式：

</td>
<td style="border: 0;" valign="top">

![](curve.resources/curvepointsmodes.gif){zoomable="yes"}

</td>
</tr>
</table>

![](curve.resources/reset.png){width="20px"}  將點模式重設為預設值。

![](curve.resources/lock.png){width="20px"}  鎖定/解鎖兩個貝茲處理器，讓使用者可以同時或獨立移動它們。

![](curve.resources/bezier_both.png){width="20px"} 兩側的點數由貝茲處理員控制。

![](curve.resources/bezier_r.png){width="20px"} 點的右側由貝茲處理器控制，左側則保持平坦。

![](curve.resources/bezier_l.png){width="20px"} 點的左側由貝茲處理器控制，右側則保持平坦。

![](curve.resources/flat.png){width="20px"} 兩側保持平坦

### 顯示輸入直方圖

您可以透過點擊 ![](curve.resources/histogram.png){width="20px"}來顯示或隱藏輸入的直方圖。

![](curve.resources/input_histogram.png)

### 分別控制每個通道（色彩輸入）

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

當你輸入一個色彩節點時，你可以調整每個通道的曲線：

只要在右上角的下拉選單中選擇你想要的曲線：

</td>
<td style="border: 0;" valign="top">

![](curve.resources/channels_curves.png){zoomable="yes"}

</td>
</tr>
</table>

在 RGB 曲線模式下，您可以點擊 ![](curve.resources/channels.png){width="20px"}來切換各個通道曲線。



### 對齊、鏡像與翻轉

如果你在曲線視圖上按右鍵，會看到更多選項。

* **對齊上方：** 將所選點與最高點水平對齊。
* **對齊中間：** 將所選點水平對齊至選取範圍的平均高度。
* **對齊底部：** 將選取的點與最低點水平對齊。
* **水平/垂直分布：** 將選取軸上的點分布
* **水平/垂直翻轉：** 根據所選軸將所選點翻轉。
* **水平/垂直鏡像：** 依照所選軸對整條曲線進行鏡像

### 鍵盤快速鍵

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>左鍵+拖曳</b>

繪製選取框。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Shift + 拖曳</b>

限制 X 軸或 Y 軸上的移動。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/shift_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Alt + LMB + 拖曳</b>

暫時把手折斷，讓它們能獨立移動。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/alt_lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 調整曲線的框架

在調整處理器時，你可能會遇到某個處理器在曲線視圖上切換的情況。

在這種情況下，你可以使用按鈕 ![](curve.resources/fit.png){width="20px"} 來調整大小以符合內容。

按鈕 ![](curve.resources/frame.png){width="20px"} 會將縮放等級重設為 1。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/adjust_frame.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>


## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *灰階/色彩 PRIMARY（原色）* | 要處理的影像。 |


## 範例

*即將推出。*
