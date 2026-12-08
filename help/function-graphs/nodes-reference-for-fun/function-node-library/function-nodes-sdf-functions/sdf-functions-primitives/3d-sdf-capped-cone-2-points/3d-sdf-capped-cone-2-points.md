---
title: 有帽錐體 2 點
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> SDF 函數>Primitive > Capped cone 2 點
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 1%
---

# 有帽錐體 2 點

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![有蓋錐體 2 點圖示](./3d-sdf-capped-cone-2-points.png "有帽錐體 2 點")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

一個針對有帽錐體的 SDF 函數，由其底面與頂端的位置定義。<br>底座和頂部有可調整的半徑。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **位置基準** *Float3* | 被封頂錐體底面的位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **位置 Float3 頂端** ** | 被封頂錐體頂部的位置。<br><br><i>預設值：（0， 0， 1）</i> |
| **半徑基底***浮點* | 被封頂錐體底面的半徑。<br><br><i>預設值：0.5</i> |
| **半徑頂***浮點* | 被封頂錐體頂部的半徑。<br><br><i>預設值：0.2</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
