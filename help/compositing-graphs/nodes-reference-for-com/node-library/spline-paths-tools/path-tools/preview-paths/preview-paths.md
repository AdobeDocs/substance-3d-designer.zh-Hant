---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/node-library/spline-paths-tools/path-tools/preview-paths.html"
breadcrumb-title: ""
description: 使用路徑預覽節點在 2D 檢視中視覺化路徑資料，以便除錯與驗證。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > Spline  Path Tools > Path Tools > Paths preview
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 路徑預覽
user-guide-description: ""
user-guide-title: ""
source-git-commit: 7226507e2d8cca84ec61fb479e77ad998e3d27d9
workflow-type: tm+mt
source-wordcount: '169'
ht-degree: 1%
---

# 路徑預覽

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![節點圖示](preview-paths.resources/preview-paths-icon.png "節點圖示")

<b>分類：</b> 樣條與路徑工具>路徑工具

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 說明

在給定背景上描繪路徑的段段與頂點。 每條路徑隨機一個顏色。

你會得到與「遮罩到路徑[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/mask-to-paths/mask-to-paths.md)」預覽輸出類似的結果<b></b>，但選項更多。

</td>
</tr>
</table>

<a name="inputs"></a>

## 輸入

|  |  |
|:---|:---|
| <b>背景</b> <i>顏色</i> | 在 之上放置一張背景圖片，並顯示路徑。 這同時也控制渲染大小。 |
| <b>路徑</b> <i>顏色</i> | 編碼區段路徑的清單。 將此輸入連接到 Mask to Paths[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/mask-to-paths/mask-to-paths.md) 的結果，或連接至另一個 Path-processing 節點。 |

<a name="parameters"></a>

## 參數

|  |  |
|:---|:---|
| <b>顯示角落</b> <i>布林</i> | 在每個頂點上顯示一個標記為角落的正方形（加法混合）。 |
| <b>顯示頂點</b> <i>布林</i> | 在每個頂點上顯示一個圓形圖形（加法混合）。 角落仍以方形顯示。 |
| <b>區段厚度（px）</b> <i>浮動</i> | 調整渲染後段的厚度（以像素為單位）。 |

## 範例

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![節點範例 1](preview-paths.resources/PathsToSpline-Variant2-Before_1.jpg "節點範例 1")

</td>
<td style="border: 0;" valign="top">

![節點範例 2](preview-paths.resources/PathsToSpline-Variant1-Before_1.jpg "節點範例 2")

</td>
</tr>
</table>
