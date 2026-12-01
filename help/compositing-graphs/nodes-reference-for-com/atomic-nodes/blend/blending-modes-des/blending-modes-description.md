---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/blend/blending-modes-description.html"
breadcrumb-title: ""
description: 了解 Substance 3D Designer 中可用的混合模式，用來將材質與不同合成效果結合。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Blend > Blending modes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 混合模式
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '555'
ht-degree: 0%
---

# 混合模式

[混合](../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md)節點提供以下混合模式：

## 複製

*複製*&#x200B;混合模式會將前景放在背景之上。

![混合模式：複製](blending-modes-description.resources/image2015-8-20-9-38-0.png "混合模式：複製"){zoomable="yes"}

對於彩色影像，透明度預設會考慮 alpha 通道。

這可以透過使用「Alpha 混合」參數來變更。

![混合模式：複製（2）](blending-modes-description.resources/image2015-8-20-14-15-29.png "混合模式：複製（2）"){zoomable="yes"}

## 加法（線性迴避）

*新增*&#x200B;混合模式會將前景輸入值加入背景中對應的每個像素。

![混合模式：新增（線性避開）](blending-modes-description.resources/image2015-8-20-9-38-19.png "混合模式：新增（線性避碼）"){zoomable="yes"}

## 減法

「減幅&#x200B;*混合模式」*&#x200B;會從背景中每個對應像素中減去前景輸入值。

如果減法結果小於 0，則數值會被限制為 0，因此呈現純黑色。

![混合模式：減](blending-modes-description.resources/image2015-8-20-9-38-35.png "法混合模式：減法"){zoomable="yes"}

## 乘以

*「倍頻*&#x200B;混合模式」會將背景輸入值乘以前景中對應的每個像素。

由於每個像素的值介於 0 到 1 之間，結果相較原始結果總是相等或更暗。

![混合模式：相乘](blending-modes-description.resources/image2015-8-20-9-38-53.png "混合模式：相乘"){zoomable="yes"}

## 新增字幕

*新增子方塊*&#x200B;混合模式的運作方式如下：

* 值大於 0.5 的前景像素會被加到其對應的背景像素中。
* 前景像素值小於 0.5 的像素會從其對應的背景像素中扣除。

![混合模式：新增字幕](blending-modes-description.resources/image2015-8-20-9-39-11.png "混合模式：新增字幕"){zoomable="yes"}

## Max（Lighten）

*最大*&#x200B;混合模式會選擇背景與前景之間的較高值。

![混合模式：最大（變亮）](blending-modes-description.resources/image2015-8-20-9-40-12.png "混合模式：最大（變淺）"){zoomable="yes"}

## Min（暗黑）

*最小*&#x200B;混合模式會選擇背景與前景之間的較低值。

![混合模式：最小（加深）](blending-modes-description.resources/image2015-8-20-9-40-31.png "混合模式：最小（加深）"){zoomable="yes"}

## Switch

*Switch* 的混合模式與複製模式相似，但有一個&#x200B;*關鍵*&#x200B;差異：

* 「不透明度」設為 0：連接至「前景」輸入 *的節點串流不會被計算*。
* 「不透明度」設為 1：連接至「背景」輸入 *的節點串流不會被計算*。

因此，此模式可用來提升圖表的效能。

[Switch](../../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/switch/switch.md) 和 [Switch 灰階](../../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/switch/switch.md)節點在這些特定配置中會被設定為使用混合節點。

![混合模式：切換](blending-modes-description.resources/image2015-8-20-9-38-0.png "混合模式：切換"){zoomable="yes"}

## 分割

*分割*&#x200B;混合模式會將背景輸入像素的值除以前景中對應的每個像素。

![混合模式：分割](blending-modes-description.resources/image2015-8-20-9-41-32.png "混合模式：分割"){zoomable="yes"}

## 疊加層

*疊加*&#x200B;混合模式結合了「Multiply」與「Screen Blending」兩種模式：

* &#x200B;
  * 如果下層像素的值低於 0.5，則 *會套用 Multiply* 類型的混合
  * 如果下層圖層像素的值高於 0.5，則 *會套用螢幕* 類型混合

![混合模式：疊加](blending-modes-description.resources/image2015-8-20-9-41-50.png "混合模式：疊加"){zoomable="yes"}

## 螢幕

在螢幕混合模式下，兩個輸入中的像素值會被反轉、相乘，然後再反轉。

結果是與乘法相反的效果，且相較於原始效果總是相等或更高（更亮）。

![混合模式：螢幕](blending-modes-description.resources/image2015-8-20-9-42-11.png "混合模式：螢幕"){zoomable="yes"}

## 柔和的光線

柔光混合模式會根據前景顏色的亮度，產生細微的淺色或暗色效果。

亮度超過 50% 的混合顏色會使背景像素變亮，亮度低於 50% 的顏色會使背景像素變暗。

![混合模式：柔光](blending-modes-description.resources/image2015-8-20-9-42-32.png "混合模式：柔光"){zoomable="yes"}
