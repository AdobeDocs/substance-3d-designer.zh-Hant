---
title: 環面
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> SDF 函式>Primitive > Torus
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 1%
---

# 環面

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![環面圖示](./3d-sdf-torus.png "托魯斯")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

SDF 函數用於環面，環面是由沿大圓掃動小圓所形成的形狀。<i>兩個圓圈的半徑可調整。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **半徑大浮***點* | 小圓盤被掃掠以形成環面表面的圓的半徑。<br><br><i>預設值：0.5</i> |
| **半徑小***浮點* | 沿著主圓掃動以形成環面的圓的半徑。<br><br><i>預設值：0.2</i> |
| **中心位置** *Float3* | 環面樞軸的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
