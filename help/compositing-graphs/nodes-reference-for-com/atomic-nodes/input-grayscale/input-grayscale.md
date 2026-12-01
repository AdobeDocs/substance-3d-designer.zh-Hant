---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/input-grayscale.html"
breadcrumb-title: ""
description: 使用輸入灰階節點為 Substance 圖表建立灰階輸入參數，供使用者公開並調整。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Input grayscale
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 輸入灰階
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '804'
ht-degree: 0%
---

# 輸入灰階

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：輸入灰階](../atomic-nodes.resources/comp_inputgrayscale.png "原子節點：輸入灰階"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

## 說明

輸入節點是一種特殊類型的節點，會在你的圖中建立動態插槽，允許在圖譜在其他情境中使用後，任何輸入都能被連接起來。

與 [輸出節點](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)不同，您必須明確放置顏色、灰階或值輸入。 無法自行建立「中立」輸入，並根據連接的元件改變類型。

輸入節點不如輸出節點[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)重要：你可以擁有完美運作且先進的圖形，不需要輸入。輸入僅在您希望以外部輸入為基礎來建立圖形或節點實例的結果時使用，例如在為 Substance 3D Painter 建立 [實例](../../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) 或 [濾鏡](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/effects/filter) 時。

另見： [輸入顏色](../input-color/input-color.md)、 [輸入值](../input-value/input-value.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="input-grayscale.resources/input-grayscale-tooltip.gif" alt="輸入灰階工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

## 參數

預設情況下，若未插入任何電源，輸入顏色或灰階會回傳黑色。 您可以設定不同的預設值，或將現有[的點陣資源](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md) [從資源管理器](../../../../interface/the-explorer-window/the-explorer-window.md)拖曳到圖表中的輸入節點，以預覽欄位中的資料。這只適用於色彩和灰階輸入。 預設值在其他情境中使用時會持久，預覽點陣圖在其他處會被丟棄。

如果你想在另一個圖的輸出中看到它，你必須將該圖匯出成點陣圖，以符合上述方法，或使用「情境內」編輯。

|  |  |
| --- | --- |
| <b>PKG 資源路徑</b> *String* | 指向一個自訂的點陣圖資源以進行預覽。 |
| <b>預設值</b> *顏色/灰階/數值* | 如果這個插槽沒有連接任何東西，則允許你使用非黑色以外的預設輸入值。 |

## 屬性

|  |  |
| --- | --- |
| <b>識別碼</b> *String* | 唯一必須且獨特的屬性。 無法包含空格。 如果沒有設定標籤，這個方法用於標記輸入，以及區分不同輸出。 不要只把這些設定放在「input\_1」！ |
| <b>描述</b> *String* | 設計師函式庫與畫家書架中使用的可選描述。 |
| <b>標籤</b> *String* | UI 標籤用於 Designer 和 Painter UI 中漂亮的標籤。 可以包含空格。 建議設定名稱類似識別碼，只是用空格鍵代替底線。 |
| <b>使用者資料</b> *String* | 額外的可選使用者資料，可用於特定篩選操作，基本上是一個通配字元、自訂資料欄位。 |
| <b>團體</b> *String* | 群組屬性用於將 Designer [連結建立模式](../../../../interface/the-graph-view/link-creation-modes/link-creation-modes.md)中的輸入群組在一起。 具有相同（區分大小寫）群組屬性的輸入，將在緊湊材料模式下以單一連接方式呈現。 |

## 繼承

<table>
<tr style="border: 0;">
<td style="border: 0; vertical-align: top">

當存在多個輸入時，你需要注意圖形如何 [從這些輸入繼承其基礎參數](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 。\
基本參數包括 <b>輸出大小</b>、 <b>輸出格式</b> 及 <b>平鋪模式</b>等。

輸入可以定義為 [主要輸入](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)。 此輸入將驅動所有設定 *為相對於父*&#x200B;繼承方法的輸入屬性。 這是輸入節點預設&#x200B;*設定的繼承方法*。

</td>
<td width="25%" style="border: 0;" valign="top">

![Substance 圖中的主要輸入](input-grayscale.resources/node-primary-input.png)

</td>
</tr>
</table>

您可以點擊 *該節點上的 RMB* ，並在情境選單中選擇「 <b>設為主要輸入」選項，將輸入節點設為圖形的主輸入</b> 。\
節點的主輸入會在連接器&#x200B;*上以*&#x200B;一個小黑點標示（在本節旁範例中以紅色圈圈標示）。

或者，任何設定為 *「相對於輸入* 繼承」方法的輸入，都會繼承其所連接節點的屬性， *無論* 主輸入為何。

最後，您可以將某個屬性的繼承方法 *設為 Absolute*，來覆寫其任何值。

>[!TIP]
>
> 欲了解更多關於繼承的資訊，請前往 [本文件中的「實體繼承圖表」](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 頁面。

>[!IMPORTANT]
>
> *Substance 3D 資產（SBSAR）[&#128279;](../../../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)不支援*輸入節點&#x200B;*的相對於輸入*&#x200B;繼承方法。在發佈套件前，請將所有輸入節點的繼承方法設為 *相對於父* 節點。

## 整合屬性

輸入不會直接傳送到 3D 視圖，但其使用屬性會被 [Substance 3D Painter](https://experienceleague.adobe.com/zh-hant/docs/substance-3d-painter/using/home) 用來自動填補特定地圖（多用於 [濾鏡](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/effects/filter)系統）。

此外，使用屬性也會用於 [連結建立模式](../../../../interface/the-graph-view/link-creation-modes/link-creation-modes.md)，以匹配正確的輸入與輸出插槽。

<b>用途</b>

|  |  |
| --- | --- |
| <b>組件</b> *String* | 這決定了最終輸入中實際包含哪些聲道。 這是舊有設定，現在已不再被整合和圖形使用。 |
| <b>用途</b> *String* | 為此輸入定義一種型別或用法。 它指示其他節點應該如何連接這個輸入...... |
| <b>色彩空間</b> *String* | 設定此輸入應解讀的色彩空間。 |
