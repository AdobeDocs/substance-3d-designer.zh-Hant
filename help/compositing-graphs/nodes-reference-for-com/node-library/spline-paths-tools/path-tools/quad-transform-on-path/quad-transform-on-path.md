---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/node-library/spline-paths-tools/path-tools/quad-transform-on-path.html"
breadcrumb-title: ""
description: 使用「路徑上的四邊形變換」節點，對沿路徑曲線的元素套用二次變換。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > Spline  Path Tools > Path Tools > Quad Transform on Path
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 路徑上的四邊形轉換
user-guide-description: ""
user-guide-title: ""
source-git-commit: 7226507e2d8cca84ec61fb479e77ad998e3d27d9
workflow-type: tm+mt
source-wordcount: '182'
ht-degree: 2%
---

# 路徑上的四邊形轉換

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![節點圖示](quad-transform-on-path.resources/quad-transform-on-paths-icon.png "節點圖示")

<b>分類：</b> 樣條與路徑工具>路徑工具

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 說明

使用 4 個控制柄來變形路徑。

</td>
</tr>
</table>

<a name="inputs"></a>

## 輸入

|  |  |
|:---|:---|
| <b>路徑</b> <i>顏色</i> | 編碼區段路徑的清單。 將此輸入連接到 Mask to Paths[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/mask-to-paths/mask-to-paths.md) 的結果，或連接至另一個 *Path-processing* 節點。 |

<a name="outputs"></a>

## 輸出

|  |  |
|:---|:---|
| <b>路徑</b> <i>顏色</i> | 變形的路徑。 你可以使用 [路徑預覽](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/preview-paths/preview-paths.md) 來了解結果代表什麼，或使用其他路徑處理節點，或輸入 [路徑到樣條](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-to-spline/paths-to-spline.md) 曲線，進一步以樣條處理方式處理。 |

<a name="parameters"></a>

## 參數

|  |  |
|:---|:---|
| <b>p00</b> <i>Float2</i> | 左上控點的位置。 |
| <b>p01</b> <i>Float2</i> | 右上角控制點的位置。 |
| <b>p02</b> <i>Float2</i> | 左下角控制點的位置。 |
| <b>p03</b> <i>Float2</i> | 右下角控制點的位置。 |

## 範例

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<table>
  <tr>
    <td>
      <img src="quad-transform-on-path.resources/PathsPolygon_Variant1.jpg" alt="PathsPolygon_Variant1">
      <br><i>之前</i>
    </td>
    <td>
      <img src="quad-transform-on-path.resources/QuadTransformOnPaths-Variant1-After.jpg" alt="QuadTransformOnPaths-Variant1-After">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
<td style="border: 0;" valign="top">

<table>
  <tr>
    <td>
      <img src="quad-transform-on-path.resources/PathsPolygon_Variant1.jpg" alt="PathsPolygon_Variant1">
      <br><i>之前</i>
    </td>
    <td>
      <img src="quad-transform-on-path.resources/QuadTransformOnPaths-Variant2-After.jpg" alt="QuadTransformOnPaths-variant2-After">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![節點範例 1](quad-transform-on-path.resources/QuadTransformOnPaths-Demo2.gif "節點範例 1")

</td>
<td style="border: 0;" valign="top">

![節點範例 2](quad-transform-on-path.resources/QuadTransformOnPaths-Demo1.gif "節點範例 2")

</td>
</tr>
</table>
