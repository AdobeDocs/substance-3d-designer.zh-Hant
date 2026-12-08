---
title: 偏移 P
description: Designer > Substance 合成圖>節點參考 >Node 函式庫> SDF 函式 > Transform > Offset P
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '144'
ht-degree: 2%
---

# 偏移 P

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![偏移 P 圖示](./3d-sdf-transform-offset-p.png "偏移 P")

**收錄於：** SDF 函數> 轉換

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

沿著向量偏移世界空間。<br>輸出變換後的世界位置可以連接到 <b>大多數 SDF 函數的 P</b> 輸入，以在這個變換後的世界空間中定義它們。<br><br><i>小提示：</i> P 變換可以串接，但請記得結果取決於運算的順序。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **偏移***浮點3* | 世界空間的距離會在 X、Y 和 Z 方向上偏移。 |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
