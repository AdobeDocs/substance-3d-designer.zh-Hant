---
title: 舞台佈景材料
description: 設定 SDF 場景材質的基底顏色、粗糙度與金屬度。
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '113'
ht-degree: 2%
---

# 舞台佈景材料

<table style="border: 0">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![設定材質圖示](set-material.png "設定材質")

<b>分類：</b> 材料> 3D 功能

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

設定 SDF 場景材質的基底顏色、粗糙度與金屬度。

接著可以針對 Shape splatter v2[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) 輸出中所有已濺射的 SDF 形狀擷取這些值。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
|----------------------------|----------------------------------|
| **SDF 場景***漂浮* | 輸入SDF場景。 |
| **基底色** *Float3* | 要設定的 RGB 基底顏色值。 |
| **金屬性***浮球* | 要設定的金屬度值。 |
| **粗糙度***浮球* | 要設定的粗糙度值。 |
