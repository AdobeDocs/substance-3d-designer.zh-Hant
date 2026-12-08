---
title: 圓柱 2 點
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫 > SDF 函式 > Primitive > Cylinder 2 點
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 2%
---

# 圓柱 2 點

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![圓柱 2 點圖示](./3d-sdf-cylinder-2-points.png "圓柱 2 點")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

一個針對可調整半徑圓柱體的 SDF 函數，該圓柱由起始與結束圓盤的位置所定義。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **Start** *Float3* | 圓柱起始盤的位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **端***浮點3* | 圓柱端盤的位置。<br><br><i>預設值：（0， 0， 1）</i> |
| **半徑***浮點* | 圓柱體的半徑。<br><br><i>預設值：0.25</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
