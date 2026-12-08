---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/2d-view/color-sampler.html"
breadcrumb-title: ""
description: 在 2D 視圖中使用色彩取樣器工具，從紋理中取樣色彩以精確匹配顏色。
helpx_creative_field: ""
helpx_description: Designer > Interface > 2D view > Color sampler tool
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 色彩取樣工具
user-guide-description: ""
user-guide-title: ""
source-git-commit: d570940b578528008f7924aa66dc339fb468e76a
workflow-type: tm+mt
source-wordcount: '406'
ht-degree: 0%
---

# 色彩取樣工具

![色彩取樣工具](color-sampler.resources/color-sampler-demo.png "色彩取樣工具"){zoomable="yes"}

色彩取樣器工具讓你<b>在調整參數或切換節點時，追蹤 2D 視圖[&#128279;](../../../interface/2d-view/2d-view.md)中特定像素</b>的值。

它會在視窗中放置一個針腳，並取樣該位置像素的顏色與位置。

## 使用此工具

請依照以下步驟存取並使用此工具：

1. 點擊 2D 檢視工具列中的「![](color-sampler.resources/color-sampler-information-button.png)<b>資訊</b>」按鈕以開啟資訊停靠點與工具列
1. 點擊![](color-sampler.resources/color-sampler-tool-icon.png)<b>資訊工具列中的色彩取樣器工具</b>按鈕
1. 在視窗中，點擊你想要取樣的特定像素以放置![](color-sampler.resources/color-sampler-pin-icon.png)<b>釘選</b>
1. 檢視資訊停靠區專用區段中取樣的數值
1. 使用完工具後，點擊![](color-sampler.resources/color-sampler-remove-pin.png)<b>「刪除</b>」按鈕以移除視圖上的釘腳。\
   您也可以點擊該釘選，然後在快顯選單中選擇「刪除」動作來移除。

以下是該工具實際運作的示範：

![色彩取樣器：使用工具](color-sampler.resources/color-sampler-demo.gif "顏色取樣器：使用該工具"){zoomable="yes"}

*點擊放大*

+++複製取樣後的 RGBA 值
你可以點擊腳位上的右鍵，並在情境選單中選擇「複製 RGBA 值」動作，來複製取樣的數值。

複製的數值可以使用 <b>顏色縮圖</b>貼入參數中。

資訊面板中的顏色縮圖也可以直接拖放到這些參數的顏色縮圖上。

![色彩取樣器：複製 RGBA 值](color-sampler.resources/color-sampler-demo-copy-rgba-values.gif "顏色取樣器：複製 RGBA 值"){zoomable="yes"}



*點擊放大*

+++

## 取樣資訊

<table>
<tr style="border: 0;">
<td width="70.00%" style="border: 0;" valign="top">

資訊分為三種類型與兩種格式。

* <b>儲存在影像各 RGBA 通道中的取樣值</b> ：\
  變異\* / 浮點數
* <b>HSV 表示中取樣的顏色</b> ：\
  8 位元整數 / 浮點數
* <b>像素的位置</b> （以像素數及正規化影像空間表示）：\
  整數/浮點數

</td>
<td width="30.00%" style="border: 0;" valign="top">

![抽樣資訊](color-sampler.resources/color-sampler-information.png "抽樣資訊"){zoomable="yes"}

</td>
</tr>
</table>

此值取決於影像所使用的位元深度。 在 Substance 圖中，位元深度由 <b>輸出格式控制</b> [基礎參數](../../../compositing-graphs/graph-parameters/graph-parameters.md)。

可用的位元深度如下：

* <b>8 位元整數：</b> 256 個整數值，範圍從 0 到 255。
* <b>16 位元整數：</b> 65,536 個整數值，範圍從 0 到 65,535。
* <b>HDR 低精度（16 位元）：</b>以 16 位元編碼的浮點數值。
* <b>HDR 高精度（32 位元）：</b>以 32 位元編碼的浮點數值。 這是 Designer 中可用的最高精度。
