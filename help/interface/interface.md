---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface.html"
breadcrumb-title: ""
description: 了解 Substance 3D Designer 工作區介面，包括檢視、面板與自訂選項。
helpx_creative_field: ""
helpx_description: Designer > Workspace
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 工作空間
user-guide-description: ""
user-guide-title: ""
source-git-commit: 68f4e265ed6bfff47965698b9cee1dfe444bc5b6
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 0%
---

# 工作空間

工作區被劃分為稱為 <b>停靠區的獨立區域，這些區域</b>可以 [調整大小、移動，或從 Designer 的主視窗中移除停靠](../interface/customizing-your-wor/customizing-your-workspace.md) 到浮動停靠區。

以下是 Designer 的預設停靠座配置：

![Substance 3D Designer 主視窗](interface.resources/interface-main-window.jpg "Substance 3D Designer 主視窗")

>[!NOTE]
>
> 介面縮放
> 
> 設計師從作業系統&#x200B;*取得特定比例的使用者介面元素*。因此，任何對使用者介面縮放的調整都應在作業系統的顯示設定中進行。
> 
> 針對 Windows 系統：為確保在 Designer 中正確套用顯示設定，請 *登出* 作業系統使用者工作階段，變更設定後再登入。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

## 主選單與工具列

主工具列讓你能使用額外選單，例如[偏好設定視窗](../interface/preferences-window/preferences-window.md) ，並有幾個按鈕能快速建立新的 Substance 圖表與套件。

</td>
<td style="border: 0;" valign="top">

![主選單與工具列](interface.resources/interface-main-toolbar.png "主選單與工具列")

</td>
</tr>
</table>

* <b>檔案： </b>允許您建立新的套件與資源，並儲存及關閉目前正在處理的套件。 此選單的功能也可在此工具列上作為快速按鈕使用。
* <b>編輯： </b>提供復原與重做功能（下方快速按鈕提供），以及 [偏好設定](../interface/preferences-window/preferences-window.md)，方便深入自訂。
* <b>工具：</b> 控制 Substance 引擎，並允許您存取插件管理員。
* <b>視窗：</b> 允許您隱藏或顯示任何視窗（部分預設隱藏），並可將視窗配置重設回預設。
* <b>說明： </b>提供額外資訊與線上資源，例如 Substance Academy 或此文件網站。

## 主選單與工具列

![主選單與工具列](interface.resources/interface-main-toolbar.png "主選單與工具列")

主要工具列是多項功能、設定與資訊（如 [偏好設定](../interface/preferences-window/preferences-window.md)）的存取點。

它還提供幾個按鈕來操作基本功能：
* 建立新的 Substance 圖表
* 載入包裹
* 儲存所有套件
* 使用下拉式歷史資料堆疊復原與重做動作

>[!NOTE]
>
>在 macOS **上**，主選單會移到 macOS 選單列。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## 總管

![探險家](interface.resources/interface-explorer.png "探險家"){zoomable="yes"}

總管視窗是管理 [套件](../before-you-start/overview/what-is-a-3d-file/what-is-a-substance-3d-file.md) 及其 [資源](../resources/resources.md)的主要方式。 這裡是每次工作時段的開始與結束。

[了解更多→](the-explorer-window/the-explorer-window.md)

</td>
<td width="50%" style="border: 0;" valign="top">

## 圖書館

![圖書館圖書館](interface.resources/interface-library.png ""){zoomable="yes"}

資料庫停靠欄預設提供對 Designer 資料庫中所有內容的存取，以及你的 [自訂內容](../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。

[了解更多→](the-library/the-library.md)

</td>
</tr>
</table>


## 圖表檢視

Graph 檢視底座是 Substance 3D Designer 中最重要的視窗。 它會顯示 Designer 中任何類型圖表的節點網絡（[Substance 圖表](../compositing-graphs/substance-compositing-graphs.md)、 [Substance 函數圖表](../function-graphs/function-graphs.md)、 [FX-Map 圖表](../function-graphs/fxmaps/fxmaps.md)），並允許您建立與編輯這些節點。

[了解更多→](the-graph-view/the-graph-view.md)

![圖表檢視](interface.resources/interface-graph-view.png "圖表檢視")

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## 2D 視圖

2D 檢視是一個用來檢視節點與點陣圖資源輸出的視窗。 它提供多種檢視模式與檢查工具。

[了解更多→](2d-view/2d-view.md)

![2D 視圖](interface.resources/interface-2d-view.png "2D 視圖"){zoomable="yes"}

</td>
<td width="50%" style="border: 0;" valign="top">

## 3D 檢視

3D 視圖提供 3D 場景的視覺化，方便預覽材質，並可依照不同光線條件切換環境。 它採用了我們自家的 3D 渲染器。

[了解更多→](3d-view/3d-view.md)

![3D 視圖](interface.resources/interface-3d-view.png "3D 視圖"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

## 屬性

屬性擴充座是一份情境敏感的屬性清單，包含可調整參數及原始資料，用來檢視與編輯檔案總管、圖表檢視與 3D 檢視中內容的屬性。

[了解更多→](properties/properties.md)

</td>
<td width="30%" style="border: 0;" valign="top">

![屬性](interface.resources/interface-properties.png "屬性"){zoomable="yes"}

</td>
</tr>
</table>
