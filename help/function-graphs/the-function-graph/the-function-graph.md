---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/function-graphs/the-function-graph.html"
breadcrumb-title: ""
description: 了解 Designer 中的 Substance 函數圖，以建立自訂函數與可重複使用的節點網路。
helpx_creative_field: ""
helpx_description: Designer > Substance function graphs > The Substance function graph
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Substance 函數圖
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 0%
---

# 與 Substance 圖的相似之處

乍看之下，Substance 函數圖和 Substance 圖非常相似，工作流程也幾乎相同。

![Substance function 圖](the-function-graph.resources/image2015-12-18-11-29-28.png "Substance function 圖")

## 導航也類似

在 Substance 函數圖中，您可以像在 Substance 圖中一樣建立和組織節點。

您可以透過相同方式存取這些節點：

* 來自圖書館
* 按空格鍵或 Tab 鍵
* 透過右鍵點擊並使用新增節點選單

### 工作流程類似

就像 Substance 圖中一樣，你會透過串聯一連串節點來建立你的函數，每個節點都使用前一個節點產生的結果。

輸出會定義參數的值或像素處理器節點的輸出。

## 與 Substance 圖的差異

### 節點

Substance 函數圖中可用的節點與你在 Substance 圖中會遇到的節點完全不同。 你可以在這裡[&#128279;](../nodes-reference-for-fun/nodes-reference-for-function-graphs.md)查看目錄。

### 產出

與 Substance 圖不同，一個函數只能有一個輸出。

另一點要注意的是，沒有特定的輸出節點可以輸入最終結果。 相反地，你可以直接將產生預期結果的節點標記為輸出：

![Substance 函數圖的輸出節點](the-function-graph.resources/image2015-12-18-13-49-43.png "Substance 函數圖的輸出節點"){width="80%" align="center" zoomable="yes"}


#### 如何定義輸出節點？

要定義輸出，只需在產生預期輸出的節點上按右鍵，然後點選 *「設定為輸出」節點：*

![定義輸出節點](the-function-graph.resources/setoutputnode.gif "定義輸出節點"){width="80%" align="center" zoomable="yes"}

>[!WARNING]
>
> **再次檢查產生的結果類型**
> 
> 如果您注意到 *「設定為輸出節點* 」顯示為灰色，表示該節點產生的值與參數或像素處理器預期的值不同。

<table border="0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

至於 Substance 圖表，你可以匯入在另一個圖表中建立的函數。 您可以右鍵點擊參考圖表，然後選擇「開啟參考資料」以開啟它：

</td>
<td width="40%" style="border: 0;" valign="top">

![開啟參照的 Substance 函數圖](the-function-graph.resources/image2017-6-27-10-44-55.png "開啟參照的 Substance 函數圖"){zoomable="yes"}

</td>
</tr>
</table>

如果你有一個包含多個函數的 sbs，你可以直接把它拖放到 Substance 函數圖表中，並在出現的清單中選擇你想匯入的函數：

![從套件](the-function-graph.resources/sbsdrag.gif "中移除 Substance 函數圖 從套件中移除 Substance 函數圖"){width="80%" align="center" zoomable="yes"}
