---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/exporting-bitmaps.html"
breadcrumb-title: ""
description: 學習如何從 Substance 合成圖表匯出材質與點陣圖，以供外部應用程式與工作流程使用。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exporting Bitmaps
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 匯出點陣圖
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 0%
---

# 匯出點陣圖

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

本頁說明 Substance 3D Designer 如何匯出至多種不同的點陣圖檔案格式，以及如何批量匯出多個 UV-Tiles。如果你想匯 [出成 PSD 檔案](../exporting-psd-files/exporting-psd-files.md)，有專門的頁面專門處理這件事。

</td>
<td width="70%" style="border: 0;" valign="top">

![簡化出口](exporting-bitmaps.resources/exportflow.png "簡化出口")

</td>
</tr>
</table>


## 匯出概念

匯出點陣圖時，記得以下幾點很重要：

* 你是 **從圖表**&#x200B;匯出，不是從套件匯出。 套件本身不會產生影像內容。
* 匯出的位圖數量（及解析度）由 **圖形的輸出** 決定。
* 所有輸出/點陣圖都設定了檔案類型。
* 出口和出版[&#128279;](../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)是不一樣的，務必清楚了解兩者的差異！

## 顯示「匯出輸出」對話方塊

一旦準備好匯出，有兩種方式可以進入匯出對話方塊：

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

在 [檔案總管](../../interface/the-explorer-window/the-explorer-window.md) 視窗中，對欲匯出的圖表按右鍵，選擇 **「匯出輸出為點陣圖」。**

![](exporting-bitmaps.resources/export-explorer.gif){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

在圖表檢視[&#128279;](../../interface/the-graph-view/the-graph-view.md)中，點擊工具按鈕![](exporting-bitmaps.resources/tools-button.png)並選擇&#x200B;**「匯出輸出...」**

![](exporting-bitmaps.resources/export-graph.gif){zoomable="yes"}

</td>
</tr>
</table>

## 匯出材質

預設會開啟「匯出輸出」對話框，切換到「貼圖」標籤，讓你匯出圖表輸出的貼圖。
它提供您自訂匯出選項。

1. **目的地：** 所有要儲存檔案的位置。
2. **格式：** 所有匯出檔案所使用的檔案類型。
3. **模式：** 基於元資料關鍵字產生檔案類型的通用方法。 以下顯示基於第一個輸出的範例檔名，供驗證。\
   以下列出所有可用的選項：
   * `$(graph)` - 當前圖表名稱
   * `$(identifier)` - 電流輸出識別碼
   * `$(description)` - 電流輸出的描述
   * `$(label)` - 電流輸出標籤
   * `$(user\_data)` - 用戶對當前輸出的自訂資料
   * `$(group)` - 電流輸出的輸出組
   * `$(colorspace)` - 目前輸出的色彩空間（僅適用於 *OCIO* 與 *Adobe ACE* [色彩管理](../../color-management/color-management.md) 模式）
4. **輸出：** 切換圖表中特定的輸出與輸出群組。 按鈕全部開關。 當只有一個位圖變更時非常有用。
5. **自動匯出：** 切換按鈕，在變更後立即啟用圖表輸出的自動重新匯出。 僅限當前圖表。 視設定而定，可能會很重、很慢。
6. **匯出：** 匯出目前設定，或關閉對話框。

![匯出輸出對話框](exporting-bitmaps.resources/fromgraph-1.png "匯出輸出對話框"){align="center"}

>[!INFO]
> 
> 材質匯出時會依圖中計算出的解析度，而該解析度通常會繼承自圖的父解析度。 前往 [「輸出尺寸](../../compositing-graphs/output-size/output-size.md) 」頁面，進一步了解 Substance 圖表中影像解析度的計算方式。

## 批次材質

在 Designer 中處理 UV 圖塊網格時，匯出對話框可以用稍微不同的方式使用，允許一次批次匯出多個 UV 圖塊。 請確認你了解這個工作流程，並且已正確地將一個 Substance 圖[&#128279;](../../compositing-graphs/substance-compositing-graphs.md)指派給一個或多個 UV-Tiles。\
批次分頁也是匯出圖表解析度與工作（父）解析度不同的快速方式。

以上述相同的方法開始對話框，只要確保你在資源管理器&#x200B;*中右鍵點擊* UV-Tile 指派的圖表，或在使用工具按鈕時，*已在圖表檢視中開啟該 UV-Tile 指派的圖表*&#x200B;即可。

1. **批次材質：** 請確保選擇此標籤而非標準 **的材質** 標籤，否則選項 2-3 將無法使用。
2. **UV 圖塊：** 就像輸出一樣，允許你切換是否匯出特定 UV 圖塊。
3. **[輸出大小](../../compositing-graphs/output-size/output-size.md)：** 覆蓋匯出解析度，讓您能在最大輸出時工作更小、更有效率。

![批次匯出輸出對話框](exporting-bitmaps.resources/batch.png "批次匯出輸出對話框"){align="center"}

## MaterialX

前往 [專屬頁面](../export-materialx/export-materialx.md) 了解如何將圖形輸出匯出到 [MaterialX](../../learning-tutorials/essentials/glossary/glossary.md#m)。
