---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/sampler-nodes.html"
breadcrumb-title: ""
description: 在 Substance 3D Designer 函數圖表中存取取樣節點，取樣紋理並擷取色彩值。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Samplers
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 取樣器
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 0%
---

# 取樣節點

這些節點會在輸入影像中選取提供的二維座標的值：

**取樣灰階** 取樣會在灰階影像中輸入 **位置** 取樣亮度值，並以 **浮點** 值輸出。

**取樣色彩** 取樣於彩色影像中輸入 **位置** 的 RGBA 值，並輸出為 **Float4** 值，其中 R、G、B 與 A 分量分別對應至 X、Y、Z 和 W 分量。

![取樣節點](sampler-nodes.resources/image2016-1-12-14-45-43.png "取樣節點"){width="80%" zoomable="yes" align="center"}

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

座標從輸入的左上角開始，水平與垂直範圍介於 0 到 1 之間。

超出此範圍的位置會依據所選 **的位址模式** 來處理（見下文）。

</td>
<td width="30%" style="border: 0;" valign="top">

![像素座標](sampler-nodes.resources/samplercoords.png "像素座標")

</td>
</tr>
</table>

>[!NOTE]
>
> **&#x200B;**&#x200B;位置輸入應為 Float2 值，其中影像的 X 與 Y 座標分別對應到該值的 X 與 Y 分量

## 參數

+++ 輸入影像

讓你選擇要用哪個節點輸入來進行取樣。

清單會根據目前連接的輸入動態調整。 這表示當你連接節點輸入時，會新增條目。

輸入的編號從 0 開始，因此連接到節點第一個輸入的影像會被列為 *輸入影像 0*。

+++

+++ 篩選模式

允許您定義當取樣影像中的像素因解析度差異而無法完全對應到輸出影像時，如何處理插值。

**最近**\
像素將依照原樣&#x200B;*映射到目標*，並設定在匹配座標上。若目標解析度較低，該像素可能完全被忽略。 若目標解析度較高;它將映射到覆蓋其範圍的所有像素。 輸出會 *更* 清晰，看起來會稍微 *有*&#x200B;鋸齒。

**雙線性濾波**\
會對來源影像套用濾鏡處理，使其像素映射到目標解析度 *，使像素間的過渡變得* 平滑。 輸出會 *比較* 平滑，看起來會稍微 *模糊*。

+++

+++ 位址模式

控制範圍外 `[0;1]` 的位置值如何處理。

**重複**\
隨著數值增加，在範圍上循環 `[0;1]` 。\
例如：3.4 是 0.4，-1.7 是 0.3。

**夾具與邊緣**\
將數值從範圍夾到 `[0;1]` 最接近的上限。\
例如：.3.4 是 1，-1.7 是 0。

+++
