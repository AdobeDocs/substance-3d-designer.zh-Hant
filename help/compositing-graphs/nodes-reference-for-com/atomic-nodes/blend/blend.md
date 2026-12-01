---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/blend.html"
breadcrumb-title: ""
description: 使用混合節點，利用各種混合模式將兩個材質混合在一起，以創造合成效果。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Blend
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 混合
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '329'
ht-degree: 0%
---

# 混合

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：混合](../atomic-nodes.resources/comp_blend.png "原子節點：混合"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

使用指定的混合模式及可選遮色片將兩張影像合併。

它是所有 Atomic 節點中最有用的節點，幾乎你在 Substance 3D Designer[&#128279;](https://www.adobe.com/tw/products/substance3d-designer.html) 裡建立的任何圖形都會利用這個節點。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="blend.resources/blend-tooltip.gif" alt="混合工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

它的功能類似於在 Substance 3D Painter[&#128279;](https://www.adobe.com/tw/products/substance3d-painter.html) 或 [Photoshop](https://www.adobe.com/ch_fr/products/photoshop/landpa.html) 中，兩個層層彼此相疊，並依照你在頂層設定的混合模式混合。

>[!TIP]
>
> 在此專屬頁面[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blending-modes-des/blending-modes-description.md)中了解混合節點中可用的混合模式。



## 參數

|  |  |
| --- | --- |
| <b>不透明度</b> *浮動* | 前景圖層與背景融合的不透明度。 它獨立於不透明度輸入運作，並作為額外的乘數。 |
| <b>混合模式</b> *整數*[靜態](../../../../learning-tutorials/essentials/glossary/glossary.md#s) | 設定要使用的混合操作。   請參閱專門介紹混合模式[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blending-modes-des/blending-modes-description.md)的頁面。 |
| <b>Alpha 混合</b> *整數*[靜態](../../../../learning-tutorials/essentials/glossary/glossary.md#s) | 決定當色彩輸入具有 Alpha 通道時的混合行為：<ul data-preserve-html="true"> <li data-preserve-html="true">使用來源 alpha</li> <li data-preserve-html="true">忽略 alpha</li> <li data-preserve-html="true">直線 alpha 混合</li> <li data-preserve-html="true">預乘 alpha 混合</li> </ul> |
| <b>作物面積</b> *Float4* [靜態](../../../../learning-tutorials/essentials/glossary/glossary.md#s) | 允許設定自訂裁切區域，使其行為類似額外的不透明度遮色片。 任何被裁切的區域都只會顯示背景。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>前景</b> *灰階/彩色* | 混合操作的頂層或前景圖層。 |
| <b>背景</b> *灰階/色彩 PRIMARY（原色）* | 混合操作的底層或背景圖層。 |
| <b>不透明度</b> *灰階* | 可選配 Alpha 遮罩輸入。 |

>[!IMPORTANT]
>
> 混合節點有動態輸入，會根據你的連線在灰階和色彩之間切換。<b> 一個混合節點只能混合兩個相同類型的</b>輸入。
> 
> 將色彩與灰階輸入連接到前景與背景時，會出現一條虛線紅色連接線，表示計算錯誤。
> 
> 這是新手用戶在彩色與灰階連線上遇到問題的首要原因：務必確保兩種連接方式相同！


## 範例

*即將推出。*
