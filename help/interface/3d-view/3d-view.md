---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/3d-view.html"
breadcrumb-title: ""
description: 使用 Substance 3D Designer 中的 3D 檢視來預覽 3D 物件上的材質並測試光照條件。
helpx_creative_field: ""
helpx_description: Designer > Interface > 3D view
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 3D 檢視
user-guide-description: ""
user-guide-title: ""
source-git-commit: 674869263a4c5baf7d33a619299035e974106518
workflow-type: tm+mt
source-wordcount: '3559'
ht-degree: 0%
---

# 3D 檢視

3D 視圖幫助你透過自訂網格與渲染的 PBR 材質來檢視並理解你的材質。<br>和所有 Substance 3D Designer 視窗一樣，它透過右鍵選單選項和拖放操作與其他視窗協同運作。

3D 視圖也提供兩種主要的 3D 場景材質渲染方法：
* 利用 **Rasterizer** 與 **OpenGL** 渲染器實現快速、即時的視覺化
* 搭配 **GPU 路徑追蹤** 渲染器的高品質光線追蹤渲染

在這裡了解更多： [3D 渲染器](3d-renderers/3d-renderers.md)

+++ 3D 檢視底座

![3d-view.png](3d-view.resources/3d-view.png)

+++

## 視窗互動

下方章節簡要說明如何執行常見動作，並附上動畫 GIF 來說明流程。

![視窗導覽視窗導覽](3d-view.resources/3d-navigate.gif "視窗導覽")

### 導航

3D 視圖攝影機與環境可透過三種方式控：

* <b>軌道：</b> LMB+阻力
* <b>平移</b>：MMB+拖曳 / Ctrl+RMB+拖曳
* <b>縮放</b>：使用滑鼠滾輪捲動 / RMB+拖曳
* <b>旋轉環境：</b> ⇧+RMB+拖曳
* <b>聚焦於所選網格：</b> F（若沒有選取範圍，則聚焦整個場景）
* <b>軌道點燈 1：</b> 按 Ctrl+⇧+LMB+拖曳
* <b>將點燈 1 移近/遠離原點：Ctrl</b> +⇧+RMB+拖曳
* <b>重設相機軌道位置：</b> R
* <b>重設相機軌道位置與屬性：</b> ⇧+R

使用觸控板（僅限 macOS）

* <b>軌道：</b> 兩指滑動
* <b>平移：</b> ⇧+兩指滑動
* <b>縮放： </b>雙指捏合 / ⌘+雙指滑動
* <b>旋轉環境：</b> ⇧+兩指滑動

>[!NOTE]
>
> 縮放方向
> 
> 每種縮放方法都會被其他方法反轉：
> 
> * 滑鼠滾輪向上&#x200B;*拉近場景*
> * 右鍵加拖曳向上&#x200B;*推移畫面*
> 
> 縮放方向可在偏好設定[&#128279;](../../interface/preferences-window/preferences-window.md)中反轉。

### 選取並聚焦

你可以直接在視窗中與網格互動：

<b>按住 ⇧ 並點擊網格上的 LMB 鍵以選取網格。</b> 選取的網格具有藍色輪廓。

<b>按 F 鍵將焦點鎖定所選網格</b>。 聚焦網格會讓攝影機移動到框架上，並繞著它旋轉。

<b>選取網格</b> 時點擊右鍵，可在情境選單中存取其材質動作。

<b>按下 Esc 鍵取消選取。</b> 游標不一定要在網格上。

![3D 檢視 - 聚焦並取消選取](3d-view.resources/sceneBrowser-focus.gif "3D 檢視 - 聚焦並取消選取"){zoomable="yes"}

*選取、聚焦、取消選取*

![3D 檢視 - 情境選單](3d-view.resources/sceneBrowser-contextualMenu.gif "3D 視圖 - 情境選單"){zoomable="yes"}

*選擇，情境選單*

>[!NOTE]
>
> 這些動作在已 [棄用的 OpenGL](../../interface/3d-view/3d-renderers/3d-renderers.md) 渲染器中不可用。

### 改變環境照明（IBL）

Designer 預設支援基於影像的光照（IBL）。 高動態範圍點陣圖用於渲染環境光照。

你可以將這個環境圍繞著你的 3D 物件旋轉，或者載入預設或自訂 HDR 光源環境。 請注意，你的 HDR 影像應使用等矩形投影，且精度為 32 位元浮點數。

⇧+RMB+拖曳 <b>可旋轉 3D 視圖中的環境</b> 。

若要設定精確的旋轉，請在頂部 3D 檢視工具列中使用 <b>「環境」>「編輯</b> 」，並在屬性視窗中更改 <b>旋轉角度</b> 滑桿。

若要使用預設的 HDR 光源環境，請在資料庫中點選<b> 3D 檢視類別</b>中的 <b>HDRI 環境</b>區段，然後將任一圖示拖放到 3D 檢視[中。](../../interface/the-library/the-library.md)

若要使用您自己的自訂 HDR 光源環境，請將檔案拖放到檔案總管視窗中的套件中匯入 HDR 影像（<b>提示時請連結</b> 該檔案）。 然後拖放資源，選擇 <b>「緯度/經度全景</b> 」作為目標。

### 指示燈

前往 <b>「燈光」>「編輯屬性</b> 」以切換場景中的點燈。

點燈 1 可透過按住 LMB 或 RMB 並在光照模式下拖曳視窗，繞過場景原點移動。 <img src="3d-view.resources/image2020-9-17-10-30-37.png" width="24" />

在相機模式下 <img src="3d-view.resources/image2020-9-17-10-31-32.png" width="24" /> 你也可以按住 Ctrl+⇧ 鍵搭配滑鼠按鈕，暫時切換到燈光模式。

## 以 3D 檢視檢視資料

![檢視 Substance 圖表輸出](3d-view.resources/3d-material.gif "檢視 Substance 圖表輸出")

### 實質圖表

您可以在 3D 檢視中將整個材質視為完整材質檢視。 這是最常見的工作方式，會將輸出節點[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)的使用屬性與 3D 檢視材質的相關貼圖槽匹配。這代表你的輸出必須正確設定（使用範本確保如此），並且你選擇了材質/視窗著色器支援

您可以在圖表檢視中點擊&#x200B;*右鍵（RMB*）一個空區[，並在情境選單中選擇「**在 3D 檢視**&#x200B;中檢視輸出」選項，以檢視圖表的所有](../../interface/the-graph-view/the-graph-view.md)輸出。

您也可以在不打開圖表的情況下查看圖形的輸出，方法是在 Explorer[&#128279;](../the-explorer-window/the-explorer-window.md) 停靠區點選圖資源上的 RMB，並在情境選單中選擇「**在 3D 檢視**&#x200B;中檢視輸出」選項。

作為圖表情境選單的替代方案，您可以將圖表 [從資源管理器](../the-explorer-window/the-explorer-window.md) 停靠欄拖曳至3D檢視，以達到相同效果。

載入圖表&#x200B;*時*，其輸出預設會自動套用在 3D 檢視中。您可以在偏好設定[&#128279;](../../interface/preferences-window/preferences-window.md)中停用此行為。前往&#x200B;**「編輯>偏好設定>圖>常用**」，並在開啟圖表&#x200B;**選項時取消勾選「** 3D 檢視中的檢視輸出」。

>[!NOTE]
>
> **多材質槽**
> 
> 如果你使用包含多個單一材質的自訂網格，系統會要求你選擇要將材質分配到哪個材質槽位。 使用上述任一方法，點擊老虎機以確認你的選擇。 欲了解更多關於教材及作業的資訊，請閱讀下方詳細章節。

![在 3D 檢視](3d-view.resources/3d-channel.gif "中檢視節點與圖形輸出 在 3D 檢視中檢視節點與圖形輸出")

### 單一節點/圖形輸出

在 3D 檢視[&#128279;](https://substance3d.adobe.com/)中，您可以在任何可用的材質通道中只檢視單一輸出。這雖然較少使用，但適合預覽快速測試或沒有輸出的單一節點。

您可以在圖表檢視[&#128279;](../../interface/the-graph-view/the-graph-view.md)中右鍵點擊任何節點，並選擇<b>「在 3D 檢視</b>中檢視」，而非僅輸出節點。系統會顯示一個可用頻道清單，供您指派節點。 點選任一以確認。

您也可以使用 *RMB* 將圖表檢視中的任何節點拖放到 3D 檢視中。 系統會顯示一個可用頻道清單，供您指派節點。 點選任一以確認。

您可以透過在總管[&#128279;](../the-explorer-window/the-explorer-window.md)停靠欄中展開圖表資源，並使用 *LMB* 將該輸出拖曳至 3D 檢視，來檢視任何單一的圖形輸出。系統會顯示一份可用頻道清單，列出可指派節點的頻道。 點選任一以確認。

![檢視自訂 3D 網格](3d-view.resources/3d-mesh.gif "檢視自訂 3D 網格")

## 檢視（自訂）3D 場景

Designer 提供十幾種預設網格。 這些網格擁有統一且可用的 UV 座標，適用於大多數貼圖鋪設的情境。 也可以匯入並檢視自己的 3D 網格。\
從 <b>頂方欄位的場景</b> 下拉選單中選擇任一預設網格。

如需自訂 3D 場景，請前往 [「使用 3D 場景](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) 」章節。

![變更材料性質](3d-view.resources/3d-materials.gif "變更材料性質")

## 變更著色器屬性

Designer 預設有幾種不同的 [著色器](../../learning-tutorials/essentials/glossary/glossary.md#s) ，每個著色器除了貼圖通道之外還有其他選項。 它們可以單獨設定。

請記住，Designer [的不同 3D 渲染器](../../interface/3d-view/3d-renderers/3d-renderers.md) 著色器會不同，只有標有「Common」標籤的設定在切換渲染器時會套用。

要更改目前的著色器，請前往 **材質** 選單，然後開啟你想編輯材質的子選單。

例如，若要調整「平面（高解析度）」場景中「&#39;&#39;材質的材質屬性`Default`，請前往 **「材質>預設」>「編輯屬性**」。 接著在屬性底座中找到該材質屬性。

著色器可以透過子選單中的「重置材質」或「重置到場景狀態」動作來重置。 如果您是在 3D 檢視中檢視 Substance 圖表的輸出，則需要重新套用它們。

>[!NOTE]
>
> **關於鑲嵌**
> 
> 網格的分格可透過&#x200B;**位移彈出視窗[&#128279;](displacement/displacement.md#tessellation)中的分格因子**&#x200B;參數調整。
> 受該參數控制的特定屬性會依目前的 3D 渲染器而異：
> 
> * **Rasterizer/GPU 路徑追蹤器：** 每個物件的屬性，名為 **Refine level**。 在場景瀏覽器[&#128279;](scene-browser/scene-browser.md)中選取物件`Mesh`，即可顯示其屬性並直接編輯。
> * **OpenGL：** 每個材質的屬性，名為 **Tessellation factor**。 前往 [材質屬性](#change-shader-properties) 頁面直接編輯。

![匯出場景](3d-view.resources/3d-view-export-scene.gif "匯出場景")

## 匯出場景

在此頁面[&#128279;](../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md)了解如何匯出 3D 場景。

### 匯出鑲嵌網格（僅限 OpenGL 渲染器）

您可以將網格從 <b>3D 視圖</b>匯出為 OBJ</b>、<b>FBX</b> 或 <b>PLY</b> 格式的檔案<b>。若 *啟用了量化* 位移，幾何體的細分會被烘焙到匯出的網格中。

然而，原始網格的頂點法線可能與其新位移的形狀不符，這表示位移的網格可能無法正確渲染。 你可以用兩種方式來管理這件事：

* 使用網格 *法線貼圖* ，這樣會提供正確的法線
* *匯出時使用網格法線貼圖重新計算網格法線* ，這表示這些法線會被烘焙到匯出的網格中，法線貼圖就不再必要了

若要匯出 3D View 網格，請前往 <b>場景>匯出鑲嵌網格...</b>，設定你對法線重新計算的選擇，然後為匯出的網格選擇位置、名稱與檔案格式。

>[!NOTE]
>
> 此功能在 macOS **上無法&#x200B;*使用。***

>[!IMPORTANT]
>
> 有幾點注意事項
> 
> 如果原始網格有多個材質和/或 UV 集合，這些會合併 *成一個*。
> 
> 匯出過程的持續時間及檔案大小取決於網格三角形數量與 *拼接因子*。 高的鑲嵌因子值會根據 GPU 內建記憶體池的不同，導致不穩定。
> 
> 話雖如此，鑲嵌網格的頂點數應該與高度&#x200B;*貼圖的*&#x200B;像素數相&#x200B;*符*。
> 
> 如果網格比高度貼圖更密集，使用 <b>Phong</b> 平鋪時網格會稍微平滑一些，但你應該先確保匯出網格時達到所需的高度貼圖細節，然後再用其他軟體再優化匯出的網格。

>[!WARNING]
>
> **TDR（僅限 Windows）**
> 
> 此功能要求逾時偵測與恢復（TDR</b>）<b>必須符合我們文件本頁[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/substance-3d-painter/using/technical-support/technical-issues/gpu-issues/gpu-drivers-crash-with-long-computations-tdr-crash)所列建議值，並符合 Designer [技術需求](../../before-you-start/system-requirements/system-requirements.md)中所述。

## 選單列

選單列提供 7 個與 3D 檢視相關的選單。 以下是所有可用選項的概覽。

+++場景
<b>場景</b>選單處理顯示的幾何體（3D 資源）以及 3D 視圖狀態。3D 資源只包含網格，場景狀態則是燈光、攝影機及相關設定，也可以同時包含網格。

![場景選單網格](3d-view.resources/3d-view-meshes.png "場景選單網格")



<b>編輯： </b>載入場景選項於 [屬性](../../interface/properties/properties.md) 面板中。 允許你切換 3D 網格的可見性。

<b>標準基本元件：</b> 在 3D 檢視中顯示下列任一簡單 3D 網格。

* 立方體

* 圓柱體

* 空心盒子

* 內箱

* 平面

* 平面（高解析度）

* 球體

<b>擴展基本元件：</b> 在 3D 檢視中顯示下列任一 3D 網格。

* 布料

* 墊子球

* 圓角立方體

* 圓柱體

* 球體 2 磚塊

* 環面

<b>在 2D 檢視中顯示 UV：</b>啟用目前選取網格的 UV 以疊加形式在 2D 檢視[&#128279;](../2d-view/2d-view.md)中顯示。

<b>從目前場景建立 3D 資源...：</b> 從目前場景建立一個新的 [3D 場景資源](../../resources/3d-scene-resource/3d-scene-resource.md) ，並以套件形式建立。

<b>載入狀態檔...： </b>載入外部儲存 [的場景狀態檔](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) （\*.sbsscn）。 不會取代 3D 網格，只會載入 3D 渲染器、攝影機和燈光的設定。

<b>載入帶有網格的狀態檔...：</b> 載入外部儲存 [的場景狀態檔](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) （\*.sbsscn）。 載入 3D 渲染器、攝影機、燈光的設定，以及其參考的 3D 場景。 .

<b>儲存狀態檔...： </b>將 3D 視圖目前狀態儲存到 [場景狀態檔](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) （\*.sbsscn）。

<b>將目前狀態儲存為預設： </b>將 3D 視圖的當前狀態設定為 [場景狀態檔案](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) ，以在建立新 3D 視圖時預設使用。 每次重設或初始化 3D 視圖時，都會載入此檔案，且可在專案設定[&#128279;](../../interface/preferences-window/project-settings/project-settings.md)中設定。

<b>出口場景：</b> *（僅限光柵化器/GPU 路徑追蹤渲染器）* 匯出目前場景為 [扁](../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md)平化場景，僅寫入結果場景，且對原始場景的任何參考都會遺失。 匯出場景的內容取決於所選匯出格式所支援的功能。\
可用格式：STL、FBX、GLB、GLTF、PLY、USDC、USD、USDA、USDZ、OBJ。

<b>匯出帶有圖層的場景：</b> *（僅限 Rasterizer/GPU 路徑追蹤渲染器）*將目前場景匯出為 [分層場景](../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md)，所有對原始場景的編輯都會以非破壞性工作流程儲存為獨立檔案。 此功能僅適用於 USD 檔案格式。\
可用的格式包括：USDC、USD、USDA。

<b>匯出鑲嵌幾何：</b> *（僅限 OpenGL 渲染器）* 將目前帶有鑲嵌的場景匯出為原始幾何體，請參閱匯出場景章節。

<b>重設場景： </b>將 3D 視圖重設為預設。

有些軟體更新可能會改變場景狀態檔案的儲存/載入方式。

如果場景無法 *正確* 從檔案還原，建議手動設定場景所需的狀態，然後 *重新匯出* 場景狀態檔案。

+++

+++材質
<b></b>材質選單會根據載入的 3D 網格與所使用的渲染器而改變。

「材質」選單列出了場景中分配給某個網格的所有材質。 「材料」選單中列出的每個材料，都有一個子選單，包含材料動作：

<b>編輯</b> - 在屬性視窗中編輯目前材質的設定。

<b>著色器清單</b> - 目前 3D 渲染器[&#128279;](../../interface/3d-view/3d-renderers/3d-renderers.md)可用的所有[著色器](../../learning-tutorials/essentials/glossary/glossary.md#s)。

<b>載入定義...： </b>（僅限 OpenGL 渲染器）讓你載入自訂 [的 GLSLFX 著色器。](../../interface/3d-view/glslfx-shaders/glslfx-shaders.md) 著色器已加入上述清單中。

<b>重設共用參數：</b> 重設所有在著色器間通用的參數。 例如，在 Rasterizer/GPU 路徑追蹤器與 OpenGL 渲染器之間切換時，Adobe 標準材質[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/substance-3d/general-knowledge/asm/adobe-standard-material)中的多個參數值會被帶入。

<b>重新命名：</b> 變更此素材的標籤。

<b>重設材質：</b> 將所有著色器參數重設為預設值。 如果貼圖連接到著色器的任一個取樣器，它們會被斷開連接。

<b>將材質重設為場景狀態：</b>*（僅限 Rasterizer/GPU 路徑追蹤渲染器）*&#x200B;會將所有覆寫材質[&#128279;](../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)的屬性重設為場景原始值，包括原始材質（如有的話）。

<b>新增： </b>將一項新材料加入清單。 預設情況下，它未被使用，並可[透過場景瀏覽器](../../interface/3d-view/scene-browser/scene-browser.md)連接到場景材質[&#128279;](../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)。

+++

+++光源
<b>燈光</b>選單只處理較舊、較舊的環境燈與點燈。這些燈不符合 PBR 標準，無法提供與 HDR 影像渲染相同的高品質效果。

<b>編輯：</b> 編輯環境光和兩點光的個別設定。

<b>重設燈光：</b> 將燈光屬性重設為預設狀態。

+++

+++相機
相機<b></b>選單讓你可以更改相機設定、切換到預設角度，並載入儲存在自訂 3D 網格檔案中的相機角度。

<b>編輯屬性：</b> 在屬性停靠欄中開啟預設相機的設定。

<b>焦點： </b>（F） 將預設攝影機聚焦在目前選取的網格上。 也就是說，為網格做框架並對齊攝影機樞軸。 如果沒有進行選取，則會使用場景的全域邊界框。

<b>場景攝影機：</b> 如果場景包含一個或多個攝影機，它們會在此列出，其設定會作為預設套用到場景的預設攝影機。

<b>視角：</b> 預設攝影機的預先設定視角。 這些只會影響相機的變形（位置與旋轉）。

* 預設：從物件左前方拍攝的高角度鏡頭。

* 返回

* 底部

* 正面

* 靠左

* 靠右

* 頂端

<b>儲存渲染...：</b> （Alt+S） 將目前渲染中的影像儲存到磁碟，解析度依渲染器屬性指定，或若設定了覆寫解析度，則保留相機的預設屬性。

<b>將渲染複製到剪貼簿：</b> （Alt+C） 將目前渲染的影像複製到剪貼簿，以便貼到外部影像編輯器中。

<b>重設位置：</b> （R） 重設相機的位置。

<b>重設選取：</b> （Shift+R） 重設相機的位置與屬性。

+++

+++環境
<b>環境</b>選單可讓您修改與 HDRI 環境相關的設定，用於為 PBR 校正材質進行照明。

<b>編輯屬性：</b> 提供存取 HDR 環境設定，用於 PBR 的光照。 具體來說，你可以切換可見度、透過預覽調整曝光，以及用精準滑桿設定旋轉......

<b>重設環境：</b> 將所有環境屬性重設為預設值。

+++

+++展示
顯示選單可讓您切換檢視模式、輔助工具及渲染場景的資訊：

<b>軸：</b> 切換視窗中 3D 軸的顯示。

<b>格子：</b> 切換世界 frid 的顯示方式。

<b>解析度：</b> 切換小型解析度計數器的顯示方式。

<b>場景統計：</b> 切換場景統計的顯示方式，例如多邊形數量、材質數量、靜態網格數量等。

<b>渲染時間：</b> 計算完整影像取樣所需的時間。

<b>取樣數：</b> 用於累積抗鋸齒（光柵化）或路徑追蹤（GPU 路徑追蹤）所計算的像素取樣量。

<b>背面剔除：</b>關閉此選項後，你能從兩側&#x200B;*看到網格面*。此選項可與線框圖搭配使用。

<b>邊界框：</b> 切換網格邊界框的顯示。

<b>線框：</b> 切換網格線框的顯示。

<b>Light：</b> 切換點燈輔助線的顯示。

<b>頂點切空間：</b> 以彩色控件顯示所有頂點的切線、雙法線與法線向量

部分選項可在場景工具列中作為按鈕切換使用。

+++

+++渲染器
<b>「渲染器</b>」選單可讓您切換 3D 渲染器，並透過<b>「編輯屬性</b>」動作存取目前 3D 渲染器的屬性。

可用的渲染器及其設定詳列於 [此專頁](../../interface/3d-view/3d-renderers/3d-renderers.md)。

+++

## 場景工具列

預設位於 3D 檢視左側邊框的 **場景** 工具列，提供檢視與互動場景的控制功能。

它也讓你能存取 [Displacement 彈出視窗](displacement/displacement.md) 和 [場景瀏覽器](scene-browser/scene-browser.md) dock。

>[!NOTE]
>
> 工具列可利用最&#x200B;*左邊的控制點*（以三條平行線表示）在 *3D 檢視&#x200B;**停靠座周圍重新定位***。




### 顯示選項

#### 頂端

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-scene-browser.png" width="24" />  <b>場景瀏覽器</b>

顯示 3D 場景中所有元素的階層結構。

>[!INFO]
>
>場景瀏覽器及其功能在專屬頁面[&#128279;](../../interface/3d-view/scene-browser/scene-browser.md)中有詳細介紹。


<img src="3d-view.resources/3d-view-scene-toolbar-select.png" width="24" />  <b>選擇</b>

啟用場景中網格的直接選取。

<code>LMB</code> 在場景中選取一個網格。

選取場景中的單一網格。 選取的網格在視窗中會顯示藍色輪廓，並在場景瀏覽器[&#128279;](../../interface/3d-view/scene-browser/scene-browser.md)中被標示出來。

選取網格可使用情境選單，點擊右鍵即可顯示<code></code>.

網格也可以在相機或光照模式中選取，按 <code>Shift+LMB</code>.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-camera.png" width="22" />    <b>相機</b>

啟用對場景中攝影機的直接控制。

<code>LMB</code> 相機繞著目標旋轉。<br><code>RMB</code> 將攝影機移近或遠離目標。

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-environment.png" width="24" />  <b>表演環境</b>

此按鈕用來切換場景環境的顯示方式。 同樣的設定也可在 3D 檢視的選單列中，從「環境」>「編輯</b>」進入屬性停靠<b>區找到。

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-light.png" width="24" />  <b>光</b>

可直接控制場景中的點燈 1。

<code>LMB</code> 攝影機繞場景原點旋轉。<br><code>RMB</code> 將光線移近或遠離場景的原點。

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-render-settings.png" width="24" />  <b>渲染器設定</b>

在屬性[&#128279;](../properties/properties.md)停靠欄中顯示目前渲染器的設定。

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-pathtracer.png" width="24" />  <b>啟用 Pathtracer</b>

切換 GPU 路徑追蹤[&#128279;](3d-renderers/3d-renderers.md#gpu-path-tracer)渲染器的選取範圍。

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-shadows.png" width="24" />  <b>啟用陰影</b>

切換 Rasterizer[&#128279;](3d-renderers/3d-renderers.md#rasterizer) 渲染器中即時陰影的渲染。

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-ground-plane.png" width="24" />  <b>啟用接地平面</b>

切換 Rasterizer[&#128279;](3d-renderers/3d-renderers.md#rasterizer) 與 [GPU 路徑追蹤](3d-renderers/3d-renderers.md#gpu-path-tracer)渲染器中地面平面的渲染。

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-displacement.png" width="24" />  <b>位移</b>

顯示 [位移彈出視窗](displacement/displacement.md)。

<br>

#### 底部

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-grid.png" width="24" />  <b>格網</b>

切換世界格線的顯示。

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-stats.png" width="24" />  <b>現場統計</b>

切換場景統計資料的顯示，例如多邊形數量、材質數量、靜態網格數量等。

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-pivot.png" width="24" />  <b>軸心</b>

切換視窗中 3D 軸的顯示。

<br>

#### 僅限 OpenGL 渲染器

<br>

![](3d-view.resources/3d-view-display-backface-culling.jpg)<b>背面剔除</b>

關閉此選項後，*你就能從兩側看到網格面*。此選項可與線框圖搭配使用。

<br>

![](3d-view.resources/3d-view-display-bounding-box.jpg)<b>邊界框</b>

切換網格邊界框的顯示。

<br>

![](3d-view.resources/3d-view-display-vertex-tangent-space.jpg)<b>頂點切空間</b>

以彩色工具顯示所有頂點的切線、雙法線與法線向量。

<br>

![](3d-view.resources/3d-view-display-wireframe.jpg)<b>線框圖</b>

切換網格的顯示為線框。

## 顯示工具列

預設位於 3D 檢視</b>面板底部<b>*的<b>顯示</b>工具列*，讓您控制渲染後影像在視窗中的顯示方式。

>[!NOTE]
>
> 工具列可利用最&#x200B;*左邊的控制點*（以三條平行線表示）在 *3D 檢視&#x200B;**停靠座周圍重新定位***。

### 3D 渲染 AOV

<table style="margin-top: 32px; margin-bottom: 32px">
    <tr style="border: 0; vertical-align: top">
        <td style="border: 0">
            <p>你可以使用 <img src="./3d-view.resources/aov/aov-icon.png" alt="3D 渲染 AOV 圖示" style="padding-left: 5px; padding-right: 5px" /> 3D 渲染 AOV 按鈕顯示不同的 <a href="../../learning-tutorials/essentials/glossary/glossary.md#a">AOV</a></b>。<b></p>
            <p>AOV 讓你能單獨檢視網格與材質資訊，方便專注工作與除錯。</p>
            <p>有些 AOV 的 <i>HDR 值</i> 在視窗中被壓縮為 1（純白）或 0（純黑）。<br>若要檢視完整的數值範圍，您可以將 AOV 的 3D 渲染匯出為支援 HDR 值的影像檔案格式，例如 <code>.exr</code>。<br>使用 <code>Camera > Save render...</code> 選單選項匯出目前的 AOV。</p>
            <p><i>注意：</i> AOV 僅在使用 Rasterizer 與 GPU 路徑追蹤器的 <a href="./3d-renderers/3d-renderers.md">3D 渲染器</a>時可用。</p>
        </td>
        <td style="width: 33%; border: 0">
            <img src="3d-view.resources/aov/aov-composited.jpg" alt="合成的 3D 渲染 AOV" />
        </td>
    </tr>
</table>

### 色彩通道

您可以使用「色彩通道」</b>按鈕顯示影像![](3d-view.resources/2d-view-icon-channels.png)<b>的單一通道。這會開啟一個組合框，讓你選擇要顯示的<b>紅</b><b>、綠<b></b>、藍</b>三種頻道。選取 <b>RGB</b> 選項後，所有通道都會恢復影像的正常畫面。

色彩通道按鈕的&#x200B;*圖示*&#x200B;會根據目前顯示的通道而改變&#x200B;*。<b>*</b>

### 色彩空間

為了最準確地呈現顏色，影像預設會以&#x200B;*與螢幕*&#x200B;所使用的&#x200B;*色彩空間相符的色彩空間*&#x200B;顯示。

可用的控制項會依專案設定[&#128279;](../../interface/preferences-window/project-settings/project-settings.md)中設定的色彩管理模式而定。在本頁的 [色彩管理](../../color-management/color-management.md) 區段中，進一步了解這些控制項。
