---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/the-graph-view/graph-items/comment.html"
breadcrumb-title: ""
description: 在 Substance 3D Designer 圖表中新增註解，以記錄您的工作流程並說明節點連接。
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Comment
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 留言
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '351'
ht-degree: 0%
---

# 留言

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![圖表項目：註解](../graph-items.resources/graphatomic_comment.png "圖表項目：註解"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

註解只是一段可以放置在圖表任意位置的自由浮動文字。

它旨在註解和解釋圖表的部分內容。 其 <b>Description</b> 屬性會儲存正在顯示的文字。

</td>
</tr>
</table>

>[!NOTE]
>
> 註解具有自動換行功能，旨在減少其在圖表中的佔用量。

## 建立註解

預設註解類型會獨立於圖表中的節點放置。

它可以透過以下方式建立：

+++ 節點選單

在圖表檢視中按 **空白鍵** 開啟 **節點選單**，並在清單中選擇「註解」項目。

輸入 `comment` 搜尋欄位即可勾選該項目並更快找到。

+++

+++ 捷徑

如果在偏好設定中，鍵盤快速鍵已對應到「[&#128279;](../../../../interface/preferences-window/preferences-window.md)註解」項目，當圖表檢視聚焦時按下該快捷鍵。

+++

+++ 情境選單

在圖表檢視中，對任意物件或空白處按下 **右鍵** ，然後選擇 **新增註解** 選項。

+++

+++ 圖表工具列

在圖表檢視工具列中，點擊節點調色盤&#x200B;**中的**「註解」按鈕。

+++

+++ 圖書館

在資料庫中，選取「 **圖表項目** 」類別，然後將「註解」項目拖曳到圖表檢視中。

+++

>[!TIP]
>
> 當評論被建立時，其「描述」屬性會自動獲得焦點，讓您能立即編輯評論中的文字。

## 已為父化留言

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

父級註解是指附加在圖中特定節點&#x200B;*上的註解*，當該節點移動時，註解會跟著移動;當節點被刪除時，註解也會隨之刪除。

當&#x200B;**&#x200B;單一節點目前被選取時，或透過該單一節點的情境選單所建立的註解，皆為該節點的父級。

將滑鼠移至已為父的註解，會標示出它所連接的節點。

</td>
<td width="30%" style="border: 0;" valign="top">

![留言：已為父版留言](comment.resources/graph-comment_parented.gif "留言：已為父版留言"){zoomable="yes"}

</td>
</tr>
</table>

## HTML 格式化

文字可使用 HTML 標籤進行格式化。 此格式設定可透過![](comment.resources/graph-frames_html-markup-button.png)<b>評論<b>的 Description</b> 屬性中的 HTML 標記</b>按鈕切換。

>[!TIP]
>
> 在框架[&#128279;](../../../../interface/the-graph-view/graph-items/frame/frame.md)文件的說明</b>部分了解更多此功能<b>。

![註解：HTML 標記](comment.resources/graph-comment_html-markup.gif "註解：HTML 標記"){zoomable="yes" align="center"}
