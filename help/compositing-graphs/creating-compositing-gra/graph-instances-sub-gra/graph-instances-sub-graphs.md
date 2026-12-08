---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/creating-a-substance-compositing-graph/graph-instances-sub-graphs.html"
breadcrumb-title: ""
description: 使用圖形實例與子圖來建立可重複使用的圖形元件與模組化材料工作流程。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Creating a Substance compositing graph > Graph instances and subgraphs
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 圖實例與子圖
user-guide-description: ""
user-guide-title: ""
source-git-commit: 26b8fdac084dab153d72a29e520f7ede751ddfd3
workflow-type: tm+mt
source-wordcount: '579'
ht-degree: 0%
---

# 圖實例與子圖

![](graph-instances-sub-graphs.resources/sub-graph.png)

圖實例是參考 <b>另一個圖</b>的節點。 主機圖中實例節點所參考的圖可稱為 <b>主機圖的子圖</b> 。

使用實例讓圖形可以在一個或多個圖表中多次重複使用，甚至跨不同套件使用。

## 為什麼我應該使用圖形實例？

<b>將圖表拆分成多個子圖，能</b>讓你更有效率<b>地工作&#x200B;**。</b>

當你在 Designer 裡複製一串節點時，大概可以把那條鏈拆成子圖，讓它更容易重複使用和更新。

### 你要怎麼建立一個圖實例？

將檔案總管中的圖 A 拖曳到另一個圖 B 中，建立 <b>一個參考圖 A 的實例節點</b> 。

只要選取節點，並使用情境選單中的「從選取建立圖表」，即可快速將節點拆分成新的圖表。 接著系統會提示您設定新圖的識別碼，該識別碼應為唯一。

請注意，如果所選節點已連接圖中其他節點，您也應在新圖中建立[&#128279;](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md)輸入與[輸出](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)節點，以將這些連接帶入子圖。

此外，之後還應手動以參考新圖的實例節點替換原節點。

最後，您應決定在將專案發佈至可共享的 SBSAR 檔案時，是否將子圖公開給使用者。 請參閱圖表屬性[&#128279;](../../../compositing-graphs/graph-parameters/graph-parameters.md)中的「在 SBSAR 中暴露」參數。

### 關於繼承的一點話

使用子圖的另一個好處是，每個子圖實例都能 <b>適應其所處的情境</b> 。 換句話說，同一個圖的兩個實例可能有不同的輸出解析度、位元深度和平鋪模式。

這是 <b>在圖譜中工作時的基本概念</b> ，我們強烈建議你在準備進一步使用實例時，先多了解 [Substance 圖](../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 中的繼承。

請注意，雖然圖實例與子圖的概念同樣適用於 Substance 函數圖，但如同該頁所討論的繼承僅適用於 Substance 圖。

### 我可以把自己的圖形實例加入節點函式庫嗎？

<b>是的，這是可行 </b>的，但需要一些特定的設定。 請參閱本文件的「管理自訂內容與篩選器[&#128279;](../../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)」頁面以了解更多資訊。

### 你能檢查圖實例的來源圖嗎？

![（勾選）](graph-instances-sub-graphs.resources/check.svg) 是的， *且僅限* 於從 **Substance 3D 檔案（SBS）**&#x200B;載入的圖表實例。 這些實例節點帶有 *深紅色* 標籤。\
在節點上按右鍵以開啟其情境選單，並選擇 **「開啟參考」** 選項。

>[!NOTE]
>
> 在檢視來源圖表時，若&#x200B;**在偏好設定[&#128279;](../../../interface/preferences-window/preferences-window.md)的「圖表**」區段勾&#x200B;*選&#x200B;***「情境內編輯**」選項，即可使用實例圖表的輸入資料。

![（減號）](graph-instances-sub-graphs.resources/forbidden.svg)**&#x200B;無法檢查從 &#x200B;** Substance 3D 資產（SBSAR）**&#x200B;實例載入的圖表，因為這些圖表已經編譯完成。您只能在資源管理器&#x200B;**&#x200B;面板中載入資產**，以檢視已曝光的圖表清單及其參數。這些實例節點帶有 *綠色* 標籤。\
在節點上按右鍵以開啟其情境選單，並選擇 **「載入套件** 」選項。

>[!NOTE]
>
> **原子節點**
> 
> *原子*&#x200B;節點是直接透過 Substance 引擎中的程式碼實作的，並非&#x200B;**&#x200B;圖形的實例，因此稱為 atomic：它們是 *Substance 圖[&#128279;](../../../compositing-graphs/substance-compositing-graphs.md)中所有*&#x200B;其他節點最小的組件&#x200B;**。

### 範例專案

<table style="border: 0">{{sample-filters}}
</table>
