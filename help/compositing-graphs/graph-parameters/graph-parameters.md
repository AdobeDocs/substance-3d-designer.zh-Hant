---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/graph-parameters.html"
breadcrumb-title: ""
description: 了解如何在 Substance 3D Designer 中建立和管理圖表參數，以控制材料屬性與行為。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Graph parameters
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 圖參數
user-guide-description: ""
user-guide-title: ""
source-git-commit: d4c661f684d4f1b5e6a62a3efc712310b6943785
workflow-type: tm+mt
source-wordcount: '1492'
ht-degree: 0%
---

# 圖參數

本頁說明 Substance 圖表</b>的<b>標準參數。

圖表有幾個你可以修改的參數。 您可以點擊&#x200B;*圖表中的空白*&#x200B;處，或在資源管理器</b>面板中選取圖表&#x200B;*項目*<b>來找到它們。參數接著會顯示在參數檢視中。

<a name="base-parameters"></a>

## 基本參數

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

本節包含會影響 *其所包含*&#x200B;所有節點的參數。

事實上，這個圖中每個基準參數設為「相對於父 [」繼承方法](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 的節點，都會從 *圖形的* 基礎參數取得其值。

反過來，圖形的基礎參數值會依照圖形所處的情境而定。

</td>
<td style="border: 0;" valign="top">

![基底參數](graph-parameters.resources/doc-graph-props-base-params.png "基底參數"){width="512px" zoomable="yes"}

</td>
</tr>
</table>

例如，當該圖形被用作另一個圖的實例節點時，其基礎參數預設會使用「相對於輸入」繼承方法。 這表示它們會從連接到主要輸入的節點取得數值。 （除非它們被 [覆寫](#input-parameters)）

在多數情況下，繼承在定義這些值以及這些值如何隨圖變化方面扮演重要角色。 因此，強烈建議在使用這些參數之前，先充分了解 [Substance 圖](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 中的繼承。

|                      |                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|:---------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <b>輸出大小</b> | 此參數允許您選擇 *圖表中影像的基礎解析度* 。  使用 <div><img data-preserve-html="true" height="22" src="graph-parameters.resources/props-output-size-lock.jpg"/></div> 鎖定按鈕可讓高度與寬度值一致，並在調整尺寸時保持影像方正。<br><br>*預設值：（0,0） - 相對於母版*    [了解更多](../../compositing-graphs/output-size/output-size.md) |
| <b>輸出格式</b> | 允許從以下選項中選擇 *圖表中的基底位元深度* ：<ul data-preserve-html="true"><li data-preserve-html="true">8 位元</li><li data-preserve-html="true">16 位元</li><li data-preserve-html="true">HDR 低精度 16F（16 位元浮點數）</li><li data-preserve-html="true">HDR 高精度 32F（32 位元浮點數）</li></ul>*預設值：每個通道 8 位元-相對於父頻道* |
| <b>像素尺寸</b> | 定義像素大小。 我們建議將 Width 和 Height 兩&#x200B;**值都設為** 1 **。*預設值：（1,1） - 相對於**&#x200B;父層&#x200B;**&#x200B;*** |
| <b>平鋪模式</b> | 從以下選項中定義圖表中的基礎 *平鋪模式* ：<ul data-preserve-html="true"> <li data-preserve-html="true">沒有鋪磚</li> <li data-preserve-html="true">水平鋪磚</li> <li data-preserve-html="true">垂直鋪磚</li> <li data-preserve-html="true">H+V 鋪磚（即水平與垂直）</li> </ul>*預設：H 與 V 平鋪 - 相對於父層* |
| <b>隨機種子</b> | 定義圖形的基礎 *隨機種子* 。  使用 <div><img data-preserve-html="true" height="22" src="graph-parameters.resources/prop-randomise.jpg"/></div> 按鈕用來為隨機種子指派新的隨機值。<br><br>*預設值：0 - 相對於父節點* |

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

<a name="attributes"></a>

## 屬性

<b>屬性</b>區段包含&#x200B;*圖形的元資料*，提供識別&#x200B;**、*分類*&#x200B;及&#x200B;*依作者設計套用*&#x200B;圖形的資訊。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![圖形屬性](graph-parameters.resources/doc-graph-props-attributes.png "圖形屬性"){zoomable="yes"}

</td>
</tr>
</table>

+++屬性列表

|                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|:---------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **識別碼** | 這是圖形的名稱，且必須唯一&#x200B;**——同一封裝中不得有兩個或以上具有相同<b>識別碼</b>的圖形。它在 Explorer 面板中用作圖形&#x200B;*的名稱*[。<br><br>*注意：*&#x200B;識別碼&#x200B;*不能是空字串*。](../../interface/the-explorer-window/the-explorer-window.md)空字串會自動被替換為 `_` 或 `Substance_graph`。 此值僅可使用&#x200B;*以下字元：*`A-Z, 1-9, @$%[{]}_-`。** 未授權字元會自動被替換為 `_`。<br><br>*預設：新增\_Graph，或由使用者在建立圖表時設定* |
| **標籤** | <b></b>在面對使用者&#x200B;*的情境下，會用標籤取代<b>識別</b>碼來顯示*&#x200B;圖表名稱&#x200B;*，以提升可讀*&#x200B;性——例如[&#128279;](../../interface/the-library/the-library.md)資料庫條目或[實例節點](../creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)標籤。標籤可以 *是唯一的*，且可能包含特殊字元。<br><br>*提示：* 如果您重新命名圖表——例如在 [檔案管理器](../../interface/the-explorer-window/the-explorer-window.md) 中——您可能也想更改其標籤！<br><br>*預設值：空白* |
| **類型** | <b>類型</b>用於定義實體圖[&#128279;](../../compositing-graphs/substance-compositing-graphs.md)的預期用途。它主要用於「 [Send」互通性功能](../../interface/the-explorer-window/send-to-interoperability/send-to-interoperability.md)。 |
| **材料模型** | 設定圖形的材質模型可確保在 3D 檢視中使用適當的著色器（若有與模型&#x200B;*相符的著色器*）。<br>例如：在 3D 檢視中以 `OpenPBR v1.1` 材質模式檢視圖表時，將選擇 `OpenPBR Surface` 目標材質的著色器。<br><br>若未找到匹配的著色器，或圖形模型被設定為 `Undefined`，則 3D 檢視中用於目標材質的著色器保持 *不變*。 |
| **物理尺寸** | 此值指定紋理在 *物理世界中*&#x200B;的尺寸，單位為 X（長度）、Y（寬度）與 Z（高度）。 因此，它本質上與圖中產生的物質相關。 例如，實體尺寸可以用來在 2D 檢視</b>與 3D 檢視</b>中以正確的比例<b>顯示紋理。<br><br>*小提示：*&#x200B;在 Substance 函數圖中，使用 $physicalsize [內建變數](../../function-graphs/variables/system-variables/system-variables.md)，將 Substance 圖形的實體尺寸以 Float3 值擷取。<br><br>*注意：***目前 *3D 檢視**&#x200B;中未&#x200B;***考慮 Z** <b>值。**因此，材料的高度比例**&#x200B;值應使用&#x200B;**設定為**&#x200B;高度比例&#x200B;**的輸出**&#x200B;節點，或直接在材料屬性&#x200B;**中**&#x200B;設定。<br><br>*預設值：（0,0,0）* |
| **圖示** | 此區域允許您定義 *圖示，該圖示* 將被 **資料庫** 用來顯示此圖表的條目。 （無論是作為 SBS 還是 SBSAR）這個圖示也用於其他場合，例如 [Substance 3D Painter](https://www.adobe.com/tw/products/substance3d-painter.html) 的書架。 該地區提供以下選項：<ul data-preserve-html="true"> <li data-preserve-html="true"><b>瀏覽</b>：讓您瀏覽系統檔案 <i>中現有的映像檔，該映像</i> 應用作圖示</li> <li data-preserve-html="true"><b>生成</b>：此工具利用我們 <a href="../../interface/3d-view/3d-renderers/3d-renderers.md">自家的 3D 渲染器生成圖示</a></li> <li data-preserve-html="true"><b>貼上</b>：允許您將目前在剪貼簿</i>中的<i>影像資料貼上為圖示</li> <li data-preserve-html="true"><b>移除</b>：此選項 <i>會移除</i> 現有圖示並保持圖示槽 <i>為空</i></li></ul>*註 1：***生成**&#x200B;選項使用圖形的&#x200B;**實體尺寸**&#x200B;來決定`Height scale`位移效果的值。如果&#x200B;**圖中存在設定為 usage 的 `physicalSize` Output** 節點，則會使用該輸出。若不存在此類輸出，則改用圖形屬性&#x200B;**&#x200B;**&#x200B;中的值。如果屬性值為 （0,0,0），則使用預設值 10。<br><br>*註 2：*  在資料庫中，若未定義圖示，則 *會使用圖表的第一個輸出* 影像。<br><br>*預設值：空白* |
| **包裝** | *此圖表所屬套件&#x200B;**的絕對*檔名**。**&#x200B;**&#x200B;資料夾按鈕可讓您在此位置開啟新的系統&#x200B;*檔案瀏覽器視窗*。*預設：套件檔名 / 若套件從未儲存，則為空* |
| **SBSAR曝光** | 此控制是否能&#x200B;*在圖的&#x200B;**套件**&#x200B;中發佈的 SBSAR **檔案中檢視***&#x200B;該圖形及其輸出。若套件中的某些圖表僅作為&#x200B;*套件主圖形的子圖形*&#x200B;使用，且&#x200B;*不應出現*&#x200B;在 **SBSAR** 中，此功能非常有用。*預設值：是* |
| **在圖書館中顯示** | 控制若封裝儲存在庫監控&#x200B;**&#x200B;**&#x200B;**&#x200B;的位置，圖表是否應在函式庫&#x200B;**&#x200B;中**&#x200B;顯示&#x200B;**。*預設值：在專案設定的函式庫標籤中設定* |
| **描述** | 這是 *圖表的描述文字* 。它可在資料庫&#x200B;**中圖形條目的**&#x200B;提示、該&#x200B;**圖形的任何實例**&#x200B;節點，以及已有&#x200B;**實體整合**&#x200B;的軟體中可見&#x200B;**。*預設值：空白* |
| **類別** | 您可以使用此欄位為資料庫&#x200B;**中的此圖表項目設定&#x200B;*類別*。*預設值**：空白* |
| **作者** | 您可以使用此欄位輸入 *作者姓名* 。*預設值：空白* |
| **作者網址** | 此欄位允許您輸入 *網址* ——例如作者的網站。*預設值：空* |
| **標籤** | 您可以使用此欄位新增您自己的 *標籤*，以提升 *圖表的可搜尋性* 與 *可* 被發現性。*預設值：空白* |
| **團體** | 啟用節點選單中項目的分組功能。 共享相同「群組」值的資源，例如圖形或點陣圖，會集中在以該群組命名的區段中。 *預設值：空* |
| **使用者資料** | 您可以使用此欄位新增您自己的額外資料。 這對於第三方軟體的自訂整合非常有用。 Substance 3D Painter 與 Sampler 會利用這些使用者資料來設定特定行為。*預設值：空白* |
| **範本資料** | 當 Substance 圖表被用作範本時，此屬性會設定 [範本的類別與副標題](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md)。 它們的區分方式如下 &lt;category>：&lt;subtitle>     <br><br>*;預設值：空值*&lt;/subtitle>&lt;/category> |

+++
<a name="input-parameters"></a>

## 輸入參數

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

所有與圖表相關的參數，包括[已暴露的](../../compositing-graphs/manage-parameters/manage-parameters.md)參數[&#128279;](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)，都在此被管理、編輯與預覽。

[也可以為部分或全部參數建立參數預設](../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md) 。

</td>
<td style="border: 0;" valign="top">

![輸入參數](graph-parameters.resources/doc-graph-props-input-parameters.png "輸入參數"){zoomable="yes"}

</td>
</tr>
</table>

+++覆寫基礎參數
當將另一個圖形中的圖形用作 [實例節點](../creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)時，您可以控制該新實例節點上任意基底參數的預設值。

打開「輸入參數」區塊頂端的漢堡選單，前往「覆寫基礎參數」子選單，選擇一個你想設定任意預設值的基礎參數。

所選參數的編輯器會顯示在圖形輸入參數清單的最上方。 接著你可以依需求調整其價值與 [繼承方式](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 。

+++

>[!IMPORTANT]
>
> <b>使用[情境內編輯](../../interface/preferences-window/preferences-window.md)時，預覽</b>與<b>預設</b>標籤會被停用。

<a name="inputs"></a>

## 輸入

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

在此部分，會列出圖中 [所有的輸入](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md) 節點。

你可以在每個項目最左邊的控制柄上拖放，重新排序它們。

</td>
<td style="border: 0;" valign="top">

![輸入](graph-parameters.resources/doc-graph-props-inputs.png "輸入"){zoomable="yes"}

</td>
</tr>
</table>

<a name="outputs"></a>

## 輸出

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

在此部分，圖中 [所有的輸出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) 節點。

你可以在每個項目最左邊的控制柄上拖放，重新排序它們。

</td>
<td style="border: 0;" valign="top">

![輸出](graph-parameters.resources/doc-graph-props-outputs.png "輸出"){zoomable="yes"}

</td>
</tr>
</table>
