---
title: 聯合光滑
description: Designer > Substance 合成圖 > 節點參考 >Node 函式庫> SDF 函數> 運算子 > Union smooth
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 2%
---

# 聯合光滑

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Union smooth 圖示](./3d-sdf-op-union-smooth.png "Union smooth")

**分類：** SDF 函數>運算元

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

回傳兩個 SDF 形狀的新增體積，並可調整其交集邊緣的平滑。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| <b>SDF 1</b> *浮動* | 第一個SDF形狀。 |
| <b>SDF 2</b> *浮動* | 第二個SDF形狀。 |
| **平滑***漂浮劑* | 平滑半徑，從交點的邊緣開始。<br><br><i>預設值：0</i><br><br><i>注意：</i> 在平滑半徑交點處可能會出現硬邊。 |
