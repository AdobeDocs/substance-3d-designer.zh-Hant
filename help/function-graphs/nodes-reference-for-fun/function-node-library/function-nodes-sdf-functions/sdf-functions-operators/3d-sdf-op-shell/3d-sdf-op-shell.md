---
title: 貝殼
description: Designer > Substance 合成圖 > 節點參考 > Node 函式庫> SDF 函數 > Operator > Shell
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 3%
---

# 貝殼

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![殼圖示](./3d-sdf-op-shell.png "殼")

**分類：** SDF 函數>運算元

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

使 SDF 形狀為空心，並可調整厚度以調整其形成的包絡。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :-- | :-- |
| **SDF** *浮動* | 輸入的 SDF 形狀。 |
| **厚度***浮子* | 殼體的厚度，向內及向外塗層。<br>當厚度增加時，外殼會變圓角。<br><br><i>預設值：0.02</i> |
