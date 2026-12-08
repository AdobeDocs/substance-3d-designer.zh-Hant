---
title: 搖滾
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> SDF 函式 > Primitive > Rock 的 Substance compositing graphs
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 1%
---

# 搖滾

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![搖滾偶像](./3d-sdf-rock.png "搖滾")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

一個用於參數化且可隨機化岩石形狀的 SDF 函數，並以 SDF 函數構建。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| <b>Max。 面向</b> *整數* | 岩石的最大面數（最多 32 個）。<br><br><i>預設值：8</i> |
| **平滑***漂浮劑* | 套用在岩石邊緣的圓弧半徑。<br><br><i>預設值：0</i> |
| **隨機***浮點數* | 會抖動面的方向與中心距離。<br>因此，數值越大，岩石越小。<br><br><i>預設值：0</i> |
| **種子***浮球* | 隨機性</b>參數的種子<b>。<br><br><i>預設值：0</i> |
| **比例***浮點* | 岩石形狀的全球尺度。<br>套用於隨機性之後<b>、平滑性</b>之前<b>。<br><br><i>預設值：0.5</b></i> |
| **中心位置** *Float3* | 岩石樞軸的世界空間位置。<br><br><i>預設值：（0， 0， 0.5）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><i>預設值：未轉換的世界空間位置。</i> |
