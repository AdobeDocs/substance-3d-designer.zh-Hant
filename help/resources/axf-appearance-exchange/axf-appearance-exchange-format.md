---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/resources/axf-appearance-exchange-format.html"
breadcrumb-title: ""
description: 了解如何在 Substance 3D Designer 中匯入並使用 AxF 外觀交換格式資源來匯入材質。
helpx_creative_field: ""
helpx_description: Designer > Resources > AxF (Appearance eXchange Format)
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: AxF（外觀交換格式）
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '2140'
ht-degree: 0%
---

# AxF（外觀交換格式）

<table>
<tr style="border: 0;">
<td width="25.00%" style="border: 0;" valign="top">

[![AxF 檔案圖示](axf-appearance-exchange-format.resources/axf-file-icon.png)](https://www.xrite.com/axf)

</td>
<td width="75.00%" style="border: 0;" valign="top">

Substance 3D Designer 支援 [X-Rite 的外觀變更格式。](https://www.xrite.com/axf) 這個格式的創作者這樣描述它：

「AxF 檔案用於擷取、儲存、編輯並傳達複雜的材料特性，貫穿數位設計工作流程。 AxF 提供一種標準方式，能在產品生命週期管理（PLM）、電腦輔助設計（CAD）及最先進的渲染應用程式中，儲存並分享所有相關的外觀資料——顏色、質感、光澤、折射、半透明、特殊效果（閃爍）及反射屬性。」

</td>
</tr>
</table>

簡單來說，AxF 檔案包含由 X-Rite TAC7 掃描器硬體擷取的多種材質，並搭配描述材質額外屬性的元資料。 這表示 AxF 不只是貼圖資料：它還帶有著色特性。

AxF 檔案 *不會* 匯入為套件 [資源](../../resources/resources.md)。 匯入過程[&#128279;](#importing-axf-files)是[從 AxF 檔案中擷取材質與元資料，然後用這些資料準備從專用範本](#graph-templates)製作的圖表。

可用的範本針對兩種 AxF 工作流程：

* <b>將</b> AxF 檔案中的 SVBRDF 材質轉換為 PBR 材質;
* <b>在原地編輯</b> SVBRDF 材質並將其 [匯出](#exporting-axf-files) 為現有的 AxF 檔案作為新圖層。

>[!NOTE]
>
> 支援的材質模型
> 
> 只有使用 <b>SVBRDF</b> （空間變化 BRDF）模型的材質才能 *在 Designer 中完整* 載入並編輯。
> 
> 可以使用 <b>EP-SVBRDF</b> （節能 SVBRDF）模型的材料進行載入，但只能編輯與視覺化 SVBRDF 模型中現有的特徵。 EP-SVBRDF 獨有的功能不被支援。
> 
> 其他模型則不被支援。

## 匯入 AxF 檔案

AxF 檔案匯入工作流程可從以下兩種方法之一啟動：

+++主畫面

在主畫面[&#128279;](../../interface/home-screen/home-screen.md)左側區段點擊<b>「匯入 AxF...」</b>按鈕。

![AxF：從主畫面](axf-appearance-exchange-format.resources/axf_home-screen.png "開始匯入AxF：從主畫面開始匯入"){width="600px"}

+++

+++總管

在檔案總管[&#128279;](../../interface/the-explorer-window/the-explorer-window.md)中點選套件上的 RMB，然後在套件的情境選單中切換到<b>匯入 AxF</b>>。

![AxF：從檔案管理器](axf-appearance-exchange-format.resources/axf_explorer.png "開始匯入 AxF：從資源管理器開始匯入"){width="600px"}

+++

### 匯入對話框

<b>AxF 匯入</b>對話框可讓您檢視從所選 AxF 檔案載入的資料，並設定執行預定編輯或轉換所需的圖表範本。

它分為四個部分：

<b>標頭</b>會顯示 AxF 檔案中偵測到的材料名稱及其表示方式（目前始終為 SVBRDF）。嵌入檔案中的預覽縮圖也會顯示。

「 <b>範本」</b> 區段讓您設定 [Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md) 範本，開始處理材料。 請參閱下方的 [圖表範本](#graph-templates) 章節，了解更多關於這些範本及其設定方式的資訊。

<b>「貼圖」</b> 列出所有從 AxF 檔案中擷取、與偵測到材質相關的貼圖。 每個材質都會顯示其名稱、原生解析度、資料格式及實體尺寸。

<b>「元資料</b> 與 <b>屬性」</b> 列出從 AxF 檔案中從材質擷取的資料。 這些會影響某些 Substance 圖形範本屬性的設定方式（請參閱 [下方「圖形範本](#graph-templates) 」章節）。

![AxF：匯入對話框](axf-appearance-exchange-format.resources/axf_import.png "AxF：匯入對話框")

### 結果

點擊<b>確定</b>按鈕後，會在檔案總管[&#128279;](../../interface/the-explorer-window/the-explorer-window.md)中建立一個套件。該套件包含以下資源：

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b></b>資源資料夾會為從 AxF 檔案匯入的每種材料設置一個&#x200B;*子資料夾*。

每個子資料夾包含另一個子資料夾，裡面包含 *從 AxF 檔案中擷取的材質貼圖* 。 最後這個子資料夾以 *材質材質表示* 方式命名（目前僅 <b>為 SVBRDF</b>）。

匯入對話框中「範本」</b>區段中為每個範本設置<b>的圖表。\
以 Substance 圖表[&#128279;](../../compositing-graphs/substance-compositing-graphs.md)為例，這些圖已預先配置，包含從 AxF 檔案擷取的材質與資料，以及您所選範本設定（請參閱下方「圖表範本」章節）。

</td>
<td style="border: 0;" valign="top">

![AxF：匯入流程](axf-appearance-exchange-format.resources/axf_package.png "的封包結果 AxF：匯入流程的封裝結果")

</td>
</tr>
</table>

## 圖表範本

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

有專門針對 AxF 工作流程 [的 Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md)範本。

點擊「 <b>新增範本</b> 」按鈕，並在下拉選單中選擇所需的圖表類型。

</td>
<td style="border: 0;" valign="top">

![AxF：在匯入對話框](axf-appearance-exchange-format.resources/axf_add-template.png "中新增範本AxF：在匯入對話框中新增範本")

</td>
</tr>
</table>

### Substance 圖表範本

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

目前有兩種類型的 Substance 圖表範本可供選擇：

<b>AxF 到 Metallic Roughness</b> 和 <b>AxF to Specular Glossiness</b> 是 *轉換* 模板，讓你能將 AxF 材質映射到標準 PBR 模型。\
這些素材可以搭配預設的 3D View 著色器使用，並與 Designer、 [Sampler](https://www.adobe.com/tw/products/substance3d-sampler.html) 中產生的其他 PBR 材質，或從我們的 [3D 資產](https://substance3d.adobe.com/assets/) 庫取得的素材結合使用。

<b>AxF to AxF</b> 是一個 *直通* 範本，讓你能在原地編輯 AxF 材質，並將這些變更匯出為現有 AxF 檔案中的新圖層。 請參閱下方「匯出 AxF 檔案」以了解更多。

</td>
<td style="border: 0;" valign="top">

![AxF：Substance 圖範本](axf-appearance-exchange-format.resources/axf-templates.png "AxF：Substance 圖範本")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

對於新增至 <b>範本</b> 清單的所有 Substance 圖表範本，會執行以下額外操作：

對於任何[與&#x200B;*從 AxF 檔案中擷取的貼圖識別*&#x200B;符相符&#x200B;*的輸入](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md)節點*，該輸入節點會被[引用該貼圖的點陣](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)圖節點取代;

圖形的<b>解析度</b>屬性（即輸出大小）會自動設定為等於或高於最大&#x200B;*擷取紋理解析度*&#x200B;的二的冪次方;

[點陣](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)節點的<b>解析度</b>屬性（即輸出大小）會在前一個操作套用後自動設定為圖形的 mach;

圖形的 <b>Physical size</b> 屬性設定為第一個&#x200B;*擷取出的*&#x200B;貼圖的物理尺寸;

*圖形參數的預設值*&#x200B;會設定為與 AxF 檔案中的資料相符。

*從 AxF 檔案中從材質擷取的元資料*&#x200B;會複製到圖表的 <b>Description</b> 屬性中。

>[!IMPORTANT]
>
> 在完成此初始設定後，不應修改圖形參數的預設值。
> 
> 它們指定了陰影屬性，這些屬性對於正確解讀貼圖中的數值至關重要。
> 
> 因此，更改這些設定會導致在 3D 視圖[&#128279;](../../interface/3d-view/3d-view.md)中視覺化材質時呈現錯誤的渲染效果。

</td>
<td style="border: 0;" valign="top">

![AxF：實體圖參數](axf-appearance-exchange-format.resources/axf_graph-props.png "AxF：實體圖參數")

</td>
</tr>
</table>

## 匯出 AxF 檔案

現有的 AxF 檔案可以直接在 Designer 中編輯，其資源會透過 [Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md)的輸出[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)來更新。

由於能將圖形輸出匯出為 AxF 檔案，Designer 中的典型 AxF 工作流程可能如下：

1. 匯入 AxF 檔案
1. 使用「AxF to AxF」Substance 圖表範本
1. 利用 Substance 圖表中的特徵與節點編輯擷取的材質
1. 將圖表輸出匯出至相同的 AxF 檔案

圖形的 <b>Physical Size</b> 屬性用於設定 <b>已編輯 AxF 檔案中更新材質的 Physical Size</b> 屬性。

>[!NOTE]
>
> 檔案中資源的變更會作為 *新圖層*&#x200B;加入。 這表示從 Designer 匯出到同一個 AxF 檔案時，該檔案的大小都會增加。

![匯出 AxF](axf-appearance-exchange-format.resources/exportaxf.gif)

<table>
<tr style="border: 0;">
<td width="40.00%" style="border: 0;" valign="top">

### 匯出對話框

<b>AxF</b> 匯出對話框可於<b>匯出</b>輸出對話框中作為專用分頁使用。

在[圖表檢視](../../interface/the-graph-view/the-graph-view.md)工具列中，開啟![](axf-appearance-exchange-format.resources/tools.jpg)<b>工具</b>選單，選擇<b>「匯出輸出...」</b>選項以顯示對話框，然後選擇 <b>AxF</b> 標籤。

</td>
<td width="60.00%" style="border: 0;" valign="top">

![AxF：圖表檢視工具列](axf-appearance-exchange-format.resources/axf_graph-export.png "中的匯出選項AxF：圖表檢視工具列中的匯出選項"){zoomable="yes"}

</td>
</tr>
</table>

對話框包含三個主要區塊：

「 <b>檔案</b> 輸入」欄位可讓您選擇應編輯的目標 AxF 檔案。 該檔案會載入並檢查，若有效，則使用其資料填充下方的「AxF 資源」欄位。

<b>映射輸出</b>會在輸出欄位列出圖表輸出，並與目標檔案中具有相同&#x200B;*識別碼*&#x200B;的 AxF 資源匹配&#x200B;*其使用*&#x200B;情況。若偵測到任何問題，會在備註欄中以警告（黃色）或錯誤（參考）的形式顯示。

<b>未映射輸出會</b> 列出目標檔案中無法映射的圖形輸出與 AxF 資源。 這些輸出被忽略，而這些 AxF 資源也未曾改變。

>[!NOTE]
>
> 圖形輸出必須將其 <b>Group</b> 屬性設為 &#39;AxF&#39;，才能在此對話框中列出。

![AxF：匯出對話框](axf-appearance-exchange-format.resources/axf_export.png "AxF：匯出對話框")

點擊 <b>「開始匯出 </b>」以新增包含映射輸出變更的圖層編輯目標 AxF 檔案。

結果會以訊息顯示在對話框狀態列的進度列旁。

>[!TIP]
>
> 每次執行匯出時，目標檔案中都會建立一個新圖層。 因此，務必謹慎且有目的地匯出檔案大小與複雜度。

### 將輸出映射到 AxF 資源

當匯出為現有的 AxF 檔案時，其資源會透過圖形輸出進行更新。 Designer 會將資源識別碼與[具有相同識別碼<b></b>的 Output](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) 節點匹配。

此外，輸出的 <b>群組</b> 屬性 *必須* 設為「AxF」，才能在 AxF 匯出對話框中列出（見上文）。

![AxF：Substance 圖表的輸出使用](axf-appearance-exchange-format.resources/axf_output_usage.png "情況 AxF：Substance 圖表的輸出使用情況")

資源可以是貼圖（例如點陣圖）或統一圖（例如數值），具有特定通道數量。 圖形輸出必須完全符合該通道數量。 若非如此，匯出過程中該資源將產生錯誤，且該資源將保持不變。

通道數量會根據提供給輸出節點的資料類型而有所不同：

* <b>點陣圖（紋理）：</b>[Components](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) 屬性用於指定通道數量，其中 R 為一個通道，RG 為兩個通道，依此類推。此屬性用於讓 Designer 知道應該編碼在資源中，顏色位圖中的哪一個 RGBA 通道。
* <b>值（統一）：</b> 向量值的分量數用來指定通道數量，其中 [Float](../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/constant-nodes/constant-nodes.md) 為一個通道， [Float2](../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/constant-nodes/constant-nodes.md) 為兩個通道，依此類推。

>[!IMPORTANT]
>
> 在 <b>AxF to AxF</b> Substance 圖範本中，[鏡面瓣</b>貢獻的輸出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)節點<b>預設為&#x200B;*單一通道*（即其 Components 屬性設為 &#39;R&#39;）。\
> 如果匯入的 AxF 檔案在其 Specular Lobe 資源中使用了多個通道，請相應地設定 Output&#39;s <b>Components</b> 屬性。
> 
> 例如，對於使用兩個通道（紅色代表鏡面粗糙度，綠色代表鏡面各向異性）的鏡面波瓣資源，將 Components 屬性設為 &#39;RG&#39;。

## 在 3D 檢視中檢視 AxF 檔案

在 3D 檢視[&#128279;](../../interface/3d-view/3d-view.md)中渲染 AxF SVBRDF 材質的方法取決於匯入設定。[&#128279;](#importing-axf-files)

+++轉換為 PBR

如果你想將 AxF 檔案中的 SVBRDF 材質轉換成標準 PBR 材質，那麼匯入設定很可能會包含 [Substance 圖形轉換範本](#graph-templates)。

在這種情況下，你應該在 3D 檢視中使用 **OpenGL 渲染器** ，並選取 <code>AxF SVBRF</code> 著色器。\
接著，您可以拖放您在匯入對話框中設定的 Substance 圖表，將其輸出連接至著色器。

![AxF：檢視轉換](axf-appearance-exchange-format.resources/axf-view-for-convert.gif "AxF：檢視轉換")

+++

+++原地編輯

如果您的目標是對現有的 AxF 檔案進行 *編輯* ，請依照以下指示，根據所選渲染器來視覺化其 SVBRDF 材質：

有專用的 GLSLFX 著色器，可利用 AxF 檔案 <b>中的 SVBRDF 表示來視覺化材質：AxF SVBRDF</b>。

著色器可在<b>材質</b>選單中使用：開啟場景材質的子選單（預設為「預設」），並在 AxF SVBRDF</b> 條目中<b>選擇任一技術。

在同一<b>子選單中使用「編輯</b>」選項，在屬性[&#128279;](../../interface/properties/properties.md)停靠欄中顯示著色器的屬性。\
特別是， <b>「平鋪」</b> 屬性可讓您調整模型上貼圖的平鋪，讓您能以適當的比例觀測材質。

選擇著色器後，在圖表空白處點選 RMB，並選擇「<b>在 3D 檢視</b>中檢視輸出」選項，以在 3D 檢視[&#128279;](../../interface/3d-view/3d-view.md)中顯示其輸出。

![AxF： SVBRDF GLSLFX 著色器](axf-appearance-exchange-format.resources/axf_glslfx-svbrdf.png "AxF： SVBRDF GLSLFX 著色器"){width="600px"}

這個著色器目前 *仍在開發* 中，有些功能尚未支援。 因此，雖然它可以提供材料特性的概覽，但不應用於細微調整。

在同一<b>子選單中使用「編輯</b>」選項，在屬性[&#128279;](../../interface/properties/properties.md)停靠欄中顯示著色器的屬性。\
特別是， <b>「平鋪」</b> 屬性可讓您調整模型上貼圖的平鋪，讓您能以適當的比例觀測材質。

選擇著色器後，在圖表空白處點選 RMB，並選擇「<b>在 3D 檢視</b>中檢視輸出」選項，以在 3D 檢視[&#128279;](../../interface/3d-view/3d-view.md)中顯示其輸出。

![AxF：版本檢視](axf-appearance-exchange-format.resources/axf-view-for-edit.gif "AxF：版本檢視")
<i>注意：</i> 從切換到 Iray 渲染器這段影片請忽略，直到最後，因為 Iray 渲染器和 MDL 支援已 <i>在 Designer 16.0.0 版本中移除</i> 。

+++

### 支援的型號變體

3D 視圖中使用的著色器支援以下變體，適用於鏡面、菲涅耳及透明透射機模型：

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">
<b>鏡面變體</b>

* Ward / Geisler-Moroder 2010
* GGX / Walter2007
* GGX / Ross 2005

</td>
<td style="border: 0;" valign="top">
<b>菲涅耳變體</b>

* Schlick 1994
* Schlick 1994 彩色版
* 簡單菲涅耳

</td>
<td style="border: 0;" valign="top">
<b>透明塗層變速箱的變體</b>

* Refractive Dirac *（僅限 OpenGL）*
* 折射式 Dirac / 無立體角壓縮 *（僅限 OpenGL）*
* 非折射狄拉克
* 非折射 Dirac / DSPBR 2020x
* GGX

</td>
</tr>
</table>
