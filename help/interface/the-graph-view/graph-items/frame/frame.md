---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/the-graph-view/graph-items/frame.html"
breadcrumb-title: ""
description: 在 Substance 3D Designer 圖表檢視中使用框架來組織與分組節點，以提升視覺清晰度。
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Frame
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 邊框
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1717'
ht-degree: 0%
---

# 邊框

<table>
<tr style="border: 0;">
<td width="25.00%" style="border: 0;" valign="top">

![圖表項目：框架](../graph-items.resources/graphatomic_frame.png "圖形項目：框架"){width="200px"}

</td>
<td width="75.00%" style="border: 0;" valign="top">

框架透過視覺化地將圖表中的物件分組，讓你輕鬆將所有物件一起移動，從而簡化圖表的可讀性與佈局。

例如，可以為框架命名和著色，使得在進行總覽時，圖形結構能清晰呈現，這在圖表複雜度增加時非常有幫助。

它們也可以加註解，因此可以作為說明某些節點為何以特定方式設置的紀錄工具。

</td>
</tr>
</table>

## 外觀

根據滑鼠游標的位置或是否屬於選取範圍，框架會以不同的視覺風格呈現，告訴你是否以及如何與它互動。

+++ 預設

預設情況下，框架是一個帶有圓角的矩形，並以其 **框架顏色** 屬性中所選的顏色填滿。 該顏色的較深色調會套用在框架的輪廓上。

標題屬性中的&#x200B;**&#x200B;**&#x200B;標題會以灰色顯示在框架左上角。

![框架（預設狀態）](frame.resources/graph-frames-default.png "框架（預設狀態）"){width="512px" align="center"}

+++

+++ 標頭懸停

當滑鼠滑鼠懸停在畫面頂端時，會顯示一個標題列。

可透過拖曳該標題列或其標題來移動框架。

![框架（懸停狀態）](frame.resources/graph-frames-hover.png "框架（懸停狀態）"){width="512px" align="center"}

+++

+++ 已選取

選取時，框架的輪廓會以藍色標示。 輪廓變得更粗了。

![框架（已選狀態）](frame.resources/graph-frames-selected.png "框架（已選狀態）"){width="512px" align="center"}

+++

## 建立框架

框架可以以以下任一方式在任何圖形類型中新增：

+++ 節點選單

在圖表檢視中按 **空白鍵** 開啟 **節點選單**，並在清單中選擇「框架」項目。

輸入 `frame` 搜尋欄位即可勾選該項目並更快找到。

+++

+++ 捷徑

如果在偏好設定中，鍵盤快速鍵已對應到「[&#128279;](../../../../interface/preferences-window/preferences-window.md)框架」項目，當圖表檢視聚焦時按下該快捷鍵即可。

+++

+++ 情境選單

在圖表檢視中，按下 <b>任一物件或空白處的右鍵</b> ，然後選擇 <b>「新增框架</b> 」選項。

+++

+++ 圖表工具列

在圖表檢視工具列中，點擊節點調色盤</b>中的<b>「框架」按鈕。

+++

+++ 圖書館

在資料庫中，選取圖形 **項目** 類別，然後將「框架」項目拖放到圖表檢視中。

+++

### 框架選擇

如果在建立框架時，圖表中的選取範圍是啟用狀態，該框架會自動調整以完全包含所選物件。

基於這點，使用鍵盤快速鍵建立框架，能讓在圖表中為內容進行框架的速度更快。

![框架：框架選擇](frame.resources/graph-frames_creation.gif "框架：框架選擇"){zoomable="yes" align="center"}

>[!TIP]
>
> 當框架建立時，其「標題」屬性會自動獲得焦點，讓您能立即編輯框架標題。

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### 隨機著色

當框架建立時，其顏色預設會被設定為隨機色相。

此行為可透過偏好設定[&#128279;](../../../../interface/preferences-window/preferences-window.md#graph)中圖表區段的專用選項&#x200B;**&#x200B;**「建立新框架時使用隨機顏色」切換。

</td>
<td width="40%" style="border: 0;" valign="top">

![graph-frames-random-colors.gif](frame.resources/graph-frames-random-colors.gif){zoomable="yes"}

</td>
</tr>
</table>


## 操作框架

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

影格可以透過拖曳標題列或頁首列來 <b>平</b> 移，並 <b>透過拖曳任一邊框或角落來調整大小</b> 。

圖中突顯了平移（藍色）與調整大小（黃色）的互動區域。

</td>
<td width="40%" style="border: 0;" valign="top">

![框架：互動區域](frame.resources/graph-frames_interaction-zones.png "框架：互動區域")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### 格線對齊

預設情況下，當畫面移動或調整大小時，會吸附到中等格線。

按住 <b>Ctrl</b> （Windows）/ <b>Cmd</b> （macOS）鍵，將吸附移至小格線，進行更細緻的調整。

</td>
<td width="40%" style="border: 0;" valign="top">

![影格：格線吸附](frame.resources/graph-frames_grid-snapping.gif "Frame：格線吸附"){zoomable="yes"}

</td>
</tr>
</table>

## 屬性

選取框架時，屬性停靠欄[&#128279;](../../../../interface/properties/properties.md)中可使用以下屬性：

+++ 標題

**標題**&#x200B;位於畫面左上角。其標題可見性可以透過「 **標題可見** 」屬性來開啟或關閉。

標題的大小可以鎖定在最小螢幕尺寸，這樣縮小圖表時仍能清晰閱讀。 您可以透過勾選圖表檢視[&#128279;](../../../../interface/the-graph-view/the-graph-view.md)工具列的「資訊&#x200B;**」下拉選單中的**「框架標題」選項來完成此操作。

![框架：標題](frame.resources/graph_frames_title.gif "框架：標題"){zoomable="yes"}

+++

+++ 說明

**描述**&#x200B;是可選的額外文字，可用來註解框架內容。

文字可透過 HTML 標籤進行格式化。 此格式可透過點擊 ![](frame.resources/graph-frames_html-markup-button.png) **HTML 標記** 按鈕切換。

請參考下方的「描述」章節了解更多。

![框架：說明](frame.resources/graph-frames_description.gif "框架：說明"){zoomable="yes"}

+++

+++ 顏色

**框架顏色**&#x200B;用於在圖表檢視中填滿整個框架。當框架建立時，顏色預設會 [隨機](#random-coloring) 設定。

使用色彩選擇器來編輯顏色。 顏色的 alpha 通道控制 *影格的不透明度* ，值為 0 表示影格完全透明。

![框架：顏色](frame.resources/graph-frames_colour.gif "框架：顏色"){zoomable="yes"}

+++

## 說明

框架可以加上文字註解，文字會放置在框架內。 文字會向左對齊，並從框架的左上角開始。 使用框架的 [Description](#properties) 屬性來編輯該文字。

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### 標準

<b>標題</b>以粗體字體顯示，位於畫面左上角。標題的可見性可以開啟或關閉。

它的大小可以鎖定在最小螢幕尺寸，這樣在縮小圖表時仍能保持可讀性。 您可以透過勾選圖表檢視[&#128279;](../../../../interface/the-graph-view/the-graph-view.md)工具列的「資訊</b>」下拉選單中的<b>「框架標題」選項來完成此操作。

</td>
<td width="40%" style="border: 0;" valign="top">

![框架（預設描述）](frame.resources/graph-frames-descr.png "框架（預設描述）"){zoomable="yes"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### HTML 格式化

文字可以在框架的 **Description** 屬性中使用 HTML 標籤來格式化。 必須透過在同一屬性中使用 ![](frame.resources/graph-frames_html-markup-button.png) **HTML 標記** 按鈕來啟用格式設定。

</td>
<td width="40%" style="border: 0;" valign="top">

![框架（HTML 格式描述）](frame.resources/graph-frames-descr-html.png "框架（HTML 格式描述）"){zoomable="yes"}

</td>
</tr>
</table>

您可以將此範例複製並貼到框架的描述屬性中，自行測試此功能：

```
<h2>HTML formatting</h2>

<p>This is a description formatted using <b>HTML markup</b>.</p>

<p>Formattig text makes it more <i>pleasant</i>, <font color="#CC8822">impactful</font> and <code>clearly structured</code> for users.</p>

<p><img src="image_filepath">  Images are also supported! <sup>How nice!</sup></p>
```

以下是用於格式化文字的實用標籤清單：

+++ HTML 格式化標籤

|                          |                                             |
|--------------------------|---------------------------------------------|
| 粗體 | `<b>...</b>` |
| 斜體 | `<i>...</i>` |
| 顏色 | `<font color="#4A567C">...</font>` |
| 段落 | `<p>...</p>` |
| 換行符 | `<br>` |
| 標題 | `<h1>...</h1>`， `<h2>...</h2>`， 等等。 |
| 影像 | `<img src="{path_to_image}">` |
| 上標 | `<sub>...</sub>` |
| 無序清單（項目符號） | `<ul>   <li>...</li>   <li>...</li>  </ul>` |
| 有序清單（數字） | `<ol>   <li>...</li>   <li>...</li>  </ol>` |
| 程式碼 | `<code>...</code>` |


+++

## 納入規則

若物件符合包含規則，則視為包含於框架中。 這些規則會依物件及特殊情況而有所不同。 以下列出了它們。

每個插圖中的黃色符號代表必須完全位於該框架範圍內的點或區域，該物件才會被納入該框架。

+++ 節點

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

**使用中心點**。

節點下方顯示的徽章、連接器及資訊皆被忽略。

</td>
<td width="25%" style="border: 0;" valign="top">

![框架包含：節點](frame.resources/frame_inclusion_node.png "框架包含：節點")

</td>
</tr>
</table>

+++

+++ 停靠節點

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

**使用主機&#x200B;*節點的*中心點**。

主機節點是節點所對接的節點。

如果多個節點被停靠成一條鏈，則整個鏈中會使用最後一個停靠節點的主機節點。

</td>
<td width="40%" style="border: 0;" valign="top">

![框架包含：停靠節點](frame.resources/frame_inclusion_node_docked.png "框架包含：停靠節點")

</td>
</tr>
</table>

+++

+++ 高節點

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

節點的高度可能不同，取決於輸入或輸出連接器的數量。

當連接器被顯示或隱藏、新增或移除時，節點的高度會從中心&#x200B;**&#x200B;位置調整。

</td>
<td width="25%" style="border: 0;" valign="top">

![框架包含：高節點](frame.resources/frame_inclusion_node_tall.png "框架包含：高節點")

</td>
</tr>
</table>

+++

+++ 點節點

**使用點的中心點**。\
連接器、入口圖示和名稱全都被忽略。

![框架包含：點節點](frame.resources/frame_inclusion_dot.png "框架包含：點節點")

+++

+++ 留言


<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

**使用註解&#x200B;*邊界框*的中心點**（黃色輪廓）。

已設為父版的留言不符合留言的包含規則。\
取而代之的是<b>使用父&#x200B;*節點的*&#x200B;中心點</b>。

節點下方顯示的徽章、連接器及資訊皆被忽略。

</td>
<td width="50%" style="border: 0;" valign="top">

![框架包含：註解](frame.resources/frame_inclusion_comment.png "框架包含：註解")

</td>
</tr>
</table>

![框架包含：已父化註解框架](frame.resources/frame_inclusion_comment_parented.png "包含：已父化註解"){width="256px"}

+++

+++ 別針

**會使用釘圖示的尖端**。

![框架包含：導航圖釘](frame.resources/frame_inclusion_pin.png "框架內嵌：導航圖釘")

+++

+++ 框架

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

**使用巢狀框架的邊界框**。

這表示巢狀框架必須完全位於另一個框架的範圍內，才能被納入後者。

標題被忽略了。

</td>
<td width="40%" style="border: 0;" valign="top">

![框架包含：巢狀框架](frame.resources/frame_inclusion_frame.png "框架包含：巢狀框架")

</td>
</tr>
</table>

+++

## 調整大小與內容

![框架：調整大小以配合內容](frame.resources/graph-frames_fit-size-to-content.png "框架：調整大小以配合內容")

當你在圖表中做調整時，某個框架可能不再能優雅地調整以符合其內容。 在這種情況下，可以自動調整畫面的位置與大小，使其能依照內容的跨度調整，並以一個中等格格為填充。

操作方法是點擊 **框架標題列或標題列上的右鍵** （請參見 [外觀](#appearance) ），並在快顯選單中選擇 <b>「適配大小與內容</b> 」選項。

>[!NOTE]
>
> 若至少 *有一個* 圖形物件符合框架的 [包含規則](../../../../interface/the-graph-view/graph-items/frame/frame.md)，則此選項可用。

<table style="border: 0">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 符合描述文字

如果框架有描述，會盡量調整說明旁的空白。

如果該空間內無任何物件可容納，則進一步調整框架高度以配合描述。

</td>
<td style="border: 0;" valign="top">

![框架：適合內容尺寸（附說明）框架](frame.resources/graph-frames_fit-description.png "：適合內容尺寸（含說明）")

</td>
</tr>
</table>

+++ 範例

![框架：適合內容尺寸（GIF）框架](frame.resources/graph-frames_fit-size-to-content.gif "：適合內容尺寸（GIF）"){width="80%" align="left" zoomable="yes"}

+++

## 自動展開

![框架：自動展開](frame.resources/graph-frames_auto-expand.png "框架：自動展開")

隨著圖表的擴大，影格的內容可能需要重新排列。 節點可能會移動以騰出空間以容納新增內容，或是內容需要拉開更間距以提升可讀性。

為了方便這些調整，可以在移動 [包含物件](#inclusion-rules)時自動展開框架：移動物件時按 <b>住 Shift</b> 鍵，讓框架邊框自動調整，保持物件在範圍內。

這同樣適用於可能包含多個物件的選取範圍。 在這種情況下，每個物件的主機影格會同時進行調整。

如果物件未完全被框架範圍包圍，但仍符合包含[規則](#inclusion-rules)，按下 Shift</b> 鍵後，框架會被調整，以額外填充一個中等格子<b>。

>[!NOTE]
>
> 雖然 <b>在移動過程中的任何時刻按下或放開 Shift</b> 鍵以觸發或取消畫面的自動調整，但 *完成移動時必須* 按住該鍵才能有效套用調整。

+++ 範例

![影格：自動展開（GIF）](frame.resources/graph-frames_auto-expand.gif "影格：自動展開（GIF）"){width="80%" align="left" zoomable="yes"}

+++

## 獨立與框架及內容互動

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

在移動影格前按住 `Alt` （Windows、Linux）/ `⌥` （macOS），可使其獨立於內容移動。
當框架移動時，畫面的內容會保持原位。

</td>
<td width="40%" style="border: 0;" valign="top">

![框架：僅限](frame.resources/graph-frames-move-frame-only.gif "移動框架 框架：僅限移動框架"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

在繪製選取框前按住 `Alt` （Windows、Linux）/ `⌥` （macOS），以忽略選取範圍中的框架。\
只有該框架的內容會被加入選取範圍。

</td>
<td width="40%" style="border: 0;" valign="top">

![框架：僅](frame.resources/graph-frames-marquee-select-content-only.gif "選取視窗選取內容 視窗：視窗選取內容"){zoomable="yes"}

</td>
</tr>
</table>
