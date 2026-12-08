---
title: 有帽錐體
description: Designer > Substance compositing graphs > Nodes 參考 Substance compositing graphs >Node library > SDF 函式 > Primitive > Capped Cone
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '145'
ht-degree: 2%
---

# 有帽錐體

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![有帽錐圖示](./3d-sdf-capped-cone.png "有帽錐")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

SDF 功能用於可調整底座與頂部半徑的封頂錐形。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **半徑基底***浮點* | 被封頂錐體底面的半徑。<br><br><i>預設值：0.5</i> |
| **半徑頂***浮點* | 被封頂錐體頂部的半徑。<br><br><i>預設值：0.2</i> |
| **高度***浮點* | 封頂錐體從底部起的 Z-up 高度。<br><br><i>預設值：1</i> |
| **中心位置** *Float3* | 封頂圓錐軸點的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
