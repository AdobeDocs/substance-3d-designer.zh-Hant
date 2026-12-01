---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/text.html"
breadcrumb-title: ""
description: 使用文字節點產生具有可自訂字型與樣式的文字紋理，以建立基於文字的圖案。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Text
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 文字
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '268'
ht-degree: 1%
---

# 文字

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：文字](../atomic-nodes.resources/comp_text.png "原子節點：文字"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

文字節點提供一種方式，讓你能將使用者建立的文字置入圖表中。 使用者也可以選擇字型、對齊與旋轉等設定，以自訂文字位置。

文字節點非常強大，也是唯一能輕鬆放置文字的方式。 由於放置總是在有限的方形畫布上，且字型由系統定義的外部清單驅動，使用起來有點棘手。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="text.resources/text-tooltip.gif" alt="文字提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

僅支援 Truetype （.ttf） 及某些 Opentype 字型。 如果清單中缺少字型，這很可能就是原因所在。 <b>字型無法作為參數公開。</b>

當 Graph using Text 發佈到 sbsar 時，字型會像點陣圖及其他資源一樣嵌入套件中，以確保它能在所有系統與應用程式中正常運作。



## 參數

|  |  |
| --- | --- |
| <b>色彩模式</b> *布林* | 可在灰階與彩色輸出影像之間切換。 |
| <b>文字</b> *String* | 決定文字描述。 |
| <b>字型</b> *String* | 用於呈現文字的字型資源。 |
| <b>字型大小</b> *浮動* | 文字的字型大小（以點數為單位）。 |
| <b>對齊</b> *整數* | 設定文字對齊方式為左、居中（預設）或右對齊。 |
| <b>轉型</b> *Float4* | 套用在渲染後文字上的 2x2 轉換矩陣。 |
| <b>位置</b> *Float2* | 輸出影像中文字的位置。 |
| <b>背景</b> *Float/Float4* | 輸出影像的背景顏色。 |
| <b>字型顏色</b> *Float/Float4* | 文字的顏色。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>背景</b> *灰階/色彩 PRIMARY（原色）* | 輸出影像的背景顏色。 |


## 範例

*即將推出。*
