---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/best-practices/performance-optimization-guidelines.html"
breadcrumb-title: ""
description: 了解 Substance 3D Designer 的效能優化指南，以提升圖形效能並縮短處理時間。
helpx_creative_field: ""
helpx_description: Designer > Best Practices > Performance optimization guidelines
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 效能優化指引
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '1055'
ht-degree: 0%
---

# 效能優化指引

## 實質圖表

你的 [Substance 圖表](../../../../compositing-graphs/substance-compositing-graphs.md) 越複雜，渲染它們所需的運算能力就越大。 你應該試 <b>著在複雜度和渲染速度</b>之間取得平衡。\
如果你要在即時圖形應用程式中使用它們，例如遊戲，這點尤其&#x200B;**&#x200B;重要。

一般來說，暴露自訂參數且可在執行時修改的節點， <b>應盡可能放置在圖表</b>末端。

這是因為每個節點的輸出在可能的情況下都會被快取。 因此，可調整節點的位置越高，每當這些暴露參數被修改時，需要處理的輸出就會越多。 如果你的暴露節點接近圖的末端，只需要重新計算它與輸出節點之間的少數節點。

例如，若在圖表開頭調整均勻顏色，以下所有節點都會重新計算。 如果你調整放在輸出前的 HSL 節點，只有這個節點會被重新計算，大幅提升圖形的效能。

請仔細記下以下指引：

### 一般效能相關設定

+++  GPU 引擎比 CPU 引擎快很多


除非你用的是不支援（內建）顯示卡，否則建議使用 GPU Substance 引擎（用 Hotkey F9 更換）。

+++ 

+++ 切換圖的父解析度速度較慢

它會重新計算圖表、快取以及所有縮圖。 最好使用[<b>匯出對話框](../../../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md)中的批次</b>標籤，這樣可以避免繁複且不必要的重新計算（例如匯出到 8192 解析度時）。

+++ 

+++ 在極端情況下，可能需要增加記憶體快取容量

應用程式 [會限制影像快取所能使用的](../../../../interface/preferences-window/preferences-window.md) RAM 容量，但你可以小心地覆蓋或增加這個限制。

+++ 

### 圖優化

+++ 要特別注意節點解析和繼承！

過高的數值會嚴重影響效能，因此請考慮材料可能如何使用，以及是否能減少所需資料量。

我們建議您進一步[了解 Substance 圖表](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)中的節點解析度（輸出大小）[&#128279;](../../../../compositing-graphs/output-size/output-size.md)與繼承。

+++ 

+++ 當不需要顏色時，請使用灰階

色彩作業所需的時間是灰階作業的四倍。 也盡量減少彩色與灰階之間的字體轉換。

+++ 

+++ 當不需要 16 位元時，請使用 8 位元

Substance 引擎的 CPU 版本（SSE2） *實際上並不* 支援 16 位元色彩或 8 位元灰階。 GPU 引擎支援 8/16 位元的四種組合以及灰階/彩色。 *目前，Unity 和 Unreal Engine 的外掛*&#x200B;程式中只有 CPU 引擎被使用。

+++ 

+++ 盡可能將節點輸出大小最小化

有時候，縮減部分節點不會影響最終結果，但會影響效能。 例如，將統一色彩節點設定為與文件輸出大小相同的是沒有意義的：統一色彩應設為絕對 [16px x 16px]，後續節點則設為相對於母色。 一般來說，這個技巧對低頻影像（如Perlin雜訊）效果良好。

+++ 

+++ 請勿使用小於 16*16 像素的影像

這會降低渲染效能。

+++ 

+++ 使用混合節點時，請在不需要時停用 Alpha 混合

這相當於整張灰階影像的影像處理，完全可以避免。

+++ 

+++ 有些雜訊產生器會受到繪製圖案數量的影響

例如， [方塊產生](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/tile-generator/tile-generator.md) 器節點隨著你加入的圖案越多，處理速度會變慢。

+++ 

+++ 有些噪音會受到比例因子的影響

這個因素實際上會帶來更多圖案。 受影響的節點包括噪音、細胞圖案等。如果你需要白噪音模式，請不要使用比例值非常高的噪音，改用 [白噪音](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/noises/white-noise/white-noise.md) 或 [White Noise Fast](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/noises/white-noise-fast/white-noise-fast.md) 節點。

+++ 

+++ 相反地，也有一些非常快速的雜訊產生器

這些包括 [快速](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/noises/white-noise-fast/white-noise-fast.md)白噪音、 [分形和基底](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/noises/fractal-sum-base/fractal-sum-base.md)噪聲，以及 [各向異性雜訊](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/noises/anisotropic-noise/anisotropic-noise.md)。

+++ 

+++ 在某些情況下，使用大量影像取樣功能時要特別小心

功能皆在 CPU 引擎上執行，像素處理器[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)除外[。如果你在 Value Processors](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) 或 [FX-Maps](../../../../function-graphs/fxmaps/fxmaps.md) 裡做大量影像取樣（改變$pos座標），就會在 VRAM 和 CPU 記憶體之間頻繁切換，導致效能延遲。

+++ 

### 針對行動裝置使用的優化

+++ 不建議使用 Warps 和 FX-Maps

它們對效能消耗非常高。

+++ 

+++ 避免模糊節點

改用縮小比例的轉換。

+++ 

+++ 盡可能使用灰階工作

在圖表結束時切換到色彩模式。

+++ 

+++ 盡可能在輸出間共享節點

這在高解析度與高位元深度下是顯著的記憶體節省，且能明顯縮短整體圖計算時間。

+++ 

### 嵌入點陣圖的尺寸優化

[位圖](../../../../resources/bitmap-resource/bitmap-resource.md) [的輸出大小](../../../../compositing-graphs/output-size/output-size.md) [預設設為「絕對」。](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)這表示如果點陣圖透過節點鏈連接到輸出，最終輸出就會被強制為嵌入位圖的大小。\
你在位圖後面插入的節點，其輸出大小會設定為[「相對於輸入」。](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)這表示節點也會固有位圖大小，並將這個大小沿節點鏈傳遞至輸出端。 要修正這個問題，你需要把位圖後面的節點設定為「相對於父[&#128279;](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)大小」。

如果圖表設定為動態解析度，您可以將嵌入點陣圖的輸出大小改為相對於父尺寸。\
這樣位圖大小會根據父圖改變，避免圖形處理比所需解析度更高的位圖。

>[!WARNING]
>
> 將點陣[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)圖節點設[&#128279;](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)為「相對於父節點」並將[圖表發佈](../../../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)到Substance 3D資產（SBSAR），將儲存點陣圖的解析度&#x200B;**為256x256**，而非原始大小。建議改為將位圖節點[輸出大小](../../../../compositing-graphs/output-size/output-size.md)的繼承方法維持為「絕對」，並在位圖節點後方使用[設定為「相對於父」的轉換二維](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md)節點......

![嵌入式點陣圖優化 1](performance-optimization-guidelines.resources/input-1.jpg "嵌入式點陣圖優化 1")

![嵌入式點陣圖優化 2](performance-optimization-guidelines.resources/relativetoparent.jpg "嵌入式點陣圖優化 2")

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

此外，建議將點陣圖資源格式設為 Jpeg，以減少已發佈 Substance 3D 資產（SBSAR）的大小。

</td>
<td style="border: 0;" valign="top">

![嵌入式點陣圖優化 3](performance-optimization-guidelines.resources/format.jpg "嵌入式點陣圖優化 3")

</td>
</tr>
</table>
