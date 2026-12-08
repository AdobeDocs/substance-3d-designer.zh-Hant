---
title: '減法平滑 '
description: 'Designer > Substance 合成圖 > Nodes 參考 Substance compositing graphs > Node library > SDF 函數> 運算子 > 減法平滑 '
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '118'
ht-degree: 2%
---

# 減法平滑

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![減法 平滑圖示](./3d-sdf-op-subtraction-smooth.png "減法平滑 ")

**分類：** SDF 函數>運算元

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

從 SDF 2 形狀中減去 SDF 1 形狀的體積，並在兩者交點處施加可調整的平滑處理。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| <b>SDF 1</b> *浮動* | SDF形狀正在被從中減去。 |
| <b>SDF 2</b> *浮動* | SDF 形狀從 SDF 1 形狀中相減。 |
| **平滑***漂浮劑* | 在兩個形狀<br><br><i>交點處套用的平滑。注意：</i> 在平滑半徑交點處可能會出現硬邊。 |
