---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/node-library/spline-paths-tools/path-tools/paths-warp.html"
breadcrumb-title: ""
description: 使用路徑扭曲節點沿著路徑曲線扭曲貼圖，以創造曲線與有機圖案。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > Spline  Path Tools > Path Tools > Paths Warp
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 路徑扭曲
user-guide-description: ""
user-guide-title: ""
source-git-commit: 7226507e2d8cca84ec61fb479e77ad998e3d27d9
workflow-type: tm+mt
source-wordcount: '215'
ht-degree: 1%
---

# 路徑扭曲

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![節點圖示](paths-warp.resources/paths-warp-icon.png "節點圖示")

<b>分類：</b> 樣條與路徑工具>路徑工具

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 說明

依據漸層輸入</b>變形輸入路徑<b>。（效果與傳送[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/warp/warp.md)節點相同。）

</td>
</tr>
</table>

<a name="inputs"></a>

## 輸入

|  |  |
|:---|:---|
| <b>路徑</b> <i>顏色</i> | 編碼區段路徑的清單。 將此輸入連接到 Mask to Paths[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/mask-to-paths/mask-to-paths.md) 的結果，或連接至另一個 Path-processing 節點。 |
| <b>漸層輸入</b> <i>灰階</i> | 高度狀的輸入控制扭曲的數量與方向。 （效果與傳送[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/warp/warp.md)節點相同。） |

<a name="outputs"></a>

## 輸出

|  |  |
|:---|:---|
| <b>路徑</b> <i>顏色</i> | 改造後的路徑。 你可以使用 [路徑預覽](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/preview-paths/preview-paths.md) 來了解結果代表什麼，或使用其他路徑處理節點，或輸入 [路徑到樣條](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-to-spline/paths-to-spline.md) 曲線，進一步以樣條處理方式處理。 |

<a name="parameters"></a>

## 參數

|  |  |
|:---|:---|
| <b>強度</b> <i>浮動</i> | <b>強度</b>參數設定變形的強度。 |
| <b>步驟數</b> <i>整數</i> | 使用較高的數值可將輸入路徑以多個小幅度扭曲。<br>這能防止路徑自交，尤其是在使用高 <b>強度</b> 值時。 |

## 範例

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<table>
  <tr>
    <td>
      <img src="paths-warp.resources/PathsToSpline-Variant2-Before.jpg" alt="PathsToSpline-Variant2-Before">
      <br><i>之前</i>
    </td>
    <td>
      <img src="paths-warp.resources/PathsWarp-Variant1-After.jpg" alt="路徑變體1之後">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
<td style="border: 0;" valign="top">

<table>
  <tr>
    <td>
      <img src="paths-warp.resources/PathsToSpline-Variant2-Before.jpg" alt="PathsToSpline-Variant2-Before">
      <br><i>之前</i>
    </td>
    <td>
      <img src="paths-warp.resources/PathsWarp-Variant2-After.jpg" alt="PathsWarp-Variant2-After">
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

![節點範例 1](paths-warp.resources/PathsWarp-Demo1.gif "節點範例 1")

</td>
<td style="border: 0;" valign="top">



</td>
</tr>
</table>
