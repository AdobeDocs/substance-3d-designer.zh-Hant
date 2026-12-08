---
title: 長柱體
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> SDF 函式>原始>長柱體
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '198'
ht-degree: 1%
---

# 長柱體

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![長柱圖示](./3d-sdf-elongated-cylinder.png "長柱")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

SDF 功能適用於可調整長度、半徑及邊緣圓角的長柱體。<br>拉長的圓柱體是兩個圓柱橋接而成的。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **高度***浮點* | 起始與結束圓柱自其底部起的 Z-up 高度。<br><br><i>預設值：0.5</i> |
| **半徑***浮點* | 起始與結束圓柱的半徑。<br><br><i>預設值：0.5</i> |
| **圓滑***浮子* | 套用在延長圓柱邊緣的圓弧半徑。<br><br><i>注意：</i> 在圓角半徑交會處可能會出現硬邊。<br><br><i>預設值：0</i> |
| **中心位置** *Float3* | 延長圓柱體樞軸的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **伸長距離***浮點* | 起始圓柱體被拉長的距離。<br>也就是起始圓柱與結束圓柱中心之間的距離。<br><br><i>預設值：0.5</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
