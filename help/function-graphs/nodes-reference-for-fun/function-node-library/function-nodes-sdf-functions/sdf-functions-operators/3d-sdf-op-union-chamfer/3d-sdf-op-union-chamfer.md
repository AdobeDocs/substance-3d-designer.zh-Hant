---
title: 聯合倒角
description: Designer > Substance compositing graphs > Nodes 參考，> Node 函式庫> SDF 函數>運算子>聯合倒角
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 2%
---

# 聯合倒角

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![聯合倒角圖示](./3d-sdf-op-union-chamfer.png "聯合倒角")

**分類：** SDF 函數>運算元

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

回傳兩個 SDF 形狀的新增體積，並在它們交集的邊緣加上一個可調整半徑的額外體積。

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
| **半徑***浮點* | 沿著形狀交集邊緣所加的體積半徑。<br><br><i>預設值：0</i> |
