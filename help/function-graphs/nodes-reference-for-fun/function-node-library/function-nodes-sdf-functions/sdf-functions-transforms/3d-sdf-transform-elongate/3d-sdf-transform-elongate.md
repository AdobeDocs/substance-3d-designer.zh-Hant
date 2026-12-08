---
title: 拉長
description: Designer > Substance 合成圖>節點參考 > Node 函式庫> SDF 函式> Transform > Elongate
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '134'
ht-degree: 2%
---

# 拉長

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![延長圖示](./3d-sdf-transform-elongate.png "延長")

**收錄於：** SDF 函數> 轉換

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

將 SDF 形狀從可調整位置拉長。<br>有效地線性地延伸 SDF 形狀的體積，從可調整切片開始。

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
| **伸長***浮點3* | X、Y、Z 軸上的伸長。 |
| **中心位置** *Float3* | 圖形將被拉長的空間位置。<br>也就是被拉長的切片位置。 |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
