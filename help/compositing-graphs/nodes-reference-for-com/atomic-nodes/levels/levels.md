---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/levels.html"
breadcrumb-title: ""
description: 使用色階節點調整材質的亮度、對比與色調範圍，以進行色彩校正與強化。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Levels
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 關卡
user-guide-description: ""
user-guide-title: ""
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '551'
ht-degree: 0%
---

# 關卡

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：層級](../atomic-nodes.resources/comp_levels.png "原子節點：層級"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

調整影像陰影、中間調與高光的全域色調範圍與色彩平衡。

「層級」節點允許您透過設定輸入與輸出重映射因子來重新映射輸入的音調，這些重映射因子以其他 2D 影像編輯器常見的直方圖介面呈現。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="levels.resources/levels-tooltip.gif" alt="等級工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

它是 Substance 3D Designer 中核心且最實用的節點之一，經常用於重新映射與調整圖表中的數值，因為它提供了最精確且精確的數值變更介面。

雖然它是個重要節點，但對某些使用情境來說介面可能有點繁瑣，所以務必考慮 [Auto Level](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/auto-levels/auto-levels.md)、 [Contrast/Luminosity](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/contrast-luminosity/contrast-luminosity.md) 和 [Histogram Scan](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/histogram-scan/histogram-scan.md) 等替代方案。



該節點提供兩種介面來調整其數值：直方圖與滑桿。 你可以在「特定參數」頁首列最右邊的按鈕切換它們：

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

框框按鈕用來切換直方圖（上方）值滑桿（下方）之間的介面。

</td>
<td width="66.67%" style="border: 0;" valign="top">

![](levels.resources/button_hist.png)

![](levels.resources/button_sliders.png)

</td>
</tr>
</table>

|  |  |
| --- | --- |
| <b>低音量</b> *Float/Float4* | 定義輸入影像的低光強度。 將輸入 Low 值重新映射為全黑。 |
| <b>高等級</b> *Float/Float4* | 定義輸入影像的高光等級。  將輸入的 High 值重新映射為全白。 |
| <b>中路的音量</b> *Float/Float4* | 定義輸入影像的中間調層次。  將輸入的中間值重新映射為中灰色。 |
| <b>調低</b> *Float/Float4* | 定義輸出影像的低光強度。  夾鉗輸出黑值以設定限制。 |
| <b>保持高度平衡</b> *Float/Float4* | 定義輸出影像的高光等級。  夾緊輸出白色值以設定限制。 |
| <b>中間夾具</b> *布林* | 決定在計算輸出電平前，是否將轉換後的輸入值夾定為 [0， 1]。 |

## 使用指南

請觀看這段關於等級節點及其直方圖編輯器的影片概述：

### 快速動作

在「特定參數」標頭列中，您可以找到按鈕，方便存取直方圖的各種功能：

![等級節點快速動作](levels.resources/specific_params.png "等級節點快速動作")

<b>1 - 反轉：</b> 交換「Level out low」與「Level out high」參數的值。

<b>2 - 自動調平：</b> 自動調整「低設定」與「高設定設定」參數的值，分別調整為影像中最低與最高設定。

<b>3 - 切換介面：</b> 切換直方圖編輯器與滑桿編輯器。

### 直方圖

直方圖編輯器是為了視覺化、快速調整而設計，當不需要精確數值，且參數暴露也不是重點時。 這通常是使用等級系統最快速且最簡單的方法。

![](levels.resources/histogram_usage.gif)

根據輸入類型（色彩或灰階），你可以使用直方圖上方的下拉選單選擇要修改的通道。

### 滑桿

滑桿編輯器捨棄了任何視覺編輯器，只呈現數值滑桿，這對於想要夾緊或重新映射到非常精確的數值，或是想 [暴露這些參數](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)時特別有用，因為這只有在滑桿編輯器中才能做到。

滑桿會根據顏色或灰階輸入而改變：色彩輸入會為每個 RGBA 通道分別產生 4 個滑桿，灰階只有一個滑桿，方便操作。 請參閱上方的參數列表，每個滑桿都有說明。

## 輸入連接器

|  |  |
| --- | --- |
| <b>輸入</b> *灰階/色彩 PRIMARY（原色）* | 要處理的影像。 |


## 範例

*即將推出。*
