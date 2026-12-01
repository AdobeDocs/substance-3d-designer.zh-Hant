---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/gradient-dynamic.html"
breadcrumb-title: ""
description: 使用漸層（動態）節點建立可由輸入參數和數值控制的動態漸層。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Gradient (Dynamic)
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 漸層（動態）
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '313'
ht-degree: 0%
---

# 漸層（動態）

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：漸層動態](../atomic-nodes.resources/comp_dyngradient.png "原子節點：漸變動態"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

重新映射影像中的灰階值，使用另一影像中由一列或一列像素提供的漸層值。

它作為漸層節點的一個小小替代方案，但與漸層節點不同的是，漸層色彩鍵並非內部定義，而是來自外部輸入。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="gradient-dynamic.resources/gradient-dynamic-tooltip.gif" alt="漸層動態工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

這主要避免了無法暴露參數的問題，因為顏色參數會移出節點。 這正是讓它變得「動態」的原因。

雖然 Gradient（Dynamic）本身並不是一個難以使用的節點，但它的應用情境更為複雜：大多數標準用法都可以由一般 Gradient 節點覆蓋。

當你被漸層編輯器的鍵系統限制過多，希望顏色和坡度位置由其他輸入、參數和圖表部分來驅動時，這個節點就會派上用場。

或者，也可以使用漸層輸入位置滑桿，在單一斜坡輸入中交替切換儲存在多個漸層之間。



## 參數

|  |  |
| --- | --- |
| <b>漸層定址</b> *布林* | 設定漸層是否重複（磚塊）或夾緊。   此參數決定灰階輸入中 [0， 1] 範圍外的 HDR 像素如何處理：是夾緊還是摺疊至 [0， 1]。 |
| <b>梯度方向</b> *整數* | 設定「梯度輸入」應沿何軸取樣：<ul data-preserve-html="true"> <li data-preserve-html="true"><i>水平：</i> 取樣一列 X 軸上的像素。</li> <li data-preserve-html="true"><i>垂直：</i> 在 Y 軸上取樣一列像素。</li> </ul> |
| <b>漸層輸入位置</b> *浮動* | 在「漸層輸入」中要取樣的像素列或列的標準化位置。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>灰階輸入</b> *灰階 PRIMARY（主要灰階* ） | 要重新映射的灰階影像。 |
| <b>漸層輸入</b> *色彩/灰階* | 漸層是從這張影像取樣而來的 |


## 範例

*即將推出。*
