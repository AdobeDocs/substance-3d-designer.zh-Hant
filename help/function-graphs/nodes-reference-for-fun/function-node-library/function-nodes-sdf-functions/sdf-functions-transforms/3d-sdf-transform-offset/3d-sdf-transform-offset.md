---
title: 偏移
description: Designer > Substance compositing graphs > Nodes 參考 >Node 函式庫> SDF 函數> Transform > Offset
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 5%
---

# 偏移

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![偏移圖示](./3d-sdf-transform-offset.png "偏移")

**收錄於：** SDF 函數> 轉換

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

將 SDF 形狀沿向量偏移。

</td>
</tr>
</table>

| 名稱 | 說明 |
| :--- | :--- |
| **SDF** *浮動* | 輸入的 SDF 形狀。 |
| **偏移***浮點3* | SDF 形狀在 X、Y、Z 方向上的距離會偏移。<br><br><i>預設值：（0， 0， 0）</i> |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
