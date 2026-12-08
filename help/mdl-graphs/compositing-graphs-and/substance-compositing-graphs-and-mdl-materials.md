---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/mdl-graphs/substance-compositing-graphs-and-mdl-materials.html"
breadcrumb-title: ""
description: 了解 Substance 合成圖表與 MDL 材質如何在 Substance 3D Designer 中協同運作，以進行材質製作。
helpx_creative_field: ""
helpx_description: Designer > MDL graphs > Substance graphs and MDL materials
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 物質圖表與 MDL 材料
user-guide-description: ""
user-guide-title: ""
source-git-commit: 6fd5e0c050832186f4395b8b2e99b252b47d6c4b
workflow-type: tm+mt
source-wordcount: '713'
ht-degree: 0%
---

# 物質圖表與 MDL 材料

本頁說明 Substance 圖形[&#128279;](../../compositing-graphs/substance-compositing-graphs.md)與 MDL 圖形之間的協同效應，以及如何將 Substance 圖形[輸出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)的材質連結到 MDL 圖形輸入。

## 概觀

Substance 圖的輸出可 *透過兩種方式傳遞給 MDL 材料的暴露參數* ，詳見本頁說明。

如果目前套用在 3D 視圖中的 MDL 材質有暴露參數，而[&#128279;](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)該參數的類型正在&#x200B;*[變化](../../mdl-graphs/main-mdl-graph-concepts/main-mdl-graph-concepts.md)*——此類型可透過<b>暴露參數屬性中的類型修改器</b>選項設定，這些參數可與&#x200B;*貼圖*&#x200B;連結：

* <b>可以將 Color</b> 參數連接到 RGBA 材質
* 灰 <b>階紋理的 Float</b> 參數

在這些情況下，原始均勻值會被提供變化值的紋理取樣器取代。 這些取樣器在 exposed 參數中定義了一個 <b>usage</b> 屬性，而這個使用方式讓 Designer 能透過匹配使用&#x200B;*情況，將 Substance 圖形輸出的貼圖與 MDL 材質*&#x200B;中的適當參數連結起來。

## 3D 檢視中的實體圖表

當使用<b>「在 3D 檢視</b>中檢視輸出」選項來處理實體圖時，或從總管</b>面板拖曳實體圖<b>到 3D 檢視</b>時<b>，輸出會與目前在 3D 檢視中顯示的 MDL 材質中匹配&#x200B;*使用量的暴露參數*&#x200B;相連。

來自 Substance 圖的個別貼圖可透過在 Substance 圖形節點上按 RMB 鍵並拖曳至 3D 視圖，連接任何支援貼圖取樣的 MDL 材質參數，不論識別碼為何。 系統會顯示可用的取樣器使用清單，您可以選擇所選材質的目標使用方式。

![暴露的 MDL 圖形輸入](substance-compositing-graphs-and-mdl-materials.resources/mdl-graph-inputs-samplers.png "暴露的 MDL 圖形輸入")

*Substance 圖輸出的紋理會與 3D 視圖中 MDL 圖的外露參數相連*

## MDL 圖中的實體圖

Substance 圖實例可直接從 Explorer</b> 面板拖<b>曳到 MDL 圖中。來自 <b>Substance 3D 檔案</b> （SBS）與 <b>Substance 3D 資產檔案</b> （SBSAR）的 Substance 圖表可用於 MDL 圖表中。

+++Substance 3D 檔案（SBS）中的 Substance 圖表
![來自 MBS 檔案的 MDL 圖](substance-compositing-graphs-and-mdl-materials.resources/mdl-sbs-instance-hl.png "中的 Substance 圖 來自 MBL 圖中的 SBS 檔案中的 Substance 圖")



*[&#128279;](../../compositing-graphs/substance-compositing-graphs.md)來自 [Substance 3D 檔案](../../before-you-start/overview/overview.md)（SBS）的 MDL 圖譜實例*

+++

+++Substance 3D 資產（SBSAR）的 Substance 圖表
![來自 MDL 圖表](substance-compositing-graphs-and-mdl-materials.resources/mdl-sbsar-instance-hl.png "中 SBSAR 檔案的實質圖表 來自 MDL 圖表中 SBSAR 檔案的實質圖表")



*[&#128279;](../../compositing-graphs/substance-compositing-graphs.md)來自 [Substance 3D 資產](../../before-you-start/overview/overview.md)（SBSAR）的 Substance 圖實例，位於 MDL 圖中*

+++

當建立 Substance 圖實例時，它會以 *具有下列特徵的節點* 形式出現：

* 每個&#x200B;**&#x200B;圖形輸出的輸入輸出連接器。輸出資料的類型如下：
  * RGBA 點陣圖：顏色（可變）
  * 灰階點陣圖：浮點（變化型）
  * 值：符合值類型（可變）
* 輸入 ** UV 座標，用來指定 UV 座標，用來映射 Substance 圖形輸出的貼圖。若未連接，預設值為 UV 空間中 X 與 Y 的經典 0-1 線性漸層
* 節點的 *標籤* 依據 Substance 圖形標籤——若未定義標籤則為識別碼——以及其第一個點陣圖輸出為縮圖

節點屬性可讓您修改 *Substance 圖中所有動態屬性* ：

* 輸出大小
* 隨機種子
* 輸入參數
* …

節點屬性也允許你設定針對 MDL 材質中貼圖&#x200B;**&#x200B;映射方式的特定參數：

* 鋪磚
* 使用實體尺寸
* 標準格式
* 切空間

Substance 圖實例節點的輸出可連接至 MDL 圖中任何符合類型的節點輸入。

請注意，變更 SBS 基礎參數區段中的任何參數<b>，都需要重新計算一個或多個 Substance 圖的輸出，這會使用 <b>Substance 引擎</b>，並且會在 MDL 圖計算基礎上產生&#x200B;*效能負擔*。</b>在 *修改實例化於 3D 視圖中實例化的 Substance 圖形* 時，預期會有效能影響。

>[!WARNING]
>
> 在 MDL 圖中使用 Substance 圖時，匯出 MDL 圖需要將 Substance 圖的輸出烘焙成點陣圖，這些點陣圖會以貼圖形式匯出，隨匯出的 MDL 檔案一併附帶。 這表示在匯出的 MDL 檔案中，Substance 圖的參數特性會 *遺失* 。
