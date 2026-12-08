---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/node-library/spline-paths-tools/path-tools/mask-to-paths.html"
breadcrumb-title: ""
description: 使用「遮罩轉路徑」節點將遮罩紋理轉換為路徑資料，以進行程序化路徑生成。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > Spline  Path Tools > Path Tools > Mask to Paths
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 遮罩到路徑
user-guide-description: ""
user-guide-title: ""
source-git-commit: 7226507e2d8cca84ec61fb479e77ad998e3d27d9
workflow-type: tm+mt
source-wordcount: '1113'
ht-degree: 0%
---

# 遮罩到路徑

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![節點圖示](mask-to-paths.resources/mask-to-paths-icon.png "節點圖示")

<b>分類：</b> 樣條與路徑工具>路徑工具

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 說明

將灰階輸入圖案<b>遮色片</b>轉換為輸出路徑</b>中編碼<b>的路徑區段清單。

可控制產生路徑的起始位置及其在清單中的順序。

生成的路徑可以透過專用節點進一步處理——例如 [路徑二維轉換](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/path-2d-transform/path-2d-transform.md)、 [路徑扭曲](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-warp/paths-warp.md) ——或利用 [路徑到樣條](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-to-spline/paths-to-spline.md) 節點轉換成樣條曲線，將形狀映射或散佈在節點上。

</td>
</tr>
</table>

>[!NOTE]
>
> 編碼路徑的方法在「路徑格式規範」[&#128279;](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-format-spe/paths-format-specifications.md)頁面中有說明。

<a name="inputs"></a>

## 輸入

|  |  |
|:---|:---|
| <b>面具</b> <i>灰階</i> | 應轉換為路徑清單的輸入模式。 |

<a name="outputs"></a>

## 輸出

|  |  |
|:---|:---|
| <b>預覽</b> <i>顏色</i> | 在遮色片上合成的預覽圖，以協助視覺化參數的效果。 |
| <b>路徑</b> <i>顏色</i> | 以彩色影像編碼的路徑清單。 每條路徑描述一組已編碼的區段清單。<br>結果可以透過另一個路徑處理節點處理，或送至 [路徑到樣條](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-to-spline/paths-to-spline.md) 節點進一步以樣條處理。 |

<a name="parameters"></a>

## 參數

|  |  |
|:---|:---|
| <b>平滑遮罩</b> <i>浮動</i> | 對輸入遮色片套用平滑效果。<br>當輸入圖案邊緣非常銳利時，這通常會造成雜訊，這很有用。 |
| <b>遮罩閾值</b> <i>浮動</i> | 將用於分離形狀外部（遮&lt; Mask Threshold Value) and the inside (values >罩閾值值）的灰階遮罩</b>值<b>。 |
| <b>Decimate Path</b> <i>浮動</i> | 隱含地控制將產生的線段數量。<br>大量的抽取會讓圓形形狀呈現多邊形，而沒有抽取則會產生幾乎每像素一個線段。<br>合理的分距能更好地匹配直線與曲線的形狀，且不會為直線產生太多中間點。 |
| <b>關閉已開啟的路徑</b> <i>布林</i> | 在開放路徑的起點與終點之間建立一段線段。<br>關閉此功能可能會修正以意想不到的方式穿越你圖案的不良線條，但路徑可能不再封閉。 |
| <b>角閾值</b> <i>浮動</i> | 每個編碼在路徑中的頂點都可以保留一個旗標，用來表示它是硬的（例如一個角）還是光滑的。<br>此參數允許您根據相鄰區段間的角度標記更多或較少的角點。<br><i>注意：</i> 目前任何現有節點都不支援此「角點」標誌，但可於 [路徑頂點處理器](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/paths-vertex-processor/paths-vertex-processor.md) 節點中使用。 您也可以使用 [「路徑」預覽](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/preview-paths/preview-paths.md) 節點來視覺化角落。 |
| <b>路徑啟動模式</b> <i>整數</i> | 選擇每個生成路徑在遮罩中形狀周圍起點的頂點的方法。<br>這在使用專用節點將產生 <b>路徑轉換為樣條</b> 時會有顯著影響，因為多個樣條節點會使用這些樣條的起點與終點。<br>*- 最銳頂點：* 與其前一頂點及後一個頂&#x200B;<br>*點形成最低角度的頂點- 指定方向極點：* 指定方向&#x200B;<br>*上的最後頂點- 最接近指定位置<br>* 的頂點 最遠離指定位置<br>的頂點* 自訂啟動函式：* 使用自訂函式選擇每個路徑起始點的頂點 |
| <b>創業方向</b> <i>浮動</i> | 描述選取啟動頂點方向的角度。 對於每個路徑，會選取該方向的最後一個頂點。<br>這個值是 *旋轉 X 向左向量所使用的圈數* 。 這表示 0 設定方向向量為 （-1， 0），0.25（90 度）則設定方向向量為 （0， 1）。<br><i>注意：</i> 當 <b>路徑啟動模式</b> 設定為「位於指定方向極值頂點」時，此參數可用 |
| <b>新創目標職位</b> <i>Float2</i> | 用於選取啟動頂點的影像位置。<br>對於每個路徑，會根據所選 <b>的路徑啟動模式</b>，選擇最接近或最遠離此位置的頂點。<br><i>注意：</i> 當 <b>路徑啟動模式</b> 設定為「最接近指定位置的頂點」或「最遠離指定位置的頂點」時，此參數可用 |
| <b>啟動功能</b> <i>浮動</i> | 用於選擇啟動頂點的函數。 它會回傳一個浮點數值。<br>對每個頂點，執行函式，並選取函數回傳 *最高結果* 的頂點。<br>可用變數：<br>*-* vertex.cornerness（Float）*）：* 作為角點候選&#x200B;<br>*頂點的分數-* vertex.pos（Float2）*）：* 影像空間<br><i>中的頂點位置注意：</i> 當路徑啟動模式設定為「最接近指定位置的頂點」或「自訂啟動函數」時，此參數可用 |
| <b>訂購模式</b> <i>整數</i> | 對生成路徑排序的方法。<br>路徑的邊界框&#x200B;*（Bbox）的位置或大小*&#x200B;可作為排序路徑的標準。<br>這在使用專用節點將生成<b>路徑轉換為樣條</b>時會有顯著影響，因為多個樣條節點會使用樣條的順序。<br>*- 舊有（快速）：*&#x200B;此節點先前版本所採用的方法，提供顯著優異的效能&#x200B;<br>*- 依 Bbox 中心位置方向排列：*&#x200B;路徑依其 Bbox 中心位置排序，從第一到最後沿指定方向&#x200B;<br>*排列- 依 Bbox Bbox 左上角位置*&#x200B;排列：路徑依其 Bbox 左上角位置，從第一到最後排列於指定方向&#x200B;<br>*- 依 Bbox 大小 - 最大至最小：*&#x200B;路徑依其 Bbox 大小由最大到最小&#x200B;<br>*排序- 依 Bbox 大小 - 從最小到最大：*&#x200B;依 Bbox 大小排序路徑，從最小到最大&#x200B;<br>*- 自訂排序函數：*&#x200B;使用自訂函數排序路徑 |
| <b>訂購方向</b> <i>浮動</i> | 描述路徑方向的角度，用來將路徑從頭到尾排列。<br>這個值是 *旋轉 X 向左方向向量所用來旋轉的圈* 數。 這表示 0 設定方向向量為 （-1， 0），而 0.25（90 度）則設定方向向量為 （0， 1）。 |
| <b>排序函數</b> <i>浮動</i> | 用於排序路徑的函數。 它會回傳一個浮點數值。<br>路徑依據此函數的值，依升序&#x200B;*排列*。換句話說，每個路徑的函數結果就是 *用來排序路徑的排序鍵* 。<br>可用變數：<br>* bbox.center （Float2）：路徑 Bbox 中心<br>的位置 * bbox.topleft （Float2）：路徑 Bbox 左上角<br>的位置 * bbox.size （Float2）：路徑 Bbox 的大小 （X： 寬度，Y： 高度） |

## 範例

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<table>
  <tr>
    <td>
      <img src="mask-to-paths.resources/MaskToPaths-Variant2-Before.jpg" alt="MaskToPaths-Variant2-Before">
      <br><i>之前</i>
    </td>
    <td>
      <img src="mask-to-paths.resources/MaskToPaths-Variant2-After.jpg" alt="MaskToPaths-Variant2-After">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
<td style="border: 0;" valign="top">

<table>
  <tr>
    <td>
      <img src="mask-to-paths.resources/MaskToPaths-Variant1-Before.jpg" alt="MaskToPaths-Variant1-之前">
      <br><i>之前</i>
    </td>
    <td>
      <img src="mask-to-paths.resources/MaskToPaths-Variant1-After.jpg" alt="MaskToPaths-Variant1-After">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![節點範例 2](mask-to-paths.resources/MaskToPaths-Demo2.gif "節點範例 2"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![節點範例 1](mask-to-paths.resources/MaskToPaths-Demo1.gif "節點範例 1"){zoomable="yes"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![節點範例 3：啟動模式](mask-to-paths.resources/MaskToPaths-Demo3.gif "節點範例 3：啟動模式"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![節點範例 3：排序模式](mask-to-paths.resources/MaskToPaths-Demo4.gif "節點範例 3：排序模式"){zoomable="yes"}

</td>
</tr>
</table>
