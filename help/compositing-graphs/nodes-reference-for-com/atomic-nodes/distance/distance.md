---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/distance.html"
breadcrumb-title: ""
description: 使用距離節點從形狀計算距離映射，以建立遮色片與程序化效果。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Distance
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 距離
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 1%
---

# 距離

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：距離](../atomic-nodes.resources/comp_distance.png "原子節點：距離"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

尋找遮色片中最近白色像素的位置，並從該位置輸出漸層，或來源影像中該位置的顏色。

此節點會從輸入最大值 0.5 灰階值的像素產生向外線性淡出（漸層）。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="distance.resources/distance-tooltip.gif" alt="距離提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

向外擴散的衰落會在遇到另一個單元時終止：它們永遠不會重疊。 內部實際上是計算並顯示距離最近像素的距離 0.5，>距離節點設為夾位/最大值。

可選的來源貼圖允許將儲存格與次級輸入貼圖的貼圖結合。

距離節點不容易掌握，但它的主要用途包括以可靠的方式展開現有遮罩（相較於模糊和調整對比）、產生 Voronoi 類型的噪聲單元，以及對現有形狀進行斜角，呈現銳利線性輪廓（之後可以重新映射）。

請參考以下 [範例](#examples) 以獲得更多資訊。



## 參數

|  |  |
| --- | --- |
| <b>色彩模式</b> *布林* | 可在灰階與彩色輸出影像之間切換。 同時也會變更「來源輸入」的輸入類型。 |
| <b>最大距離</b> *浮動* | 調整偵測遮色片中最近邊界的最大距離（以像素為單位）。 |
| <b>結合來源/距離</b> *布林* | 判斷可選的「來源輸入」如何與最終儲存格組合。<ul data-preserve-html="true"> <li data-preserve-html="true"><i>結合：</i> 將「來源輸入」值與漸淡的線性遮色片結合。 如果「來源輸入」已連接，則其值會與計算出的距離結合。</li> <li data-preserve-html="true"><i>僅來源：</i> 僅從「來源輸入」產生純色。</li> </ul> |
| <b>距離模式</b> *整數* | 選擇計算擷取遮色片中最近邊界距離的方法：<ul data-preserve-html="true"> <li data-preserve-html="true"><i>歐幾里得：</i> X/Y 差的平方總和。</li> <li data-preserve-html="true"><i>曼哈頓：</i> X/Y 差異的絕對值總和。</li> <li data-preserve-html="true"><i>切比雪夫：</i> X/Y 差異的絕對值最大值。</li> </ul>  <div><img alt="距離模式範例" class="" data-preserve-html="true" id="root_content_flex_items_position_position-par_table_copy_copy_copy_row-yj03rtt-column-0i13nfd_image" src="distance.resources/distance-comparison.jpg" title="距離模式範例"/></div> |

## 輸入連接器

|  |  |
| --- | --- |
| <b>遮罩輸入</b> *灰階 PRIMARY（主要灰階* ） | 灰階遮色片，其邊界應計算距離值。   從影像中擷取一個二進位遮罩，使用閾值 0.5，高於此閾值為白色，低於此值為黑色。 |
| <b>來源輸入</b> *色彩/灰階* | 可選的灰階影像，從中複製「遮色片輸入」最近邊界的像素值。 |


## 範例

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex01.gif)

</td>
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex02.gif)

</td>
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex03.gif)

</td>
</tr>
</table>
