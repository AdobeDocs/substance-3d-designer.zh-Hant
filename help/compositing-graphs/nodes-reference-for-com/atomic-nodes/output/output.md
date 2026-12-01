---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/output.html"
breadcrumb-title: ""
description: ""
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Output
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 輸出
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '793'
ht-degree: 0%
---

# 輸出

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：輸出](../atomic-nodes.resources/comp_output.png "原子節點：輸出"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

輸出節點指定 <b>一個實體圖的結果</b> ，若其中存在多個輸出節點，則指定其結果之一。

連接至圖形輸出節點的影像或值，會由代表該圖形的任何 [實例節點](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 輸出，並可 [匯出為圖形輸出](../../../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md)。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="output.resources/output-tooltip.gif" alt="輸出工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

同樣地，當已發佈的 [SBSAR 檔案](../../../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md) 包含此圖表時，該檔案即可在任何使用該檔案的整合或外掛中輸出該影像。

它有一個單一輸入槽，且不分類型，也就是說它會跟著與之連結的資料型別對應自己打字。

它沒有參數，而是一些屬性，對於正確標示輸出並使其用於預期用途非常重要。

每個 Substance 圖必須至少有一個&#x200B;**&#x200B;輸出節點。若不存在輸出，圖無法回傳實際結果，並 [會觸發警告](../../../../technical-issues/warnings-and-errors/warnings-and-errors.md) 。

## 屬性

|                             |                                                                                                                                                                                                                                                                                                                                      |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <b>識別碼</b> *String* | 輸出的唯一識別碼。 此屬性不能留空，且不得包含特殊字元或空格。   識別碼用於節點標籤，且「Label」屬性留空。 它也可能用來命名 [匯出的材質](../../../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md)。 |
| <b>描述</b> *String* | 作為輸出工具提示的可選說明是 Substance 圖表。 |
| <b>標籤</b> *String* | 此標籤用於輸出節點，以及代表此圖的實例節點[&#128279;](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)中對應的連接器。標籤可能包含空格和特殊字元。 |
| <b>使用者資料</b> *String* | 可用於特定篩選操作的選用元資料。 [Substance 3D Painter](https://www.adobe.com/tw/products/substance3d/apps/painter.html) 利用這些資料來 [驅動部分功能](https://experienceleague.adobe.com/zh-hant/docs/substance-3d-painter/using/content/creating-custom-effects/user-data)。 |
| <b>團體</b> *String* | 用於將輸出群組在一起的屬性，適用於 Designer [的連結建立模式](../../../../interface/the-graph-view/link-creation-modes/link-creation-modes.md)。   具有相同「群組」屬性的輸出在「Compact Material」連結建立模式中會以單一連線呈現。 |

## 整合屬性

這些屬性是供整合/外掛使用，這些外掛會消耗已發佈的 SBSAR 檔案[&#128279;](../../../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)中的圖表。

因此，它們對點陣圖匯出[&#128279;](../../../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md)的格式沒有影響。此外，Designer 中僅 <b>使用 Usage</b> 屬性，詳情請見下方。

+++ 使用情況

|                             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <b>組件</b> *String* | 用於將部分紋理通道映射到 AxF 工作流程中對應的 SVBRDF 著色器輸入。 |
| <b>用途</b> *String* | 定義輸出節點的類型與用途。 此特性非常重要，因為它驅動：<ul data-preserve-html="true"> <li data-preserve-html="true">使用某些[連結建立模式](../../../../interface/the-graph-view/link-creation-modes/link-creation-modes.md)時，Substance 圖中節點的連接 </li> <li data-preserve-html="true">在 3D 檢視中將貼圖與著色器連結（見下文：「[關於在 3D 檢視](#about-the-role-of-usages-in-the-3d-view)中使用方式的角色」）</li> <li data-preserve-html="true">在整合/外掛中將材質與材質連結</li> </ul> |
| <b>色彩空間</b> *String* | 設定此輸出應解讀的色彩空間。 被其他應用程式中的某些整合使用，對 Designer 則不影響。 |

+++

### 關於 3D 檢視中使用方式的角色

由於圖形輸出通常是特定材質通道的最終結果，因此可以自動將輸出傳送到用於 3D 視圖的著色器中對應的取樣器。

事實上，若 <b>輸出的 Usage</b> 屬性 *與 3D 檢視中的取樣器使用情況* 相符，將會連接到該取樣器。 例如，具有 `basecolor` 使用量的輸出會連接到 `basecolor` 3D 檢視著色器的取樣器。 （了解更多： [&#x200B; 以 3D 視圖](../../../../interface/3d-view/3d-view.md#view-data-in-3d-view)檢視資料）

在圖表檢視[&#128279;](../../../../interface/the-graph-view/the-graph-view.md)中的空白區域點選右鍵，並在情境選單中選擇「<b>在 3D 檢視</b>中檢視輸出」選項，以將所有輸出連接到具有&#x200B;*相同使用*&#x200B;情況的 3D 檢視取樣器。

>[!IMPORTANT]
>
> 例如，如果依順序設定多個使用值，例如將使用分配給已封裝材質中的頻道，則只有 *清單中第一個使用* 會連接到 3D 檢視。 這是已知的限制。

## 預設輸出

當一個圖表有多個輸出時，可以將其中一個設定為該圖表的預設輸出。 此說明應用於下列作業的輸出：

* 代表該圖形的任一個實例節點的縮圖
* 在 2D 檢視中檢視這些實例節點
* 該圖的縮圖在圖書館中（點此[&#128279;](../../../../interface/preferences-window/project-settings/project-settings.md)了解如何新增自己的資源）

此功能允許您將圖形輸出以任意順序排列，與圖形作為節點的視覺化方式無關。

若要將輸出節點設定為圖形的預設輸出：

* 在輸出節點上按右鍵，並在快顯選單中選擇「設為預設輸出」動作。
* 在輸出節點的屬性中，使用「屬性」區段標題中的「設為預設」按鈕。

以下是設定預設輸出前後的實例節點範例：

<table>
  <tr style="border: 0">
    <td style="border: 0">
      <img src="output.resources/defaultouput2.png" alt="defaultouput2">
      <br><i>之前</i>
    </td>
    <td style="border: 0">
      <img src="output.resources/defaultouput1.png" alt="defaultout1">
      <br><i>之後</i>
    </td>
  </tr>
</table>
