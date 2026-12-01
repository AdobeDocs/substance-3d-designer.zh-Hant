---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/grayscale-conversion.html"
breadcrumb-title: ""
description: 使用灰階轉換節點，利用各種轉換方法將色彩紋理轉換為灰階。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Grayscale conversion
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 灰階轉換
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '278'
ht-degree: 0%
---

# 灰階轉換

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：灰階轉換](../atomic-nodes.resources/comp_grayscaleconversion.png "原子節點：灰階轉換"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

透過稱重每個色彩通道的亮度，將彩色影像轉換為灰階。

此節點可作為從彩色影像中擷取灰階通道的優化方法，方法為將所有「通道權重」值設為 0，唯獨目標通道應設為 1。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="grayscale-conversion.resources/grayscale-conversion-tooltip.gif" alt="灰階轉換工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

大多數節點可設定為灰階或彩色輸出，基於簡潔與效能考量，較偏好灰階。

確實，建議一開始就使用灰階，然後在工作流程中再為影像上色，例如使用 [漸層地圖](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/gradient-map/gradient-map.md) 節點。

這表示灰階轉換節點通常只保留給你特別想將彩色影像轉成灰階的情況。 遇到這種情況，也可以看看 [灰階轉換進階](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/grayscale-conversion-adv/grayscale-conversion-advanced.md) 和 [彩色轉遮罩](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/color-to-mask/color-to-mask.md)。



## 參數

|  |  |
| --- | --- |
| <b>通道權重</b> *Float4* | 設定灰階轉換中每個 RGBA 通道的權重。   預設情況下，RGB 通道之間會以均勻分配方式分配。 |
| <b>壓平 alpha</b> *布林* | 設定 Alpha 在最終灰階結果上的行為，因為灰階值不能包含 Alpha 資訊。   當 True *時*，灰階轉換會與輸入影像的 Alpha 通道相乘 |
| <b>背景值</b> *浮動* | 設定輸入具有 alpha 遮色片時的基礎背景值。 也就是說，決定哪些像素要被視為透明。   *當「Flatten alpha」設為「True」時可用。* |

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *顏色：* PRIMARY | 要處理的彩色影像。 |


## 範例

*即將推出。*
