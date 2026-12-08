---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/resources/bitmap-resource/bitmap-painting-tools.html"
breadcrumb-title: ""
description: 使用 Substance 3D Designer 中的點陣圖繪製工具，直接在點陣圖資源上繪製以進行貼圖編輯。
helpx_creative_field: ""
helpx_description: Designer > Resources > Bitmap resource > Bitmap painting tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 點陣圖繪製工具
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1964'
ht-degree: 0%
---

# 點陣圖繪製工具

本頁說明 2D 檢視[&#128279;](../../../interface/2d-view/2d-view.md)面板中適用於相容點陣圖的繪畫工具。

![2D 檢視](bitmap-painting-tools.resources/2dview-paintingtools-main_1.png "中的點陣繪製工具 2D 檢視中的點陣繪製工具"){width="512px"}

## 概觀

[2D 檢視](../../../interface/2d-view/2d-view.md)面板提供基本的點陣圖繪製工具，讓您能直接在應用程式內手動&#x200B;*建立或編輯影像*。這些工具特別有用，例如快速繪製 *遮罩*。

這些工具支援筆輸入，包括 *筆壓*。 為了善用手繪顯示器，你可以[先把 2D 檢視](../../../interface/2d-view/2d-view.md)面板拆下來[&#128279;](../../../interface/customizing-your-wor/customizing-your-workspace.md)，然後把它放到任何看起來更方便上色的配置中調整大小。

編輯可以 *單獨*&#x200B;復原，而在編輯影像時，2D 檢視面板的其他功能仍 *可使用* ，例如 [直方圖](../../../interface/2d-view/2d-view.md) 面板、 [平鋪顯示](../../../interface/2d-view/2d-view.md)和 [背景影像](../../../interface/2d-view/2d-view.md)。

>[!IMPORTANT]
>
> 你只能在新進或匯[&#128279;](../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)入的 8 位元&#x200B;*[點陣圖資源](../../../resources/bitmap-resource/bitmap-resource.md)上繪製*。**

>[!WARNING]
>
> **僅限 Windows**
> 
> 平板電腦使用者應套用以下頁面所述的設定，以獲得最可靠的使用體驗： [設定筆與平板電腦](https://docs.substance3d.com/display/SPDOC/Configuring+Pens+and+Tablets)

![新點陣圖對話框](bitmap-painting-tools.resources/2dview-paintingtools-new-bitmap.png "新的點陣圖對話框"){width="512px"}

## 啟用繪畫工具

當符合以下關於點陣圖的條件時，繪製工具會在 2D 檢視[&#128279;](../../../interface/2d-view/2d-view.md)面板中自動啟用：

* 點陣圖是[新資源或匯入資源](../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)
* 點陣圖精度為 *8 位元*
* 點陣圖會顯示在 2D 檢視[&#128279;](../../../interface/2d-view/2d-view.md)面板中

**&#x200B;新的點陣圖可以透過以下方式建立：

* 在[總管](../../../interface/the-explorer-window/the-explorer-window.md)面板中，按一下 SBS 套件&#x200B;*或套件內資料夾**上的* RMB 鍵以開啟其右鍵選單，然後開啟<b>「新增</b>」子選單並選擇「點陣圖</b>」<b>選項
* 在圖表[&#128279;](../../../interface/the-graph-view/the-graph-view.md)中建立點[陣圖節點](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)，並在情境選單中選擇「<b>從新資源...</b>」選項

<b>「新增點陣圖</b>」視窗會開啟，讓你設定&#x200B;*新點陣圖資源的名稱*、*解析度*&#x200B;與&#x200B;*背景顏色*。

>[!NOTE]
>
> *新的* 點陣圖資源 *總是* 具有 *RGBA* 色彩和 *8 位元* 精度。

>[!WARNING]
>
> 為了讓繪製工具達到最佳效能，我們建議使用解析度為 *二* 的冪次方的點陣圖——例如 128、256、512、1024 等

## 工具列

繪畫工具與選項排列在 *2D 檢視[&#128279;](../../../interface/2d-view/2d-view.md)面板內的工具*&#x200B;列中。這些工具列可透過點擊並按住其控制柄&#x200B;*上的 LMB</b>（以三條線顯示）來移動至*&#x200B;面板任一側&#x200B;*或浮*&#x200B;動工具列&#x200B;*，然後在所需位置放開 <b>LMB</b>。*<b>

啟用繪製工具時會顯示兩個工具列： [工具選擇工具列](#tool-selection-toolbar) 與工具選項工具列，以下將說明。

## 工具選擇工具列

繪製工具可在預設位於 2D 檢視面板左側的「工具選取工具列&#x200B;**&#x200B;**」中找到**。[&#128279;](../../../interface/2d-view/2d-view.md)鍵盤快速鍵讓您能快速存取這些工具，並會在工具/函式名稱後方括號內標示：

![](bitmap-painting-tools.resources/2dview-paintingtools-icon-colors-primary.png)![](bitmap-painting-tools.resources/2dview-paintingtools-icon-colors-secondary.png)<b>色彩選擇</b> <b>縮圖：</b> 讓您定義 *主* 色與 *次色* 。 點擊任一縮圖以顯示 <b>色彩編輯器</b> 視窗並定義顏色。 工具會使用 *原色* 。 主色與次色可 *隨時互換* （<b>X</b>）

![](bitmap-painting-tools.resources/2dview-paintingtools-icon-brush.png)<b>筆刷工具 （B）：</b>當按下筆尖或 <b>LMB</b> 鍵時，使用工具選項列中定義的選項，在游標位置套用&#x200B;*主*&#x200B;色

![](bitmap-painting-tools.resources/2dview-paintingtools-icon-clone.png)<b>印章工具 （T）：</b>允許您將影像的一部分印章到另一部分上。您可以按住 <b>Alt 鍵並點擊 <b>LMB</b> 來定義&#x200B;*要蓋印的來源*</b>。當按下筆尖或 <b>LMB</b> 按鈕時，該影像區域會依照工具選項列中定義的選項，印&#x200B;*印在游標位置的目標*&#x200B;區域上。請注意，來源會&#x200B;*追蹤*&#x200B;目標的移動，且來源&#x200B;*區域的大小*&#x200B;會&#x200B;*與*&#x200B;畫筆大小相符&#x200B;**

![](bitmap-painting-tools.resources/2dview-paintingtools-clone-alignment.png)<b>啟用對齊（印章工具選項）：</b>讓您定義在新印章開始時，*來源應保持原位*，或是應&#x200B;*相對移至新印章位置*

<b>![](bitmap-painting-tools.resources/2dview-paintingtools-icon-eraser.png) 橡皮擦（E）：</b> 使用工具選項工具列中定義的選項，在按下筆尖或 <b>LMB</b> 按鈕時，將游標位置的影像目前顏色替換為 （0， 0， 0， 0） 值。 請確保 [透明度顯示](../../../interface/2d-view/2d-view.md) 已啟用，以追蹤此工具對 <b>Alpha</b> 通道的影響。

## 工具選項工具列

工具選擇工具列中可用的[工具選項可在預設位於 2D 檢視](../../../interface/2d-view/2d-view.md)面板上[方&#x200B;*的「工具選項」工具列*&#x200B;中找到。](#tool-selection-toolbar)

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 筆刷選擇

「![](bitmap-painting-tools.resources/2dview-paintingtools-brush-thumb.png)筆刷」選取</b>範圍讓你從可用的筆刷&#x200B;**&#x200B;預設中選擇&#x200B;*一個預設*&#x200B;的筆刷，設定其<b>大小</b>與<b>硬度</b> *（*&#x200B;請參閱<b>筆刷編輯器的形狀</b>章節），並顯示*筆刷筆觸的預覽*。<b>

畫筆預設可以在畫筆編輯器中建立與編輯，並在資料庫&#x200B;*中進行*&#x200B;排列。此面板中將顯示的筆刷預設是 *所有已載入筆刷預設庫的總和* 。 這些庫可以透過進入![](bitmap-painting-tools.resources/2dview-paintingtools-brushpresets-library.png)<b>畫筆庫</b>選單來管理（請參閱<b>畫筆編輯器的預設</b>區段）

「選擇背景顏色</b>」<b>![](bitmap-painting-tools.resources/2dview-paintingtools-brushpresets-previewbkgd.png)按鈕可讓您變更筆刷筆觸預覽&#x200B;*的*&#x200B;背景顏色。

</td>
<td style="border: 0;" valign="top">

![筆刷選取面板](bitmap-painting-tools.resources/2dview-paintingtools-brushes.png "筆刷選取面板")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 筆刷編輯器

![](bitmap-painting-tools.resources/2dview-paintingtools-icon-brush-options.png) <b>筆刷編輯器</b>提供細緻選項來定義筆刷的行為：

<b>預設</b>

畫筆可以自訂後儲存為<b>畫筆預設，該預設</b>會顯示在![](bitmap-painting-tools.resources/2dview-paintingtools-editor-currentpreset.png)<b>畫筆預設清單</b>和![](bitmap-painting-tools.resources/2dview-paintingtools-brush-thumb.png)<b>畫筆選取</b>面板中。

要建立預設，請依照您喜好設定下方屬性，然後點擊![](bitmap-painting-tools.resources/2dview-paintingtools-editor-addpreset.png)<b>「新增筆刷預設」</b>按鈕，並在預設名稱</b>視窗中<b>設定筆刷名稱。新預設現在會在筆刷預設列表中自動選取<b>，您可以![](bitmap-painting-tools.resources/2dview-paintingtools-editor-updatepreset.png)<b>隨時更新</b>為新的現有設定，或![](bitmap-painting-tools.resources/2dview-paintingtools-editor-deletepreset.png)<b>刪除</b>它。</b>

預設會被整理並儲存在&#x200B;*庫中，這些庫*&#x200B;可在「筆刷庫</b>」![](bitmap-painting-tools.resources/2dview-paintingtools-editor-presetlibrary.png)<b>選單中管理：

<b>匯出函式庫：</b> *將目前預設及其所有設定儲存* 到資料庫檔案中

<b>匯入資料庫：</b> *從現有函式庫檔案載入*&#x200B;預設值，並將其&#x200B;*加入*&#x200B;目前清單——同&#x200B;*名預設會被函式庫檔案中的預設取代*

<b>重設函式庫：</b> 以預設函式庫重設目前的預設值

<b>替換函式庫：</b> *從現有函式庫檔案載入* 預設，並 *關閉* 目前清單

</td>
<td style="border: 0;" valign="top">

![畫筆編輯器](bitmap-painting-tools.resources/2dview-paintingtools-brusheditor.png "畫筆編輯器")

</td>
</tr>
</table>

#### 筆刷設定

筆刷的設定分為以下幾個區段：

+++形狀
<b>Shape type</b> 參數控制筆刷的基本形狀。可用的形狀包括：

* *橢圓*：預設為 *圓形* 的圓形形狀

* *矩形*：預設為 *正方形* 的直線形狀

* *多邊形*：具有 *可* 自訂邊數與角度的直線形狀

<b>邊數計數</b>（*僅限多邊形*&#x200B;形狀）：讓您選擇多邊形的面&#x200B;*數*

<b>內半徑 </b>（*僅限多邊形* 形狀）：提供控制面 *中點* 與形狀中心之間的距離，有效建立 *星形* 圖案

<b>硬度</b>：定義&#x200B;*形狀的漸變半徑*

+++

+++變形
當對影像套用筆刷筆觸時，筆觸實際上是對筆刷圖案的重複印記，遵循本節控制項所定義的行為。

<b>大小</b>：設定筆刷形狀的直徑&#x200B;*（以像素為單位）*

<b>尺寸抖動</b>：允許您&#x200B;*隨機化*&#x200B;每個印章的筆刷大小，以&#x200B;*大小值的百分比</b>*<b>表示，並控制&#x200B;**&#x200B;隨機值範圍，從 <b>0</b> 到 <b>Size</b> 值

<b>大小控制</b>：如果你使用支援 *筆壓*&#x200B;的筆型輸入，可以使用此參數來控制筆刷大小

<b>間距</b>：控制筆刷筆觸上每個印章&#x200B;*之間的間距*。這有助於更清楚地區分和定義形狀圖案

<b>圓度</b>：預設情況下，<b>在<b>「形狀」</b>區段中選取的形狀類型</b>寬高比為 *1：1*。此參數允許您透過降低寬度&#x200B;*與高度的百分比來變更此比例*

<b>圓度抖動：讓你隨機化&#x200B;*每個印章的圓度度，以圓度</b>值的百分比*<b>表示&#x200B;*，並控制**隨機值範圍從 <b>0</b> 到 圓<b>度</b>值*</b>

<b>角度</b>：控制筆刷圖案的旋轉&#x200B;*（*&#x200B;以度為單位&#x200B;*）*

<b>角度抖動：允許您將每個印章的旋轉隨機化&#x200B;*，以*&#x200B;角度</b>值的百分比<b>*表示，並控制**隨機值範圍從 <b>0</b> 到 <b>360 </b>度*</b>

+++

+++散射
預設情況下，形狀圖案會嚴格印記在筆劃上。 你可能會想透過對形狀圖案施加偏移，讓它們散佈在筆觸周圍，營造更有機或混亂的效果。

<b>散佈</b>：每個印章與筆劃偏移的最大&#x200B;*距離*，以筆刷尺寸&#x200B;*的百分比*&#x200B;表示。請注意，這個距離預設<b>*是*&#x200B;從 0</b> 隨機化到&#x200B;*筆刷尺寸的設定百分比*，且&#x200B;*偏移的方向*&#x200B;也是隨機的

<b>數量</b>：散落的單張郵票數量

+++

+++顏色
筆刷所套用的顏色是由所選的主色&#x200B;*定義——如果<b>目前有套用筆刷材質，則由其紋理</b>所定義*。此顏色可透過本區段的控制項動態變更。

<b>流量抖動</b>：允許您&#x200B;*隨機化*&#x200B;每個印章的流量，以最大流量的百分比&#x200B;*表示*

<b>流量控制</b>：如果您使用支援 *筆壓*&#x200B;的筆輸入，可以使用此參數讓它控制流量

<b>色相抖動：讓你&#x200B;*在每個印章中隨機調整*&#x200B;顏色&#x200B;*色相偏移*，以整個色相範圍的百分比&#x200B;*表示*</b>

<b>飽和抖動</b>：允許你&#x200B;*隨機調整*&#x200B;每個印章的&#x200B;*色彩飽和度偏移*，以整個飽和度範圍的百分比&#x200B;*表示*

<b>亮度抖動</b>：允許你&#x200B;*隨機調整*&#x200B;每個印章的顏色亮度&#x200B;*偏移*，以整體亮度範圍的百分比&#x200B;*表示*

+++

+++紋理
你可以套&#x200B;*用點陣圖檔案*&#x200B;到筆刷上，用它來&#x200B;**&#x200B;印記該點陣圖，而不是用純色。筆刷紋理的行為如下：

<b>貼圖檔： </b>定義 *位圖的路徑* ，作為畫筆貼圖使用。 您可以透過系統檔案瀏覽器，使用 ![](bitmap-painting-tools.resources/2dview-paintingtools-brusheditor-selecttexture.png) 輸入欄位旁的按鈕選擇點陣圖

該材質&#x200B;*僅*&#x200B;取代筆刷的基本平面色彩，表示上述所有筆刷屬性仍可使用&#x200B;*並如*&#x200B;描述般運作

材質的顏色會&#x200B;*向設定的原色*&#x200B;偏移&#x200B;**，也就是說如果設定的主色是白色，材質顏色就可以直接使用。設定的主色越飽和，紋理顏色就越會偏向該色相

+++

### 不透明度/流動

畫筆、印章與橡皮擦工具提供不 <b>透明度</b> 與 <b>流暢</b>度的控制：

<b>不透明度</b> 控制 *印章的最大不透明度* 。 它是 *在獨立筆劃*&#x200B;上加法的，意思是只要在該區域內做多筆 *劃* ，就能將該區域的不透明度回復到最大值 100%

<b>流量</b> 控制 *工具在任何時間點所施加的效果* 量。 它是 *對同一筆劃*&#x200B;進行加法的，意思是只要在同一區域內重複 *重複同一筆劃* ，或是多次分開的筆劃，就能將該區域的不透明度回復到 100% 的最大值。

![不透明度與流量控制項](bitmap-painting-tools.resources/2dview-paintingtools-opacityflow.png "")

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

### 平鋪模式

筆刷、印章與橡皮擦工具也允許你設定平![](bitmap-painting-tools.resources/2dview-paintingtools-icon-tiling.png)<b>鋪模式</b>，定義當筆劃觸及影像範圍外區域時，它們能否&#x200B;*繞回*&#x200B;影像另一側：

<b>平鋪 X 與 Y</b>：筆刷筆觸可同時平鋪&#x200B;**

<b>平鋪 X</b>：筆刷筆觸僅水平平鋪&#x200B;**

<b>Y平</b>鋪：筆刷筆觸僅垂直平鋪&#x200B;**

<b>無平鋪</b>：筆觸 *不會平鋪*

</td>
<td width="25.00%" style="border: 0;" valign="top">

![平鋪模式](bitmap-painting-tools.resources/2dview-paintingtools-tiling.png "平鋪模式")

</td>
</tr>
</table>
