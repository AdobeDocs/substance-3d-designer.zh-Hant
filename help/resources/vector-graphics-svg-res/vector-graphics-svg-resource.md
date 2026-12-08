---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/resources/vector-graphics-svg-resource.html"
breadcrumb-title: ""
description: 在 Substance 3D Designer 中匯入並使用 SVG 向量圖形作為資源，進行程序化材質的建立。
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 向量圖形（SVG）資源
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '792'
ht-degree: 0%
---

# 向量圖形（SVG）資源

Substance 3D Designer 支援有限類型與功能集的向量圖形，透過 SVG 格式（可縮放向量圖形）提供。 SVG 檔案可以作為外部資源帶入，或直接在 Designer 中建立。

匯入或建立時，資料會直接序列化成套件資料，因此不需要外部檔案。 接著可以使用向量編輯工具[&#128279;](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)在 2D 視圖中進行編輯。

向量圖形可用於 Substance 圖形，透過 [SVG 節點](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md) [將圖形光柵化](../../learning-tutorials/essentials/glossary/glossary.md#r)為像素。

>[!TIP]
>
> **Adobe Illustrator 檔案** （`.ai`）可匯入 Designer，請參閱 [下方「從 Illustrator 檔案](#bitmap-resources-from-illustrator-files) 中取得的點陣圖資源」。


## 屬性

套件中的 SVG 資源具有多種屬性可供自訂。 大多數屬性沒有主要用途，主要用於函式庫濾鏡，但少數屬性會影響渲染品質。

| 屬性名稱 | 目的 |
| :-- | :-- |
| **識別碼** | 用於參考套件中的 SVG 資源，必須是唯一的。 |
| **檔案路徑** | 資源所參考的 SVG 檔案在磁碟上的路徑。 |
| **描述** | 此資源在資源的「總管[&#128279;](../../interface/the-explorer-window/the-explorer-window.md)」與[「資料庫](../../interface/the-library/the-library.md)」工具提示中所顯示的描述。 |
| **類別** | 用於[整理與整理圖書館](../../interface/the-library/the-library.md)中的[資源](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。 |
| **標籤** | 用於[整理與整理圖書館](../../interface/the-library/the-library.md)中的[資源](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。 |
| **作者** | 用於[整理與整理圖書館](../../interface/the-library/the-library.md)中的[資源](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。 |
| **作者網址** | 用於[整理與整理圖書館](../../interface/the-library/the-library.md)中的[資源](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。 |
| **標籤** | 用於[整理與整理圖書館](../../interface/the-library/the-library.md)中的[資源](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。 |
| **使用者資料** | 可選的額外資料，未用於向量圖形。 |
| **在圖書館中顯示** | 決定是否應在資料庫檢視中隱藏 [SVG 資源。](../../interface/the-library/the-library.md) |
| **向量圖形品質** | 影響渲染品質。 其範圍並非線性，最佳品質在 0.5 時達到。 |


## SVG 著作

由於 Designer 只支援有限的功能集，因此你必須特別注意所使用的視覺功能。

一般而言，以下情況成立：

* 只有簡單的原始形狀與路徑才能保證繪製正確
* 支援描邊，但只會產生 1 像素寬的描邊，且描邊樣式會被忽略
* 虛線樣式肯定會壞掉
* 文字需要轉換成路徑/輪廓才能渲染
* 以下功能不被支援：
  * [複合路徑](https://helpx.adobe.com/ie/illustrator/desktop/manage-objects/reshape-transform-objects/create-compound-paths.html)
  * 進階功能如漸層
  * CSS 屬性的樣式元素


## 推薦匯出選項

匯出選項對各應用程式略有不同：

<table style="border: 0">
<tr style="border: 0">
<td width="70%" style="border: 0" valign="top">

### Adobe Illustrator

[只要注意以下選項，Adobe Illustrator](https://www.adobe.com/tw/products/illustrator.html) 能讓你對 SVG 匯出有最大程度的控制。

* **另存新檔**， *而不是* 「匯出為新檔」！
* **筆劃** 支援不佳，請用 `Object > Path > Outline Stroke` 以可靠顯示它們。
* **SVG 設定** 檔其實沒那麼重要，不過設定 `Tiny` 檔（大多數時候）會預設為絕對正確的設定
* **字型**：轉換為輪廓
* **CSS 屬性：**&#x200B;除「樣式元素」以外的任何選項&#x200B;**
* **保留 Illustrator 編輯功能**：未勾選
* **響應式**：未勾選

右側圖片展示了建議的匯出選項。

>[!IMPORTANT]
>
> 畫板會影響產生的 SVG 檔案結果。 有些 Illustrator 檔案範本會引入多個畫板。\
> 盡量只有一個裁切好的畫板，並在畫板視窗中選擇它，以 SVG 儲存。

</td>
<td width="30%" style="border: 0" valign="top">

![Illustrator SVG 匯出選項](vector-graphics-svg-resource.resources/svg-export-options-ai.jpg "Illustrator SVG 匯出選項"){zoomable="yes" align="center"}
*點擊放大*

</td>
</tr>
</table>

### Inkscape

Inkscape 原生儲存為 SVG，但對檔案格式的控制較少。 Inkscape 檔案大多能在應用程式中原生運作，但有一些限制：

* 在 Substance 3D Designer 中，描邊只會顯示為 1px 寬，請使用 **Path > Stroke to Path** 」來讓它們正常運作。
* 文字無法運作，請使用 **Path > Object to Path** 來讓文字正常運作。

### Adobe Photoshop

Photoshop 有一個非常有限的 SVG 匯出器（`File > Export > Export as..`），目前無法為 Substance 3D Designer 產生正確結果。 你可以取得形狀和路徑資訊，但樣式總是儲存為元素，這與此不相容。

它可用於簡單的黑白形狀遮色片，解決方法是使用 [Alpha Split](../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md) 從 SVG 中擷取 Alpha。

或者，也可以將 Photoshop 匯出的 SVG 匯 [入](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)，讓你能 [在應用程式內原生編輯樣式資訊。](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)

>[!TIP]
>
> **Photoshop 檔案** （`.psd`）可在 Designer 中匯入，其中的圖層會被擷取並轉換為 [點陣圖資源](../bitmap-resource/bitmap-resource.md)。\
> 圖層中存在的任何向量圖形都會被點陣化。
>
> 在專頁了解更多： [匯入 Photoshop 檔案](../psd-resource/psd-resource.md)。



## 來自 Illustrator 檔案的點陣圖資源

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ai-filetype-icon.png](vector-graphics-svg-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Adobe Illustrator （`.ai`） 檔案可以匯入到 Designer。 這些檔案中的畫板會被擷取、點陣化並轉換為點陣圖資源。

此方法涉及將畫板光柵化，保留所有視覺特徵（漸層、筆觸、圖案、效果等） 代價是捨棄向量資訊。

在專屬頁面了解更多： [匯入 Illustrator 檔案](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
