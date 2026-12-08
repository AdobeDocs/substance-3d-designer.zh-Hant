---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/fx-map.html"
breadcrumb-title: ""
description: 使用 FX-Map 節點將函數圖套用到貼圖上，以建立程序化的圖案與效果。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > FX-Map
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: FX-Map
user-guide-description: ""
user-guide-title: ""
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '341'
ht-degree: 0%
---

# FX-Map

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：FX-Map](../atomic-nodes.resources/comp_fxmaps.png "原子節點：FX-Map"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

FX-Map 可以一再複製並細分影像或圖案的輸入，並透過參數與邏輯函數控制每個圖案的分布。

它是最強大的原子節點之一，也是應用程式中最複雜的節點。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="fx-map.resources/fxmap-tooltip.gif" alt="FX-Map 工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

與 [Pixel 處理器](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)類似，定義並建立決定此節點行為與輸出的函數由您自行決定。


>[!TIP]
>
> 請參考專門的指南[&#128279;](../../../../function-graphs/fxmaps/fxmaps.md)，進一步了解 FX-Map 的流程。

>[!IMPORTANT]
>
> 建議在嘗試使用 FX-Map 節點之前，對軟體的各個面向非常熟悉，並且在為參數建立 [數學函數](../../../../function-graphs/function-graphs.md) 時沒有問題。


請記住，與其他節點不同，FX-Map 的大部分行為並非由參數決定，而是 [透過編輯其內部的 FX-Map 函數](../../../../function-graphs/fxmaps/fxmaps.md) 。

|  |  |
| --- | --- |
| <b>色彩模式</b> *布林* | 可在灰階與彩色輸出影像之間切換。 色彩會比灰階慢得多。 |
| <b>背景</b> *Float/Float4* | 設定用於合成結果的背景起始顏色。 |
| <b>渲染區域</b> *Float4* | 允許你設定效果貼圖兩側的起始像素範圍，從而產生拉伸效果。 |
| <b>平鋪區域</b> *Float4* | 允許您偏移 FX-Map 的平鋪距離。 |
| <b>Cull Out（戶外）</b> *布林* | 透過 [剔](../../../../learning-tutorials/essentials/glossary/glossary.md#c) 除超出正常範圍的模式來進行最佳化。 |
| <b>粗糙度</b> *浮動* | 功能為深度與不透明度的倍增器。 它對效果貼圖混合過程施加偏向。 |
| <b>全域不透明度</b> *浮動* | 設定 FX-map 輸出的全域不透明度。 |

## FX-Map 指南

*即將推出。*

## 輸入連接器

|  |  |
| --- | --- |
| <b>背景</b> *灰階/色彩 PRIMARY（原色）* | 輸出影像的背景顏色。 |
| <b>輸入影像#</b> *灰階/彩色* |  |


## 範例

![](fx-map.resources/fxmap_example.png)

## 範例專案

<table style="border: 0">{{sample-fx-maps-grid}}{{sample-fx-maps-noise}}
</table>

## 範例專案

<table style="border: 0">{{sample-fx-maps-grid}}{{sample-fx-maps-noise}}
</table>
