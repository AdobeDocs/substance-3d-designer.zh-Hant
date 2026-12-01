---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/gradient-map.html"
breadcrumb-title: ""
description: 使用漸層映射節點將灰階值對應到顏色，使用漸層漸變來進行著色與效果。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Gradient map
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 梯度圖
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '1160'
ht-degree: 0%
---

# 梯度圖

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：梯度映射](../atomic-nodes.resources/comp_gradient.png "原子節點：梯度映射"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

使用自訂漸層重新映射影像中的灰階值。

此節點具有雙重功能：可簡單地作為<b> </b>灰階轉色彩轉換節點，或是為灰階輸入上色，我會將其映射到自訂的色彩漸變。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="gradient-map.resources/gradient-map-tooltip.gif" alt="漸層地圖工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

該節點提供先進且功能豐富的漸層編輯器，能精準地映射多種顏色：請前往 [本頁的漸層編輯器](#gradient-editor) 區了解更多。



|  |  |
| --- | --- |
| <b>色彩模式</b> *布林* | 將輸出模式設定為彩色或灰階。 |
| <b>梯度尋址</b> *布林* | 將漸層設定為重複（平鋪）或夾定超出 [0， 1] 範圍的數值。 |
| <b>梯度</b> *漸層鍵陣列* | 用於映射輸入灰階值的自訂漸層斜坡。   可在原地編輯，或使用 [漸層編輯器](#gradient-editor)進行編輯。 |

## 漸層編輯器

此視窗提供控制，可編輯漸層映射節點用來將灰階值映射到顏色的參考漸層。

可以透過以下方式從梯度地圖節點的 <b>屬性</b> 開啟：

* 點擊漸層編輯器</b>按鈕上的 <b>LMB;
* 在漸層列上的釘點上按兩下 LMB。 點擊的釘腳會自動在漸層編輯器中選取，讓您能直接編輯其數值。

![漸層編輯器](gradient-map.resources/image2017-2-17-16-13-5.png "漸層編輯器")

### 編輯漸層針腳

顏色及其在漸層條上的位置是由放置在漸層條上的針碼來控制。

每個針腳會在漸層上的位置設定一種顏色。

第一與最後針腳之前與之後的漸層部分分別設定為該針的顏色。

![漸層編輯器 - 漸層檢視](gradient-map.resources/image2017-2-17-17-27-46.png "漸層編輯器 - 漸層檢視")

以下控制項可用於編輯針腳：

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>新增釘選</b>

點擊漸層上的 LMB，或就在下方按一下，可以在你在漸層條上點擊的位置新增一個釘點。

新針腳會在該位置設定為漸層的顏色。

</td>
<td style="border: 0;" valign="top">

![漸層編輯器 - 新增釘選](gradient-map.resources/move-pin.gif "漸層編輯器 - 新增釘選")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>移動釘</b>

按住 LMB 並拖曳選取的針腳沿著漸層條移動它們。

您也可以選取針腳並使用<b></b>位置參數來設定其位置。位置是位於 [0;1] 範圍內的一個值，其中 0 是梯度的起點，1 是其終點。

![漸層編輯器 - 針腳位置參數漸](gradient-map.resources/image2015-8-27-13-56-2.png "層編輯器 - 針腳位置參數")

</td>
<td style="border: 0;" valign="top">

![漸層編輯器 - 移動釘](gradient-map.resources/movepin2.gif "漸層編輯器 - 移動釘")

</td>
</tr>
</table>

當選取多個針腳時，可以同時&#x200B;*移動*&#x200B;它們。當一個或多個針腳在移動時達到梯度的末端時，根據用於移動的滑鼠按鈕，可選擇兩種行為：

* <b>LMB：</b> 瓶子留在末端，代表它們會在到達該位置時堆疊，且相對位置會改變;
* <b>MMB：</b> 針會繞回漸層的另一端，代表它們的相對位置保持不變。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>刪除釘選</b>

選取針腳並按 Delete 鍵，或將針腳拖離漸層條以刪除它們。

</td>
<td style="border: 0;" valign="top">

![漸層編輯器 - 刪除釘圖](gradient-map.resources/removepin.gif "漸層編輯器 - 刪除釘圖")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>反轉位置</b>

鏡像選取針腳在漸層上的位置。

</td>
<td style="border: 0;" valign="top">

![漸層編輯器：反轉位置](gradient-map.resources/invert.gif "漸層編輯器：反轉位置")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>清除所有</b>

移除漸層條上的所有針腳。

</td>
<td style="border: 0;" valign="top">

![漸層編輯器 - 全部清除](gradient-map.resources/remove.gif "漸層編輯器 - 全部清除")

</td>
</tr>
</table>

<b>反轉顏色</b>

此按鈕會將所選針腳的顏色切換為負數。

<b>去飽和</b>

此按鈕會降低所選針腳所設定的顏色的飽和度。

### 插值模式

針腳設定好後，您可以使用可用的插值模式控制顏色如何從一個針腳過渡到下一個針腳：

+++線性
預設插值模式：在每個針腳間套用簡單的線性插值，使漸層均勻地推進。

+++

+++平坦切線
當將梯度之間的過渡視為貝茲曲線，其中針腳是曲線上的點時，此模式會將這些點設定為水平切線。

這會產生一種類似平滑步進插值的過渡。

選取此模式時， <b>中點</b> 參數會啟用，並可讓您偏移曲線垂直中點在兩點之間的水平位置。 這實際上將天秤在「出」與「入」之間傾斜。

+++

+++平滑
對每點之間的插值曲線套用平滑處理。

選取此模式時， <b>Smoothness</b> 參數會啟用，並可讓您調整平滑強度，其中值為 0 <b>時等於線性</b> 插值模式。

+++

+++無插值
顏色只會在針腳的位置改變，並且會保持不變，直到漸層條上的下一個針腳出現。

這導致顏色之間出現明顯的階梯，且只有針所設定的顏色會出現在漸層上。

+++

### 色彩選擇器

![漸層編輯器 - 色彩選擇器](gradient-map.resources/image2017-2-17-18-21-29.png "漸層編輯器 - 色彩選擇器")

色彩選擇器允許您以多種方式設定顏色：

* <b>漸層與色相條</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  調整小工具在漸層中的位置以及色相條中瀏海的位置，以設定顏色。

  </td>
  <td style="border: 0;" valign="top">

  ![色彩選擇器 - 漸層區域與色相條](gradient-map.resources/colorpalette.gif "顏色選擇器 - 漸層區域與色相條")

  </td>
  </tr>
  </table>

* <b>RGB、HSV 與 Alpha 滑桿</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  RGB、HSV 和 Alpha 滑桿讓你能精確設定顏色，無論是調整滑桿或直接設定其數值。

  或者，在滑桿下方的專用輸入欄位使用十六進制碼。

  </td>
  <td style="border: 0;" valign="top">

  ![色彩選擇器 - RGB、HSV 與 Alpha 滑桿](gradient-map.resources/image2017-2-17-18-31-41.png "顏色選擇器 - RGB、HSV 與 Alpha 滑桿")

  </td>
  </tr>
  </table>

* <b>在螢幕上挑選</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  使用 <b>「選擇</b> 」按鈕，並在畫面任意位置點擊 LMB，即可在該位置取樣顏色。

  </td>
  <td style="border: 0;" valign="top">

  ![色彩選擇器 - 螢幕上](gradient-map.resources/pick.gif "選擇 顏色選擇器 - 螢幕上選擇")

  </td>
  </tr>
  </table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

選取的顏色會在色彩縮圖的上半部預覽。\
下半部顯示先前使用的顏色。 雙擊左鍵即可將調整後的顏色回復到該顏色。

</td>
<td width="16.67%" style="border: 0;" valign="top">

![顏色選擇器 - 還原顏色](gradient-map.resources/image2015-8-27-14-40-39.png "顏色 顏色選擇器 - 還原顏色")

</td>
</tr>
</table>

當選取多個腳位時，RGB、HSV 和 Alpha 滑桿會變成 delta（Δ）滑桿，也就是用來讓每個腳位的值以相同幅度偏移。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

此外，以下功能可在顏色縮圖下方作為按鈕使用：

<b>反轉：</b> 將顏色切換為負片;

<b>轉灰色：</b> 降低顏色飽和度;

<b>複製&#x200B;</b>*：* 將目前選取的顏色複製到剪貼簿;

<b>貼上：</b> 切換到剪貼簿目前的顏色;

<b>sRGB</b>：使用 sRGB 色彩空間來顯示顏色。 停用時，會使用線性色彩空間;

<b>浮點數：</b> 以浮點數顯示 RGB、HSV 和 Alpha 滑桿值。

</td>
<td width="25.00%" style="border: 0;" valign="top">

![色彩選擇器 - 按鈕](gradient-map.resources/invert2.gif "顏色選擇器 - 按鈕")

</td>
</tr>
</table>

### 漸層滴管

漸層吸管是此節點最實用的功能之一，只要在參考圖片上畫一條線，就能創造出複雜的漸層。

![漸層編輯器 - 漸層選擇器](gradient-map.resources/pickgradient.gif "漸層編輯器 - 漸層選擇器")

<b>精準</b>滑桿會幫助你調整新建立的漸層，透過增加或減少按鍵數量：鍵數越低，漸層越能精確匹配你選擇的數值。

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *灰階 PRIMARY（主要灰階* ） | 要處理的灰階影像。 |


## 範例

*即將推出。*
