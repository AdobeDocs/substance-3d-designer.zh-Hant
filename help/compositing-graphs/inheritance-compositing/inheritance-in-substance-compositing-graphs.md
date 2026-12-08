---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/inheritance-in-substance-compositing-graphs.html"
breadcrumb-title: ""
description: 了解 Substance 合成圖中的繼承運作方式，以建立可重複使用的圖階層與變體。
helpx_creative_field: ""
helpx_description: Designer > Substance graphs > Inheritance in Substance graphs
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 實體圖中的繼承
user-guide-description: ""
user-guide-title: ""
source-git-commit: 8822ab86999c970650785988f1fb7464fba9ae21
workflow-type: tm+mt
source-wordcount: '1668'
ht-degree: 0%
---

# 實體圖中的繼承

本頁說明繼承如何在 Substance 3D Designer[&#128279;](https://www.adobe.com/tw/products/substance3d-designer.html) 中應用[於 Substance 圖表](../../compositing-graphs/substance-compositing-graphs.md)，以及繼承對圖形輸出的影響。

![繼承方法](inheritance-in-substance-compositing-graphs.resources/inheritance-overview-1.png "繼承方法"){zoomable="yes"}

## 概觀

Substance 圖中的所有節點都可以 *從來源繼承* 某些參數的值。 繼承意指在來源端變更值時，所有繼承該來源節點都會 *同步* 變更。 這是支撐 Substance 3D Designer 在生成參數化資產方面強大力量的基本概念之一。

### 繼承方法

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![「絕對」繼承方法](inheritance-in-substance-compositing-graphs.resources/ds-inheritance-absolute.png "圖示「絕對」繼承方法圖示"){width="128"}

<b>絕對</b>

不繼承，參數值以任意且局部&#x200B;*的方式定義*

</td>
<td style="border: 0;" valign="top">

![「相對於輸入」繼承方法](inheritance-in-substance-compositing-graphs.resources/ds-inheritance-relative-to-input.png "的圖示「相對於輸入」繼承方法的圖示"){width="128"}

<b>相對於輸入</b>

該值是從連接至節點主輸入&#x200B;*端*&#x200B;的資料繼承而來

</td>
<td style="border: 0;" valign="top">

![「相對於父」繼承方法](inheritance-in-substance-compositing-graphs.resources/ds-inheritance-relative-to-parent.png "的圖示「相對於父」繼承方法的圖示"){width="128"}

<b>相對於父</b>

此值是從 *節點或圖形的父* 節點繼承而來

</td>
</tr>
</table>

![繼承方法示範繼](inheritance-in-substance-compositing-graphs.resources/inheritance-overview.gif "承方法示範"){zoomable="yes"}

繼承方法適用於節點的 [基礎參數](../../compositing-graphs/graph-parameters/graph-parameters.md)，基參數是所有節點共有的參數集合，用來控制 *節點行為的基本面向* 。 這些參數包括：

* **輸出大小**
* **輸出格式** （即位元深度）
* **像素大小**
* **像素比例**
* **平鋪模式**
* **隨機種子**

這應該能讓你了解單一&#x200B;*節點的變化*&#x200B;如何影響該節點下游&#x200B;*所有節點的*&#x200B;解析度、精度與平鋪行為。

>[!WARNING]
>
> 理解本頁討論概念的重要提醒： *實例節點* 是 [代表另一個圖](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)中某圖的節點，具有 *其獨立的參數值*，因此稱為 *實例*。\
> 例如，同一圖中的兩個 [Perlin 雜訊](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/noises/perlin-noise/perlin-noise.md)節點，都是同一來源圖（`perlin_noise`在 `noise_perlin_noise.sbs`中）的表示&#x200B;**，並各自&#x200B;*擁有自己的參數值*&#x200B;集合。

>[!NOTE]
>
> **輸出大小：**&#x200B;使用![](inheritance-in-substance-compositing-graphs.resources/props-output-size-lock.jpg)鎖定按鈕讓 Height 值&#x200B;*與 Width 值相符*\
> **隨機種子：** 使用 ![](inheritance-in-substance-compositing-graphs.resources/prop-randomise.jpg) 按鈕為隨機種子指派新的隨機值。

## 進行變更

### 變更繼承方法

在屬性面板中，節點屬性的基底參數[&#128279;](../../compositing-graphs/graph-parameters/graph-parameters.md)區段中列出的所有參數，在其標籤對面都會有一個（圖示）<b>「設定繼承方法</b>」下拉選單按鈕。\
此按鈕讓您選擇應用於參數的繼承方法。

![變更繼承方法](inheritance-in-substance-compositing-graphs.resources/inheritance-change.gif "變更繼承方法"){width="512px"}

在大多數情況下， *節點*&#x200B;的基底參數會設定為 *相對於輸入*&#x200B;的相對於，以利用串接節點的程序行為;而 *圖形*&#x200B;的基底參數則設 *為相對於父*&#x200B;節點，讓全域參數能根據圖形所處的情境調整。

### 調整繼承值

某些基礎參數，例如[輸出大小](../../compositing-graphs/output-size/output-size.md)、像素大小或隨機種子，可以相對繼承值&#x200B;*進行調整*。

例如，當 Output Size 參數使用&#x200B;*「相對於...*&#x200B;繼承」方法時，值或`(1, -1)`表示 X 的繼&#x200B;*承值解析度高出一次方解析度，且比繼承值低**一次*&#x200B;方解析度，例如：

* 繼承價值： `(9, 9)` 即 `2^9, 2^9 = 512, 512`
* 相對價值： `(1, -1)` 即 `2^(9+1), 2^(9-1) = 256, 1024`

>[!NOTE]
>
> [輸出大小](../../compositing-graphs/output-size/output-size.md)頁面深入探討這個關鍵的基底參數，建議閱讀以了解節點最終解析度的計算方式。

如果函數套用到基礎參數，該函數的結果也會使用該參數的繼承方法來解讀。\
以輸出大小為例為例，若函數旨在將繼承的解析度在 X 和 Y 上加倍，應 `(2, 2)` 輸出整數 2 的值。

## 節點與圖的父子關係

在使用相對於父繼承方法時，您應該了解在特定情境下該父繼承究竟是什麼。

節點的父節點就是 *它所處的圖* 。

圖的父層是 *它所處的情境* ：

* 如果該圖是一個子圖，作為實例節點&#x200B;*實例化到另一個宿主圖*&#x200B;中，那麼該子圖的父圖就是實&#x200B;*例節點*。該實例節點的父節點是 *主機圖*。
* 如果該圖是根圖，那麼父圖就是 *應用程式本身* ，以及該應用程式為給定參數設定的任何值。 例如，圖表會繼承<b>圖形檢視工具列[&#128279;](../../interface/the-graph-view/the-graph-view.md)中設定的 Parent Size</b> 參數。

>[!WARNING]
>
> 在將套件發佈到 Substance 3D 資產檔案（SBSAR）時，父子關係會依 *現狀* 套用。 這表示將任何參數設定為 *Absolute* 繼承方法，該參數會 *鎖定* 在已發佈資產中的當前值。\
> 雖然這對於點陣[&#128279;](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)圖節點或[最佳化等用途](../../learning-tutorials/essentials/best-practices/performance-optimization/performance-optimization-guidelines.md)來說是理想的，但我們&#x200B;*強烈*&#x200B;建議在處理 Substance 圖時使用&#x200B;*相對*&#x200B;繼承方法，除非有&#x200B;*明確且刻意的目的*。

### 情境內編輯

在圖形實例節點上使用 [情境內編輯](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) 時，該圖的父節點就是 *實例節點*。 在此情況下，<b>圖形檢視工具列[&#128279;](../../interface/the-graph-view/the-graph-view.md)中的父尺寸</b>設定會被&#x200B;*停用*，因為圖形會繼承實例節點的基礎參數。

此特性是&#x200B;*上下文編輯的重點*，應在&#x200B;**&#x200B;設定繼承方法及評估任何節點基底參數的當前值時納入考量。

## 具有多重輸入的繼承

當圖有多個輸入時，每個輸入可能繼承其離散輸入資料或圖本身，視其繼承方法而定：

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![「相對於輸入」繼承方法](inheritance-in-substance-compositing-graphs.resources/ds-inheritance-relative-to-input.png "的圖示「相對於輸入」繼承方法的圖示"){width="128"}

<b>相對於輸入</b>

輸入會繼承其離散輸入資料，不論圖形的基底參數為何。 這對於控制每次輸入的資料非常有幫助。

</td>
<td style="border: 0;" valign="top">

![「相對於父」繼承方法](inheritance-in-substance-compositing-graphs.resources/ds-inheritance-relative-to-parent.png "的圖示「相對於父」繼承方法的圖示"){width="128"}

<b>相對於父</b>

輸入是從圖中繼承而來，而它接收到的資料也會相應調整。

</td>
<td style="border: 0;" valign="top">



</td>
</tr>
</table>

### 主要輸入

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![主要輸入色/灰階](inheritance-in-substance-compositing-graphs.resources/inheritance-primary-input-both.png){width="64"}

</td>
<td width="25%" style="border: 0;" valign="top">

![主要輸入顏色](inheritance-in-substance-compositing-graphs.resources/inheritance-primary-input-color.png){width="64"}

</td>
<td width="25%" style="border: 0;" valign="top">

![主要輸入灰階](inheritance-in-substance-compositing-graphs.resources/inheritance-primary-input-grayscale.png){width="64"}

</td>
<td width="25%" style="border: 0;" valign="top">
</td>
</tr>
</table>

其中一個輸入可設定為圖形的主要&#x200B;**輸入**，方法是點擊&#x200B;**該[輸入](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md)節點的右鍵**，並在情境選單中選擇&#x200B;**「設為主要輸入**」選項。

</td>
<td width="40%" style="border: 0;" valign="top">

![輸入連接器類型](inheritance-in-substance-compositing-graphs.resources/inheritance-primary-input.png "輸入連接器類型"){zoomable="yes"}

</td>
</tr>
</table>

當圖被實例化到另一個圖中作為實例節點時，所有設定 *為相對於輸入* 的實例節點基參數都會繼承與 *該輸入*&#x200B;相關的資料。 實例節點的主輸入可透過連接器上的小暗點來識別。

其他設定為 *Relative to parent* 的輸入會繼承相同的 Base 參數值，因為它們繼&#x200B;*承自圖形，而*&#x200B;圖形&#x200B;*繼承自實例節點\**，而圖則繼承自主輸入。

\*：若圖形採用*&#x200B;相對於父* 繼承法，則此情況為真。

## 範例

以下是一些涵蓋不同繼承情形的例子，以及以下演員所設定的繼承方法之間的互動，從上而下：

1. 應用
2. 宿主圖
3. 主機圖中的實例節點
4. 子圖——即實例節點所參考的圖
5. 子圖中的節點

*演員的繼承方法*&#x200B;集合會以橘色顯示在其上方。*繼承*&#x200B;到來源的流向以橘色線條顯示。

字母代表 *獨立的* 基礎參數集合，並有助於追蹤哪些資料由哪個角色繼承。

+++ 範例 A

![繼承圖 A](inheritance-in-substance-compositing-graphs.resources/inheritance-schematic-a.png "繼承圖 A"){zoomable="yes" align="center" width="60%"}

+++

+++ 範例B

![繼承圖 B](inheritance-in-substance-compositing-graphs.resources/inheritance-schematic-b.png "繼承圖 B"){zoomable="yes" align="center" width="60%"}

+++

+++ 範例 C

![繼承圖 C](inheritance-in-substance-compositing-graphs.resources/inheritance-schematic-c.png "繼承圖 C"){zoomable="yes" align="center" width="60%"}

+++

+++ 範例 D

![繼承圖 D](inheritance-in-substance-compositing-graphs.resources/inheritance-schematic-d.png "繼承圖 D"){zoomable="yes" align="center" width="60%"}

+++

## 範例專案

<table style="border: 0">{{sample-inheritance}}
</table>

## 繼承問題故障排除

當你建構圖並增加其複雜度時，可能會遇到因繼承而產生的意料之外結果。 如果某個節點的輸出解析度或精度（例如位元深度）不正確，你應該往繼承鏈&#x200B;*上一層追蹤*，找出這些值的來源。

一個好的起點是檢查節點下方顯示的資料：這些包括該節點第一個輸出&#x200B;*輸出影像的解析度、色彩格式和精度*。雖然理解解析度很簡單，但第二項資料值得詳述：

* *字母前綴*&#x200B;指的是圖片的色彩格式：
  * <b>L</b>：亮度（即灰階）
  * <b>C</b>：顏色
* 這些 *數字* 代表影像的位元深度，從最低到最高排列：
  * <b>8</b>：8 位元整數（0-1 共 256 步）
  * <b>16</b>：16 位元整數（0-1 中共 65,536 步）
  * <b>16F</b>：16 位元浮點數（超過 0-1 的低精度值，包括負數）
  * <b>32F</b>：32 位元浮點數（超過 0-1 的高精度值，包含負數）

如果節點有多於一個輸出，你可以用兩種簡單方式檢查它們的解析度和精度：

* 在輸出連接器&#x200B;*上按<b>兩下 LMB*</b>，即可在 2D 視圖[&#128279;](../../interface/2d-view/2d-view.md)中顯示影像，並檢查 2D 視圖視窗左下角&#x200B;*顯示*&#x200B;的影像資訊
* 建立一個 [Levels](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/levels/levels.md) 或 [Transformation 2D](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md) 節點，並將其輸入連接到你想檢查的輸出。 節點預設會 *繼承輸出，* 然後你可以檢查節點下方的值。

現在你可以往上走，看看圖中節點鏈 *上的第一個出現意外值的節點* 。 檢查其基礎參數的繼承方法。

如果沒有任何異常且該節點是實例節點，你需要更深入地打開該實例節點所參考的圖表。 從圖的輸出節點開始重複這個過程，往上游延伸。

### 一個常見的例子

特別是， *主要輸入* 概念容易 *被忽略* ，可能導致繼承問題。

[Blend](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md) 節點非常容易受到這種影響，因為它被使用得非常頻繁。其 <b>背景</b> 輸入即為主要輸入。

![輸出大小繼承](inheritance-in-substance-compositing-graphs.resources/inheritance-blend.png "輸出大小繼承"){width="512px" zoomable="yes"}

你需要注意混合兩個輸入的順序：如果你想要保持解析度和精度的輸入，應該連接到背景輸入，前提是你需要的混合模式允許。 如果沒有，那你可能需要調整混合節點的基底參數及其繼承方法來補償。
