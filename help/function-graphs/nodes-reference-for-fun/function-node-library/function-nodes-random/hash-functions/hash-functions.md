---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/function-node-library/function-nodes-random/hash-functions.html"
breadcrumb-title: ""
description: 在函數圖中使用雜湊函數，根據輸入座標產生確定性的隨機值。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Function node library > Random > Hash
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 雜湊函數
user-guide-description: ""
user-guide-title: ""
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '156'
ht-degree: 2%
---

# 雜湊函數

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![雜湊節點：圖示](hash-functions.resources/hash-icon.png "雜湊節點：圖示"){width="200px"}

<b>分類於：</b> 隨機函數>

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

根據用作種子的輸入值，計算介於 0 到 1 之間的偽隨機值。

標題中的數字顯示 input 與 output 的值類型。 例如：Hash 23 輸入 float2 並輸出 float3 值。

</td>
</tr>
</table>

當雜湊節點輸出多個組件的值時，每個組件都有不同的偽隨機值。

可用版本及其輸入類型與輸出類型：

<table style="border: 0">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>雜湊 11：</b> 浮點→浮點

<b>雜湊 14：</b> 浮點數→ 浮點數4

<b>雜湊 21：</b> Float2 → Float

<b>雜湊 22：</b> Float2 → Float2

</td>
<td style="border: 0;" valign="top">

<b>Hash 24：</b> Float2 → Float4

<b>Hash31：</b> Float3 → Float

<b>雜湊 32：</b> Float3 → Float2

</td>
</tr>
</table>

## 輸入連接器

| 名稱 | 說明 |
| :-- | :-- |
| **輸入** | 作為種子計算偽隨機輸出的值。 |

## 範例

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

![Hash 14 範例](hash-functions.resources/hash14-example.png "Hash 14 範例"){zoomable="yes"}

</td>
<td width="50%" style="border: 0;" valign="top">


![Hash 32 範例](hash-functions.resources/hash32-example.png "Hash 32 範例"){zoomable="yes"}

</td>
</tr>
</table>
