---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/svg.html"
breadcrumb-title: ""
description: 使用 SVG 節點匯入並渲染 SVG 向量圖形作為材質，以建立可縮放的圖形元素。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > SVG
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: SVG
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '425'
ht-degree: 0%
---

# SVG

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：SVG](../atomic-nodes.resources/comp_svg.png "原子節點：SVG"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

將 [SVG 影像](../../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) 渲染為點陣圖。 換句話說，就是將向量形狀映射到像素。

建立此節點有幾種方式，且所有方式都需要你了解[連結與匯入資源](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)之間的差異。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="svg.resources/svg-tooltip.gif" alt="SVG 工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

你可以從頭建立節點，或是將 SVG 檔案放入圖表檢視中。


>[!TIP]
>
> 產生或匯入的 SVG 影像可以使用 2D 檢視[&#128279;](../../../../interface/2d-view/2d-view.md)停靠區中的[向量編輯工具](../../../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)進行編輯。

>[!IMPORTANT]
>
> 此節點依賴外部資源，因此在操作時需注意幾點：
> 
> * SVG 節點可以回傳顏色或灰階，但預設為顏色，即使資源是灰階向量。 這會影響圖表的效能與複雜度，因此如有需要，請務必切換到「灰階」 [色彩模式](#parameters) 。
> * 刪除 SVG 節點並不會[刪除套件](../../../../learning-tutorials/essentials/glossary/glossary.md#p)中的 [SVG 資源](../../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)，您必須在檔案管理器[&#128279;](../../../../interface/the-explorer-window/the-explorer-window.md)中手動操作。
> * SVG 形狀會被 [鑲](../../../../learning-tutorials/essentials/glossary/glossary.md#t) 嵌成幾何/多邊形，然後 *光柵化* ，以便在 Substance 圖形中作為點陣圖使用。 用於這些運算的技術不支援多種向量屬性，例如輪廓。 在這裡了解更多關於這些限制的[&#128279;](../../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)資訊。

>[!WARNING]
>
> SVG 形狀會被 [鑲](../../../../learning-tutorials/essentials/glossary/glossary.md#t) 嵌成幾何/多邊形，然後 *光柵化* ，以便在 Substance 圖形中作為點陣圖使用。
> 
> 用於這些運算的技術不支援多種向量屬性，例如輪廓。
> 
> 在這裡了解更多關於這些限制的[&#128279;](../../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)資訊。


## 參數

|  |  |
| --- | --- |
| <b>色彩模式</b> *布林* | 決定節點的輸出類型，要以彩色或灰階回傳。 |
| <b>背景顏色</b> *色彩/灰階* | 設定輸出影像的背景顏色，或用於未被向量形狀覆蓋的區域。   *當「背景[&#128279;](#inputs)」輸入連接時，會被覆寫。* |
| <b>PKG 資源路徑</b> *String* | 節點所參考的 SVG 資源[&#128279;](../../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)路徑[。建議不要手動輸入，而是從資源總管複製資源貼到參數文字欄位，或直接從總管](../../../../interface/the-explorer-window/the-explorer-window.md)拖放點陣圖資源到圖表中的 SVG 節點。 |

## 向量編輯工具

向量形狀可以在 Designer 中進行編輯。 在此區[&#128279;](../../../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)段中進一步了解編輯工具。

## 輸入連接器

|  |  |
| --- | --- |
| <b>背景</b> *灰階/色彩 PRIMARY（原色）* | 設定輸出影像的背景顏色，或用於未被向量形狀覆蓋的區域。   *連接時會覆寫「[背景顏色](#parameters)」參數。* |


## 範例

*即將推出。*
