---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/best-practices/filesize-reduction-guidelines.html"
breadcrumb-title: ""
description: 了解減少 Substance 圖形檔案大小的指引，以優化效能與儲存需求。
helpx_creative_field: ""
helpx_description: Designer > Best Practices > Filesize Reduction Guidelines
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 檔案大小減少指引
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '826'
ht-degree: 0%
---

# 概觀

在某些情況下，Substance 3D 資產（SBSAR）[&#128279;](../../../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)的總檔案大小可能是一個重要因素。本頁涵蓋幾個在嘗試減小檔案大小時需注意的重要領域與設定。

檔案大小主要由 [嵌入的點陣圖決定。](../../../../resources/bitmap-resource/bitmap-resource.md) 這些檔案會連結、嵌入或烘焙，並作為資源加入  [Substance 3D Designer](https://www.adobe.com/tw/products/substance3d-designer.html) 檔案（SBS）。 只有在圖形中使用，也就是直接或透過節點鏈連接到輸出的點陣圖，才會發佈在 Substance 3D 資產中。 在 Substance 3D 檔案中，點陣圖對檔案大小沒有影響，因為所有點陣圖資源仍儲存在檔案外部。

>[!IMPORTANT]
>
> 請確保所有 Bitmap[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) 節點的輸出大小[&#128279;](../../../../compositing-graphs/output-size/output-size.md)屬性都設定為 *Absolute [* 繼承方法](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)。若非如此，其參考 [的 Bitmap 資源](../../../../resources/bitmap-resource/bitmap-resource.md) 會在已發佈的 Substance 3D 資產檔案中以預設的 256\*256 解析度儲存，這會影響*&#x200B;一個或多個輸出的品質* 。

## 檔案大小因子

影響 SBSAR 總檔案大小的因素有幾種不同。 以下列出這些內容，並附有簡短說明。

+++解決方法
顯然影響很大。 請盡量使用最小解析度，並記得您可能也希望 Substance 檔案能支援高解析度。 你可以使用標準的解析度遮罩技巧，讓較小的位圖看起來更大。

*可在：外部軟體中找到，或在 Designer 中匯入/重新匯出點陣圖。*

+++

+++檔案色彩模式
在匯出前於影像編輯器設定的色彩模式，在使用 Raw 點陣圖格式時，也會影響檔案大小。 僅灰階的點陣圖比 RGB（A） 影像小。

*可在：外部軟體中找到，或在正確設定 [輸出節點](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) 時，在 Designer 中匯入/重新匯出點陣圖。*

+++

+++檔案格式
圖片的檔案格式會有所不同，但在某些情況下可以忽略。 像 Photoshop 這樣的程式能稍微控制 JPG 壓縮，有時也能提供不錯的折衷方案。

*可在：外部軟體中找到，或在 Designer 中匯入/重新匯出點陣圖。*

+++

+++在圖中的用法
你將點陣圖節點設定為哪種模式，也會影響 Designer 如何壓縮檔案，例如在圖表中使用灰階模式檔案作為色彩點陣圖，檔案會變大。 務必正確設定這些！

*可於：[點陣節點屬性中找到。](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)*

+++

+++封裝中的點陣圖格式
在資源屬性中，你可以選擇「原始」或「Jpeg」壓縮。 這對最終結果可能產生相當大的影響。

*可於：點陣圖資源屬性，透過總管視窗找到。*

+++

+++封裝中的位圖壓縮品質
使用「JPEG」點陣圖格式時，下方滑桿會影響品質與檔案大小。 這個滑桿的表現不太可預測，但 1 通常代表最高品質的 JPG 壓縮，而 0.5 則代表最小的大小。

*可於：點陣圖資源屬性，透過總管視窗找到。*

+++

+++發佈時的壓縮模式
發佈到 SBSAR 時，你可以在「Auto」、「Best」和「None」之間選擇壓縮，如果你使用的是「RAW」點陣圖格式，這些選項會帶來相當大的差異。 這對出口速度也有很大影響。 一般不建議使用「無」，因為它不會提升品質。

*可於：SBSAR 套件的最終發佈設定中找到。*

+++

## 檔案大小比較

下表顯示所有設定彼此之間的影響。 所使用的點陣圖是一張 4096x4096 的產生雜訊影像，從 Photoshop 匯出為 24 位元 TGA 或 JPG，品質為 8。 TGA 也曾以灰階和 RGBA 模式匯出。

圖只是把一個點陣節點連接到單一輸出。 點陣模式依據來源檔案模式設定。

雖然右側表格並非完全確定，但從比較視覺結果與檔案大小時，可得知以下幾點：

* Raw Bitmap + Compression Best 提供最佳品質與可接受的檔案大小。
* 預壓縮的原始檔案在大多數情況下能提供較小的檔案大小，但品質成本較高。
* 檔案大小最小但品質最差的是 JPG 套件格式，品質為 0.5。
* 灰階的檔案大小不一定較小，但在相似設定下，品質會比彩色高。

>[!NOTE]
>
> **JPEG 點陣圖格式**
> 
> 值得注意的是，像法線貼圖、向量貼圖等需要高精度的特殊貼圖，可能不應該設定成 Jpeg 壓縮，因為這會導致更明顯的偽影！

| 來源圖片 | TGA 彩色 | 彩色 JPG | 灰階TGA | 灰階 JPG |
|------------------------------------------------------|-----------|-----------|---------------|---------------|
| <b>原始點陣圖格式</b> 壓縮模式： *無* | 48 MB | 48 MB | 16 MB | 16 MB |
| <b>原始點陣圖格式</b> 壓縮模式： *最佳* | 9.11 MB | 3.37 MB | 5.06 MB | 4.75 MB |
| <b>JPEG 點陣圖格式</b> 壓縮品質： *1* | 5.09 MB | 1.94 MB | 6.30 MB | 2.49 MB |
| <b>JPEG 點陣圖格式</b> 壓縮品質： *0.5* | 231 KB | 230 KB | 626 KB | 569 KB |
| <b>JPEG 點陣圖格式</b> 壓縮品質： *0* | 407 KB | 433 KB | 990 KB | 808 KB |
