---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/the-graph-view.html"
breadcrumb-title: ""
description: 了解如何使用 Substance 3D Designer 中的圖表檢視來建立與編輯基於節點的材質圖表。
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 圖表檢視
user-guide-description: ""
user-guide-title: ""
source-git-commit: a4c2e2345b8c0a83ad95ebf3a88dedb2867e878c
workflow-type: tm+mt
source-wordcount: '3778'
ht-degree: 0%
---

# 圖表檢視

本頁呈現 Substance 3D Designer 的圖形檢視底座。

圖表檢視是 Substance 3D Designer[&#128279;](https://www.adobe.com/tw/products/substance3d-designer.html) 的主要視窗，您可以在此編輯與編輯圖表。圖表檢視有兩個主要區域：頂部的工具列，方便快速存取特定功能;以及實際放置節點的圖形區域。

圖形檢視適用於所有圖形類型，但在 Substance 圖表[&#128279;](../../compositing-graphs/substance-compositing-graphs.md)、[函數圖表](../../function-graphs/function-graphs.md)與 [FX-Map 圖表](../../function-graphs/fxmaps/fxmaps.md)之間略有差異，主要出現在工具列區域。

## 視窗導覽

此圖表可透過以下操作進行導覽：

+++ 平移

使用 <b>MMB / Ctrl+RMB</b> 來平移圖表檢視。 在觸控板（僅限 macOS）上，使用 <b>兩指滑動</b>。

![在圖表檢視](the-graph-view.resources/navigating-pan.gif "中平移 在圖表檢視中平移"){width="512px"}

+++

+++ Zoom

使用 <b>滑鼠滾輪 / Alt + RMB</b> 在圖表檢視中縮放游標的位置。 在觸控板（僅限 macOS）上，按住 Cmd</b> 時使用<b>兩指捏合/兩指滑動。

![放大圖表檢視](the-graph-view.resources/navigating-zoom.gif "放大圖表檢視"){width="512px"}

>[!NOTE]
>
> 縮放方向
> 
> 每種縮放方法都會被其他方法反轉：
> 
> * 滑鼠滾輪向上 *拉近圖表* 檢視
> * Alt+RMB 並向上拖曳 *可將* 圖表視圖推開
> 
> 縮放方向可在偏好設定[&#128279;](../../interface/preferences-window/preferences-window.md)中反轉。

+++

+++ 焦點

使用 <b>F 鍵</b>聚焦於所選節點，或若未選取則聚焦整個圖表。
連結會被忽略：框架中只考慮節點。

![在圖表檢視](the-graph-view.resources/navigating-focus.gif "中聚焦 在圖表檢視中聚焦"){width="512px"}

+++

+++ 導覽釘

你可以用 <b>F2 鍵</b>的導覽釘</b><b>跳到圖表中的關鍵部分。請參見[&#128279;](../../interface/the-graph-view/graph-items/graph-items.md)下方[圖表項目](#graph-items)。

![在圖表檢視](the-graph-view.resources/navigating-pins.gif "中使用導覽釘 在圖表檢視中使用導覽釘"){width="512px" zoomable="yes"}

+++

## 移動物件

在物件（例如節點或圖形項目）上按一下 LMB，然後按住並拖曳游標，即可 <b>在圖形上移動節點</b> 。 如果選取多個物件，所有選取的物件都會與游標下方的物件一同移動。

如果游標 <b>在移動物件時抵達圖表檢視的邊界</b> ，視圖會沿游標方向平移。 請注意，游標越遠離邊框，平移速度越快。\
這同樣適用於跨越圖表檢視邊界繪製選取方塊。

預設情況下，物件在移動時會吸 <b>附到格線</b> 上。 移動物件時按住 Ctrl（Windows）/ ⌘ （macOS）鍵以關閉吸附功能。

## 圖表項目

有多個輔助物件可用來協助組織與導航圖表，特別是當圖表成長成複雜節點網絡時，這些節點可能難以閱讀：

* <b>點狀節點</b> 讓你能重新導向和合併連線，也可以當 <b>作入口</b> 來隱藏冗長或難以操作的連線;
* <b>Frames</b> 幫助您以可見的標題與顏色編碼來分組節點;
* <b>註解</b> 功能讓您追蹤節點或節點群組的功能，並進行其他有用的註解;
* <b>導覽釘</b> 可讓您快速跳轉至圖表中的重點。

>[!NOTE]
>
> 請參閱本文件中的「圖表項目[&#128279;](../../interface/the-graph-view/graph-items/graph-items.md)」章節以了解更多資訊。

## 圖表情境選單

在圖表空白處點擊右鍵時，會出現情境選單，可能包含以下選項：

| 選項 | 說明 |
|---|---|
| **新增節點** | 開啟節點選單以在圖表中新增節點。 |
| **新增評論** | 新增一個未具 [備式的註解](../../interface/the-graph-view/graph-items/graph-items.md) 圖表物件。 |
| **新增框架** | 新增一個 [框架](../../interface/the-graph-view/graph-items/graph-items.md) 圖形物件。 |
| **新增釘選** | 新增一個 [釘圖](../../interface/the-graph-view/graph-items/graph-items.md) 物件。 |
| **新增點節點** | 新增一個 [點](../../interface/the-graph-view/graph-items/graph-items.md) 節點。 |
| **以 3D 視圖檢視輸出** | 透過匹配使用情況，將圖形中所有輸出分配給 3D 視圖[&#128279;](../../interface/3d-view/3d-view.md)中的材質。請參閱 [下方「與 3D 檢視](#interacting-with-the-3d-view) 互動」。 |
| **重設並以 3D 檢視輸出** | 在 3D 視圖[&#128279;](../../interface/3d-view/3d-view.md)中重設材質，並透過匹配使用量將圖表中的所有輸出指派給該材質。請參閱 [下方「與 3D 檢視](#interacting-with-the-3d-view) 互動」。 |
| **以 2D 視圖檢視輸出** | 在 2D 檢視[&#128279;](../../interface/2d-view/2d-view.md)中顯示圖表的其中一個輸出。請參閱 [下方「與 2D 視圖](#interacting-with-the-2d-view) 互動」。 |
| **計算節點縮圖** | 觸發圖中所有節點的結果計算——這些結果將儲存在影像快取[&#128279;](../../interface/preferences-window/preferences-window.md)中——並使用它們的第一個輸出作為縮圖。 |
| **清除節點縮圖** | 清除 [包含圖表中所有節點結果的影像快取](../../interface/preferences-window/preferences-window.md) ，進而清除該節點的縮圖。 |
| **儲存套件** | 儲存包含此圖表的套件。 |
| **膏** | 將目前複製到剪貼簿中的節點，包括其上游連接，貼到游標所在的位置。 如果游標不在圖形檢視視窗中，節點會放置在視窗中央。 |
| **貼上時不連結** | 將目前複製到剪貼簿中的節點（不包括其上游連線）貼到游標所在位置。 如果游標不在圖形檢視視窗中，節點會放置在視窗中央。 |
| **全部選取** | 選取圖表中的所有節點。 |
| **上一個釘圖** | 在圖表中導覽至前一個 [Pin](../../interface/the-graph-view/graph-items/graph-items.md) 物件。 |
| **下一個釘選** | 導覽至圖表中的下一個 [Pin](../../interface/the-graph-view/graph-items/graph-items.md) 物件。 |
| **複製選取** | 將選取的節點、連線及參數值複製到剪貼簿。 |
| **刪除選取範圍** | 刪除所選節點。 |
| **刪除並重新連結** | 刪除所選節點，並以從上游節點直接連接下游節點取代之（如可能）。 |
| **重複選取** | 在同一圖表中複製選取的節點，包括其上游連線，並置於游標位置。 如果游標不在圖形檢視視窗中，節點會放置在視窗中央。 |
| **重複選取且不連結** | 在同一圖表中複製選取的節點，將其上游連線排除在游標位置。 如果游標不在圖形檢視視窗中，節點會放置在視窗中央。 |
| **選擇上游節點** | 選取所選節點上游的所有節點。 |
| **選取下游節點** | 選取所選節點下游的所有節點。 |
| **交換連結** | 交換所選輸入與輸出連接器之間的連接。<br><br>僅當選擇包含兩個連結，或三個節點且其中兩個節點連接至同一第三個節點的輸入時，才可用。 |
| **停用節點/選取** | 停用所選節點，使其不影響串流結果。 請參閱 **下方的「停用節點** 」。 |

## 使用節點

圖主要是節點的載體，節點可以接收、生成並修改資料，然後將其輸出為圖形的結果。 使用節點涉及以下概念與操作。

### 建立與管理節點

節點可以以 5 種方式放置在圖中，不論圖的類型為何：

+++ 從節點工具列

從節點工具列</b>上的<b>圖示點擊或拖曳。只有 [原子節點](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) 才能以此方式放置。

![從工具列](the-graph-view.resources/node-creation-toolbar.gif "建立原子節點從工具列建立原子節點"){width="512px" zoomable="yes"}

+++

+++ 新增節點動作

在圖表的空白區域上按右鍵，然後選擇 <b>「新增節點</b>」。 只有 [原子節點](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) 才能以此方式放置。

![以滑鼠右鍵點擊圖表](the-graph-view.resources/node-creation-rightclick.gif "建立原子節點以右鍵點擊圖表建立原子節點"){width="512px" zoomable="yes"}

+++

+++ 來自圖書館

從資料庫檢視</b>拖曳縮圖<b>到圖表檢視中。此方法[適用於所有類型的節點，包括節點實例](../../compositing-graphs/nodes-reference-for-com/node-library/node-library.md)。

![從函式庫](the-graph-view.resources/node-creation-library.gif "建立節點從函式庫建立節點"){width="512px" zoomable="yes"}

+++

+++ 節點選單

按下 <b>空白鍵</b> 以進入 <b>節點選單</b>。

![使用空白鍵選單建立節點使用空白鍵選單](the-graph-view.resources/node-creation-spacebar.gif "建立節點"){width="512px" zoomable="yes"}

+++

+++ 鍵盤快速鍵

使用 <b>對應到節點的鍵盤快速鍵</b> 。 映射會在偏好設定視窗[&#128279;](../../interface/preferences-window/preferences-window.md)中執行。

節點會在圖形檢視中游標所在的位置建立。\
如果游標不在視窗外，節點會在視窗中心建立。

![建立帶有鍵盤快速鍵](the-graph-view.resources/node-creation-shortcuts.gif "的節點 建立具有鍵盤快速鍵的節點"){width="512px"}

+++

如果在選擇另一個節點時放置了一個節點，Designer 會嘗試自動將新節點連接到舊節點。\
此自動連線總是將新節點置於舊節點 *之後* 。

移除節點有兩種方式，取決於您希望如何處理遺失連結：

+++ 刪除

選取節點並按下 <b>Delete 鍵</b>，或以滑鼠右鍵選擇 <b>「刪除選取</b>範圍」。 這會破壞所有現有連線，可能導致功能失效。

![刪除節點](the-graph-view.resources/node-deletion-delete.gif "刪除節點"){width="512px"}

+++

+++ 刪除並重新連結

選取節點並按 <b>Backspace</b> 鍵，或按右鍵選擇 <b>「刪除並重新連結</b>」。 這會盡可能保留連結，防止功能損壞。

![刪除並重新連結節點](the-graph-view.resources/node-deletion-backspace.gif "刪除並重新連結節點"){width="512px" zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

### 節點選單

在圖表檢視中按下 <b>空白鍵</b> 會顯示節點選單。

此選單透過搜尋介面提供存取資料庫[&#128279;](../../interface/the-library/the-library.md)中所有節點的存取，並讓你喜愛的節點出現在清單頂端。

您可以使用方向鍵瀏覽搜尋結果。 清單會 *循環*，使用第一個項目的「向上」方向鍵會跳到最後一個項目。

搜尋是 *模糊的*，意思是它會容忍搜尋詞中的細微差異。 例如，「Colour」對「Color」、「Normalize」與「Normalise」等等。

如果 *圖表中只選取單一* 節點，或是透過拖曳節點連接器而生成節點選單，搜尋結果會根據輸出類型自動 *篩選* 。\
例如，只有主 [輸入為灰階類型的節點才會](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 被列出，作為灰階類型的輸出。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![圖表檢視：節點選單](the-graph-view.resources/graph-node-menu_fuzzy-search.png "圖表檢視：節點選單")

</td>
</tr>
</table>

### 選擇節點

您可以選取一個或多個節點來複製、刪除、在圖表中移動它們等等。

若要選取 *單一* 節點，請將游標放在該節點上，然後按一下 LMB。

若要選取 *多個* 節點，有以下幾種方法可供選擇：

+++ 一個接一個

![逐一選擇節點](the-graph-view.resources/node-selection-onebyone.gif "逐一選擇節點"){width="512px"}

按住 <b>Ctrl</b> ，然後在節點上按一下 <b>LMB</b> 。 未選取的節點會 *被加入* 選取範圍，而選取的節點則會 *從選取範圍中移除* 。

+++

+++ 選擇框

在圖表空白處點擊 <b>LMB</b> ， *按住再拖曳* 游標以繪製選取框。 放開 LMB 時，會選取至少部分包含&#x200B;*在方框中的節點*。

![選取帶有選取框](the-graph-view.resources/node-selection-box.gif "的節點選取帶有選取框的節點"){width="512px" zoomable="yes"}

+++

+++ 上游 

點擊 <b>節點上的 RMB</b> ，並選擇「 <b>選擇上游節點」</b> 選項：選取該節點及所有屬於連接該節點 *輸入* 的串流中的節點;

![選擇上游節點](the-graph-view.resources/node-selection-upstream.gif "選擇上游節點"){width="512px" zoomable="yes"}

+++

+++ 下游

點擊 <b>節點上的 RMB</b> ，並選擇「 <b>選擇下游節點」</b> 選項：該節點及所有連接至該節點 *輸出* 的串流中節點都會被選取。

![選擇下游節點](the-graph-view.resources/node-selection-downstream.gif "選擇下游節點"){width="512px" zoomable="yes"}

+++

### 節點內容選單

在節點上點擊 RMB 時，會出現一個情境選單，並可能包含以下選項：

| 選項 | 說明 |
|---|---|
| **以 2D 視圖檢視輸出** | 在 2D 視圖[&#128279;](../../interface/2d-view/2d-view.md)中顯示節點的其中一個輸出。請參閱 [下方「與 2D 視圖](#interacting-with-the-2d-view) 互動」。 |
| **以 3D 視圖檢視** | 透過匹配使用情況，將節點的所有輸出指派給 3D 視圖[&#128279;](../../interface/3d-view/3d-view.md)中的材質。請參閱 [下方「與 3D 檢視](#interacting-with-the-3d-view) 互動」。 |
| **重設並以 3D 檢視** | 在 3D 視圖[&#128279;](../../interface/3d-view/3d-view.md)中重置材質，並透過匹配使用量將節點的所有輸出指派給該材質。請參閱 [下方「與 3D 檢視](#interacting-with-the-3d-view) 互動」。 |
| **以 3D 視圖檢視輸出** | 透過匹配使用情況，將特定節點輸出指派給 3D 視圖[&#128279;](../../interface/3d-view/3d-view.md)中的材質。<br><br>適用於 [圖形實例](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) 節點。 |
| **新增評論** | 建立一個 [註解](../../interface/the-graph-view/graph-items/graph-items.md) 圖物件並將其設為父級節點。 |
| **新增框架** | 建立一個 [框架](../../interface/the-graph-view/graph-items/graph-items.md) 圖形物件並將其擬合到所選節點。 |
| **將資訊複製到剪貼簿** | 將節點的唯一識別碼（UID）複製到剪貼簿。 |
| **公開參數** | 顯示 [此節點的「暴露節點參數](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) 」對話框。 |
| **創建** | 為每個節點的輸入和/或輸出建立輸入和/或輸出節點。<br><br>適用於 [圖形實例](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) 節點。 |
| **開放參考文獻** | 將此節點[&#128279;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)參考的圖形載入為獨立的圖形檢視標籤。<br><br>適用於 [圖形實例](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) 節點。 |
| **上下文中的開放參考** | 將此節點[&#128279;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)參考的圖形[，作為現有圖檢視標籤中的麵包屑，載入目前圖形的上下文中。<br><br>當偏好設定](../../interface/preferences-window/preferences-window.md)中勾選[「啟用情境內編輯&#x200B;**」時**，圖形實例](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)節點可用。 |
| **從選取範圍建立圖表** | 將選取的節點複製到新的圖表中。 |
| **複製選取** | 將選取的節點、連線及參數值複製到剪貼簿。 |
| **刪除選取範圍** | 刪除所選節點。 |
| **刪除並重新連結** | 刪除所選節點，並以從上游節點直接連接下游節點取代之（如可能）。 |
| **重複選取** | 複製同一張圖中所選節點，包括它們的上游連線。 |
| **重複選取且不連結** | 在同一圖表中複製所選節點，但不包括其上游連線。 |
| **選擇上游節點** | 選取所選節點上游的所有節點。 |
| **選取下游節點** | 選取所選節點下游的所有節點。 |
| **交換連結** | 交換所選輸入與輸出連接器之間的連接。<br><br>當選取範圍包含兩個連結時，該選項可用。 |
| **停用節點/選取** | 停用該節點或所選節點，使其不影響串流結果。 請參閱 **下方的「停用節點** 」。 |

>[!IMPORTANT]
>
> 如果&#x200B;*游標*&#x200B;放在節點&#x200B;*上時點擊了 RMB*，這些情境選單中的幾個選項會鎖定&#x200B;*該*&#x200B;節點，無論圖表中&#x200B;*是否選取*&#x200B;其他節點。
> 
> 因此，為了獲得一致可預測的結果，建議總是將游標放在你真正想透過情境選單動作鎖定的節點上。

### 連接節點

節點 A 的 *輸出連接器* 可以連接到另一個節點 B 的 *輸入連接器*，這樣節點 B 就會使用 A 的輸出資料來執行運算。

>[!NOTE]
>
> 節點的所有連接器不&#x200B;**&#x200B;一定都必須連接。保持連接器裸露會導致以下情況：
> 
> * 對於 *輸入* 連接器：節點會回退至該輸入的預設值;
> * 對於 *輸出* 連接器：在計算圖形時，資料會被忽略並丟棄。

您可以<b>按每個連接器上的 LMB 建立</b>新連結，順序&#x200B;*可任意。*

![連接節點](the-graph-view.resources/links-create.gif "連接節點"){width="512px" zoomable="yes"}

此外，若在選擇節點 A 時建立節點 B，則 *節點 A 的第一個輸出* 會自動連接到 *節點 B 的主要輸入* 。

![自動連接至主要輸入](the-graph-view.resources/links-primaryinput.gif "自動連接至主要輸入"){width="512px" zoomable="yes"}

現有連結可執行&#x200B;**&#x200B;以下操作：

+++ 刪除

點擊連結上的 LMB 並按下 *Delete 鍵*<b>，</b>或按住 Alt 鍵點擊任何有連結的連線來刪除連結<b>。</b>按住 Alt 鍵點擊會刪除該連線上的所有連結。

![刪除連結](the-graph-view.resources/links-delete.gif "刪除連結"){width="512px"}

+++

+++ 複製

按住 <b>Ctrl</b> 鍵、點擊 <b>連接器上的 LMB</b> 鍵並拖曳游標來複製連結。 點擊另一個連接器上的 LMB 以連接連結。

![複製連結](the-graph-view.resources/links-duplicate.gif "複製連結"){width="512px"}

+++

+++ 動起來

可透過按住 <b>Shift</b> 鍵、點擊 <b>連接器上的 LMB</b> ，再拖曳游標，將連結從一個連接器移到另一個連接器。 點擊 <b>另一個連接器上的 LMB</b> 以連接連結。

![移動連結](the-graph-view.resources/links-move.gif "移動連結"){width="512px"}

+++

### 停用節點

>[!NOTE]
>
> 這只適用於 [Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md)。

節點可以被停用，使其 *在圖表中無影響* ，但不需要斷開或刪除。

停用節點具有以下行為：

* 它們會以 ![](the-graph-view.resources/graph-badge-disabled.png)  <b>「身心障礙</b> 者」徽章、 *虛線輪廓*&#x200B;以及內部 *重定向* 連結取代縮圖顯示;
* 節點會以主要 *輸入*&#x200B;輸出接收到的資料;
* 停用的節點可以串 *連* 在一起;
* 它們的性質與連接不會 *被*&#x200B;修改;
* 它們的停用狀態會 *被儲存* 並持續於各工作階段持續存在;
* 發佈到 SBSAR 時，所產生的檔案會 *考慮* 節點的停用狀態——也就是說，你看到的就是你得到的。

您可以使用 Shift+D</b> 鍵，或在圖表中右鍵點擊，並在情境選單中選擇<b>「停用節點/停用選取</b>」項目，來停用某個節點或一組已選取的節點<b>。

![停用節點](the-graph-view.resources/node-disabling.gif "停用節點"){width="512px"}

>[!IMPORTANT]
>
> 只有符合下列條件的節點才能被停用：
> 
> * 節點至少 *有一個輸入*
> * 節點只有 *一個輸出*
> * *主要輸入與輸出的類型*&#x200B;必須&#x200B;*相符*——例如灰階對灰階、顏色對顏色
> * 所有被選定節點必須具有 *相同的狀態* ——也就是說，所有節點都必須啟用，啟用它們的規則相同

## 與 2D 視圖互動

>[!NOTE]
>
> 這只適用於 [Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md)。

若要在 2D 檢視[&#128279;](../../interface/2d-view/2d-view.md)中顯示節點輸出，請在節點上按兩下 LMB，或在該節點上按一下 RMB，然後在情境選單中選取「[在 2D 檢視](#interacting-with-the-2d-view)中檢視輸出」選項。如果節點有多個輸出，請在子選單中選擇所需的輸出。

您可以在圖表檢視[&#128279;](https://substance3d.adobe.com/)中按一下空白區域的右鍵，並在情境選單中選擇「[在 2D 檢視](#interacting-with-the-2d-view)中檢視輸出」選項，以顯示任何圖形輸出。如果圖表有多個輸出，請在子選單中選擇所需的輸出。

## 與 3D 視圖互動

>[!NOTE]
>
> 這只適用於 [Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md)。

若要在 [3D 檢視](../../interface/3d-view/3d-view.md)中套用節點輸出，請在節點上按一下 RMB，並在情境選單中選擇「 <b>在 3D 檢視</b> 中檢視」選項。 如果節點有多個輸出，請在子選單中選擇所需的輸出。 然後選擇目前在 3D 視圖中使用的著色器的目標通道。

（*[僅限* Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md)）您可以在 3D 檢視中，在圖表檢視中按一下空白區域的右鍵，並在情境選單中選擇「<b>在 3D 檢視</b>中檢視輸出」選項，以套用所有圖形輸出。請確保圖表中有一個或多個[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)輸出節點，且設定正確[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)。

## 工具列

>[!NOTE]
>
> 完整清單僅適用於 [Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md)。 其他圖形類型則提供 *有限* 的這類選項。

### 圖表工具

主工具列可在每種圖形類型中找到，提供通用功能，以及其他工具列的可見性切換功能。 你可以找到以下功能：

![](the-graph-view.resources/graphtools-focusselection.png)**焦點選擇**（F）\
聚焦於選取範圍，或在選取範圍為空時顯示整個場景。

![](the-graph-view.resources/graphtools-resetzoom.png)**重設縮放**（Z）\
將目前縮放等級回復預設狀態，並將視圖置中於圖表中央。 可以是放大或縮小。

![](the-graph-view.resources/graphtools-exportview.png)   **匯出圖表檢視**\
</b>以 1：1 解析度匯出完整圖表為影像。 適合分享整個圖表的截圖。

![](the-graph-view.resources/graphtools-nodeinfo.png)**節點資訊**\
*- 顯示連接器名稱：* 切換節點上每個連接器的名稱顯示方式。\
*- 顯示節點徽章：* 切換所有節點上的節點徽章。\
*- 顯示節點大小：* 切換節點解析度顯示（[僅限 Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md) ）。\
*- 顯示時序：* 切換每個節點的毫秒時序顯示（[僅限 Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md) ）。\
*- 縮小時限制文字縮放：*&#x200B;將圖表項目[&#128279;](../../interface/the-graph-view/graph-items/graph-items.md)的文字保持在超過縮放門檻後的恆定螢幕大小，縮小時文字仍清晰可見。

![](the-graph-view.resources/image2020-6-26-16-26-52.png)**節點尋找**&#x200B;器（Ctrl+F）\
啟用工具尋找圖表中的節點、暴露參數及其他變數。 在專屬頁面[&#128279;](../../interface/the-graph-view/node-finder/node-finder.md)了解更多資訊。

![](the-graph-view.resources/graphtools-highlightflow.png)**高光流程**\
選取目前選取節點之前或之後連接的任何節點。 適合追蹤複雜節點路徑。

![](the-graph-view.resources/graphtools-nodepalette.png)**節點調色盤**\
顯示或隱藏節點工具列，詳見下方。

![](the-graph-view.resources/graphtools-rectanglelinks.png)**矩形連結**\
在節點間切換圓形或長方形連結。 FX-Maps 無法使用 [。](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)

![](the-graph-view.resources/graphtools-nodealignment.png)**節點對齊工具**\
啟用工具來排列圖表中所選節點。 在專屬頁面[&#128279;](../../interface/the-graph-view/node-alignment-tools/node-alignment-tools.md)了解更多資訊。

#### 僅實體圖表

![](the-graph-view.resources/graphtools-parentsize.png)**父尺寸**\
切換母版解析度控制項設定的顯示，詳見下方。

![](the-graph-view.resources/graphtools-linkmodes.png)**連結建立模式**（1、2、3）\
可選擇標準（1）、材料（2）及緊湊材料（3）連結建立模式，以單獨或批次連結節點連接器。 在專屬頁面[&#128279;](../../interface/the-graph-view/link-creation-modes/link-creation-modes.md)了解更多資訊。

![](the-graph-view.resources/graphtools-timing.png)**時序控制**\
讓你重置所有節點和時間。

![](the-graph-view.resources/graph-cleaner.jpg)**工具**\
*- 清理：*&#x200B;移除所有未連接輸出[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)節點的串流節點。\
*- 匯出輸出：* 開啟 [點陣圖匯出介面](../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md)。\
*- 重新匯出輸出：* 再次執行先前匯出操作。\
*- PSD 匯出器：* 開啟 [PSD 匯出器](../../compositing-graphs/exporting-psd-files/exporting-psd-files.md) 介面。

![](the-graph-view.resources/graphtools-cache.png)**節點影像快取**\
</b>切換節點影像快取切換的顯示，詳見下方。

![](the-graph-view.resources/graph-cleaner.jpg)**移除未使用的節點**\
</b>顯示移除圖表中未使用節點的選項，詳見下文。

### 節點調色盤

節點工具列會依圖形類型而有所不同：

[![節點調色盤](the-graph-view.resources/graphtools-nodepalette-substance.png)](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)<br>
<b>[實體圖](../../compositing-graphs/substance-compositing-graphs.md)：參見[原子節點](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)與[圖項目](../../interface/the-graph-view/graph-items/graph-items.md)</b>。


![圖表項目調色](the-graph-view.resources/graphtools-nodepalette-function.png "盤圖表項目調色盤")<br>
<b>[實體函數圖表](../../function-graphs/function-graphs.md)：</b> 請參閱 [圖表項目](../../interface/the-graph-view/graph-items/graph-items.md)。


![FX-Map 調色盤](the-graph-view.resources/graphtools-nodepalette-fxmap.png "FX-Map 調色盤")<br>
<b>[FX-Map 圖表](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)：</b> 請參閱 [圖表項目。](../../interface/the-graph-view/graph-items/graph-items.md)

### 父尺寸

![母版大小工具列](the-graph-view.resources/graphtools-parentsize.png "母版大小工具列")

此工具列僅在 [&#128279;](../../compositing-graphs/output-size/output-size.md)Substance 圖表中可用，並設定[圖形父節點&#x200B;**](../../compositing-graphs/substance-compositing-graphs.md)的輸出大小，若使用&#x200B;*相對於父*[節點繼承方法](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)，該圖形的輸出大小會影響其輸出大小。

水平與垂直大小預設會連結，但非正方形材質可取消 *連結* 。 數值也可以重設為預設值 256 x 256。

### 節點影像快取

![節點映像快取設定](the-graph-view.resources/graph-toolbar-node-cache.png "節點映像快取設定")

此操作切換了在計算 [Substance 圖](../../compositing-graphs/substance-compositing-graphs.md)節點時快取的使用。

當節點被計算時，其輸出影像會儲存在記憶體中——也就是快取——以便在該節點未受到變動影響時，在重新計算圖形時可 *重複使用* 。 這表示只有圖中實際變動的部分會被重新計算。

此快取的記憶體儲存限制可在偏好設定的「一般</b>」區段中<b>，於「記憶體</b>」區段中變更<b>。[&#128279;](../../interface/preferences-window/preferences-window.md)

啟用此選項將大幅提升圖形計算的整體響應速度，但代價是 Designer 的記憶體使用量大幅增加。

### 移除未使用的節點

![移除未使用的節點下拉選單](the-graph-view.resources/graph-cleaner-menu.jpg "移除未使用的節點下拉選單")

當你在圖表中反覆嘗試時，有些對最終結果毫無影響的節點可能會被遺漏。 這不僅增加了雜亂，也造成浪費計算，因為所有節點都在圖繪製的前階段就被評估。

![](the-graph-view.resources/graph-cleaner.jpg)移除未使用節點</b>工具會刪除所有不&#x200B;*屬於串流的節點*，而串流&#x200B;*以輸出*&#x200B;節點結束。唯一的例外是&#x200B;*輸入*&#x200B;節點，因為刪除這些節點會改變參考此圖的實例節點[&#128279;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)介面。

![移除未使用的節點](the-graph-view.resources/graph-cleaner.gif "移除未使用的節點")

第一種選項會將清理作業完全套用於 *目前* 的圖表。

如果目前的圖表是 [Substance 圖](../../compositing-graphs/substance-compositing-graphs.md)，則會啟用第二個選項，讓你能 *將所有節點參數函* 數納入清理流程中。 這表示如果 [控制節點參數值的函數圖](../../function-graphs/function-graphs.md) 有未使用的節點，該圖也會依照相同規則進行清理。

清理完成後，會顯示報告對話框。 您可以在主控台</b>中找到更多`GraphCleaner`細節<b>，並以標記為 的日誌 。這些日誌會包含每個圖移除的節點數以及參數函數。

清除可一次&#x200B;**&#x200B;在所有受影響圖表中解除。
