---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/node-library/spline-paths-tools/path-tools/paths-select.html"
breadcrumb-title: ""
description: 使用「路徑選擇」節點，根據條件從路徑清單中選取並篩選特定路徑。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > Spline  Path Tools > Path Tools > Paths Select
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 路徑選擇
user-guide-description: ""
user-guide-title: ""
source-git-commit: 7226507e2d8cca84ec61fb479e77ad998e3d27d9
workflow-type: tm+mt
source-wordcount: '266'
ht-degree: 1%
---

# 路徑選擇

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![節點圖示](paths-select.resources/paths-select-icon.png "節點圖示")

<b>分類：</b> 樣條與路徑工具>路徑工具

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 說明

在 Paths 中包含的多重路徑中隔離其中一條路徑。

</td>
</tr>
</table>

<a name="inputs"></a>

## 輸入

|  |  |
|:---|:---|
| <b>標籤</b> <i>類型</i> | 編碼區段路徑的清單。 將此輸入連接到 Mask to Paths[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/mask-to-paths/mask-to-paths.md) 的結果，或連接至另一個 Path-processing 節點。 |

<a name="outputs"></a>

## 輸出

|  |  |
|:---|:---|
| <b>路徑</b> <i>顏色</i> | 只有一條路徑的路徑輸入。 你可以使用 [路徑預覽](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/preview-paths/preview-paths.md) 來了解結果代表什麼，或使用其他路徑處理節點，或輸入 [路徑到樣條](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-to-spline/paths-to-spline.md) 曲線，進一步以樣條處理方式處理。 |

<a name="parameters"></a>

## 參數

|  |  |
|:---|:---|
| <b>選擇模式</b> <i>整數</i> | 選取路徑的方法：<br>*- 依 ID：*&#x200B;從清單中選取索引與 Path ID</b> 指定路徑相符<b>的路徑;<br>*- 依長度：*&#x200B;選取長度高於或低於目標長度</b>所指定<b>閾值的路徑。 |
| <b>路徑識別碼</b> <i>整數</i> （當 <b>選取模式</b> 設定為 *ID* 時可用） | 所選路徑的索引。<br>若數值超過「路徑」*中的<b>路徑數，輸出將*</b>&#x200B;為空白。 |
| <b>長度是大還是短？</b> <i>布林值</i>（當選取模式</b>設定為&#x200B;*「依長度*」時<b>可用） | 控制選取範圍是否應包含或超過或低於目標長度</b>的長度<b>。 |
| <b>目標長度</b> <i>浮點</i>（當選取模式</b>設定為&#x200B;*「依長度*」時<b>可用） | 用於選取樣條的長度閾值。 |

## 範例

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<table>
  <tr>
    <td>
      <img src="paths-select.resources/PathsToSpline-Variant2-Before.jpg" alt="PathsToSpline-Variant2-Before">
      <br><i>之前</i>
    </td>
    <td>
      <img src="paths-select.resources/PathsSelect-Variant1.jpg" alt="PathsSelect-Variant1">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
<td style="border: 0;" valign="top">

<table>
  <tr>
    <td>
      <img src="paths-select.resources/PathsToSpline-Variant2-Before.jpg" alt="PathsToSpline-Variant2-Before">
      <br><i>之前</i>
    </td>
    <td>
      <img src="paths-select.resources/PathsSelect-Variant2.jpg" alt="PathsSelect-Variant2">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
</tr>
</table>
