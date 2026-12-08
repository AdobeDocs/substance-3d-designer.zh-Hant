---
title: 交點曲面
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> SDF 函數> Operator > Intersection surface
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '106'
ht-degree: 2%
---

# 交點曲面

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![交集曲面圖示交](./3d-sdf-op-intersection-surface.png "集曲面")

**分類：** SDF 函數>運算元

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

回傳基底 SDF 形狀中與另一個 SDF 圖形相交的部分的表面，厚度可調整。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **基礎SDF***浮動* | 所依據的 SDF 形狀。 |
| **交錯的SDF***浮子* | 與基底 SDF 圖形相交的 SDF 圖形。 |
| **厚度***浮子* | 產生的表面厚度。<br><br><i>預設值：0.02</i> |
