---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/manage-parameters.html"
breadcrumb-title: ""
description: 了解如何在 Substance 合成圖表中管理與組織參數，以更好地組織工作流程。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Manage parameters
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 管理參數
user-guide-description: ""
user-guide-title: ""
source-git-commit: 674869263a4c5baf7d33a619299035e974106518
workflow-type: tm+mt
source-wordcount: '709'
ht-degree: 0%
---

# 管理參數

當你需要以除直接調整參數以外的方式控制參數時，Designer 提供數項實用動作以：

* [複製並貼上](#copy-and-paste-parameters) 節點所有參數的值
* 將節點的值或全部參數儲存到 [預設檔案](../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md)，以便日後重複使用
* [公開節點的參數](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) 以使其可存取並連結彼此
* [依據其他參數的數值隱藏或顯示參數](../../compositing-graphs/visible-control-vis/visible-if-control-visibility-of-inputs-outputs-and-parameters.md)
* 使用 [Substance 函數圖](../../function-graphs/function-graphs.md) 來計算參數的值

## 參數動作

可用於管理參數的工具可在以下位置取得：

### 全球行動

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

當節點屬性顯示在屬性停靠欄時，可透過以下章節標題中的「<b>管理參數</b>」選單全域管理節點參數：

* 針對 [原子節點](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)：特定參數
* 針對 [實例節點](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)：實例參數

</td>
<td width="33.33%" style="border: 0;" valign="top">

![全域「管理參數」選單於屬性](manage-parameters.resources/manage-parameters-menu-global.png "中的全域「管理參數」選單在「屬性」中"){zoomable="yes"}

</td>
</tr>
</table>

此選單中的動作會影響 *該區段列出的所有* 參數：

* <b>公開參數：</b> 開啟「批次暴露參數」對話框。 每暴露一個參數，動作會建立一個新的圖形輸入，並自動使用該圖形輸入設定函數。 在此專頁[&#128279;](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)中了解更多關於公開參數的資訊。
* <b>複製參數：</b> 請參閱 [下方「複製與貼上參數](#copy-and-paste-parameters) 」章節。
* <b>貼上參數：</b> 請參閱 [下方「複製與貼上參數](../../compositing-graphs/manage-parameters/manage-parameters.md) 」章節。
* <b>將參數儲存為預設檔：</b> 在此 [專頁](../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md)中進一步了解參數預設。
* <b>從預設檔套用參數：</b> 在此 [專頁](../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md)中進一步了解參數預設。
* <b>全部重設：</b> 將所有參數重設為預設值與範圍。 如果函數被套用到任何參數，則會將其排除。

>[!NOTE]
>
> 某些原子節點無法執行某些動作。 請參閱 [下方原子節點的限制](#atomic-nodes-limitations) 。

### 單一參數動作

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

如果您想管理 *單一* 參數，請使用參數標籤對面的「<b>管理函數</b>」選單。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![本機「管理參數」選單於屬性](manage-parameters.resources/manage-parameters-menu.png "中的本機「管理參數」選單"){zoomable="yes"}

</td>
</tr>
</table>

您可以透過三種方式將 Substance 函數圖[&#128279;](../../function-graphs/the-function-graph/the-function-graph.md)套用到該參數：

* <b>作為新的圖形輸入顯示：</b> 這會建立一個新的圖形輸入，並自動使用該圖形輸入設定函數。 在此專頁[&#128279;](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)中了解更多關於公開參數的資訊。
* <b>空函數：</b> 從零開始撰寫函式。
* <b>常數值：</b>從設定為參數目前值的常數值節點[&#128279;](../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/constant-nodes/constant-nodes.md)開始編輯函數。
* <b>重設：</b> 將參數重設為預設值與範圍。 如果對參數套用了函數，則會駁回該參數。

>[!NOTE]
>
> 複製/貼上與預設檔案動作適用於所有參數，因此無法支援單一參數。

### 節點內容選單

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

上述全域&#x200B;*選單中的*&#x200B;部分參數操作可在節點情境選單中使用。點選節點上的 RMB，然後前往「管理參數」以存取它們。

請注意，複製/貼上動作在此選單中不可用。 你可以在上述節點屬性中找到它們。

以下針對原子節點的限制同樣適用於此選單。

</td>
<td width="50.00%" style="border: 0;" valign="top">

![節點情境選單](manage-parameters.resources/manage-parameters-node-menu.png "中的「管理參數」選單 節點情境選單中的「管理參數」選單"){zoomable="yes"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

## 複製與貼上參數

可以複製來源節點的所有參數值，並貼到目標節點上。 來源節點與目標節點的參數會 <b>根據其識別碼與類型</b>進行匹配。

例如，一個參數「Scale」，其識別碼為「scale」且類型為「Float」，若其識別碼同樣為「scale」且類型為「Float」，則可複製貼到另一個參數「Shape Scale」上。

此功能的運作方式與使用 [參數預設檔](../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md)相同。 事實上，複製到剪貼簿的資料與 SBSPRS 預設檔案中儲存的資料相同，且可貼入任何文字編輯器進行檢視與編輯。

</td>
<td style="border: 0;" valign="top">

![複製與貼上參數](manage-parameters.resources/copy-paste-parameters.gif "複製與貼上參數"){zoomable="yes"}

</td>
</tr>
</table>

## 原子節點的限制

由於某些原子節點[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)的特定實作與控制方式，部分功能無法使用。

這些行動......

* [複製/貼上參數](#copy-and-paste-parameters)
* [儲存/套用預設檔案](../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md)

...以下原子節點無法使用：

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

[點陣圖](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)

[曲線](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/curve/curve.md)

[距離](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/distance/distance.md)

[FX-Map](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)

[漸層（動態）](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/gradient-dynamic/gradient-dynamic.md)

</td>
<td style="border: 0;" valign="top">

[梯度圖](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/gradient-map/gradient-map.md)

[輸入顏色](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md)

[輸入灰階](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-grayscale/input-grayscale.md)

[輸入值](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-value/input-value.md)

[輸出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)

</td>
<td style="border: 0;" valign="top">

[像素處理器](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)

[SVG](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)

[文字](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md)

[制服顏色](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md)

[價值處理器](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md)

</td>
<td style="border: 0;" valign="top">



</td>
</tr>
</table>
