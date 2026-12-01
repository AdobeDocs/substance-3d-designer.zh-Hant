---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/working-with-3d-scenes/extracting-materials-values-and-textures.html"
breadcrumb-title: ""
description: 從 3D 場景擷取材質屬性，用於 Substance 圖表中的材質建立工作流程。
helpx_creative_field: ""
helpx_description: Designer > Working with 3D scenes > Extracting materials values and textures
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 擷取材質、數值與紋理
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '853'
ht-degree: 0%
---

# 擷取材質、數值與紋理

材料的特性可以被擷取出來，用於 Substance 圖表。

## 來自材質的新圖表

「從材質輸入建立圖表」動作會建立一個新的 Substance 圖表，包含材質所使用的所有材質材質

使用此動作時會發生幾件事：

* 在所選位置建立以材料命名的物質圖。
* 每個材質使用的材質都會建立一個 [點陣圖資源](../../../../resources/bitmap-resource/bitmap-resource.md) ，並放置在以材質命名的資料夾中，位於「資源」資料夾下方。
* 在圖表中， [為每個位圖資源建立點陣](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) 圖節點，並自動連接到 [材料屬性後使用貼圖設定的輸出](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) 節點。
* 如果同一材質的每個通道都用來驅動不同的材質屬性（稱為[通道封裝](../../../essentials/glossary/glossary.md#c) [），系統會自動加入灰階轉換](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/grayscale-conversion/grayscale-conversion.md)節點以選擇適當的通道。
* 圖表會自動與材質連結，其外觀在你對圖表進行編輯之前不會改變。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![從紋理輸入建立圖表 - 在「3D 檢視」視窗](extracting-materials-values-and-textures.resources/createGraphFromTexturesActionViewport.png "中的動作 從紋理輸入建立圖表 - 在「3D 檢視」視窗中的動作"){zoomable="yes"}

*3D 檢視視窗中的動作*

</td>
<td style="border: 0;" valign="top">

![從材質輸入建立圖表 - 在「材質」選單](extracting-materials-values-and-textures.resources/createGraphFromTexturesActionMaterials.png "中的動作 從材質輸入建立圖表 - 在「材質」選單中的動作"){zoomable="yes"}

*材料選單中的動作*

</td>
<td style="border: 0;" valign="top">

![從紋理輸入建立圖表 - 在「屬性」停靠](extracting-materials-values-and-textures.resources/createGraphFromTexturesActionProps.png "中的動作從貼圖輸入建立圖表 - 在「屬性」停靠中的動作"){zoomable="yes"}

*屬性停靠中的動作*

</td>
</tr>
</table>

![由材質貼圖](extracting-materials-values-and-textures.resources/createGraphFromTexturesResult.png "建立圖表的結果 從材質貼圖建立的結果"){zoomable="yes"}

*從材質貼圖建立的圖形結果*

+++示範
![從紋理輸入建立圖表 - 示範](extracting-materials-values-and-textures.resources/createGraphFromTextures.gif "從紋理輸入建立圖表 - 示範"){zoomable="yes"}



+++

>[!TIP]
>
> 您可以將游標放在物件上，然後按 <b>Shift+LMB</b> 選取，即可在 3D 檢視視窗中快速且直接存取此動作。 然後點擊 RMB 以進入承載該動作的情境選單。

>[!NOTE]
>
> 對於使用內 *嵌紋理* 的格式（例如：USDZ），紋理需要先解壓並複製到磁碟上。 這會產生額外步驟，選擇要擷取材質的位置。

## 擷取紋理

「將紋理擷取到圖形」動作會在現有圖形中為材質所使用的紋理建立一個新的點陣圖節點。

使用此動作時會發生幾件事：

* [為材質所使用的材質建立一個點陣圖資源](../../../../resources/bitmap-resource/bitmap-resource.md)，並放置在以材質命名的資料夾中，位於「資源」資料夾下方。
* 在所選圖表中，會為該位圖資源建立一個 [點陣](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) 圖節點，並自動連接到 [使用該材質屬性設定的輸出](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) 節點。

如果圖形中已&#x200B;*為材料屬性*&#x200B;設定的輸出，則&#x200B;*不會建立*&#x200B;節點，僅執行點陣圖資源的建立。

例如：將「Base Color」屬性的紋理擷取到已設定為「Base Color」的輸出節點的圖形上，該圖形中將不會產生任何節點。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![將紋理擷取到圖表 - 屬性停靠](extracting-materials-values-and-textures.resources/extractTextureAction.png "中的動作擷取貼圖到圖表 - 在屬性停靠中的動作"){zoomable="yes"}

在屬性停靠中對材料屬性的動作

</td>
<td style="border: 0;" valign="top">

![將紋理擷取到圖表 - 「選擇目標圖表」對話框](extracting-materials-values-and-textures.resources/extractSelectGraph.png "將材質擷取到圖表 - 「選取目標圖表」對話框"){zoomable="yes"}

「選擇目的地圖表」對話框

</td>
<td style="border: 0;" valign="top">



</td>
</tr>
</table>

![紋理擷取](extracting-materials-values-and-textures.resources/extractTextureResult.png "結果 紋理擷取結果"){zoomable="yes"}

紋理擷取的結果

+++示範
![擷取貼圖至圖表 - 示範](extracting-materials-values-and-textures.resources/extractTextureToGraph.gif "將貼圖擷取貼圖 - 示範"){zoomable="yes"}



+++

「將材質擷取為資源」動作只會為材質所用材質建立一個點陣圖資源，並將其放入以材質命名的資料夾中，位於「資源」資料夾下。

>[!NOTE]
>
> 對於使用內 *嵌紋理* 的格式（例如：USDZ），必須將紋理解壓並複製到磁碟上。 這會產生額外步驟，選擇要擷取材質的位置。

## 擷取值

「將值擷取到圖表」動作會在現有圖中為某個材料屬性值建立新的 [值處理器](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) 節點。

使用此動作時會發生幾件事：

* 在所選圖表中， [會為該屬性建立一個值處理器](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) 節點，並自動連接到 [該材質屬性之後設定的輸出](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) 節點。
* 在 Value 處理器節點的 [Substance 函數圖](../../../../function-graphs/function-graphs.md)中， [會建立一個與值型別相符的常數節點](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/constant-nodes/constant-nodes.md) ，並將其設定為擷取出來的值作為圖的輸出。

如果圖形中已&#x200B;*設定為材質屬性*&#x200B;的輸出，則&#x200B;*不會建立*&#x200B;節點。

例如：將「各向異性水準」屬性的值抽取到已設定為「各向異性水準」的輸出節點的圖中，該圖中將不會產生任何節點。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![將數值擷取到圖表 - 屬性停靠](extracting-materials-values-and-textures.resources/extractValueAction.png "中的動作擷取到圖表的值 - 在屬性停靠中的操作"){zoomable="yes"}

在屬性停靠中對材料屬性的動作

</td>
<td style="border: 0;" valign="top">

![擷取數值至圖表 - 「選擇目標圖表」對話方塊](extracting-materials-values-and-textures.resources/extractSelectGraph.png "擷取數值至圖表 - 「選擇目標圖表」對話框"){zoomable="yes"}

「選擇目的地圖表」對話框

</td>
<td style="border: 0;" valign="top">

![擷取數值至圖形 - 值處理器節點函數](extracting-materials-values-and-textures.resources/extractValueResult2.png "中的常數節點擷取至圖形 - 值處理器節點函數中的常數節點"){zoomable="yes"}

值處理器節點函數中的常數節點

</td>
</tr>
</table>

![價值擷取](extracting-materials-values-and-textures.resources/extractValueResult.png "結果 價值擷取結果"){zoomable="yes"}

數值提取結果

+++示範
![擷取圖表值 - 示範](extracting-materials-values-and-textures.resources/extractValueToGraph.gif "擷取圖表值 - 示範"){zoomable="yes"}



+++
