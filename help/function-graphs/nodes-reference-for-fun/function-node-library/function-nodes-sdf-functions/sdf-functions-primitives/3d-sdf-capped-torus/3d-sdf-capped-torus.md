---
title: 有帽環
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> SDF 函式 > Primitive > Capped torus
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '236'
ht-degree: 1%
---

# 有帽環

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![有帽環面圖示](./3d-sdf-capped-torus.png "有帽環面")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

一個用於有帽環面的 SDF 函數，其中小圓沿大圓的掃掠可以以一定角度被封頂。<br>兩個圓圈的半徑可調整。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **主半徑***浮點* | 小圓沿此線掃動以形成環面表面的主圓半徑。<br><br><i>預設值：0.5</i> |
| **小半徑***浮點* | 沿著大圓掃動以形成環面的小圓半徑。<br><br><i>預設值：0.2</i> |
| **角度***浮球* | 中心角度，依序定義主圓的修剪弧線，小圓不會沿此弧線掃過。<br><br><i>預設值：0.75</i> |
| **角度偏移***浮點* | 小圓不會沿主弧線掃動的主弧偏移量。<br><br><i>預設值：0</i> |
| **對稱***布林* | 控制修剪弧線應以一個方向或兩個方向繪製。<br><br><i>預設值：True</i> |
| **中心位置** *Float3* | 已封頂環面樞軸的世界空間位置。<br><br><i>預設值：（0， 0， 0.5）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
