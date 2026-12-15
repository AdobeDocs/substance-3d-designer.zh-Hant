---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/publishing-substance-3d-asset-files-sbsar.html"
breadcrumb-title: ""
description: 了解如何從 Designer 發佈 Substance 3D 資產檔案（SBSAR），以便在其他應用程式與引擎中使用。
helpx_creative_field: ""
helpx_description: Designer > Substance graphs > Publishing Substance 3D asset files (SBSAR)
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 發佈 Substance 3D 資產檔案（SBSAR）
user-guide-description: ""
user-guide-title: ""
source-git-commit: 690c13636931baf27895640648dd4a90b10c5d08
workflow-type: tm+mt
source-wordcount: '1238'
ht-degree: 0%
---

# 發佈 Substance 3D 資產檔案（SBSAR）

本頁說明 Substance 3D Designer 如何將套件發佈為 <b>Substance 3D 資產</b> 檔案，這是一種帶有 <b>SBSAR</b> 副檔名的特殊檔案格式，適用於 Substance 生態系統及其他支援它的應用程式。

通常使用 Substance 的 3D 資產比點陣圖更好，因為它更靈活且輕巧。 如果你是在 Substance 3D Painter、Sampler[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/substance-3d-sampler/using/home) 或 [Player](https://helpx.adobe.com/substance-3d-player/home.html) 中使用它們，使用[「傳送至...」會更快。功能](../../interface/the-explorer-window/send-to-interoperability/send-to-interoperability.md)。 [&#128279;](https://experienceleague.adobe.com/zh-hant/docs/substance-3d-painter/using/home)

![簡化](publishing-substance-3d-asset-files-sbsar.resources/exportflow.png "發佈 SBSAR 檔案 簡化發佈 SBSAR 檔案")

## 出版概念

發布 Substance 圖表時，記得以下幾點：

* 你<b> 發佈的是包含所有內容的套件</b>，而不是單一 [的 Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md)。 Substance 3D 資產接著讓你能從這個套件中的所有 Substance 圖表產生內容。
* 已發佈的套件完全獨立<b></b>：所有所需資源都嵌入於檔案中。這代表它們比 SBS 檔案更容易分享。
* Substance 3D 資產的輸出可以完全動態</b>呈現<b>。[解析度不設定;可修改曝光參數。](../../learning-tutorials/essentials/key-concepts/substance-graph-key-concepts.md) 然而，已無法編輯圖表。
* Substance 3D 資產可在 Designer 之外使用，無論是在所有 Adobe Substance 3D 產品、Adobe Dimension 以及任何具備 [Substance 整合的](https://experienceleague.adobe.com/zh-hant/docs/substance-3d/ecosystem/home)應用程式中。
* 出版和匯出[&#128279;](../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md)是不同的，務必清楚了解兩者的差異。

## 準備發佈

發佈比匯出點陣圖需要更多準備。 這是因為你發佈的 Substance 3D 資產是動態工具，而不僅僅是貼圖當前狀態的靜態快照。 具體來說，您需要記住以下幾點：

* 確保圖形解析度（[輸出大小](../../compositing-graphs/output-size/output-size.md)）設定為&#x200B;*「相對於父[*&#x200B;繼承」方法](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)，這表示解析度是動態的，可以即時變更。
* 請確保 [圖表輸出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) 已正確設定，包含名稱、標籤及使用標籤。
* 請確保 [參數（如有需要）已正確](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)組織並命名。
* 如果圖表描述某種材料，請將其材料模型[&#128279;](../graph-parameters/graph-parameters.md)屬性設為該材料的模型。
* 請確保所有 Bitmap[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) 節點的輸出大小[&#128279;](../../compositing-graphs/output-size/output-size.md)屬性都設定為 *Absolute [* 繼承方法](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)。若非如此，其參考 [的 Bitmap 資源](../../resources/bitmap-resource/bitmap-resource.md) 會在已發佈的 Substance 3D 資產檔案中以預設 <b>的 256\*256</b> 解析度儲存，這會影響*&#x200B;一個或多個輸出的品質* 。
* 如果套件中存在不應該在 Designer 以外可用的圖表（例如僅在特定情境下運作的輔助或「工具」子圖），請將它們設定為隱藏在其屬性中。 請見下文。

## 出版方法

一旦準備好發佈，有兩種方式可以進入發佈對話框，兩者皆透過 [檔案管理器](../../interface/the-explorer-window/the-explorer-window.md)。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

在檔案管理器中，對套件按右鍵並選擇![](publishing-substance-3d-asset-files-sbsar.resources/image2020-9-23-9-39-58.png)**「發佈 .sbsar 檔案...」**，或按快捷鍵 Ctrl + P。

在以對話框發佈一次後，您也可以像之前&#x200B;**一樣使用![](publishing-substance-3d-asset-files-sbsar.resources/image2020-9-23-11-15-35.png)**&#x200B;發佈 .sbsar 檔案，在不看到對話框的情況下重複發佈流程，並立即以相同設定發佈。

</td>
<td style="border: 0;" valign="top">

![](publishing-substance-3d-asset-files-sbsar.resources/publish-rightclick.gif)

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

在檔案管理器中，點擊頂端工具列的「發佈」按鈕 ![](publishing-substance-3d-asset-files-sbsar.resources/image2020-9-23-9-39-58.png) 。

在「以對話框發佈一次」後，您也可以使用「以上一檔方式發佈」按鈕 ![](publishing-substance-3d-asset-files-sbsar.resources/image2020-9-23-11-15-35.png) 重複發佈流程，而不看到對話框，立即以相同設定發佈。

</td>
<td style="border: 0;" valign="top">

![](publishing-substance-3d-asset-files-sbsar.resources/publish-toolbutton.gif)

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

## 資產發佈選項

在資產發佈選項出現之前，系統會提示您儲存 Substance 3D 檔案（SBS），如果尚未儲存，並會提示您將 Substance 3D 資產儲存在哪裡。 為了避免看到檔案提示與對話框並加快檔案輸出速度，請使用 <b>上述方法的發佈</b> 功能。

</td>
<td style="border: 0;" valign="top">

![資產發佈選項](publishing-substance-3d-asset-files-sbsar.resources/publish-dialog.png "資產發佈選項")

</td>
</tr>
</table>

以下選項可供選擇：

<b>「檔案路徑」</b> 會開啟檔案對話框，以選擇儲存 Substance 3D 資產檔案的位置。 預設路徑是系統的使用者文件。 如果套件已儲存，路徑就是套件的位置。 如果套件是在工作階段期間發佈的，路徑就是最後一次發佈的位置。

<b>壓縮</b> 組壓縮組會影響壓縮檔的壓縮選項，並影響檔案大小。

<b>生成缺失圖示</b> 會[使用內建的 PBR 渲染](../../compositing-graphs/nodes-reference-for-com/node-library/material-filters/pbr-utilities/pbr-render/pbr-render.md) 技術，為每個圖表的屬性建立縮圖。

<b>「暴露圖表 </b>」列出本套件中將暴露的所有圖表，以下說明圖表的排除部分。

>[!NOTE]
>
> **隨機種子暴露**
> 
> 「隨機種子曝光」設定已不再在「發佈」對話框中可用。 相反地，請將圖形的隨機種子屬性設 [為 Absolute，而不是 relor，以避免它被使用。](../../compositing-graphs/graph-parameters/graph-parameters.md)

## 將已發佈資產中的圖表排除

你套件中的某些圖表可能不適合外部使用。 這些子圖通常被視為一個較大整體的一部分，即主素材的子程式。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

若要排除圖表在 Substance 3D 資產檔案中顯示或可使用，請存取該圖表的屬性（在圖表檢視中雙擊空白區域，或在總管中單擊該圖表），然後開啟<b></b>屬性展開。在 SBSAR</b> 中將「暴露」設<b>為<b>「否</b>」，以在發佈時隱藏它。

</td>
<td style="border: 0;" valign="top">

![](publishing-substance-3d-asset-files-sbsar.resources/image2020-9-23-10-40-21.png)

</td>
</tr>
</table>

### 發佈對話框警告

發佈對話框有時會以黃色顯示警告。 以下是常見的選項，並附有說明與解決方案。

* 一個或多個圖表沒有輸出\
  此警告表示您正嘗試發佈包含一個或多個沒有輸出節點的圖表的套件。 解決方法是在圖表中加入 [帶有黃色警告三角形的輸出節點](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)。
* 一個或多個圖表的輸出大小參數非相對於父圖\
  此警告表示一個或多個圖表被設定為錯誤的輸出大小。 通常是圖本身的性質。 此警告表示當您發佈此圖表時，將無法對此圖表進行動態解析度控制。 解決方法是進入帶有黃色三角形的圖形屬性，並將輸出大小的 [繼承方法](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 設為 *相對於父*&#x200B;值。

## Substance 3D 資產的限制

雖然 Substance 3D 資產是 Substance 生態系統中最強大且最具動態性的格式，但仍有一些小的技術限制需要注意。

* 已發佈的 Substance 3D 資產套件是一種單向檔案格式。 你無法將 Substance 3D 資產「反編譯」回 Substance 3D 檔案（SBS）。 唯一能「編輯」Substance 3D 資產的方法，就是編輯原始的 Substance 3D 檔案。 你仍然可以將 Substance 3D 資產套件內容作為新 Substance 圖表中的節點使用（開啟並拖放），所以這並不是很大的限制。
* Substance 3D 資產檔案有版本可推斷相容性。 核心 Substance 引擎會不時更新，加入新功能。 使用這些功能的套件需要被支援這些新功能的應用程式讀取。 這並非所有 Substance 應用程式的問題，因為它們都是同時更新的，但外掛與整合的相容性延遲可能會較長。\
  請使用專案偏好設定[&#128279;](../../interface/preferences-window/project-settings/project-settings.md)中的 Substance Engine 相容性顯示選項來追蹤任何潛在問題。
* 部分暴露的參數——例如 *靜態* 參數——一旦圖表作為 Substance 3D 資產的一部分發佈，就會被 *隱藏* 。 請參閱[「暴露參數](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)」頁面的[限制](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)章節，了解這些參數的清單並進一步了解靜態參數的一般性。
