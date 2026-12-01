---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/channel-shuffle.html"
breadcrumb-title: ""
description: 使用「通道洗牌」節點重新排列紋理中的色彩通道，以創造色彩效果與通道切換。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Channels shuffle
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 頻道切換
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '267'
ht-degree: 0%
---

# 頻道切換

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：通道洗牌](../atomic-nodes.resources/comp_shuffle.png "原子節點：通道洗牌"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

將一或兩個輸入影像的色彩通道重新排列到輸出影像中。

也就是說，它接受兩個輸入，並允許你回傳一個輸出，其中紅、綠、藍、Alpha 通道中的任何一個可以互換或設定為輸入的任一通道。

基本上，它允許你以任何可能的方式打包和交換 RGB 通道。 灰階輸入會視為顏色：紅、綠、藍和 Alpha 都回傳相同的數值。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="channel-shuffle.resources/channels-shuffle-tooltip.gif" alt="頻道洗牌工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Channel Shuffle 有基本選項，但在大多數進行 Channel packing、Stripping 並設定 Alpha Channel 的情況下，使用 [RGBA Merge](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/rgba-merge/rgba-merge.md)、 [RGBA Split](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/rgba-split/rgba-split.md)、 [Alpha Merge](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-merge/alpha-merge.md) 和 [Alpha Split](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md) 會比較快。 它們設定為執行預設動作，不需要更改多個參數或之後轉換成灰階。 如果你想要更進階、有更多混合選項的版本，可以看看 [Channel Mixer](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/channel-mixer/channel-mixer.md)。



## 參數

|  |  |
| --- | --- |
| <b>紅色頻道</b> *整數* | 選擇要插入輸出影像紅色通道的來源通道。 |
| <b>綠色通道</b> *整數* | 選擇要插入輸出影像綠色通道的來源通道。 |
| <b>藍色頻道</b> *整數* | 選擇要插入到輸出影像藍色通道中的來源通道。 |
| <b>阿爾法通道</b> *整數* | 選擇要插入到輸出影像 Alpha 通道中的來源通道。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入 1</b> *彩色/灰階 PRIMARY* （主要解析度） | 主要輸入影像。 |
| <b>輸入 2</b> *色彩/灰階* | 次要輸入影像。 |


## 範例

*即將推出。*
