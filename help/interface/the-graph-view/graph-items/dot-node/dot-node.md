---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/the-graph-view/graph-items/dot-node.html"
breadcrumb-title: ""
description: 在 Substance 3D Designer 中使用點節點與入口節點來建立連接點並組織圖表流程。
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 點節點（亦為入口網站）
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '567'
ht-degree: 0%
---

# 點節點（亦為入口網站）

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![圖形項目：點節點（亦稱 Portal）](../graph-items.resources/graphatomic_dot.png "圖形項目：點節點（亦為 Portal）"){width="200"}

</td>
<td width="75%" style="border: 0;" valign="top">

**Dot** 節點是一個輔助工具，讓你透過重新路由和分組連接來簡化並整理圖表。它對於在其他連線或節點上運行的許多長連線的圖特別有用。

一對 Dot 節點可以作為 **入口** ，隱藏跨越長距離的連線，或是在難以路由連線的地方。

</td>
</tr>
</table>

## 建立點節點

點節點可以以以下任一方式在任何圖形類型中新增：

+++ 插入連結

按 **住 Alt** 鍵並將滑鼠移停在連線上以顯示點狀節點預覽，然後點擊 LMB 在該連線位置新增點狀節點。

![插入點狀節點](dot-node.resources/dot-node-insert-optim.gif "插入點狀節點"){zoomable="yes" align="center"}

+++

+++ 節點連接器

在從節點連接器拖曳新連線時按下 **Alt** 鍵，即可在該位置插入點狀節點。

您可以繼續拖曳新連線，並重複此操作以依您喜好路由該連線。

![Dot：從連接器](dot-node.resources/graph-dot_create-from-connector.gif "建立 Dot：從連接器建立"){width="80%" zoomable="yes" align="center"}

+++

+++ 節點選單

按下 **空白鍵** 以顯示 **節點選單**，然後選擇「點」項目或在搜尋欄輸入 `dot` 該項目，以快速搜尋該項目並找到它。

![節點選單](dot-node.resources/dot-node-insert-menu.png "中的點節點節點選單中的點節點"){width="80%" zoomable="yes" align="center"}

+++

>[!TIP]
>
> 當建立 Dot 節點時，其「Name」屬性會自動獲得焦點，讓您能立即編輯節點名稱。

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## 連結合併

按住 **Alt** 鍵，將 Dot 節點移到來自與 Dot 節點相同來源的連結上，即可將它們合併。

</td>
<td width="40%" style="border: 0;" valign="top">

![合併連結](dot-node.resources/dot-node-congrenate-links-optim.gif "合併連結"){zoomable="yes"}

</td>
</tr>
</table>

## 入口

<table style="border: 0">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

![點節點作為入口網站 - 圖示](dot-node.resources/dot-node-portal.png "點節點作為入口網站 - 圖示")

</td>
<td width="85%" style="border: 0;" valign="top">

點節點可以當作 **傳送門戶** ，在圖中傳送長距離資料，而不會有冗長的連結，影響可讀性。 這有效地隱藏了點節點之間的連結。

</td>
</tr>
</table>

![Dot node 作為入口](dot-node.resources/dot-node-portal-demo.gif "網站 Dot 節點作為 portal"){width="80%" zoomable="yes" align="center"}

### 建立入口網站

當傳送端點節點被命名時，會在兩個 Dot 節點——一個發射端與一個接收端——之間自動建立一個入口。 為 Dot 節點命名是透過在其 Name **屬性中**&#x200B;設定唯一識別碼來完成。

當圖中存在一個或多個具名的點節點時，任何點節點都可以透過以下方式作為接收端連接到該圖：

* 在接收端輸入與發射端輸出之間建立連結;
* 在接收端 **的輸入入口網站** 屬性中選擇傳送端名稱。

複製或複製接收器可保留其與發射端的連接，作為入口。

### 識別入口網站

作為入口的點狀節點會在用作入口的連接器旁放置無線訊號圖示。

選取任何用作入口的點節點，會以虛線顯示其與其他入口的隱藏連接。

### 刪除入口網站

當傳送端&#x200B;**&#x200B;**&#x200B;名稱被清除，或隱藏連線被以下方式刪除時，入口網站會被刪除：

* 選擇一個入口網站，然後選擇隱藏的連線並刪除它;
* 選擇接收器，並在屬性中按下&#x200B;**輸入入口旁**&#x200B;的 X **鍵**。

>[!IMPORTANT]
>
> FX-Map 圖表[&#128279;](../../../../function-graphs/fxmaps/fxmaps.md)不支援將點節點作為入口。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### 教學

我們製作了專門關於點節點作為傳送門的教學，點擊縮圖可在 YouTube 觀看。

</td>
<td width="50%" style="border: 0;" valign="top">

[![dot-node-portal-tutorial.jpg](dot-node.resources/dot-node-portal-tutorial.jpg)](https://www.youtube.com/watch?v=n8ihB3YBRPo)

</td>
</tr>
</table>
