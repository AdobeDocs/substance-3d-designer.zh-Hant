---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/technical-issues/parameters-not-working-as-expected.html"
breadcrumb-title: ""
description: 排除 Substance 圖形參數未如預期運作的問題並尋找解決方案。
helpx_creative_field: ""
helpx_description: Designer > Technical issues > Parameters not working as expected
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 參數未如預期運作
user-guide-description: ""
user-guide-title: ""
source-git-commit: e704973ca22166966ce2b9036f60f7770be4dbed
workflow-type: tm+mt
source-wordcount: '295'
ht-degree: 0%
---

# 參數未如預期運作

本頁列出 Substance 3D Designer 參數無法如預期運作的常見原因，並提供每種疑難排解步驟。

## 參數在預覽模式及已發佈的 Substance 3D 資產（SBSAR）中無法運作

![（錯誤）](parameters-not-working-as-expected.resources/error.svg)<b>問題</b>

在使用 [Designer 的預覽模式](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)時，或從該圖表發佈[&#128279;](../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)的 Substance 3D 資產（SBSAR）參數清單中，部分已暴露的圖形參數未&#x200B;*被列出*。

![（勾選）](parameters-not-working-as-expected.resources/check.svg)<b>建議步驟</b>

缺失的參數很可能[是靜態參數](../../learning-tutorials/essentials/glossary/glossary.md#s)，圖&#x200B;*在處理*&#x200B;完成&#x200B;*後無法即時編輯——也就是說，這些參數無法即時編輯*&#x200B;以快速且有效地執行演算法。每次圖表被 *編輯* 或 *發佈*&#x200B;時，Designer 都會進行烹煮。 受此類限制影響的參數列於[本文件「暴露參數](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)」頁面的限制[&#128279;](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)部分。

因此，靜態參數在 Designer 中可見且可編輯，但在已發佈的 Substance 3D 資產中則隱藏&#x200B;**。您可以在發佈到 Substance 3D 資產之前，使用 [預覽模式](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) 查看這些限制的生效情況。

以下是靜態參數列表：

| 節點 | 參數 |
|:---------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------|
| 所有節點 | 平鋪模式，像素比例 |
| [制服顏色](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md) | 色彩模式 |
| [像素處理器](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md) | 色彩模式 |
| [混合](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md) | 混合模式 Alpha 混合 裁切區域 |
| [FX-Map](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md) | 混合模式 |
| [象限](../../function-graphs/fxmaps/the-quadrant-node/the-quadrant-node.md) | 圖案輸入影像 透明影像輸入影像濾波 |

## 套用至參數的 Substance 函數圖表結果錯誤

![（錯誤）](parameters-not-working-as-expected.resources/error.svg)<b>問題</b>

套用在節點參數上的 Substance 函數圖，當使用負整數&#x200B;*時*，不會輸出預期值。

![（勾選）](parameters-not-working-as-expected.resources/check.svg)<b>建議步驟</b>

負整數目前尚未得到適當支援。 作為一個變通方法，可以在 Integer2[&#128279;](../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/constant-nodes/constant-nodes.md) 值中使用負整數值，再用 [Swizzle Integer](../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/vector-and-swizzle-nodes/vector-and-swizzle-nodes.md) 節點將其擷取。
