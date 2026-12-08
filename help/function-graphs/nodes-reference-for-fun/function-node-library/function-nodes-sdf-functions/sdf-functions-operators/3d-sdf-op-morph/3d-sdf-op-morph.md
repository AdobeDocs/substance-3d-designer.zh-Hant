---
title: Morph
description: Designer > Substance compositing graphs > Nodes 參考 Substance compositing graphs >Node library > SDF 函式 > Operator > Morph
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '104'
ht-degree: 2%
---

# Morph

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Morph 圖示](./3d-sdf-op-morph.png "Morph")

**分類：** SDF 函數>運算元

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

根據可調整的混合因子，回傳基底 SDF 形狀與目標 SDF 形狀之間的線性插值值。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **基礎SDF***浮動* | 基礎 SDF 形狀。 |
| **目標SDF***浮動* | 目標SDF形狀。 |
| **混合因子***浮點* | 用於變形輸入形狀的混合因子，其中 0 為基礎形狀，1 為目標形狀。 |
