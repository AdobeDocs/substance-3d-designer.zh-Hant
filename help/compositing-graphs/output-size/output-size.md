---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/output-size.html"
breadcrumb-title: ""
description: 為 Substance 合成圖表設定輸出大小，以控制材質解析度與品質。
helpx_creative_field: ""
helpx_description: Designer > Substance graphs > Output size
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 輸出大小
user-guide-description: ""
user-guide-title: ""
source-git-commit: 8822ab86999c970650785988f1fb7464fba9ae21
workflow-type: tm+mt
source-wordcount: '1006'
ht-degree: 5%
---

# 輸出大小

它是圖形的 <b>基礎參數中的第一個參數</b> ，與 <b>輸出格式</b> （或位元深度）一起，必須理解它，因為它對圖形的輸出有很大影響，無論是在 Designer 內，還是作為 [已發佈的 Substance 3D 資產（SBSAR）](../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md) 檔案，都會影響圖形的輸出。

>[!TIP]
>
> 我們強烈建議你先對 Substance 圖[&#128279;](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)中的繼承有有良好理解，作為有效運用 Output Size 屬性的基礎。

>[!NOTE]
>
> 使用 ![](output-size.resources/props-output-size-lock.jpg) 鎖定按鈕讓 Height 值 *與 Width 值相符* 。

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

## 二值的冪次方

輸出大小參數決定圖形或節點所輸出紋理&#x200B;*的解析度*。

紋理是一種在圖形運算中受限於圖形處理硬體運算方式所施加限制的物件。 其中一項限制是紋理必須代表一張像素數在 X 和 Y 中為 *二*&#x200B;的冪次方的圖像。

</td>
<td width="33.33%" style="border: 0;" valign="top">

| 2的冪次方 | 像素 |
| --- | --- |
| 7 | 128 |
| 8 | 256 |
| 9 | 512 |
| 10 | 1024 |
| 11 | 2048 |
| 12 | 4096 |
| 13 | 8192 |

</td>
</tr>
</table>

輸出大小屬性使用 *對數步長* ，輕鬆映射二的冪次方的遞增（例如 256、512、1024 等） 以 *線性尺度* （例如 8、9、10 等）計算。 這表示將 X 或 Y 的輸出大小值增加或減少，就像將當前解析度乘除以 2 一樣。

這同樣適用於輸出大小值由 [函數](../../function-graphs/function-graphs.md)控制時，該函數應輸出目標對數值（相對或絕對值），而非目標解析度。

>[!IMPORTANT]
>
> 在 X 與 Y 上同時增加或降低解析度會將像素數 *乘以或除以 4*，這對圖形 *的效能* 與 *記憶體佔用*&#x200B;有顯著影響。\
> 因此，我們強烈建議使用 *實際達到理想結果所需的最低解析度* 。 控制解析度是我們 [眾多效能優化準則](../../learning-tutorials/essentials/best-practices/performance-optimization/performance-optimization-guidelines.md)之一。

>[!NOTE]
>
> 在函數圖[&#128279;](../../function-graphs/function-graphs.md)中，`$size`和`$sizelog2`[系統變數會](../../function-graphs/variables/system-variables/system-variables.md)回傳一個 Float2 值，分別以原始像素數或二的冪次方等於節點或圖形目前解析度。\
> 例如，對於 1024\*512 的影像，回 `$size` 傳 `(1024,512)` 而回 `$sizelog2` 傳 `(10,9)`。

## 相對大小

當輸出大小屬性使用&#x200B;*相對繼* [&#x200B; 承方法](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)時，其值會以相對於繼承的對數值&#x200B;*的修飾符*&#x200B;表示。

相對於繼承解析度的修飾值在對數刻度上範圍為 -12 到 +12，預設值為 0。 這表示每超過或低於一個步驟，解析度就會加倍或減半。 右表示範了繼承值為 9（即 512 = 2^9）與 11（即 2048 = 2^11）時，相對解析度在一維度上的變化：

注意，超過 8196 時，大小是 *有*&#x200B;上限的。 此上限由<b>偏好設定[&#128279;](../../interface/preferences-window/preferences-window.md)的「一般</b>」區段中的「烹煮大小限制</b>」設定<b>控制。請注意，使用超高解析度會帶來成比例的效能成本與指數級的記憶體佔用。 此外，圖形處理的限制會對貼圖的最大大小設下硬性限制。

| -5 | -4 | -3 | -2 | -1 | 0 | +1 | +2 | +3 | +4 | +5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 16 | 32 | 64 | 128 | 256 | <b>512</b> | 1024 | 2048 | 4096 | 8196 | 8196 |
| 64 | 128 | 256 | 512 | 1024 | <b>2048</b> | 4096 | 8196 | 8196 | 8196 | 8196 |

>[!NOTE]
>
> 低於 16 的解析度 *沒有* 上限，但不建議降低，因為低於此門檻不會有效能提升。 相反地，效能反而&#x200B;*因為 Substance 引擎</b>的特定實作<b>而下降*。因此，在 Substance 圖表中，請以 16x16 作為一般最小解析度。

## 變更繼承方法

在大多數情況下，根據項目不同，輸出大小屬性的預設 [繼承方式](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 如下：

* 圖表： *相對於父圖*
* 節點： *相對於輸入* ——此情況下使用由節點 [主輸入](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) 繼承的值
* [點陣](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) 圖節點： *絕對* — 請參閱 [Bitmap 資源](../../resources/bitmap-resource/bitmap-resource.md) 頁面及 [效能優化指引](../../learning-tutorials/essentials/best-practices/performance-optimization/performance-optimization-guidelines.md) ，了解原因

點擊節點或圖表的屬性，然後在[「屬性](../../interface/properties/properties.md)」面板中，找到<b>「基底參數</b>」區段的<b>「輸出大小</b>」屬性。點選繼承方法下拉選單，選擇所需的繼承方法。

![輸出大小繼承方法](output-size.resources/change-mode.gif "輸出大小繼承方法"){width="512px"}

## 範例問題

如果你是 Adobe Substance 3D Designer[&#128279;](https://www.adobe.com/tw/products/substance3d-designer.html) 的新用戶，可能會遇到一些常見問題。我們將在下方列出一些範例及解決方案。

+++問題一
**![（錯誤）](output-size.resources/error.svg) 問題**

![範例問題 1](output-size.resources/problem2-bad.png "範例問題 1")



**父尺寸**&#x200B;設定呈&#x200B;*灰色，*&#x200B;且圖表解析度為不理想的 256\*256。

在圖的屬性中，輸出大小屬性的繼承方法被設為 *Absolute*，這會停止繼承，改用任意的值。

**![（勾選）](output-size.resources/check.svg) 解決方案**

![範例問題 1 解答](output-size.resources/problem2-good.png "範例問題 1 解答")



將圖形輸出大小的繼承方法設定為 *相對於父*&#x200B;尺寸。

+++

+++問題二
**![（錯誤）](output-size.resources/error.svg) 問題**

![範例問題 2](output-size.resources/problem1-bad.png "範例問題 2")



上面你可以看到一個情況：圖表的輸出解析度（512\*512）與父圖設定的解析度（1024\* 1024）不同，儘管圖本身設定 *為相對於父*圖。

問題出在 [Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) 節點。 預設&#x200B;*採用絕對*&#x200B;繼承方法，並根據 Bitmap 資源[&#128279;](../../resources/bitmap-resource/bitmap-resource.md)選擇了 512\*512 作為解析。連接其上的節點會設定為 *相對於輸入*，因此其輸出大小會繼承自點陣圖節點。

**![（勾選）](output-size.resources/check.svg) 解決方案**

![範例問題 2 解答](output-size.resources/problem1-good.png "範例問題 2 解法")



將 Bitmap 節點的輸出大小繼承方法設為 *相對於父*&#x200B;節點，這樣問題就能在鏈條後端解決。

+++

+++問題三
**![（錯誤）](output-size.resources/error.svg) 問題**

![範例問題 3](output-size.resources/problem3-bad.png "範例問題 3")



上面你可以看到一個問題，解析度在鏈條中途跳得很高，導致輸出解析度遠高於父節點所定義的範圍。

問題是因為轉換二維[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md)節點的相對修飾符為 3，使輸出變大 8 倍所造成。

**![（勾選）](output-size.resources/check.svg) 解決方案**

![範例問題 3 解法](output-size.resources/problem3-good.png "範例問題 3 解法")



將寬度與高度的相對修飾符設為 0，這樣就不會進行放大。

+++
