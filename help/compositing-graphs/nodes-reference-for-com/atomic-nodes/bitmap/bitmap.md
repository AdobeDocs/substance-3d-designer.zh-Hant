---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/bitmap.html"
breadcrumb-title: ""
description: 使用 Bitmap 節點匯入並使用點陣圖影像作為 Substance 合成圖中的貼圖。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Bitmap
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 點陣圖
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---

# 點陣圖

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子節點：點陣](../atomic-nodes.resources/comp_bitmap.png "圖 原子節點：點陣圖"){width="200px"}

<b>收錄於：</b> 原子節點

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

將 [點陣圖資源](../../../../resources/bitmap-resource/bitmap-resource.md) 載入圖表。

此節點用於將點陣[&#128279;](../../../../learning-tutorials/essentials/glossary/glossary.md#b)圖匯入圖表，或建立新的點陣圖以配合[點陣繪製工具](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)使用。

建立此節點有幾種方式，且所有方式都需要你了解[連結與匯入資源之間的差異。](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="bitmap.resources/bitmap-tooltip.gif" alt="點陣圖工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

您可以從頭建立節點，或將支援格式的點陣[&#128279;](../../../../learning-tutorials/essentials/glossary/glossary.md#b)圖放入圖表檢視中。

>[!TIP]
>
> 產生或匯入的 8 位元點陣圖可以使用 2D 檢視底座中的[點陣圖繪製工具](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)進行繪製[。](../../../../interface/2d-view/2d-view.md)

>[!IMPORTANT]
>
> 這個節點依賴外部資源，因此在操作時有幾點需要注意：
> 
> * 點陣圖節點可以回傳顏色或灰階兩種，但即使資源是灰階點陣圖，預設仍為顏色。 這會影響圖表的效能與複雜度，因此如有需要，請務必切換到「灰階」 [色彩模式](#parameters) 。
> * 刪除點陣圖節點並不會[&#128279;](../../../../resources/bitmap-resource/bitmap-resource.md)刪除套件[&#128279;](../../../../learning-tutorials/essentials/glossary/glossary.md#p)中的位圖資源，這必須在檔案總管[&#128279;](../../../../interface/the-explorer-window/the-explorer-window.md)中手動操作。
> * 另一方面，在檔案總管中刪除 [Bitmap 資源](../../../../resources/bitmap-resource/bitmap-resource.md) 時要小心：該資源仍會被存放在快取中，仍能在該工作階段的圖表中運作，但下次載入 [套件](../../../../learning-tutorials/essentials/glossary/glossary.md#p)時該資源會被標記為缺失。
> * 當 Substance 圖被 [烹煮](../../../../learning-tutorials/essentials/glossary/glossary.md#c)時，位圖解析度會固定在圖中解析度，而非基於原始大小。 建議確保 Bitmap 節點的「輸出大小」 [基礎參數](../../../../learning-tutorials/essentials/glossary/glossary.md#b) 採用「絕對」 [繼承方法](../../../../learning-tutorials/essentials/glossary/glossary.md#i)，且節點後面接著一個 [設定為「相對於父節點」（即主機圖解析度）的 Transform 2D](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md) 節點。


## 參數

|  |  |
| --- | --- |
| <b>色彩模式</b><br>布林演算法 | 決定節點的輸出類型，要以彩色或灰階回傳。 |
| <b>PKG 資源路徑</b><br>字串 | 節點 [所參考的 Bitmap 資源](../../../../resources/bitmap-resource/bitmap-resource.md) 路徑。   建議不要手動輸入，而是從資源總管複製資源貼到參數文字欄位，或直接從總管[&#128279;](../../../../interface/the-explorer-window/the-explorer-window.md)拖放點陣圖資源到圖表中的點陣節點。 |
| <b>調整大小模式</b><br>整數 | 控制點陣圖在輸出畫布中的大小：<ul><li><b>拉伸：</b> 拉伸點陣圖以完全填滿畫布。</li><li><b>保持長寬比：</b> 將影像縮放至適合畫布的同時，保留原始長寬比。</li><li><b>不調整大小：</b> 不要縮放點陣圖。 如果位圖大於畫布，這會裁切該點陣圖。</li></ul> |
| <b>整數調整大小方法</b><br> | 調整大小時，點陣圖的篩選方法如下：<ul><li><b>平滑：</b> 對像素與鄰近像素進行雙線性濾波插值，呈現更平滑但更模糊的畫面。</li><li><b>最近：</b> 直接套用最近像素的值，使畫面更清晰但帶有鋸齒效果。</li></ul> |
| <b>對齊</b><br>整數 | 當輸出畫布未填滿時，將點陣圖定位的方法如下：<ul><li><b>居中：</b> 將點陣圖對齊到輸出畫布的中心</li><li><b>左上角：</b> 將點陣圖對齊到輸出畫布的左上角</li></ul><i>注意：</i>當調整尺寸模式</b>設為<code>「伸展」時<b>，此參數會被忽略</code>. |
| <b>填充顏色</b><br>Float4 | 當位圖未覆蓋整個輸出時，用來填補空白的顏色。<br><br><i>注意：</i>當「調整大小模式</b>」設為<code>「拉伸」時<b>，此參數會被忽略</code>. |


## 附加功能

### 點陣圖繪製工具

點陣圖可以在 Designer 中編輯。 在此區[&#128279;](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)段中進一步了解編輯工具。

### UDIM 背景

在 UDIM 情境下處理 Substance 圖時，引用以 UDIM 範本設定的點陣圖資源的點陣圖節點會自動為當前 UDIM 磚塊選取正確的影像。


## 範例

<table style="table-layout:fixed">
    <tr style="border: 0;">
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-stretch.png" class="modal-image" alt="調整大小模式：拉伸" />
            <i>調整大小模式：拉伸</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-keep-aspect-ratio.png" class="modal-image" alt="調整大小模式：保持長寬比" />
            <i>調整大小模式：保持長寬比</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-no-resize.png" class="modal-image" alt="調整大小模式：不調整大小" />
            <i>調整大小模式：不調整大小</i>
        </td>
    </tr>
</table>
