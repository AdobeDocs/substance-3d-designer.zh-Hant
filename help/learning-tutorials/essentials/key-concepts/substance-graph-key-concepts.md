---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/substance-compositing-graph-key-concepts.html"
breadcrumb-title: ""
description: 學習 Substance 合成圖的核心概念，包括節點、連線與工作流程基礎。
helpx_creative_field: ""
helpx_description: Designer > Substance graphs > Substance graph key concepts
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Substance Graph 關鍵概念
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '861'
ht-degree: 0%
---

# Substance Graph 關鍵概念

本頁列出在 Substance 3D Designer 中使用 Substance 圖形時需要理解的重要概念。

## 子圖表/發佈

[發佈圖表](../../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md) 或建立子圖表，是兩個非常相似且抽象的概念。 這表示任何圖譜或節點網絡都可以被「打包」在一起，並轉化為可重複使用的獨立資源。 建立 [子圖](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) 大多是在應用程式內部進行，目的是讓某些內容能在高效且智慧的工作流程中重複使用，避免一組節點反覆重複。 發佈則需額外匯出為 Substance 3D 資產（SBSAR）格式，使節點網路圖譜在應用程式外也能使用，例如為 Unreal Engine 建立材質時。

輸入、輸出與暴露參數對此概念極為重要，因為它們是圖形作為子圖或作為 Substance 3D 資產使用後仍能與之互動的唯一方式。 原因如下：

* 沒有輸出就代表你的圖 <b>什麼都不會產生，完全</b> 沒有資料。
* 沒有外露參數表示您的圖表 <b>無法以任何方式自訂</b> 。 你無法設定像是效果強度、混合影像的不透明度、特定區域的顏色等等......
* 「無輸入」表示在某些情況下，你無法用<b> 自己的影像資料</b>自訂圖表結果，例如烘焙的網格貼圖來產生效果、輸入影像進行模糊，或自訂遮色片來隔離特定區域。

## 輸入與輸出

[輸出](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)是一個產生單一二維結果的節點。它是你的圖表的終點，是一個完成的結果。 只有與輸出相關的資料才能匯出到 Designer 之外，甚至還能用於其他圖表。

以下是你應該知道的幾件事：

* 你可以有任意多個輸出，但至少必須有一個 <b>輸出</b>。
* 輸出解析度最高可<b></b>達 8192px 寬或高，可以是<b>彩色或灰階</b>，且可匯出為任何支援的檔案類型。
* 輸出可以且應該有 <b>唯一</b> 名稱來辨識，這在匯出時很有幫助。
* 任何節點右側的每個接頭其實都是輸出端。 （更多資訊請見上方「子圖表」）

[輸入](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md)和輸出類似，是一個空的、開放的插槽，供你或其他使用者連接自己的資料。它允許在外部使用者定義的影像資料中建立圖形，例如修改輸入影像的濾鏡（例如模糊或對比度調整）。

以下是你應該知道的幾件關於 Inputs 的事：

* 輸入完全是 <b>可選</b>的，只有在需要時才應該加進去。 沒有最低或最高金額。
* 輸入有一個固定的解析度（通常與圖表相關），你會定義它，以及輸入是灰階還是彩色。 任何與它相連的都會被轉換成符合這個標準的格式。
* 輸入可以是硬碟裡的點陣圖檔、其他圖表、Painter 或 Alchemist 的圖層等等。
* 任何節點左側的每個連接器都是輸入。 （更多資訊請見上方「子圖表」）

## 繼承

當影像與數值從節點傳遞到其他節點時，這些影像的某些 *屬性* ——也就是其 <b>基礎參數</b> ——也會在 *整個圖中傳播* ，例如解析度、精度（即位元深度）、平鋪以及隨機種子。

這種傳播是由 [每個節點對這些屬性所採用的繼承方法](../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 所定義的。 事實上，節點可以 *繼承其他節點或其所處圖的屬性* 。\
繼承方法可以包括：

* *相對於父*
* *相對於輸入*
* *絕對* ——即無繼承權

繼承可能相當抽象且難以管理，因此我們強烈建議你 [查看專門詳細討論此事的頁面](../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 。

## 參數暴露

「暴露參數」是一個非常深入的概念，但可以總結為：選取圖形中節點的特定屬性，並為它們建立一個專用的 UI 控制元素，一旦圖形被用作子圖或以存檔形式發佈，就能輕鬆使用。 由於您已無法快速或輕鬆地選取節點並調整其屬性，因此目標是建立另一個主要控制面板，將所有與此特定圖表相關的屬性歸類。

以下是您應該了解的關於暴露參數的一些事項：

* Exposed Parameters <b>會將控制項從節點移動到圖表</b>，基本上是在階層結構中向上移動一層。
* 因此，暴露參數在節點上無法再更改，只能在圖形上變更。
* Exposed Parameters 可以完全自訂名稱、標籤、數值、UI 編輯器類型，甚至在特定條件下隱藏與顯示。

「暴露參數」對初學者來說是一個抽象且困難的概念，[關於此主題](../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)有更多專門的文件，但建議在深入「暴露參數」之前，先充分熟悉軟體的其他基本面向。
