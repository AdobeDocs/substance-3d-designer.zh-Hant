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
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '611'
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

![](curve.resources/image2017-2-17-14-5-36.png)

</td>
</tr>
</table>

![](curve.resources/image2017-2-17-14-13-27.png)  將點模式重設為預設值。

![](curve.resources/image2017-2-17-14-12-6.png)  鎖定/解鎖兩個貝茲處理器，讓使用者可以同時或獨立移動它們。

![](curve.resources/image2017-2-17-14-14-0.png)  兩側的點數由貝茲處理員控制。

![](curve.resources/image2017-2-17-14-16-22.png)  點的右側由貝茲處理器控制，左側則保持平坦。

![](curve.resources/image2017-2-17-14-18-25.png)  點的左側由貝茲處理器控制，右側則保持平坦。

![](curve.resources/image2017-2-17-14-19-32.png)  兩側保持平坦

![](curve.resources/curvepointsmodes.gif)

### 顯示輸入直方圖

你只要點擊輸入的直方圖，就能顯示或隱藏輸入的直方圖 ![](curve.resources/image2017-2-17-14-50-13.png)

![](curve.resources/image2017-2-17-14-48-35.png)

### 分別控制每個通道（色彩輸入）

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

當你輸入一個色彩節點時，你可以調整每個通道的曲線：

只要在右上角的下拉選單中選擇你想要的曲線：

</td>
<td style="border: 0;" valign="top">

![](curve.resources/image2017-2-17-14-52-43.png)

</td>
</tr>
</table>

在 RGB 曲線模式下，您可以按/按住以下鍵 ![](curve.resources/image2017-2-17-14-55-0.png)隱藏或顯示個別通道曲線：

![](curve.resources/image2017-2-17-14-55-38.png)

### 對齊、鏡像與翻轉

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

如果你在曲線視圖上按右鍵，會看到更多選項。

<b>對齊上方：</b> 將所選點與最高點水平對齊。

<b>對齊中間：</b> 將所選點水平對齊至選取範圍的平均高度。

<b>對齊底部：</b> 將選取的點與最低點水平對齊。

</td>
<td width="50.00%" style="border: 0;" valign="top">

![](curve.resources/image2017-6-27-16-11-9.png)

</td>
</tr>
</table>

<b>水平/垂直分布：</b> 將選取軸上的點分布

<b>水平/垂直翻轉：</b> 根據所選軸將所選點翻轉。

<b>水平/垂直鏡像：</b> 依照所選軸對整條曲線進行鏡像

### 鍵盤快速鍵

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>左鍵+拖曳</b>

繪製選取框。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/ctrl.gif)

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

![](curve.resources/shift.gif)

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

![](curve.resources/altclick.gif)

</td>
</tr>
</table>

### 調整曲線的框架

在調整處理器時，你可能會遇到某個處理器在曲線視圖上切換的情況。

在這種情況下，你可以使用按鈕 ![](curve.resources/image2017-2-20-19-11-53.png) 來調整大小以符合內容。

按鈕會 ![](curve.resources/image2017-2-20-19-12-45.png) 將縮放等級重設為 1

![](curve.resources/viewzoom.gif)

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *灰階/色彩 PRIMARY（原色）* | 要處理的影像。 |


## 範例

*即將推出。*
