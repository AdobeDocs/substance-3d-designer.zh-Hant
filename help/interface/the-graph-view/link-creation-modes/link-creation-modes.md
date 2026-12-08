---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/the-graph-view/link-creation-modes.html"
breadcrumb-title: ""
description: 了解 Substance 3D Designer 圖形檢視中的連結建立模式，以有效連接節點。
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Link creation modes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 連結建立模式
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4bc8119f74d46907451904f1824a73608cec762c
workflow-type: tm+mt
source-wordcount: '424'
ht-degree: 0%
---

# 連結建立模式

在 Substance 圖中，你可以使用三種模式之一連接節點：

<table style="table-layout:fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![連結建立模式：標準](link-creation-modes.resources/link-creation-mode-standard.gif "連結建立模式：標準"){zoomable="yes"}\
*點擊放大*

</td>
<td style="border: 0;" valign="top">

![連結建立模式：材質](link-creation-modes.resources/link-creation-mode-material.gif "連結建立模式：材質"){zoomable="yes"}\
*點擊放大*

</td>
<td style="border: 0;" valign="top">

![連結建立模式：緊湊型材料](link-creation-modes.resources/link-creation-mode-compact-material.gif "連結建立模式：緊湊型材料"){zoomable="yes"}\
*點擊放大*

</td>
</tr>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-standard.png)**標準版**（1）

不強制執行任何條件。

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-material.png)**材質** （2）

輸入與輸出會根據其使用情況進行匹配。

如果兩者中只有一個有使用量，連線則依標準模式執行。

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-compact.png)**緊湊材質**（3）

跟 Material 一樣。

屬於同一 *群組* 的輸入與輸出會被摺疊。

</td>
</tr>
</table>

您可以隨時在圖表工具列中，點擊![](link-creation-modes.resources/link-creation-mode.png)**連結建立模式**&#x200B;按鈕，或使用上述鍵盤快速鍵切換模式。

在材料&#x200B;**&#x200B;**&#x200B;與緊湊材料&#x200B;**模式中**，輸入與輸出&#x200B;*之間使用量不匹配*&#x200B;的連接是被禁止的。

## 模式

|                 | ![link-creation-mode-icon-standard.png](link-creation-modes.resources/link-creation-mode-icon-standard.png)<br>標準 | ![link-creation-mode-icon-material.png](link-creation-modes.resources/link-creation-mode-icon-material.png)<br>材料 | ![link-creation-mode-icon-compact.png](link-creation-modes.resources/link-creation-mode-icon-compact.png)<br>緊湊材質 |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **輸入** | 所有輸入皆可見。 | 所有輸入皆可見 | 每組僅輸入一次 |
| **輸出** | 所有輸出皆可見。 | 所有輸出皆可見 | 每組僅有 1 個輸出 |
| **連結** | 所有連結皆可見。 | 所有連結皆可見 | 每個群組僅有 1 個連結（綠色） |
| **交通連結** | 你要一個一個連結連結起來。 | 你可以根據匹配的使用方式，將連結作為多連結材料群組連接起來。<br>當一端有使用情況時，該連線即為標準連線。 | 你將連結連結為單一連結的材質群組。 |

{style="table-layout:fixed"}

## 指派群組

<table>
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

你應該為圖形的&#x200B;**輸入**&#x200B;**與輸出**&#x200B;節點指派群組，才能使用&#x200B;**材質**&#x200B;模式和&#x200B;**緊湊**&#x200B;材質模式。

您可以在節點的屬性&#x200B;**參數中指定群組**，方法是在群組&#x200B;**屬性中**&#x200B;填寫群組名稱。群組可以是任何字串值，如果連結擁有 *完全相同的*&#x200B;群組名稱且區分大小寫，則會被分組。

圖的群組輸入與輸出會在參考該圖的節點實例中以深色膠囊&#x200B;*包圍，以視覺*&#x200B;方式標示。

</td>
<td width="25%" style="border: 0;" valign="top">

![節點](link-creation-modes.resources/link-creation-mode-group-node.png "上的群組膠囊 節點上的群組膠囊"){zoomable="yes"}

</td>
</tr>
</table>

![群組屬性](link-creation-modes.resources/link-creation-mode-group.png "群組屬性"){zoomable="yes" align="center"}\
*點擊放大*

## 連結與使用情況的匹配

連結分組後，需將個別輸入與輸出匹配。 這是透過輸入與輸出&#x200B;**節點的** Usage **屬性來完成**&#x200B;的。**&#x200B;**&#x200B;如果輸入與輸出 *的使用量相*&#x200B;符，就會建立一個連結。 若未找到匹配的使用方式，則不會建立連結。

![Usage 屬性](link-creation-modes.resources/link-creation-mode-usage.png "Usage 屬性"){zoomable="yes" align="center"}\
*點擊放大*
