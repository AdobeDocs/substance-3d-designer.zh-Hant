---
title: 螺旋（約）
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫 > SDF 函式 > Primitive > Helix（約略）
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '212'
ht-degree: 1%
---

# 螺旋（約）

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![螺旋（約） 圖示](./3d-sdf-helix.png "Helix（約）")

**收錄於：** SDF 函數>原始

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

SDF 函數用於近似螺旋，螺旋是沿著曲線掃動圓形，繞軸向上繞行而形成的形狀。<br><br><i>注意：</i>由於此 SDF 函數為近似，渲染時可能會出現瑕疵。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **主半徑***浮點* | 繞線曲線相對於軸線的距離。<br><br><i>預設值：0.4</i> |
| **小半徑***浮點* | 沿著曲線掃動以形成螺旋表面的圓的半徑。<br><br><i>預設值：0.1</i> |
| **高度***浮點* | 螺旋的 Z 上高度。<br><br><i>預設值：0.5</i> |
| **繞線***浮筒* | 曲線繞軸完整繞圈的次數，每 0.5 步。<br>也就是說，螺旋會在 0.5 高度內旋轉多少圈。<br><br><i>預設值：4</i> |
| **中心位置** *Float3* | 螺旋樞軸的世界空間位置。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
