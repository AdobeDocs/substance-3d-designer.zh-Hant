---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/node-library/spline-paths-tools/path-tools/path-2d-transform.html"
breadcrumb-title: ""
description: 使用「路徑 2D 變形」節點來進行平移、旋轉與縮放操作的路徑變形。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > Spline  Path Tools > Path Tools > Path 2D Transform
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 路徑二維轉換
user-guide-description: ""
user-guide-title: ""
source-git-commit: 7226507e2d8cca84ec61fb479e77ad998e3d27d9
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 1%
---

# 路徑二維轉換

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![節點圖示](path-2d-transform.resources/path-2d-transform-icon.png "節點圖示")

<b>分類：</b> 樣條與路徑工具>路徑工具

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 說明

使用小工具轉換路徑。

</td>
</tr>
</table>

<a name="inputs"></a>

## 輸入

|  |  |
|:---|:---|
| <b>路徑</b> <i>顏色</i> | 編碼區段路徑的清單。 將此輸入連接到 Mask to Paths[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/mask-to-paths/mask-to-paths.md) 的結果，或連接至另一個 Path-processing 節點。 |

<a name="outputs"></a>

## 輸出

|  |  |
|:---|:---|
| <b>路徑</b> <i>顏色</i> | 變形的路徑。 你可以使用 [路徑預覽](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/preview-paths/preview-paths.md) 來了解結果代表什麼，或使用其他路徑處理節點，或輸入 [路徑到樣條](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-to-spline/paths-to-spline.md) 曲線，進一步以樣條處理方式處理。 |

<a name="parameters"></a>

## 參數

|  |  |
|:---|:---|
| <b>轉換矩陣</b> <i>Float4</i> | 套用到樣條上的變換矩陣。 提供三種編輯矩陣參數的模式：<br>*- 變換小工具：*&#x200B;當選取 Spline 2D 變換節點時，調整 2D 視圖[&#128279;](../../../../../../interface/2d-view/2d-view.md)中顯示的小工具的控制柄;<br>*- 旋轉/拉伸：*&#x200B;個別控制樣條曲線的旋轉與拉伸。請注意，數值總是相對於電流轉換量來套用。 例如，將 50% 寬度套用兩次會得到 25% 寬度;<br>*- 矩陣值：* 點擊 <b>「編輯矩陣值</b> 」按鈕，直接輸入矩陣的原始數值。 |
| <b>偏移</b> <i>Float2</i> | 對 X 軸（水平）與 Y（垂直）樣條套用位置偏移。 |

## 範例

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<table>
  <tr>
    <td>
      <img src="path-2d-transform.resources/PathsPolygon_Variant1.jpg" alt="PathsPolygon_Variant1">
      <br><i>之前</i>
    </td>
    <td>
      <img src="path-2d-transform.resources/Paths2DTransform-Variant1.jpg" alt="Paths2DTransform-Variant1">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
<td style="border: 0;" valign="top">

<table>
  <tr>
    <td>
      <img src="path-2d-transform.resources/PathsPolygon_Variant1.jpg" alt="PathsPolygon_Variant1">
      <br><i>之前</i>
    </td>
    <td>
      <img src="path-2d-transform.resources/Paths2DTransform-Variant2.jpg" alt="Paths2DTransform-Variant2">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
</tr>
</table>
