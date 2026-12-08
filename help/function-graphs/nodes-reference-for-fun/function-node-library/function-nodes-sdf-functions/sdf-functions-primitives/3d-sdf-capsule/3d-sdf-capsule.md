---
title: 膠囊
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> SDF 函式>Primitive > Capsule
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 2%
---

# 膠囊

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![膠囊圖示](./3d-sdf-capsule.png "膠囊")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

SDF 功能適用於可調整長度與半徑的膠囊。<br>這個艙體是兩個球體橋接而成的。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **Start** *Float3* | 起始球體的位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **端***浮點3* | 端球的位置。<br><br><i>預設值：（0， 0， 1）</i> |
| **半徑***浮點* | 起始球與終點球體的半徑。<br><br><i>預設值：0.25</i> |
| <b>起點/終點</b> *布林* | 控制起始與結束位置是否<b>應位於球體的兩端。<br>也就是說，控制膠囊高度是否應包含球體的半徑。<br><br><i>預設值：False</b> <b></b></i> |
| **中心位置** *Float3* | 膠囊樞軸的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
