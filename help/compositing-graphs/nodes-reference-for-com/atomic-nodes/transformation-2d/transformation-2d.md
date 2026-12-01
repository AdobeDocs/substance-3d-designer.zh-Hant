---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/transformation-2d.html"
breadcrumb-title: ""
description: 使用「Transformation 2D」節點對貼圖套用 2D 轉換，包括平移、旋轉與縮放。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Transformation 2D
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Transformation 2D
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 0%
---

# Transformation 2D

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：轉換 2D](../atomic-nodes.resources/comp_transformation.png "原子節點：轉換 2D"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

將 2D 變換矩陣套用於影像：平移、旋轉、縮放、對稱與剪切。

它與 Photoshop 中的變形（Ctrl-T）或 Substance 3D Painter 中的 2D 映射操作器相當相似。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="transformation-2d.resources/transformation2d-tooltip.gif" alt="transformation-2d 工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

這是一個非常實用且廣泛應用的節點，它允許增加平鋪、移除平鋪、將影像置於特定位置、拉伸或壓縮輸入等。

然而，它未必能完全符合某些應用，因此以下節點可能值得關注： [安全轉換](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/safe-transform/safe-transform.md)、 [非方形轉換](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/non-square-transform/non-square-transform.md)、 [四邊形轉換](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/quad-transform/quad-transform.md) 與 [梯形轉換](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/trapezoid-transform/trapezoid-transform.md)。


>[!TIP]
>
> 停用平鋪
> 
> 將「平鋪模式」[基底參數](../../../../learning-tutorials/essentials/glossary/glossary.md#b)的繼承方法[&#128279;](../../../../learning-tutorials/essentials/glossary/glossary.md#i)設為「絕對」，這樣你就可以將參數值設為「無平鋪」：
> 
> ![](transformation-2d.resources/tilingmode.png)

>[!NOTE]
>
> 節點屬性中的縮放與旋轉數值是 *相對於目前的*&#x200B;變換，直到您點擊「套用」按鈕後，這些值才會套用到 2D 視圖。


## 參數

|  |  |
| --- | --- |
| <b>轉換矩陣</b> *Float4* | 開啟底層的轉換矩陣以進行直接編輯。 允許你改變旋轉和縮放。 也可以透過 2D 視圖中的小工具來調整。   警告：它們與視圖不直接相關，而是可分階段進行的相對調整。 |
| <b>偏移</b> *Float2* | 定義影像的 2D 位移。 允許你改變位置或偏移，也可以透過 2D 視圖中的裝置調整。   這直接跟 2D 視圖輸出有關。 |
| <b>Mipmap 模式</b> *整數* | 允許您切換到手動 [多重疊圖](../../../../learning-tutorials/essentials/glossary/glossary.md#m) 層級，透過紋理過濾減少影像中的瑕疵。 |
| <b>Mipmap 層級</b> *整數* | 設定 [要使用的 mipmap](../../../../learning-tutorials/essentials/glossary/glossary.md#m) 等級。     *當「Mipmap 模式」設定為「手動」時可用* |
| <b>霧面色</b> *Float4* | 平鋪變換時用作背景的顏色會被停用。 也就是說，設定當變換後的輸入未覆蓋輸出區域時所使用的顏色。   若以 RGBA 色彩操作，可設定為透明。 |
| <b>過濾</b> *整數* | 設定所使用的降取樣方法。 在降低 Mipmap Level 的情況下效果並不理想。 |

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *灰階/色彩 PRIMARY（原色）* | 要改造的形象。 |


## 範例

*即將推出。*
