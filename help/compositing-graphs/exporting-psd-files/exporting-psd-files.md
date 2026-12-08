---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/exporting-psd-files.html"
breadcrumb-title: ""
description: 了解如何將 Substance 合成圖表匯出為 PSD 檔案，以供 Adobe Photoshop 及其他影像編輯工作流程使用。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exporting PSD files
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 匯出 PSD 檔案
user-guide-description: ""
user-guide-title: ""
source-git-commit: fd0ab84ad4728e2c84c240df531fd6269e4c991e
workflow-type: tm+mt
source-wordcount: '471'
ht-degree: 0%
---

# 匯出 PSD 檔案

Substance 3D Designer 允許將材質匯出至 Adobe Photoshop 文件或 PSD 檔案。本頁說明用來將圖節點轉換成圖層的特殊介面。**這個過程並非自動完成：你有很大的控制權，但要在節點與圖層之間取得精確匹配，往往是有限且不可能的。** 此外，除非你特別設定 PSD 的輸出，否則無法保證你的 PSD 會包含與圖表相同的輸出。 一般來說，你想要的準確度和正確度越高，使用者所需的努力就越多。 一般來說，唯一能以非破壞性方式緊密複製的，就是 [混合節點](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md)。 不支援調整圖層，圖層樣式或其他除圖層混合模式外的其他功能也不支援。

[Substance 3D Designer 也可以匯出成點陣圖檔案。](../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md)

## PSD 匯出對話框

PSD 匯出對話框只能透過一種方式開啟。 在[您想匯出為 PSD 的圖表檢視](../../interface/the-graph-view/the-graph-view.md)中，點選![](exporting-psd-files.resources/image2019-9-17-14-44-17.png)<b>工具</b>按鈕並選擇 <b>PSD 匯出器</b>。介面會在圖表檢視</b>中<b>顯示。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![PSD 匯出器使用者介面](exporting-psd-files.resources/psd-dialog.png "PSD 匯出器使用者介面"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

1. <b>檔案名稱與位置：</b> 在此設定資料夾與檔案名以供匯出。 按下匯出按鈕以執行匯出程序。
1. <b>新增群組：</b> 新增圖層群組
1. <b>新增圖層下拉選單：</b> 選擇兩種方法之一來新增圖層。 也可以用 *滑鼠右鍵* 拖曳節點到堆疊中來新增圖層。
1. <b>移除圖層下拉選單：</b> 移除選取圖層或全部圖層。
1. <b>Layerstack：</b> 大部分設定在這裡執行即可運作。 介面會反映 Photoshop 中有限的選項。 在這裡設定圖層名稱、混合模式和透明度。 如果圖層有兩個縮圖，第二個縮圖代表 Alpha 通道。

</td>
</tr>
</table>

## 工作流程

由於 Photoshop 不直接支援多輸出材質，因此有多種方式可以設定您的 PSD。 以下是最常見的方法簡介。

* 為所有輸出設定多個資料夾。 一個資料夾放基底色，一個放一般色，一個放粗糙度，依此類推。
* 用滑鼠右鍵拖放您的輸出至相應群組。 如果你想簡化，PSD 可以只停留在這點。
* 若要進一步擴充 PSD：往後退到圖表左側，將圖表中相關的中間步驟放入相應的群組中。 輸出/群組之間無法共享圖層。

在極少數情況下，PSD 是更重要的輸出，你可以把圖表設計成只使用混合模式。 在這種情況下，應該可以重建一個更易編輯的圖表版本，作為分層文件。
