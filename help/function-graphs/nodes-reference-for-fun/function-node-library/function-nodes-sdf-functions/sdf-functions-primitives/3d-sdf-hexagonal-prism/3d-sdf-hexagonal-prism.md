---
title: 六角柱
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> SDF 函式 > Primitive > Hexagonal prism
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 1%
---

# 六角柱

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![六角柱圖示](./3d-sdf-hexagonal-prism.png "六角柱")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

SDF 功能適用於可調整高度、半徑及邊緣圓角的六邊形棱鏡。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **高度***浮點* | 六角形稜鏡從其底面起的 Z-up 高度。<br><br><i>預設值：1</i> |
| **半徑***浮點* | 六角形棱柱的半徑。<br><br><i>預設值：0.5</i> |
| **圓滑***浮子* | 套用在六角棱柱邊緣上的圓弧半徑。<br><br><i>注意：</i> 在圓角半徑交會處可能會出現硬邊。<br><br><i>預設值：0</i> |
| **中心位置** *Float3* | 六角柱樞軸的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
