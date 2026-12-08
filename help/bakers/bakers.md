---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/bakers.html"
breadcrumb-title: ""
description: 了解如何使用 Substance 3D Designer 的烘焙工具，將基於網格的資訊計算到貼圖檔案中。
helpx_creative_field: ""
helpx_description: Designer > Bakers
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 烘焙師
user-guide-description: ""
user-guide-title: ""
source-git-commit: d570940b578528008f7924aa66dc339fb468e76a
workflow-type: tm+mt
source-wordcount: '597'
ht-degree: 0%
---

# 烘焙師

烘焙指的是將網格資訊轉移到貼圖中的&#x200B;**動作**。接著，這些資訊會被著色器和/或 Substance 濾鏡讀取，以產生更進階的效果或貼圖。

>[!NOTE]
>
> 想了解更多烘焙資訊，請參考 [烘焙說明](https://experienceleague.adobe.com/zh-hant/docs/substance-3d/bakers/home)。

<table>
<tr style="border: 0;">
<td width="70.00%" style="border: 0;" valign="top">

烘焙視窗可以透過 Explorer[&#128279;](../interface/the-explorer-window/the-explorer-window.md) 視窗中的網格檔進入。在網格名稱上按右鍵，選擇「**烘焙模型資訊**」以開啟烘焙視窗。

</td>
<td width="30.00%" style="border: 0;" valign="top">

![3D 場景資源情境選單](bakers.resources/sd-mesh-right-click.png "中的「烘焙模式資訊」選項 3D 場景資源情境選單中的「烘焙模式資訊」選項")

</td>
</tr>
</table>

![烘焙視窗](bakers.resources/sd-window-overview.png "烘焙視窗")

## 概觀

烘焙視窗分為多個面板，以下將說明。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 要烘焙的元素

此面板控制低多邊形網格的哪部分用於烘焙。

它列出了低多邊形網格檔案內的幾何體。 預設情況下，清單是根據檔案中找到的個別材質，但當需要時，也可以切換到子網格。 你可以取消勾選烘焙過程中應該忽略的元素。

</td>
<td style="border: 0;" valign="top">

![](bakers.resources/sd-mesh-selection.png)

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 輸出

此面板控制烘焙貼圖的位置。

</td>
<td style="border: 0;" valign="top">

![](bakers.resources/sd-output.png)

</td>
</tr>
</table>

| *參數* | *描述* |
| --- | --- |
| **方法** | 控制烘焙後的貼圖將如何與 Substance 套件一同儲存。可能的值：<ul data-preserve-html="true"><li data-preserve-html="true"><strong>Embedded</strong> ：烘焙好的貼圖會儲存在 Substance 套件旁邊的子資料夾中，並有特定命名。</li><li data-preserve-html="true"><strong>連結</strong> （預設）：烘焙後的貼圖會儲存在定義的資料夾中，然後再被引用到封裝的 Substance 中。</li></ul> |
| **資料夾** | 儲存時烘焙材質的位置。 點擊三點按鈕以開啟檔案對話框並選擇匯出資料夾。右側會顯示一個勾選標記，用來判斷該資料夾是否確實存在。 |
| **名稱** | 烘焙材質的命名規則。 點擊三點按鈕以開啟下拉選單並插入其他佔位符（烘焙名稱、自訂、材質、網格）。 |
| **範例** | 模擬檔名以測試命名慣例。 |
| **將資源放入網格專用資料夾** | 如果啟用，烘焙好的貼圖會儲存在名為網格檔案的資料夾中。 |

### 高解析度網格

此面板控制高多邊形網格清單及相關設定。 請參閱 [常見參數](https://experienceleague.adobe.com/zh-hant/docs/substance-3d/bakers/bakers-settings/common-parameters) 以取得更多資訊。

![高解析度網格](bakers.resources/sd-high.png "高解析度網格")

### 預設值

請參閱 [常見參數](https://experienceleague.adobe.com/zh-hant/docs/substance-3d/bakers/bakers-settings/common-parameters) 以取得更多資訊。

![預設值](bakers.resources/sd-default-values.png "預設值")

### Baker 渲染清單與設定

Bakers **渲染清單** 是你可以選擇要產生哪種烘焙材質的地方。 預設情況下，清單為空。

* **新增烘焙師：** 點擊「新增烘焙師」按鈕。
* **移除烘焙師：** 在清單中選擇烘焙師，然後點擊「刪除烘焙師」按鈕。
* **將烘焙師移到最上方：** 在清單中選取烘焙師，然後點擊「拉到頂部」按鈕。
* **向下移動烘焙師：** 在清單中選擇烘焙師，然後點擊「按下」按鈕。

每個烘焙工具預設會繼承預設值（見上文）。 例如，可以透過點擊烘焙者行上的儲存格來覆寫尺寸（解析度）。 這對線上其他設定也一樣。

點擊清單中的烘焙器時，烘焙者參數檢視會更新其特定參數。

欲了解更多具體參數，請參閱： [Bakers 設定](https://experienceleague.adobe.com/zh-hant/docs/substance-3d/bakers/bakers-settings/bakers-settings)。

![Bakers 渲染清單](bakers.resources/sd-baker-list.png "Bakers 渲染清單")
