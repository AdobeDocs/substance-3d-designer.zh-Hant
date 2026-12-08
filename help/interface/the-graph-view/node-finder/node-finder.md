---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/the-graph-view/node-finder.html"
breadcrumb-title: ""
description: 使用節點搜尋器快速搜尋並定位 Substance 圖表中的節點，以提升導航效率。
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Node finder
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 節點尋找器
user-guide-description: ""
user-guide-title: ""
source-git-commit: e211d53716b280fb2d5681d7802047294efff6a8
workflow-type: tm+mt
source-wordcount: '1286'
ht-degree: 0%
---

# 節點尋找器

![節點尋找工具列](node-finder.resources/node-finder-toolbar.png "節點尋找工具列")

節點尋找工具允許您使用文字查詢來搜尋 **節點與變數** 。\
所有不符合查詢的節點都會被調暗，使結果更突出。

查詢可符合以下任一條件：

* **由實例節點參考的圖形**&#x200B;識別碼
* **用於節點參數函數的暴露參數或變數**&#x200B;的識別碼
* 節點的 **UID** （唯一識別碼）
* 節點的 **標籤**

搜尋可以遞迴遍歷[圖實例](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)，因此節點與變數可以在子[&#128279;](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)圖間找到。\
如果您不確定需要搜尋的確切詞彙，則提供模糊搜尋選項，以套用容差範圍。

## 介面

在圖表檢視中，節點尋找器位於主工具列的最右側。\
按下 **Ctrl+F** （Windows）/ **Cmd+F** （macOS）以將焦點設定在 Node Finder 工具列的查詢欄位並開始搜尋。

**搜尋遍歷圖表**。 換句話說，當透過以下動作開啟圖表時，搜尋仍然保持有效：

* 實例節點：在情境中開啟參考（Ctrl+E / Cmd+E）（*注意：* 需在「編輯>偏好設定>圖」中啟用情境中圖編輯）
* 像素處理器：編輯功能（Ctrl+E / Cmd+E）
* 數值處理器：編輯功能（Ctrl+E / Cmd+E）
* FX-Map：編輯 FX-Map 圖表（Ctrl+E / Cmd+E）
* 節點參數：編輯函數

![節點尋找器：搜尋](node-finder.resources/node-finder-traversal.gif "過程中遍歷圖形節點尋找器：搜尋期間遍歷圖形"){zoomable="yes" align="center"}

### 查詢

![節點尋找器查詢欄位](node-finder.resources/node-finder-query-field.png "節點尋找器查詢欄位")

搜尋詞可輸入此欄位，箭頭按鈕會開啟包含當前情境中部分變數的查詢建議清單。

請參閱下方的 [搜尋查詢](#search-query) 區段，了解更多您可以執行的查詢。

### 節點類型

![節點類型](node-finder.resources/node-finder-node-types.png "此") 按鈕可讓您篩選搜尋結果，只保留特定類型的節點。

請注意，所有實例節點都是 *同一種類型的* 節點——事實上，就是「實例」類型——而原子節點各自是獨立的類型。

+++ 圖類型

該清單會根據目前的圖形類型進行上下文分析。

<table>
<tr style="border: 0;">
<td width="40%" style="border: 0;" align="center">

![節點類型（合成）](node-finder.resources/node-finder-types-compositing.png "節點類型（合成）"){align="center"}

*用於合成圖表的節點類型*

</td>
<td width="40%" style="border: 0;" align="center">

![節點類型（函數）](node-finder.resources/node-finder-types-function.png "節點類型（函數）"){align="center"}

*函數圖的節點類型*

</td>
<td width="20%" style="border: 0;" align="center">
</td>
</tr>
</table>

+++

+++ 依節點類型搜尋

![節點尋找器：依「等級」類型搜尋（合成）節點](node-finder.resources/node-finder-compositing-levels.png "尋找器：依「等級」類型搜尋（合成）"){zoomable="yes"}\
*在物質圖表中搜尋「Levels」節點類型*

![節點尋找器：依「Swizzle Float3」類型搜尋（函數）](node-finder.resources/node-finder-functions-swizzle.png "節點尋找器：依「Swizzle Float3」類型搜尋（功能）"){zoomable="yes"}\
*在 Substance 函數圖中搜尋「Swizzle Float3」節點類型*

+++

### 搜尋選項

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

搜尋 <b>選項按鈕 ![](node-finder.resources/node-finder-search-options.png)</b> 會開啟用於搜尋的設定清單，可切換開啟或關閉。

請參閱下方的「搜尋選項」區段，了解更多相關資訊。

</td>
<td width="30%" style="border: 0;" valign="top">

![節點尋找器搜尋選項](node-finder.resources/node-finder-search-options-open.png "節點尋找器搜尋選項"){zoomable="yes"}

</td>
</tr>
</table>

## 搜尋查詢

要尋找節點，文字查詢會與下列節點屬性進行比對。

>[!NOTE]
>
> 您的查詢應在撰寫時注意以下注意事項：
> 
> * 搜尋不區分大小寫。 例如，「我的節點標籤」和「我的節點標籤」會回傳相同的結果。
> * 查詢前後的空白會被忽略。
> * 在同一張圖表中不能同時執行多個查詢。 例如，「等級模糊」不會同時匹配「等級」與「模糊」節點。 同樣地，不支援邏輯運算子。

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### 實例圖識別碼

[實例節點](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) 可透過 <b>其所參考圖的識別碼</b> 來找到。

</td>
<td width="30%" style="border: 0;" valign="top">

![節點尋找器：依圖識別碼](node-finder.resources/node-finder-functions-identifier.png "搜尋 節點尋找器：依圖識別碼搜尋"){zoomable="yes"}\
*點擊圖片可放大*

</td>
</tr>
</table>

+++ Explorer 中的識別碼

圖表會在 Explorer 中依其識別碼列出。

![Explorer：套件內容](node-finder.resources/explorer-package-simple.png "Explorer：套件內容"){zoomable="yes"}

+++

+++ 實例節點工具提示中的識別碼

實例節點的工具提示包含其參考圖的識別碼。

![實例節點工具提示](node-finder.resources/node-finder-compositing-identifier.png "中的圖形識別碼實例節點工具提示中的圖形識別碼"){zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### 暴露的參數與變數

可直接搜尋外洩參數[&#128279;](../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)的識別碼，或任何其他變數。

</td>
<td width="30%" style="border: 0;" valign="top">

![節點尋找器：節點變數](node-finder.resources/node-finder-compositing-variable.png "節點尋找器：節點變數"){zoomable="yes"}\
*點擊圖片可放大*

</td>
</tr>
</table>

+++ 查詢建議

查詢欄位可展開以顯示一串建議。

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

這些包括 [目前圖形類型可用的內建變數](../../../function-graphs/variables/system-variables/system-variables.md) ，以及圖形中暴露參數的識別碼。

</td>
<td width="30%" style="border: 0;" valign="top">

![節點尋找器查詢建議](node-finder.resources/node-finder-available-query-suggestions.png "節點尋找器查詢建議"){zoomable="yes" align="center"}\
*點擊圖片可放大*

</td>
</tr>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

暴露參數的識別碼也可以直接複製或編輯到 [Substance 圖屬性](../../../compositing-graphs/graph-parameters/graph-parameters.md)中。

</td>
<td width="30%" style="border: 0;" valign="top">

![節點尋找器：公開參數](node-finder.resources/node-finder-compositing-exposed-parameter.png "節點尋找器：公開參數"){zoomable="yes"}\
*點擊圖片可放大*

</td>
</tr>
</table>

+++

+++ 從主控台警告/錯誤中搜尋變數

當圖表中節點使用的變數</b>引發<b>錯誤或警告時，請前往 <b>Windows > 控制台</b>顯示完整的錯誤/警告訊息，其中包含該變數。接著，您可以將此變數複製並貼上到 Node Finder 查詢欄位，以快速找到造成問題的節點。

變數也可以直接使用任何文字編輯器從 SBS 檔案中的 XML 資料複製。

![節點尋找器：從主控台搜尋變數 警告/錯誤](node-finder.resources/node-finder-console-identifier.png "節點尋找器：從主控台搜尋變數 警告/錯誤"){zoomable="yes" align="center"}

+++

+++ Get/Set 節點

在圖中搜尋變數（包括外露參數）時，搜尋會突顯所有 Get[&#128279;](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md) 或 [Set](../../../function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence/using-the-set-sequence-nodes.md) 節點在該節點參數函數中使用該變數的節點。

![節點尋找器：搜尋變數匹配 取得使用該變](node-finder.resources/node-finder-exposed-parameter-01.gif "數的節點尋找器 尋找變數 取得使用該變數的節點"){zoomable="yes" align="center"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### 節點 UID

圖中的每個節點都有一個唯一識別碼（UID），可用來搜尋該節點。

</td>
<td width="30%" style="border: 0;" valign="top">

![節點尋找器：依 UID](node-finder.resources/node-finder-compositing-uid-search.png "搜尋 節點尋找器：依 UID 搜尋"){zoomable="yes"}\
*點擊圖片可放大*

</td>
</tr>
</table>

+++ 複製節點的 UID

節點的 UID 可以從其情境選單複製到剪貼簿。

此動作會以以下格式複製 UID： `uid=1234567890`

![節點尋找器：複製節點 UID 動作](node-finder.resources/node-finder-compositing-uid-copy.png "節點尋找器：複製節點 UID 動作"){zoomable="yes"}

+++

+++ 從主控台警告/錯誤中搜尋節點 UID

當某個圖表中節點提出錯誤或警告時，請前往 Windows > 控制台顯示完整的錯誤/警告訊息，其中包含該節點的 <b>UID</b>。 接著，您可以將此 UID 複製並貼上到 Node Finder 查詢欄位，以快速找到造成問題的節點。

節點 UID 也可以直接使用任何文字編輯器從 SBS 檔案中的 XML 資料複製。

![節點尋找器：從主控台](node-finder.resources/node-finder-console-uid.png "搜尋節點 UID 節點尋找器：從主控台搜尋節點 UID"){zoomable="yes" align="center"}

+++

### 節點標籤

節點也可以透過標籤來找到。

在關閉模糊搜尋的情況下，使用精確標籤搜尋特定節點特別有效。

## 搜尋選項

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

搜尋 <b>選項按鈕 ![](node-finder.resources/node-finder-search-options.png)</b> 可讓您切換 <b>搜尋節點的遞迴</b> 模式與 <b>模糊</b> 模式。

兩者都可以同時啟用。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![節點尋找器搜尋選項](node-finder.resources/node-finder-search-options-open.png "節點尋找器搜尋選項"){zoomable="yes"}

</td>
</tr>
</table>

### 遞迴模式

啟用此選項，讓搜尋遍歷 [圖實例](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) ，包含子 [圖](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)的結果。

當您需要透過主控台中從警告或錯誤訊息取得的 UID 來尋找節點時，此選項在排解圖表時可能是必要的。

![節點尋找器：遞迴搜尋](node-finder.resources/node-finder-recursion-01.png "節點尋找器：遞迴搜尋"){zoomable="yes" align="center"}

*右側的查詢會標示下方的實例節點，因為左側所參考的圖形中有該查詢的匹配*

+++ 範例 1

![節點尋找器：遞迴搜尋範例 1](node-finder.resources/node-finder-recursion-01.gif "節點尋找器：遞迴搜尋範例 1"){zoomable="yes"}

實例節點會參考一個圖表，其中多個節點都匹配該查詢。

+++

+++ 範例 2

![節點尋找器：遞迴搜尋範例 2](node-finder.resources/node-finder-recursion-02.gif "節點尋找器：遞迴搜尋範例 2"){zoomable="yes" align="center"}

啟用「遞迴搜尋」選項會突顯出參考圖形的實例節點，該圖形中像素處理器節點使用與查詢相符的變數。

+++

### 模糊模式

如果您不確定查詢的確切拼字，此選項可啟用 <b>結果容錯</b> 度。

請注意，使用此選項很可能導致不想要的匹配。

![節點尋找器：模糊模式](node-finder.resources/node-finder-functions-fuzzy.png "節點尋找器：模糊模式"){zoomable="yes" align="center"}
