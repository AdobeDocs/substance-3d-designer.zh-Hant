---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/the-graph-view/node-alignment-tools.html"
breadcrumb-title: ""
description: 使用節點對齊工具組織並對齊圖表檢視中的節點，使圖表更乾淨、易讀。
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Node alignment tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 節點對齊工具
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '519'
ht-degree: 0%
---

# 節點對齊工具

![節點對齊工具列](node-alignment-tools.resources/node-alignment-toolbar.png "節點對齊工具列"){zoomable="yes"}

節點對齊工具讓您在圖表中排列節點，以提升其可讀性與撰寫體驗。 它們提供對齊節點、均勻分配節點以及將它們吸附到格子上的動作。

它們僅</b>作用於<b>目前選取的節點。

>[!NOTE]
>
> 鍵盤快速鍵
> 
> 部分動作設有鍵盤快速鍵，方便快速操作：H、V 和 S。它們會在下方動作列表中以括號顯示。
> 
> 請注意，這些會覆蓋任何 [指派給節點](../../../interface/preferences-window/preferences-window.md)的鍵盤快捷鍵。

## 陣營

節點可以水平或垂直對齊，每個軸有三種模式：

### 水平對齊

<b>![](node-alignment-tools.resources/node-alignment-h-left.png) 左：</b> 將所選節點的左側對齊至最左側節點的左側。

<b>![](node-alignment-tools.resources/node-alignment-h-center.png) 中心（H）：</b> 將所選節點的水平中心對齊於包圍它們的邊界框的水平中心。

<b>![](node-alignment-tools.resources/node-alignment-h-right.png) 右：</b> 將所選節點的右側對齊到最右側節點的右側。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![節點對齊工具：左](node-alignment-tools.resources/node-alignment-left.gif "節點對齊工具：左"){zoomable="yes"}\
*左*

</td>
<td style="border: 0;" valign="top">

![節點對齊工具：置中](node-alignment-tools.resources/node-alignment-center.gif "節點對齊工具：置中"){zoomable="yes"}\
*中心*

</td>
<td style="border: 0;" valign="top">

![節點對齊工具：右側](node-alignment-tools.resources/node-alignment-right.gif "節點對齊工具：右側"){zoomable="yes"}\
*對*

</td>
</tr>
</table>

### 垂直對齊

<b>![](node-alignment-tools.resources/node-alignment-v-top.png) 上方：</b> 將所選節點的上方與最上方節點的上方對齊。

<b>![](node-alignment-tools.resources/node-alignment-v-middle.png) 中間（V）：</b> 將所選節點的垂直中心對齊於包圍它們的邊界框的垂直中心。

<b>![](node-alignment-tools.resources/node-alignment-v-bottom.png) 底部：</b> 將所選節點的底部與最下方節點的底部對齊。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![節點對齊工具：頂部](node-alignment-tools.resources/node-alignment-top.gif "節點對齊工具：頂部"){zoomable="yes"}\
*頂端*

</td>
<td style="border: 0;" valign="top">

![節點對齊工具：中間](node-alignment-tools.resources/node-alignment-middle.gif "節點對齊工具：中間"){zoomable="yes"}\
*中間*

</td>
<td style="border: 0;" valign="top">

![節點對齊工具：底部](node-alignment-tools.resources/node-alignment-bottom.gif "節點對齊工具：底部"){zoomable="yes"}\
*底部*

</td>
</tr>
</table>

### 堆疊

堆 <b>疊 </b>選項 ![](node-alignment-tools.resources/node-alignment-stack.png) 可 <b>避免使用對齊方式時出現任何重疊</b> 。 預設是啟用的。

啟用後，節點會盡可能移動到參考位置，直到與選取範圍中的另一個節點碰撞。 這實際上是在所選軸上堆疊它們，每個節點之間留出一個介質格子的邊距。

![節點對齊工具：堆疊](node-alignment-tools.resources/node-alignment-stacking.gif "節點對齊工具：堆疊"){width="80%" zoomable="yes"}

## 發行

節點可以在當前選取的兩端節點間均勻分布，該方向在目標軸上。

<b>![](node-alignment-tools.resources/node-alignment-distribute-h.png) 水平方向：</b> 節點均勻分布於選取範圍中最左邊與最右側的節點間。

<b>![](node-alignment-tools.resources/node-alignment-distribute-v.png) 垂直方向：</b> 節點均勻分布於選取範圍的最頂端與最下方節點之間。

這些分布旨在確保 <b>節點間距均勻</b> ，無論節點大小如何。

當多個節點的中心完全對齊於所選軸上時，它們會保持不變，並在分布中視為 <b>一個</b> 。 *對齊節點中最大的*&#x200B;節點用於計算偶數間距。

請注意，當所選節點的總大小大於所選軸上可用的空間時，可能會發生重疊。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

![節點對齊工具：水平分布](node-alignment-tools.resources/node-distribution-h.gif "節點對齊工具：水平分布"){zoomable="yes"}\
*水平*

</td>
<td width="50%" style="border: 0;" valign="top">

![節點對齊工具：垂直分布](node-alignment-tools.resources/node-distribution-v.gif "節點對齊工具：垂直分布"){zoomable="yes"}\
*垂直*

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## 格線對齊

<b>Snap（S）![](node-alignment-tools.resources/node-alignment-snap.png)</b>動作會移動每個選取的節點，使其左上角位於中等格線上最近的一點。

</td>
<td width="40%" style="border: 0;" valign="top">

![節點對齊工具：格線吸附](node-alignment-tools.resources/node-alignment-snapping.gif "節點對齊工具：格線吸附"){zoomable="yes"}

</td>
</tr>
</table>
