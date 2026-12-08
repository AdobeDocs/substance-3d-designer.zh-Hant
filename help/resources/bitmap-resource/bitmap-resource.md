---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/resources/bitmap-resource.html"
breadcrumb-title: ""
description: 了解如何在 Substance 3D Designer 中匯入、建立並使用點陣圖資源，以建立基於材質的材質。
helpx_creative_field: ""
helpx_description: Designer > Resources > Bitmap resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 點陣圖資源
user-guide-description: ""
user-guide-title: ""
source-git-commit: 321f200d947104d22d1df19522750b4cb060bbf0
workflow-type: tm+mt
source-wordcount: '545'
ht-degree: 0%
---

# 點陣圖資源

點陣圖資源是套件[&#128279;](../../learning-tutorials/essentials/glossary/glossary.md#p)中的一個資源。

它可以透過 Bitmap 節點[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)在 Substance 圖中使用[&#128279;](../../interface/3d-view/3d-view.md)，作為輸入輸入輸入[到 bakers](../../bakers/bakers.md)，直接在 3D 視圖中套用成材質，......


## 儲存

點陣圖通常是 Designer 處理的最大資源。 所以你能了解 Designer 如何處理這兩種主要檔案類型，這點很重要。

### 在 Substance 3D 檔案（SBS）中

點陣圖在 SBS 中如何儲存取決於你 [是連結還是匯入，](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)請先熟悉這個概念。\
已建立或匯入的點陣圖可以使用點陣圖繪製工具[&#128279;](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)進行編輯。

與 SVG（向量圖形）資源不同，點陣圖總是外部儲存：
* **連結** 點陣圖會在磁碟上的當前位置即時被參照，而 Designer 會在套件資料中保留對該位置的參考。
* **在新套件中建立或匯入的** 點陣圖會暫時保存在位置，直到套件檔案儲存到磁碟。 儲存到磁碟後，點陣圖會儲存在套件旁的資料夾 `<package_name>.resources` 中。

### 在 Substance 3D 資產（SBSAR）中

在 SBSAR 檔案[&#128279;](../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)中，積極參與圖形結果的位圖會&#x200B;*嵌入*&#x200B;檔案中。這表示它們對最終的 SBSAR 檔案大小有很大影響。

>[!TIP]
>
> 您可以在「最佳實務[&#128279;](../../learning-tutorials/essentials/best-practices/best-practices.md)」區段的「檔案大小減少指引」[&#128279;](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md)頁面中閱讀更多關於此影響的資訊。\
> 本頁面提供如何將嵌入 SBSAR 檔案中的位圖檔案大小降至最低的建議。


## 檔案類型、色彩模式與解析度

雖然支援多種影像檔案類型，但請選擇最適合您使用情境的一種。\
相關標準包括：
* **壓縮：** 無損失與有損，以及對檔案大小的影響。
* **位元深度：** 支援平滑漸層、浮點精度及 HDR 影像。
* **色彩模式：** RGB、RGBA、灰階。


## 屬性

套件中的點陣圖資源具有多種屬性，您可以自訂。\
大多數屬性沒有主要用途，主要用於函式庫篩選器，雖然少數屬性會影響檔案大小。

| 名稱 | 說明 |
| :-- | :-- |
| **識別碼** | 用於參考套件中的點陣圖資源，必須是唯一的。 |
| **檔案路徑** | 資源所參考的點陣圖在磁碟上的路徑。 |
| **描述** | 此資源在資源的「總管[&#128279;](../../interface/the-explorer-window/the-explorer-window.md)」與[「資料庫](../../interface/the-library/the-library.md)」工具提示中所顯示的描述。 |
| **類別** | 用於[整理與整理圖書館](../../interface/the-library/the-library.md)中的[資源](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。 |
| **標籤** | 用於[整理與整理圖書館](../../interface/the-library/the-library.md)中的[資源](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。 |
| **作者** | 用於[整理與整理圖書館](../../interface/the-library/the-library.md)中的[資源](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。 |
| **作者網址** | 用於[整理與整理圖書館](../../interface/the-library/the-library.md)中的[資源](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。 |
| **標籤** | 用於[整理與整理圖書館](../../interface/the-library/the-library.md)中的[資源](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。 |
| **使用者資料** | 可選的額外資料，不用於點陣圖。 |
| **在圖書館中顯示** | 決定是否應在資料庫檢視中 [隱藏點陣圖。](../../interface/the-library/the-library.md) |
| **點陣圖格式** | 不管是 Raw 還是 JPEG，對 SBSAR 檔案大小都有很大影響。 請參閱我們的 [檔案大小減少指南](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) 以了解更多資訊。 |
| **點陣圖壓縮品質** | 只對 JPEG 壓縮產生影響，決定品質與檔案大小的平衡。 |


## 來自 Photoshop 和 Illustrator 檔案的點陣圖資源

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![psd-filetype-icon.png](bitmap-resource.resources/psd-filetype-icon.png){width="64"}
![ai-filetype-icon.png](bitmap-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Adobe Photoshop （`.psd`） 和 Adobe Illustrator （`.ai`） 檔案可以匯入到 Designer 中。 這些檔案中包含的圖層與畫板會被擷取並轉換為點陣圖資源。

在專屬頁面了解更多：
* [匯入 Photoshop 檔案](../psd-resource/psd-resource.md)
* [匯入 Illustrator 檔案](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
