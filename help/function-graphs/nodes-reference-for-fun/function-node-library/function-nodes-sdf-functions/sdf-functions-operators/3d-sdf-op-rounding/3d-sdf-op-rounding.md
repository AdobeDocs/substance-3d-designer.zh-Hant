---
title: 四捨五入
description: Designer > Substance 合成圖>節點參考 >Node 函式庫 > SDF 函數>運算子>四捨五入
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '87'
ht-degree: 3%
---

# 四捨五入

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![四捨五入圖示](./3d-sdf-op-rounding.png "四捨五入")

**分類：** SDF 函數>運算元

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

擴充 SDF 形狀，使其膨脹並平滑其硬邊。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **SDF** *浮動* | 輸入的 SDF 形狀。 |
| **半徑***浮點* | 套用在形狀邊緣上的圓弧半徑。<br><br><i>注意：</i> 在圓角半徑交會處可能會出現硬邊。<br><br><i>預設值：0.05</i> |
