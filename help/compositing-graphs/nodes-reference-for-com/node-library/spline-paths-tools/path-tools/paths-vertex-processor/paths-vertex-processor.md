---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/node-library/spline-paths-tools/path-tools/paths-vertex-processor.html"
breadcrumb-title: ""
description: 使用「路徑頂點處理器」節點，透過進階選項轉換與操作路徑頂點。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > Spline  Path Tools > Path Tools > Paths Vertex Processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 路徑頂點處理器
user-guide-description: ""
user-guide-title: ""
source-git-commit: 7226507e2d8cca84ec61fb479e77ad998e3d27d9
workflow-type: tm+mt
source-wordcount: '434'
ht-degree: 0%
---

# 路徑頂點處理器

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![節點圖示](paths-vertex-processor.resources/paths-vertex-processor-icon.png "節點圖示")

<b>分類：</b> 樣條與路徑工具>路徑工具

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 說明

對輸入 <b>路徑</b>頂點位置套用變換。

節點應依下列方式使用：

1. 編輯 <b>「每個頂點函數 </b>」參數函數;
1. 使用 <b>Get Float2</b> 節點取得頂&#x200B;*點、**前* Float 及/或 *next.pos* 變數
1. 對這些值做一些運算（例如，將它們乘以縮放路徑）;
1. 將計算結果設定為輸出。

</td>
</tr>
</table>

在查詢 prev.pos 或 next.pos 之前，請務必設定適當的<b>「先前存取</b>的頂點」和<b>「下一頂點存取</b>」的值&#x200B;**&#x200B; **\
您也可以加入輸入影像並從函式中取樣。 你必須先連接一個輸入，才能從函數中取樣。 （小心，第一個輸入是 *圖片 1*！）\
您也可以存取 *prev[2].pos* （Float2）、 *next[2].pos* （Float2）、 *vertex.corner* （bool） 和 *path.id* （float） 變數。

>[!TIP]
>
> 對進階使用者而言， [路徑格式規範](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-format-spe/paths-format-specifications.md) 說明了路徑資料如何編碼成彩色影像，並提供直接操作這些資料的技巧。

>[!NOTE]
>
> 另 [見「路徑頂點處理器簡單](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-vertex-processor-1/paths-vertex-processor-simple.md)版」。

<a name="inputs"></a>

## 輸入

|  |  |
|:---|:---|
| <b>路徑</b> <i>顏色</i> | 編碼區段路徑的清單。 將此輸入連接到 Mask to Paths[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/mask-to-paths/mask-to-paths.md) 的結果，或連接至另一個&#x200B;*Path-processing* 節點。 |
| <b>輸入#</b> <i>色彩/灰階</i> | 應在「每個頂點函數</b>」參數函數中<b>取樣的影像輸入。 |

<a name="outputs"></a>

## 輸出

|  |  |
|:---|:---|
| <b>路徑</b> <i>顏色</i> | 變形的路徑。 你可以使用 [路徑預覽](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/preview-paths/preview-paths.md) 來了解結果代表什麼，或使用其他路徑處理節點，或輸入 [路徑到樣條](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-to-spline/paths-to-spline.md) 曲線，進一步以樣條處理方式處理。 |

<a name="parameters"></a>

## 參數

|  |  |
|:---|:---|
| <b>先前存取的頂點</b> <i>整數</i> | 使用此參數將允許您透過 <b>Per Vertex Function</b> 參數函式中的 <b>Get</b> 節點，取得路徑上前一個頂點（*prev.pos*）及前一個頂點（*prev[2].pos*）的位置。 |
| <b>下一個存取頂點</b> <i>整數</i> | 使用此參數將允許您透過 <b>Per Vertex Function</b> 參數函數中的 <b>Get</b> 節點，取得路徑上下一個頂點（*next.pos*）以及下一個頂點（*next[2].pos*）的位置。 |
| <b>影像輸入次數</b> <i>整數</i> | 用於連接影像的可見 <b>Input #</b> 輸入連接器數量，這些影像應在 <b>「每個頂點函數</b> 」參數函數中取樣。<br>設定完所有所需取樣後，您可以將此參數的值降至 0，隱藏未使用的針腳。 |
| <b>每個頂點函數</b> <i>Float2</i> | 套用於每個頂點的函數。 必須回傳新的頂點位置。<br>請參閱 <b>本頁的說明</b> 章節以獲得指引。 |

## 範例

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![節點範例 2](paths-vertex-processor.resources/PathsVertexProcessor-Demo2.gif "節點範例 2")

</td>
<td style="border: 0;" valign="top">



</td>
</tr>
</table>
