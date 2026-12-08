---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/node-library/spline-paths-tools/path-tools/paths-format-specifications.html"
breadcrumb-title: ""
description: 了解路徑與樣條節點所使用的路徑格式規範與資料結構。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > Spline  Path Tools > Path Tools > Paths Format Specifications
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 路徑格式規範
user-guide-description: ""
user-guide-title: ""
source-git-commit: 7226507e2d8cca84ec61fb479e77ad998e3d27d9
workflow-type: tm+mt
source-wordcount: '2491'
ht-degree: 0%
---

# 路徑格式規範

本頁說明路徑格式，並提供使用路徑工具中功能操作該格式資料的指引。

## 格式規格

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

本節說明 Paths 文件</b>（或影像）是如何<b>編碼的：

路徑文件是一串路徑，每條路徑描述一個區段清單，並以 <b>32 位元浮點色紋理</b>編碼。

紋理分為「上層」（*$pos.y &lt; 0.5*）與「下層」（*$pos.y > 0.5*）。

「上方」部分像素中的任何資料，語意上都與「下方」部分的相應像素密切相關，反之亦然。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![路徑多邊形編碼資料](paths-format-specifications.resources/PathsPolygon_Data.jpg "路徑多邊形編碼資料")

</td>
</tr>
</table>

>[!NOTE]
>
> 路徑資料需要 32 位元精度，若使用較低位元深度會導致結果錯誤。
> 
> 因此，請務必將產生路徑資料的節點的「Ouptut Format」參數設為「HDR 高精度（32F）」。

設 `*uv\_pos*` 為「頂端」部分像素的二維位址（例如 *$pos*）。

在本文件其餘部分：

* <b>top[UV\_pos]。XYZW</b> 指的是儲存在頂部像素中的 4 個浮點數。\
  top[uv\_pos] == sample\_color（paths， uv\_pos）
* <b>bottom[uv\_pos]。XYZW</b> 指的是儲存在底部部分相符像素中的 4 個浮點數。\
  bottom[uv\_pos] == sample\_color（paths， uv\_pos + Float2（0， 0.5））

top[uv\_pos] 和 bottom[uv\_pos] 共同構成文件的語意單元 U[uv\_pos]，由 8 個浮點數組成。

### 文件標頭

每份 Paths 文件都以文件標頭開頭。 它是第一個語意單元 U[（0,0）]：

+++頂端
<b>X</b>

路徑數量（[0; 16777216]中應為正整數）。

如果有些路徑是空的，這裡仍然有效。 所以你可以把它想成「要解碼的路徑標頭數量」。

<b>YZ</b>

此文件的像素大小（即精確 `Float2(1,1) / $size`）。

這在讀取來自 [像素處理器](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md) 或 [FX-Map](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md) 的路徑時非常有用，因為其輸出大小不同。

<b>W</b>

1/16 = 0.0625（標頭標誌）

+++

+++底部
<b>XY</b>

本文件中定義的最後一個頂點的位址。 這對於新增新資料很有用。

因此，它實際上可以是任何位於掃描線順序上大於最後一個頂點位址的位址。 它必須在 &rbrack;0， 1[×]0，.5&lbrack;

<b>ZW</b>

未使用，應該是 Float2（0， 1）

+++

### 路徑標頭

文件標頭後緊接 number-of-paths = top[（0,0）]。X 個路徑標頭，按語意單元排列。\
E.g. 如果文件中有三條路徑，它們會儲存在 U[（0,1）\*pixel\_size]、U[（0,2）\*pixel\_size] 和 U[（0,3）\*pixel\_size]（其中 pixel\_size = top[（0,0）]）。YZ）。

如果路徑數量超過一行像素所能包含的範圍，剩餘的路徑標頭會依掃描線順序在下一行寫入。\
允許使用空路徑標頭（`top[...].XYZW = Float4(0,0,0,0)`;該路徑仍可作為一條空路徑）。

第 N 條路徑的路徑標頭將定義為 `path\_addr` address，定義為：

+++頂端
<b>X</b>

此路徑上的頂點數。 必須在 [0， 16777216] 範圍內。

如果封閉路徑的起點與終點位置相同，它們仍計入兩個頂點。\
只要路徑頂點為 0，它本身就是有效的路徑。

<b>Y</b>

*Is\_closed* 旗標：若路徑封閉（例如圓形）為 1，否則為 0（例如直線）。

<b>Z</b>

路徑索引 *N.*&#x200B;必須完全符合 *path\_addr* （見下方註解）。

<b>W</b>

標頭旗標：1/16 = 0.0625。

+++

+++底部
<b>XY</b>

起始（或第一個）頂點位址。

<b>ZW</b>

終點（或最後一個）頂點的位址。

+++

>[!NOTE]
>
> 你可以 `path\_addr` 使用 paths\_tools.sbs 中的函數 `Utils/pixel\_index\_to\_position` 從 N 計算： `path\_addr = pixel\_index\_to\_position(N+1)`

### 頂點資訊

頂點可以在影像中標頭之後的任何位置找到（文件標頭或路徑標頭）。 頂點可以有各種「類型」（起始、中段或結束），並透過兩個位址指標（「連結」）明確連結。

<b>起點</b> 頂 <b>點與結束</b> 頂點在這方面特別之處：為了表示封閉路徑或任意連結的路徑網絡，其中一個連結實際上被用來形成一個循環的前向鏈結串列，包含所有代表同一頂點的其他起始或結束頂點。 這些彼此匹配的頂點稱為「兄弟姊妹」。 [歡迎插圖]

正式來說，位址上的 `*vert\_addr*` 每個頂點定義如下：

+++頂端
<b>XY</b>

頂點位置。 座標可以是任何非 NaN 或非 ±inf 的浮點數值。 在此層級上沒有鋪磚的概念（可由各濾波器實作處理或不處理），因此路徑應定義於歐幾里得平面上。

<b>Z</b>

頂點路徑索引。 一個頂點只能屬於一條路徑。 （如前所述，起點頂點與結束頂點可以有兄弟節點。） 路徑索引可以用來擷取路徑標頭（見上文「路徑標頭」節），所以請務必保持同步。

<b>W</b>

頂點類型。 它分為值的符號與絕對值：

在符號部分，值為 0 表示這裡其實沒有頂點（其他所有分量也應該是 0）。 負值表示頂點被標記為「角落」;正值表示該頂點是「平滑」的。 角頂點與平滑頂點的區別是純粹且孤立的屬性，對其餘的 Paths 編碼沒有影響或意義。

在絕對值部分，會編碼像素類型（起始、中或結束）以及另一個旗標（簡單_link）：

* *0.125*：終點頂點（圖形的最後一個頂點;總是非平凡的連結，詳見下文）

* *0.25*：起始頂點（圖形的第一個頂點;永遠為非平凡連結，詳見下文）

* *0.5*：具有非平凡連結的中間頂點

* *1*：具有平凡連結的中間頂點

「平凡連結」指的是，當前路徑頂點列表中的前一個與下一個頂點分別儲存在左側像素（vert\_addr-（0，pixel\_size）））和右側像素（vert\_addr+（0，pixel\_size））中，而「非平凡連結」則表示至少有一個頂點被儲存在其他地方。

+++

+++底部
不論連結的「平凡性」如何，可信的連結值會儲存在底部：

<b>XY</b>

此路徑前一個頂點的位址。 對於起始頂點，此指標指向下一個同位頂點。\
如果 |top[vert\_addr]。W|= 1，則 bottom[vert\_addr]。XY = vert\_addr - （0，pixel\_size）

<b>ZW</b>

此路徑下一個頂點的位址。 對於 End 頂點，此指標指向下一個兄弟頂點。\
如果 |top[vert\_addr]。W|= 1，則 bottom[vert\_addr]。ZW = vert\_addr + （0，pixel\_size）

+++

## 閱讀與書寫 Paths 資訊

如果你想自己製作路徑處理節點，你有好幾種工具。

基礎功能由 [Paths 頂點處理器](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-vertex-processor/paths-vertex-processor.md) 與 [Paths 頂點處理器簡單](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-vertex-processor-1/paths-vertex-processor-simple.md) 節點提供，基本上可像 [像素處理器](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)一樣使用。

如果你需要 Paths 頂點處理器節點以外的功能（更多輸入材質，或更多前頂點或下頂點），複製這個圖形的實作可能是個不錯的起點（假設你用自訂處理取代 <b>Get（“%perVertex”）</b> 節點）。

但如果你想做比套用每個頂點函數更陌生的東西，這裡有詳細說明你可以使用的工具。 這些通常是小型輔助函數，與其他 Paths 節點&#x200B;*（paths\_tools.sbs）*&#x200B;同封包中可見。 （這些函數不會在 [<b>函式庫</b>](../../../../../../interface/the-library/the-library.md) 與 <b>節點選單</b>中顯示。）

### 「讀取」函數

在資料夾 `Read` 下方，您可以找到幾個，有助於收集關於路徑的資訊：

有些能提供關於某個像素的資訊。 它們都將取樣後的 Float4 值作為輸入，位於 \*top\* 部分。 如果你看看他們的實作，它們非常簡單。 它們的重點是傳達比原子節點更多的意義：

+++is_header
檢查目前取樣的值是路徑標頭或文件標頭。

+++

+++path_is_closed
檢查路徑標頭中的 Is\_Closed 旗標 （.Y）。 它假設你已經檢查過路徑，且`current\_pixel\_is\_document\_header`回傳為 `is\_header` false。

+++

+++is_vertex
檢查目前取樣的值是否為頂點，也就是不是標頭，也不是空像素。

+++

+++is_start_vertex
檢查 \*top-part sampled\* 值是否為起始頂點（無需先檢查 `is\_vertex` ）。

+++

+++is_mid_vertex
檢查 \*top-part sampled* 的值是否不是起始或結束頂點（無需先檢查 `is\_vertex` ）。

+++

+++is_end_vertex
檢查 \*top-part sampled\* 值是否為 End 頂點（無需先檢查 `is\_vertex` ）。

+++

+++is_segment_start
簡寫。`is\_start\_vertex || is\_mid\_vertex`對於 [基於 Fx-Map](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md) 的處理更有用，最多可處理每個片段一次。

+++

+++is_corner
檢查頂點的角點旗標（不用先確認 `is\_vertex` ：如果答案為真，你肯定在頂點上）。 請提醒，這個旗標目前尚未獲得官方節點的支援。

+++

+++has_trivial_links
如果那是頂點，則說明你是否能在不取樣底部部分的情況下，輕易推斷前一頂點與下一個頂點的位置。 （註：非頂點必回傳 false。）

你大概不會直接用這個，而是 `sample\_next\*` 用其中一個 `sample\_prev\*` 或函式，它們會幫你處理這件事。

+++

+++sample_next，sample_prev
給定取樣頂端的值及其位置`*sampled\_position*`，回傳下一個（分別是前一個）頂點取樣值，並將 Float2 變數`*next\_sampled\_pos*`設定為該鄰居的位置（在上半部）（例如 &lt;returned value=&quot;&quot;> = SampleColor（next\_sampled\_pos， image0））。 &lt;/returned> `*sampled*`&#x200B;`*input0PixSize*`必須等於路徑的像素大小（top[（0,0）]。YZ）。

如果目前像素 （`*sampled*`） 是 <b>起始</b> 頂點， *sample\_prev* 會回傳該頂點的下一個兄弟節點;同樣地，如果是 <b>End</b> 頂點， *sample\_next* 會回傳該頂點的下一個兄弟節點（也就是可能不是你想要的）。 請參考 `*sample\_next\_advanced*` 下方， `*sample\_prev\_advanced*` 以解決這個問題。

請注意，為簡化起見， <b>路徑資訊假設儲存在 input0！</b> 另外，跟函式文件裡寫的不一樣，你不需要事先宣告 `*next\_sampled\_pos*`。 `*[out]next\_sampled\_pos*` 是一個虛擬參數，用來提醒你這個第二個「回傳值」的存在。

你可以查看`*paths\_trace*`[第三次迭代節點的迭代參數中的 Fx-Map](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)，看看如何使用它的範例。

![sample_next](paths-format-specifications.resources/paths-spec_fxmap-sample-next_02.png "的最低使用情境 sample_next 的最低使用情境")



![路徑預覽中sample_next的使用情境（path_trace）路徑](paths-format-specifications.resources/paths-spec_fxmap-sample-next_01.png "預覽中sample_next的使用情境（path_trace）")



+++

+++sample_next_advanced，sample_prev_advanced
此計畫旨在處理封閉路徑。 對於開放路徑，起點或結束頂點沒有兄弟節點，因此兩個函數回傳相同且唯一的鄰居。 對於具有多個兄弟節點（以網路形式連接的路徑）的 Start 或 End 頂點，該頂點會回傳鏈結串列中下一個兄弟節點的相鄰頂點。

+++

### 「寫入」函式

在資料夾`Write`下方，你會找到一些小型輔助程式，可以建立一個 Float4，讓 <b>[Fx-Map]（../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md）。</b>

事實上， [Fx-Map](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md) 會在繪製前先將 RGB 乘以 Alpha，因此實際數值會被取消預乘以補償這點。 如果你想在 Pixel 處理器[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)中使用這些功能，我們建議你自己重新套用預乘法，或自行撰寫自訂版本（更符合你的使用情境且更易使用）。

+++document_header
建立文件標頭的上半部，並宣告您提供的路徑數量。

+++

+++document_last_vertex_spec
建立文件標頭的 \*bottom\* 部分，該部分指定最後一個頂點位址（見 A.1.）。

+++

+++path_header
根據路徑 `*nbVertices*`中的頂點數、 `*isClosed*` 旗標 `*pathIndex*`及 ，建立路徑標頭的上半部。

+++

+++start_vertex、mid_vertex、end_vertex
建立頂點的上半部，並依此設定位置、類型及其他選項。

大約 *在 mid\_vertex* 以及 *hasTrivialLinks* 參數上：理想情況下你應該設定適當的值，但如果因為任何原因你無法判斷連結是否平凡，你可以放心地設為 false（但代價是會讓生成路徑的處理變慢）。

+++

沒有底部部分的路徑標頭或頂點建構器：兩者都編碼兩個連結到頂部部分，因此這個函式本質上是兩個 Float2 的向量 Float4 建構子。 如果你用 Fx-Map[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md) 來寫，別忘了把 XYZ 除以 W（W 是位址的 Y，永遠不應該是空）。

您可以在承載 [Paths 多邊形](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-polygon/paths-polygon.md)節點的 path\_polygon.sbs </b>*套件中找到相關範例，說明如何使用這些函式<b>*。

### 處理路徑的方法

你很可能會使用 Pixel Processor 或 Fx-Map 來實作自訂處理，兩者各有優缺點：

+++FX-Map
在執行需要全域（或多條路徑）知識的高階操作，或累積性運算（例如在抽取或鑲嵌後重新包裝頂點）時，通常會優先採用 [基於 Fx-Map](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md) 的解決方案。 它也是最容易入手的，所以如果你第一次做自訂處理，可能會想用 Fx-Map，雖然 *速度可能會* 比較慢。

你首先需要熟悉 Fx-Map。 如果不是這樣，請查看 [具體文件](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)。

我們建議您參考 paths\_trace.sbs 中的 <b>*Paths 預覽[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/preview-paths/preview-paths.md)功能，以及 [paths\_polygon.sbs*</b> 中的 <b>*Paths Polygon](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-polygon/paths-polygon.md) 實作，了解如何使用 Fx-Map 分別讀取與寫入*</b>&#x200B;路徑。

+++

+++像素處理器
[如果你只需要「本地」資訊，Pixel 處理器](../../../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)解決方案就很適合。這裡我們所指的「局部」不是空間上的（元素之間的距離），而是拓撲上的（彼此連結的頂點）。 這就是頂點處理器的實作方式。 像素處理器在這類操作中通常比 Fx-Map 更快，因為每個像素的功能會被並行評估，而存取的資料量有限。 不過實作上的工作量可能更重要，因為你只能修改目前的像素。

我們不會細說，因為要說的內容會依你的具體使用情境而定，但首先要做的是確認你所在的位置：

你是不是在頂端（$pos.y &lt; 0.5) or bottom ($pos.y > 0.5）的部分？ 我們建議記得，在專用變數（例如 `*isTop*`），並且你建立 `*vert.addr*` Float2 時，這些值分別用於 `*$pos*` 上方部分和 `$pos - (0,0.5)` 下方部分。

vert.addr *有什麼*？取樣看看有沒有什麼（W ！= 0），如果有的話，到底是什麼。 是標頭（W = 0.0625）（用 檢查） `*Read/is\_header*`還是頂點（用 `Read/is\_vertex`檢查）？ 如果是標頭，是文件標頭還是路徑標頭？ （你可以用 `*Read/current\_pixel\_is\_document\_header*` 來檢查。） 使用一個或多個輔助功能來匹配你感興趣的內容。

+++
