---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/manage-parameters/exposing-a-parameter.html"
breadcrumb-title: ""
description: 了解如何在 Substance 3D Designer 合成圖表中公開參數，使材質可自訂且可重複使用。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exposing a parameter
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 揭露參數
user-guide-description: ""
user-guide-title: ""
source-git-commit: 6fd5e0c050832186f4395b8b2e99b252b47d6c4b
workflow-type: tm+mt
source-wordcount: '2267'
ht-degree: 0%
---

# 揭露參數

顯示參數是最強大的工具之一，也是將圖表開放給其他應用程式的關鍵，例如 Substance 3D Painter、Substance 3D Sampler，以及 Maya 和 3DS Max 的 Substance Integrations。

本頁說明開始學習所需的所有必要概念。 建議 [您先了解什麼是圖形實例](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)，再繼續本頁。 了解發佈與匯出的差異，以及涉及的檔案類型，也很重要[。](../../../before-you-start/overview/overview.md)

![參數暴露簡化](exposing-a-parameter.resources/parameters-5.png "參數暴露簡化")

*上方的橫線透明線條是連接的抽象表示\
從公開參數到圖形參數。*

## 了解參數並揭露

+++什麼是參數？
*參數是一個簡單的值，帶有 UI 元素，用來控制圖形的行為。* 你在所有 Substance 軟體中都會持續使用它們：用來改變顏色、設定混合模式、選擇不透明度值等等......沒有參數的話，Substance 軟體根本無法進行任何自訂。

參數可以有許多不同的形式：滑桿、旋鈕、輸入框、下拉選單等等......它們所代表的值可以是多種不同類型：小數值、整數值、布林值（真/假），甚至文字片段。

+++

+++什麼是「揭露」？
***曝光是指讓參數可在您目前的圖表檢視之外使用。***  在建立圖形時，您通常選擇節點以變更其屬性中的參數;當該參數暴露時，您可以 *啟用從外部控制面板*&#x200B;存取此參數。 這個「外部控制面板」會根據上下文有不同意思：當它在 Designer 裡作為圖形實例使用時，它就只是當作另一個節點。 當在 Substance 3D Painter、Substance 3D Sampler 或整合中使用時，這些暴露的參數將是 *您對圖表唯一的控制* 。

+++

+++為什麼揭露有幫助？
***Exposing Parameters讓Substance 3D Designer超越了簡單的貼圖編輯器，讓你能創造可自訂、動態的貼圖生成工具***  **。** 如果不曝光，Substance 材質和靜態材質其實沒什麼差別：你根本沒辦法修改它們的輸出。

+++

+++為什麼不自動、隨時公開所有參數呢？
<b> [Substance 圖表](../../../compositing-graphs/substance-compositing-graphs.md)可能相當複雜，且可能同時包含數百個參數。 每次都向使用者展示所有參數並不合理，尤其是當你建立一個目標很簡單、不需要太多參數的圖表時。</b> 在公開參數時，你扮演 UI 或 UX 設計師：思考哪些控制項合理、需要哪些數值，以及如何讓它對自己、線上其他使用者或同事都容易使用。

+++

+++我需要懂數學才能曝光嗎？ 我應該理解 Substance 函數圖表嗎？
***充分運用暴露參數不需要數學知識，函數的使用也同樣如此。***  作為初學者，你幾乎可以完全避免在函數圖[&#128279;](../../../function-graphs/function-graphs.md)中進行數學運算。唯一強烈建議 [的是對不同資料型態有不錯的基礎知識，例如整數、浮點數和布林。](../../../function-graphs/nodes-reference-for-fun/function-nodes-overview/function-nodes-overview.md)

+++

## 如何揭露

目前有兩種主要方法來揭露參數。 一種方法較適合快速暴露單一參數，第二種則較適合在一次掃描中暴露多個參數。

![單曝光方法操作操作](exposing-a-parameter.resources/single-expose2.gif "單曝光方法操作操作"){width="512px"}

### 單曝光法

1. 在屬性[&#128279;](../../../interface/properties/properties.md)面板的「特定參數」標籤下找到您想要公開的參數
1. 點擊 ![](exposing-a-parameter.resources/image2020-9-17-15-35-59.png) 下拉選項按鈕
1. 從下拉清單中選擇![](exposing-a-parameter.resources/image2020-9-17-15-37-7.png)<b>「顯示為新圖形輸入</b>」，這是第一個選項。
1. <b>會出現「顯示參數」</b>對話框，依您所需要設定任何參數屬性。

   建議至少更改 <b>識別碼</b> 與 <b>標籤</b>
1. 按下 <b>確定</b> 以確認
1. 參數名稱會 *變成藍色*，且 ![](exposing-a-parameter.resources/image2020-9-17-15-35-46.png)\
   <b> 在下拉選單選項旁會出現「編輯參數功能</b> 」按鈕，以確認該參數是否已顯示

>[!NOTE]
>
> 大多數數值領域都支援 *基本的數學公式* 作為輸入——例如 `17+3.5`， ， `7/3`， `(4+2)*3`。 按下 *Enter* 鍵以驗證公式，結果將輸入欄位。 如果公式無效，欄位會回復到先前的值。\
> 應用程式其他部分的部分數值欄位，例如[&#128279;](../../../interface/properties/properties.md)屬性擴充包，也支援此功能。

![批次暴露方法導覽](exposing-a-parameter.resources/batch-expose-2.gif "批次暴露方法導覽"){width="512px"}

### 批次曝光法

當暴露一個參數時，此方法會比前一種稍慢。 當暴露多個參數時，速度會快得多。

1. 與其尋找單一參數，不如找到「特定參數</b>」標籤右上角<b>的![](exposing-a-parameter.resources/image2020-9-17-15-39-7.png)<b>「多重曝光</b>」按鈕
1. 從下拉選單中選擇<b>「批次暴露參數...」</b>
1. <b>會出現「批次暴露</b>」對話框，讓您自訂節點所有<b>特定參數的暴露方式</b>
1. 使用 <b>全部</b>、 <b>無</b> 或特定核取方塊來決定要公開哪些參數
1. 在清單中「圖形輸入識別碼</b>」欄位<b>下方按一下參數名稱以更改其名稱。
1. 在清單中「圖形輸入群組</b>」欄位<b>下方按一下<b>群組名稱</b>，以為某個特定參數新增一個（子）群組
1. 使用 <b>底部的圖形輸入識別碼</b> 與 <b>圖形輸入群組</b> 輸入框，一次為所有暴露的參數新增前綴、後綴及輸入群組。 所有這些值都會套用在每個參數設定之上。
1. 按一下 <b>「確定</b> 」以確認並公開所有選取的參數。 參數名稱現在會顯示&#x200B;*藍色*&#x200B;以確認參數已顯示，並顯示![](exposing-a-parameter.resources/image2020-9-17-15-35-46.png)<b>編輯功能</b>按鈕。

## 限制

暴露參數有一些限制，如下表所示。

| 參數類型 | 原因 |
| --- | --- |
| [漸層漸變](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/gradient-map/gradient-map.md)、 [曲線編輯器](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/curve/curve.md)、 [字型](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md)、 [層級直方圖](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/levels/levels.md) | 要求使用無法用於使用者自訂參數的小工具。 |

另一個重要的限制與靜態參數[&#128279;](../../../learning-tutorials/essentials/glossary/glossary.md#s)有關[。這些在已發佈的 Substance 3D 資產（SBSAR）](../../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)中無法更改。

靜態參數——相較於動態參數——*在圖*&#x200B;被烹煮&#x200B;*後——也就是說，為了快速且有效率地執行演算法而進行處理，無法即時編輯*。每次圖表被 *編輯* 或 *發佈*&#x200B;時，Designer 都會進行烹煮。

因此，靜態參數在 Designer 中可見且可編輯，但在已發佈的 Substance 3D 資產中則隱藏&#x200B;**。您可以在發佈到 Substance 3D 資產前，使用預覽模式查看這些限制的生效情況：請參閱下方「預覽參數」。

作為一個變通方法，你可以使用 [開關](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/switch/switch.md) 或 [多開關](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md) 節點，以及多組邏輯組合，在這些參數的不同值/狀態之間切換。

| 節點 | 參數 |
| --- | --- |
| 所有節點 | 平鋪模式像素比例 |
| [制服顏色](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md) | 色彩模式 |
| [像素處理器](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md) | 色彩模式 |
| [混合](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md) | 混合模式 Alpha 混合 裁切區域 |
| [FX-Map](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md) | 混合模式 |
| [象限](../../../function-graphs/fxmaps/the-quadrant-node/the-quadrant-node.md) | 圖案輸入影像 透明影像輸入影像濾波 |

## 修改外洩參數

一旦暴露，就無法像以前那樣存取參數。 變更其值、重新命名、在 UI 中排列，甚至移除參數，全都在圖譜屬性層級完成。 本節說明如何操作。

若要變更已暴露參數的選項，請：

1. 點擊已暴露參數旁的下拉選項按鈕![](exposing-a-parameter.resources/image2020-9-17-15-35-59.png)
1. 選擇 ![](exposing-a-parameter.resources/image2020-9-17-15-37-7.png)<b> 「編輯已曝光的圖形輸入</b>」。 這會直接帶您到圖屬性中相關的項目
1. 在圖表的空白區域按兩下以進入圖表屬性，然後在輸入參數清單 <b>中找到該參數</b>
1. 在檔案總管</b>中<b>單擊您的圖表，然後在輸入參數清單<b>中找到該參數</b>

![輸入參數](exposing-a-parameter.resources/input-parameters-2.png "輸入參數"){width="512px"}

### 輸入參數

所有暴露的參數都會列在「輸入參數」標籤下。 以下屬性適用於最常見的情況，例如預設編輯器類型的浮點數與整數。

1. <b>識別碼</b>：此參數的唯一識別碼。 不能包含空格或特殊字元。
1. <b>標籤</b>：僅限 UI 的標籤。 若未定義標籤，識別碼會在使用者介面中顯示。 可以包含空格與特殊字元
1. <b>群組</b>：將參數群組成可摺疊區塊，保持長長的參數清單清晰且易於管理。 如果參數擁有 *完全相同的* 群組名稱，則會被分組在一起。 使用 `/` 字元來建立 *子群組* ——例如： `My Group/My Sub-group`
1. <b>說明</b>：描述欄位，作為工具提示使用。
1. <b>類型/編輯器</b>：設定資料類型以及 UI 編輯器類型。 某些編輯器僅適用於特定資料類型（例如整數的下拉清單）。 *更改編輯器在很多情況下會清除預設值，請小心。*
1. <b>預設</b>值：參數起始的預設值。 這也是你預覽節點時圖表中所使用的值。 這裡盡量用一個簡單、實用的數值，避免極端情況。
1. <b>最小</b>值：UI 的最低值
1. <b>最大</b>值：UI 的最大值
1. <b>夾鉗</b>：設定最小與最大值為軟性或硬性限制（允許使用者超越限制）。
1. <b>逐步</b>:Set 調整價值的精確度或細緻度。
1. <b>使用者資料： </b>自訂使用者資料，可用於任何目的。
1. <b>Visible If</b>：特殊表達式系統，可根據外部條件顯示或隱藏參數。 請參閱 [「若：控制輸入、輸出及參數的可見性」](../../../compositing-graphs/visible-control-vis/visible-if-control-visibility-of-inputs-outputs-and-parameters.md)

![整數參數](exposing-a-parameter.resources/dropdown.gif "下拉清單編輯器整數參數下拉清單編輯器"){width="512px"}

#### 下拉清單

一個特殊情況是整數類型下的 <b>拉選</b> 單。 沒有預設、最小或最大值，只有一個單一的值設定，讓你可以定義項目清單。

* 每個項目都對應下拉選單中的一個項目。
* Item 的第一個值是圖形實際使用的內部整數。 例如，請確保你把這些設定正確， [例如多重交換器](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md) （起始數值為 1，而非 0）。
* 第二個值是顯示給使用者的 UI Label。
* 第三個核取方塊允許您將某一項標記為預設選取項目。
* X 表示刪除一個項目，+ 則表示新增一個項目

![重新排序輸入參數](exposing-a-parameter.resources/reorder-2.gif "重新排序輸入參數"){width="512px"}

#### 重新排序

參數的重新排序可透過拖放輸入參數名稱左側的深色條紋控制柄來輕鬆完成。 請記住，分組參數會影響順序。

![預覽輸入參數](exposing-a-parameter.resources/parameter-preview-2.gif "預覽輸入參數"){width="512px"}

### 預覽參數

由於設定參數時無法看到最終結果，因此 <b>可啟用預覽模式</b> ，以檢視參數介面在外部的外觀與行為。 點擊 <b>輸入參數展開中上方中間的預覽</b> 標籤。

通常，預覽<b>模式</b>中所做的任何變更都會被&#x200B;**&#x200B;捨棄。不過，您可以使用眼睛圖示旁的<b>套用按鈕</b>，將預覽模式</b>目前的<b>數值設定為&#x200B;*新的預設值*。

[預覽模式也允許您建立內嵌預設。](../../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md)

>[!IMPORTANT]
>
> 使用 [情境內編輯](../../../interface/preferences-window/preferences-window.md)時，預覽模式會被停用。

>[!WARNING]
>
> 預覽模式旨在盡可能準確地呈現已發佈的 Substance 3D 資產（SBSAR[&#128279;](../../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)）的使用體驗。因此，本頁面列出的限制將適用於此模式，例如 *清單中缺少*&#x200B;靜態參數。

![複製並貼上輸入參數](exposing-a-parameter.resources/copy-paste-params-2.gif "複製並貼上輸入參數"){width="512px"}

### 複製貼上參數

參數可以在圖表之間複製貼上。

可透過「複製」按鈕 ![](exposing-a-parameter.resources/image2019-9-19-11-3-49.png)複製單一參數。 多個參數可透過參數選單 ![](exposing-a-parameter.resources/image2020-9-17-15-39-7.png)複製。 選擇「複製輸入」以複製所有輸入。

在參數選單中選擇貼上輸入 ![](exposing-a-parameter.resources/image2020-9-17-16-43-15.png) 以貼 ![](exposing-a-parameter.resources/image2020-9-17-15-39-7.png) 上一個或多個參數。

如果您想轉移數值，而非實際暴露的參數本身，請 [閱讀有關參數預設的說明。](../../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md)

## 移除並清潔暴露的參數

由於參數的特性，例如輸入參數可以控制多個節點，或輸入參數存在但不控制節點，可能會出現缺少或未使用的參數問題。 以下將說明常見問題及其解決方案。

![節點參數](exposing-a-parameter.resources/parameter-error.gif "錯誤節點參數錯誤"){width="512px"}

### 追蹤節點上故障參數

您可以透過位於圖表檢視頂部列的節點尋找工具 ![](exposing-a-parameter.resources/image2019-9-19-14-15-53.png)追蹤哪個節點使用了哪些參數。 點擊它，它會讓你用特定參數找到節點。

如果節點真的有問題，它會在左上角顯示警告徽章 ![](exposing-a-parameter.resources/image2019-9-19-14-23-54.png) 。 將滑鼠移到徽章上方會顯示一個包含更多資訊的工具提示。

若要重設並移除問題，請在您想修正或重設的參數中點選「編輯功能」按鈕旁的下拉式按鈕![](exposing-a-parameter.resources/image2020-9-17-15-35-59.png)，然後選擇![](exposing-a-parameter.resources/image2020-9-17-16-56-18.png)<b>「重設」。</b>這會將參數回傳至先前未曝光的狀態，藍色名稱會再次變為灰色以反映此情況。

![清理未使用的輸入參數](exposing-a-parameter.resources/clean-inputs-2.gif "清除未使用的輸入參數"){width="512px"}

### 清理未使用的輸入參數

如果你已經失去對輸入參數的掌握，也不知道哪些參數在使用，可以用一個小工具將它們清理乾淨。 點選「輸入參數」選單按鈕 ![](exposing-a-parameter.resources/image2020-9-17-15-39-7.png) ，然後選擇 <b>「清潔輸入」。</b>

會出現一個新對話框，列出所有未使用的參數。 勾選或取消勾選您想要移除或保留的參數，然後按一下「確定」。 如果沒有對話框出現，表示目前沒有未使用的參數需要清理。

![移除參數](exposing-a-parameter.resources/delete-param-2.gif "移除參數"){width="512px"}

### 移除參數

要實際移除正在使用的參數，需要兩個不同的步驟。

1. 在具有 exposed 參數的節點上，點擊「函數暴露」按鈕右側、以藍色標示的下拉箭頭： ![](exposing-a-parameter.resources/image2019-9-19-14-55-55.png)。 然後選擇「重設為預設值」。 這會移除該參數在該節點上的使用。 對使用相同參數的其他節點重複此步驟。 「重設為預設值」也會將參數元件的範圍重設為其 *軟範圍*。
1. 在圖表的輸入參數清單中，點擊參數條目最右側的 X。 這會完全刪除該參數。 如果有任何節點嘗試利用此參數，系統會顯示警告徽章（見上文）。
