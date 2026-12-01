---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/node-library/spline-paths-tools/working-with-path-and-spline-tools.html"
breadcrumb-title: ""
description: 了解如何使用路徑與樣條工具，在您的圖表中創造程序性圖案與有機形狀。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > Spline  Path Tools > Working with Path  Spline tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 使用路徑樣條工具
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 6327072f1c7ba5ef620b4feacd7df766f133adff
workflow-type: tm+mt
source-wordcount: '1544'
ht-degree: 0%
---

# 使用路徑與樣條線工具

路徑與樣條工具組是一組節點，讓你可以編輯與解析度無關的形狀與曲線，這些形狀與曲線用於繪製、映射及散佈影像。

## 概觀

### 什麼是路徑和樣條曲線？

<b>路徑是一連串點</b> 連接成直線。

<b>樣條</b> 曲線是平滑曲線，其軌跡由控制點及其切線所塑造。\
每個點也控制樣條線的高度與厚度屬性，這些屬性用來驅動影像的映射、變形與散射。

每種都能建立封閉或開放形狀。

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

### 節點輸出

節點輸出的影像是傳輸 <b>編碼資料</b> 的路徑與樣條。

例如，右邊的圖片代表由 [路徑多邊形](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-polygon/paths-polygon.md) 節點輸出的影像。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![路徑多邊形輸出](working-with-path-and-spline-tools.resources/PathsPolygon_Data.jpg "路徑多邊形輸出")

</td>
</tr>
</table>

因此，它們產生的影像無法直接作為圖形元素使用。 它們需要由工具組中的其他節點處理，這些節點能將它們轉換成圖形化的結果，然後再與其他可用於 Substance 圖形的節點一起使用。

在處理路徑與樣條曲線時，你可以使用專用 [的路徑預覽](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/preview-paths/preview-paths.md) 節點以及專用 <b>的樣</b> 條曲線預覽輸出，預覽這些物件映射在影像中的物件。

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

### 2D 視圖互動

工具組中有相當多節點可直接在 [2D 視圖](../../../interface/2d-view/2d-view.md) 中使用控制裝置進行編輯。 這些裝置包括位置裝置與轉換矩陣。

例如，樣 [條曲線生成節點如樣條（立方曲線）](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-cubic/spline-cubic.md) 或 [樣條曲線（多方二次曲線）可讓您](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-poly-quadratic/spline-poly-quadratic.md) 移動樣條曲線的控制點。 對於路徑， [選取路徑時「路徑上的](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/quad-transform-on-path/quad-transform-on-path.md) 四邊形變形」也有類似的控制。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![2D 視圖](working-with-path-and-spline-tools.resources/SplineCubic-Demo.gif "中的樣條曲線三方曲線 2D 視圖中的樣條曲線")

</td>
</tr>
</table>

### 性能

路徑與樣條曲線工具需要大量計算，因此你應該注意幾個設定，以確保在使用工具組時能達到最佳效能與反應速度：

1. 這套工具組大量運用 <b>Substance Engine</b> 的功能，在 GPU 上執行速度大幅提升。 因此，請使用系統的 GPU 版本引擎： <b>Direct3D</b> （Windows）或 <b>OpenGL</b> （macOS）。\
   你可以按 <b>F9</b> 鍵切換引擎，或是進入 <b>主選單列>切換引擎</b> 的工具。
2. 接著，我們強烈建議在<b>偏好設定[&#128279;](../../../interface/preferences-window/preferences-window.md)的圖表</b>區段關閉<b>情境編輯</b>（請在主選單列><b>「編輯偏好設定」</b>以進入此視窗）。\
   情境內編輯讓你能在主機圖的情境中開啟實例節點，這固然非常方便，但副作用是工具組影像快取所需的運算量呈指數增加。

當您將這兩種設定中的任何一項調整為建議狀態時，應該會注意到顯著的效能提升。

![資料庫](working-with-path-and-spline-tools.resources/PathsTools.jpg "中的路徑工具資料庫中的路徑工具"){align="center" width="80%" zoomable="yes"}

## 路徑工具

### 產生路徑

[路徑多邊形](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-polygon/paths-polygon.md)會產生一條形狀為指定半徑與邊數的多邊形路徑。

或者，也可以使用 [「遮罩到路徑](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/mask-to-paths/mask-to-paths.md) 」節點從灰階影像中擷取路徑。\
這是目前唯一能產生複雜形狀的方法，並且讓你能利用整個 Substance 圖形節點[&#128279;](../../../compositing-graphs/nodes-reference-for-com/nodes-reference-for-substance-compositing-graphs.md)的函式庫，產生最終會轉換成路徑的形狀。

![路徑生成節點](working-with-path-and-spline-tools.resources/paths_generation.png "路徑生成節點"){align="center" width="80%" zoomable="yes"}

### 編輯路徑

[路徑 2D 變形](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/path-2d-transform/path-2d-transform.md)、 [路徑扭曲](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-warp/paths-warp.md) 與 [路徑上的四邊形變形](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/quad-transform-on-path/quad-transform-on-path.md) 功能可讓您編輯路徑的形狀。

您也可以透過「 [路徑選擇](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-select/paths-select.md) 」節點，依索引或長度選取路徑，以移除不需要的路徑。

透過 [Paths 頂點處理器](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-vertex-processor/paths-vertex-processor.md) 節點，可以對路徑的每一點進行更複雜的處理。 [還有一個較簡單的版本](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-vertex-processor-1/paths-vertex-processor-simple.md)，適合較輕的調整。

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

### 路徑預覽節點

預覽 Paths 節點的結果是透過專用 [的 Paths 預覽](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/preview-paths/preview-paths.md) 節點完成的。\
此節點沒有輸出。 在節點上按兩下 LMB，即可在 2D 檢視[&#128279;](../../../interface/2d-view/2d-view.md)中顯示預覽。

獨立路徑在預覽中會有獨特的顏色，方便辨識每條路徑。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![路徑預覽節點](working-with-path-and-spline-tools.resources/paths_preview_node.png "路徑預覽節點")

</td>
</tr>
</table>

### 樣條路徑

你可以利用所有專門針對帶有路徑的樣條曲線工具集，透過「 [路徑到樣條](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-to-spline/paths-to-spline.md) 」節點將路徑轉換為樣條曲線。

請記住，樣條曲線是曲線，因此無法保留路徑的銳利度。 在將路徑轉換為樣條曲線時，請預期形狀會有些平滑。

在路徑中運用樣條工具組的一個非常有用的組合如下：

<b>遮罩>遮罩到路徑>路徑到樣條</b>

![路徑到樣條](working-with-path-and-spline-tools.resources/paths_to_spline.png "曲線路徑 路徑到樣條曲線"){align="center" width="80%" zoomable="yes"}

### 路徑格式規範

需要 Paths 預覽節點，因為 Paths 節點會輸出以彩色影像編碼的路徑資料。\
此編碼遵循路徑格式規範[&#128279;](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-format-spe/paths-format-specifications.md)頁面中所述的規範。

您可以使用此規範製作自己的節點，並充分利用 [Paths 頂點處理器](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-vertex-processor/paths-vertex-processor.md) 節點。

![函式庫中的樣條工具函](working-with-path-and-spline-tools.resources/SplineTools.jpg "式庫中的樣條工具"){align="center" width="80%" zoomable="yes"}

## 花鍵工具

### 產生樣條曲線

樣條可透過 Spline Circle[&#128279;](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-circle/spline-circle.md)、Spline（立方[&#128279;](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-cubic/spline-cubic.md)）或 [Spline（多方二次](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-poly-quadratic/spline-poly-quadratic.md)）等節點來生成。這些節點讓你能根據節點的不同控制方式，繪製任意軌跡的樣條曲線。

或者，也可以使用 [「路徑到樣條](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-to-spline/paths-to-spline.md) 」節點從路徑中擷取樣條曲線。\
請記住，樣條曲線是曲線，因此無法保留路徑的銳利度。 在將路徑轉換為樣條曲線時，請預期形狀會有些平滑。

在路徑中運用樣條工具組的一個非常有用的組合如下：

<b>遮罩>遮罩到路徑>路徑到樣條</b>

樣條曲線也能幫助你產生更多樣條曲線。 例如， [樣條橋（2 個樣條）](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-bridge-2-splines/spline-bridge-2-splines.md) 與 [樣條橋（列表）會](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-bridge-list/spline-bridge-list.md) 依序遍歷一串樣條曲線產生樣條。

### 編輯樣條曲線

[樣條 2D 變形](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-2d-transform/spline-2d-transform.md) 與 [樣條曲線變形](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-warp/spline-warp.md) 讓你編輯樣條曲線的形狀。

您也可以透過索引 [選取路徑以及修剪樣條，使用「樣條選擇](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-select/spline-select.md) 」節點來移除不需要的樣條。

除了軌跡之外，樣條曲線的高度與厚度特性還可在事後透過 [樣條取樣高度](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-sample-height/spline-sample-height.md) 與 [樣條取樣厚度](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-sample-thickness/spline-sample-thickness.md)來調整。

最後，透過 [「樣條合併清單](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-merge-list/spline-merge-list.md) 」節點，可以將獨立的樣條合併成單一樣條。

### 附加樣條

在撰寫與編輯樣條曲線時，你可能需要將多個樣條線合併在一起，以便調整或同時使用它們。

重要的是要記住樣條線是以有序清單</b>的形式儲存與處理<b>的。

組合樣條線是透過 [樣條附加](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-append/spline-append.md) 節點完成的。 附加是指在有序實體的末尾加入某個東西的行為。 事實上，該節點會將兩個樣條列結合起來，將第二組樣條線加在第一組的末尾。

因此，考慮你將樣條線附加在一起的順序非常重要。

這會影響需要將樣條線合併的節點，例如 [&#128279;](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-bridge-mapper-gra/spline-bridge-mapper-grayscale.md)Spline Bridge （List）、[&#128279;](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-bridge-list/spline-bridge-list.md)Spline Bridge Mapper 和 [Spline Merge List](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-merge-list/spline-merge-list.md)。

![附加連結建立模式的樣條 以連結建立模式](working-with-path-and-spline-tools.resources/splines_link_modes.gif "附加樣條"){align="center" width="80%" zoomable="yes"}

### 樣條輸入與輸出

樣條是透過一組連接器從一個節點傳遞到另一個節點的：

* <b>樣條&#x200B;</b>*座標 顏色*&#x200B;輸入樣條點的座標編碼在彩色影像的 RGBA 通道中。
* <b>樣條資料&#x200B;</b>*顏色*&#x200B;輸入樣條的額外資料，編碼在彩色影像的 RGBA 通道中。
* <b>樣條量整&#x200B;</b>*數*&#x200B;輸入樣條的數量。

來源節點的每個輸出連接器都應連接到目標節點中名稱相符的輸入連接器。

為了讓這些連接更快速，您可以使用 <b>材料</b> 或 <b>緊湊材料</b> [連結建立模式](../../../interface/the-graph-view/link-creation-modes/link-creation-modes.md)。 這讓您能在一次操作中連接三個樣條連接器。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 預覽輸出

大多數節點都有<b></b>預覽輸出，會把樣條線渲染成影像，讓你大致了解它們的軌跡和屬性。

此預覽可透過節點參數調整，使用預覽</b>群組中的<b>參數。

</td>
<td style="border: 0;" valign="top">

![在樣條曲線節點](working-with-path-and-spline-tools.resources/spline_preview_output.png "上預覽輸出 在樣條節點上預覽輸出"){zoomable="yes"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

### 以分段形式渲染

樣條曲線是沒有固有解析度的曲線，這表示它們可以無限放大或縮小，唯一能準確表示它們的限制是儲存資料時所使用的精度。

若要將樣條線繪製為像素，工具組會將其簡化為沿著樣條軌跡繪製的線條或段。

</td>
<td width="25%" style="border: 0;" valign="top">

![以線段方式渲染的](working-with-path-and-spline-tools.resources/Spline_Segments.jpg "樣條 以線段方式渲染的樣條")

</td>
</tr>
</table>

這表示你可能需要注意繪製影像中樣條曲線所使用的段數，因為這個數量可能太低無法繪製平滑曲線，或是過高而對目標解析度來說浪費。

在影像中繪製樣條的節點會有一個 <b>Segments Amount</b> 參數，讓你可以控制該數量的 Segments。 較高的數值會帶來更平滑的曲線，但代價是性能下降。

### 從樣條曲線建立影像

當你完成撰寫與編輯樣條曲線後，它們可以用來產生能利用其他 Substance 圖形節點的影像。

使用樣條曲線產生圖形主要有三種方式：

* 使用[樣條](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-render/spline-render.md) [渲染或樣條填充](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-fill/spline-fill.md)節點，使用其形狀與屬性來渲染樣條曲線;
* 沿樣條曲線進行影像繪圖，搭配像樣條曲線映射器、[樣條橋映射器](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-bridge-mapper-gra/spline-bridge-mapper-grayscale.md)及[樣條流映射器](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-flow-mapper/spline-flow-mapper.md)等映射節點[;](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-mapper-grayscale/spline-mapper-grayscale.md)
* 使用散 [佈在樣條](../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/scatter-spline-grayscale/scatter-on-spline-grayscale.md) 線上的散佈節點沿樣條線進行散佈圖案。
