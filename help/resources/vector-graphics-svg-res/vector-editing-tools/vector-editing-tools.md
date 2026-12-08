---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/resources/vector-graphics-svg-resource/vector-editing-tools.html"
breadcrumb-title: ""
description: 使用向量編輯工具在 Substance 3D Designer 中建立並修改 SVG 圖形，以製作程序化材質。
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource > Vector editing tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 向量編輯工具
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1866'
ht-degree: 1%
---

# 向量編輯工具

本頁說明 2D 檢視[&#128279;](https://docs.substance3d.com/display/SDDOC/2D+view)面板中適用於相容向量圖形的編輯工具。


## 概觀

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

[2D 檢視](https://docs.substance3d.com/display/SDDOC/2D+view)面板提供基本的向量編輯工具，讓您能直接在 Substance 3D Designer[&#128279;](https://www.adobe.com/tw/products/substance3d-designer.html) 中手動&#x200B;*建立或編輯向量圖形*。這些工具特別有用，例如快速建立 *遮罩* 或 *圖案*。

這些工具支援筆輸入。 為了善用手繪顯示器，你可以[先把 2D 檢視](https://docs.substance3d.com/display/SDDOC/2D+view)面板拆下來[&#128279;](https://docs.substance3d.com/display/SDDOC/Customizing+your+workspace)，然後把它放到任何看起來更方便上色的配置中調整大小。

編輯可以 *單獨*&#x200B;復原，而在編輯向量影像時，2D 檢視面板的其他功能仍 *可使用* ，例如 [直方圖](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Histogram) 面板、 [平鋪顯示](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Viewport)和 [背景影像](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Backgroundimage)。

</td>
<td style="border: 0;" valign="top">

![](vector-editing-tools.resources/2dview-vectorediting-main.png){zoomable="yes"}

</td>
</tr>
</table>

>[!IMPORTANT]
>
> 您只能編輯[新建或匯](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources)入的向量圖形資源[&#128279;](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)。

>[!TIP]
>
> 有 Adobe Illustrator **權限**&#x200B;的使用者可以在 Illustrator 中製作向量圖形，然後將 Illustrator 檔案（`.ai`）匯入 Designer，直接將檔案中的畫板以點陣圖的形式用於圖表。
>
> 在專屬頁面了解更多： [匯入 Illustrator 檔案](../../ai-artboard-resource/ai-artboard-resource.md)


## 啟用向量編輯工具

當符合向量圖形影像的下列條件時，向量編輯工具會在 2D 檢視[&#128279;](https://docs.substance3d.com/display/SDDOC/2D+view)面板中自動啟用：

* 向量圖形影像是 [新取得或匯入的](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources) 資源
* 點陣圖會顯示在 2D 檢視[&#128279;](https://docs.substance3d.com/display/SDDOC/2D+view)面板中

**&#x200B;新的向量圖形影像可透過以下方式建立：

* 在[檔案總管](https://docs.substance3d.com/display/SDDOC/The+Explorer+Window)面板中，按一下 SBS 套件&#x200B;*或套件內資料夾&#x200B;**上的* RMB 以開啟其情境選單，然後開啟&#x200B;**「新增&#x200B;**」子選單並選擇 &#x200B;** SVG** 選項
* 在圖表[&#128279;](https://docs.substance3d.com/display/SDDOC/The+Graph+view)中建立一個 [SVG 節點](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)，並在情境選單中選擇「**從新資源...**」選項

**「新增向量資料**」視窗會開啟，讓您設定&#x200B;*新向量圖形資源的名稱*&#x200B;與&#x200B;*解析度*。

>[!TIP]
>
> 為了讓向量編輯工具達到最佳效能，我們建議使用解析度為 *二* 的冪次方的向量圖形圖片——例如 128、256、512、1024 等 ...

### 從其他軟體匯出向量圖形

Designer *僅* 支援使用 **SVG** 檔案格式的向量圖形。

為了在 Designer 及其編輯工具中獲得最佳的相容性與可靠性，請確保所有物件都已轉換為輪廓&#x200B;*，並以平面*&#x200B;顏色&#x200B;*解組為*&#x200B;分離&#x200B;*物件，這樣*&#x200B;以下任何物件都不會殘留&#x200B;*：*

* **文字**
* **漸層**
* **圖案** （包括填色與描邊輪廓）
* **風格**

**Adobe Illustrator** 使用者可參考附上的圖片以取得建議的 SVG *匯出設定。*

+++ Adobe Illustrator 匯出選項

![Illustrator SVG](vector-editing-tools.resources/demo-svg.png "匯出選項Illustrator SVG 匯出選項"){width="80%" align="center" zoomable="true"}

+++

>[!NOTE]
>
> 若要進一步了解 SVG 的限制、從其他軟體匯出以及在 Designer 中的 SVG 屬性，請參閱 [向量圖形（SVG）資源](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) 區塊。


## 工具

繪畫工具與選項排列在 *2D 檢視[&#128279;](https://docs.substance3d.com/display/SDDOC/2D+view)面板內的工具*&#x200B;列中。這些工具列可透過點擊並按住其控制柄&#x200B;*上的 LMB **（以三條線顯示）來移動至*面板任一側&#x200B;*或浮*動工具列&#x200B;*，然後在所需位置放開**&#x200B;LMB **。***

啟用向量編輯工具時，會顯示兩個工具列：

* **工具選擇**&#x200B;**工具列**：讓您&#x200B;*選擇&#x200B;**工具以及填色/輪廓顏色*，預設位於 &#x200B;** 2D 檢視面板左側
* **工具選項工具列**：讓您設定&#x200B;*目前所選工具*&#x200B;的選項&#x200B;**，預設位於 *2D 檢視面板的上方*

鍵盤快速鍵讓您能快速存取工具，並以括號標示在工具/函式名稱後方：

+++ 色彩選擇

![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-primary.png)![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-secondary.png)**「顏色選取&#x200B;***縮圖*」可讓您為向量圖形定義&#x200B;*填色*&#x200B;與&#x200B;*輪廓*&#x200B;顏色。您可以透過以下方式開啟 **這些顏色的色彩編輯器** ：

* **填色：** 點擊 *填色* 縮圖（上方），或在畫布上雙擊 LMB

* **輪廓顏色：**&#x200B;點擊輪廓&#x200B;*顏色縮圖（底部），或*&#x200B;按住 Ctrl 鍵&#x200B;*並雙擊畫布*&#x200B;上的 LMB 鍵

設定的顏色接著會套用到 *目前選取的形狀*&#x200B;上。

如果目前&#x200B;*輪廓顏色是*&#x200B;黑色&#x200B;*——例如亮度 0 或 RGB（0， 0， 0）—在你*&#x200B;點選輪廓顏色縮圖&#x200B;*之前，該輪廓*&#x200B;顏色不會&#x200B;**&#x200B;套用到所選形狀上。

+++

+++ 轉型

![轉換工具](vector-editing-tools.resources/2dview-vectorediting-transformation.png "轉換工具"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-transformation.png)**變形**&#x200B;工具（V）可以選取形狀，這些形狀隨後會被納入變形工具中。\
此裝置允許您執行以下動作：

| 動作 | 說明 |
| :-- | :-- |
| **動起來** | 在裝置內&#x200B;*點擊並按住 LMB*。 |
| **規模** | 點擊並按住 LMB 鍵在裝置上的任一 *方形控制柄* 上，可將 *物件水平、垂直或兩者皆縮放* 。 預設情況下，縮放會相對到裝置另一側的握把&#x200B;**&#x200B;來進行。你可以按住 Alt 鍵來相對調整&#x200B;*到裝置的中心*，按住 Shift 鍵則鎖定&#x200B;**&#x200B;裝置的寬高&#x200B;*比例*。 |
| **旋轉** | 在裝置&#x200B;*外*&#x200B;的任一&#x200B;*方形控制點*&#x200B;旁按住 LMB。 |

+++

+++ 節點

![節點工具](vector-editing-tools.resources/2dview-vectorediting-node.png "節點工具"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-node.png)**節點**&#x200B;工具（A）讓您選取所選形狀的個別頂點（即節點），並編輯其位置與控制柄，並新增或移除頂點。選取形狀後，可以執行下列動作：

| 動作 | 說明 |
| :-- | :-- |
| **新增頂點** | 形狀輪廓上的Ctrl+LMB |
| **移除頂點** | 頂點上的Ctrl+LMB |
| **移動頂點** | 在頂點上保留LMB |
| **移動頂點控制代碼** | 握住把手上的LMB |
| **獨立移動頂點控制代碼** | 按住Alt+LMB鍵於操作框。 請注意，控制代碼將經過&#x200B;*解除連結*，直到&#x200B;*重設*&#x200B;為止 |
| **重設控制代碼** | 按一下頂點上的Alt+LMB。 控制代碼將重設為&#x200B;*頂點位置* |
| **移動重設頂點控制代碼** | 在頂點上按住Alt+LMB。 將會顯示&#x200B;*已連結*&#x200B;個控制代碼 |

+++

+++ 形狀

![圖案工具](vector-editing-tools.resources/2dview-vectorediting-main.png "圖案工具"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icons-shape.png) **形狀**&#x200B;工具(M)提供一組基本形狀，使用目前的&#x200B;*填滿*&#x200B;顏色，可建立並編輯：

* 矩形
* 橢圓
* 圓角矩形：圓角有一個鎖定的半徑。
* 多邊形：建立八邊形。

若要繪製基本圖，請從其&#x200B;*角*&#x200B;的任何角將LMB保持在畫布中的任何位置。 按住Alt+LMB以從其&#x200B;*中心*&#x200B;繪製形狀。

+++

+++ 筆

![鋼筆工具](vector-editing-tools.resources/2dview-vectorediting-pen.png "鋼筆工具"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-pen.png) 鋼 **筆** 工具（P）讓您使用目前 *的填色* 繪製新的自訂形狀。 提供兩種模式： **路徑模式** 與 **自由手模式**。

**路徑**

形狀會一次繪製一個頂點。 以下控制項可用：

| 動作 | 說明 |
| :-- | :-- |
| **新增直入/直出頂點** | 點擊 LMB |
| **加入曲線入/曲線出頂點** （對齊切線） | 按住左鍵並拖曳 |
| **在頂點** 新增曲線入/出曲線（未對齊的切線） | 按住 LMB 拖曳，然後按住 Alt+LMB |
| **新增曲線內向/直向頂點** | 這和曲線入/曲出頂點（不對齊的切線）相同，但出線必須放在 *新頂點上方* |
| **新增直線入/曲出頂點** | 按住 Alt+LMB 並拖曳 |
| **在下一個頂點上閉合形狀** | 按住 Ctrl 鍵 |
| **目前頂點上的閉合形狀** | 按下 Enter 鍵，或在目前圖形的第一個頂點&#x200B;*上按一下 LMB*&#x200B;鍵 |

**徒手**

可讓您在按住 LMB 的同時拖曳筆在畫布上，直接繪製形狀。

頂點會 *自動沿著筆劃放置* ，使得產生的路徑盡可能與筆劃相符。 描邊結束時，圖形會 *自動關閉* ，將第一個頂點連接到描邊中的最後一個頂點。

+++

+++ 擠出

![擠出工具](vector-editing-tools.resources/2dview-vectorediting-extrude.png "擠出工具"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude.png)**擠出**&#x200B;工具（E）*會將一個設定*&#x200B;直徑&#x200B;*的形狀相加*，該形狀沿所選&#x200B;*繪圖模式*&#x200B;繪製，並依照選項工具列中設定的合併模式&#x200B;*在畫布*&#x200B;中套用結果。

目前可用的繪圖模式如下：

| 繪圖模式 | 說明 |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-freeformpng.png)**自由形式** | 按住 LMB 時，將&#x200B;*筆拖曳在畫布上，直接繪製形狀*。<br>當筆劃結束時，形狀會被加在一起。 |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-polygonal.png)**多邊形** | 按一下 LMB 以新增角度，一次繪製一個面&#x200B;*的形狀*。<br>按下 Enter 鍵時，圖形會被加在一起。<br><br>繪製的形狀可透過以下參數進行控制：<ul><li><b>大小</b>：控制在游標位置繪製的放射狀圖形的直徑。</li><li><b>平滑度</b>：控制在筆劃結束時，繪製形狀應被 *平滑化並簡化* 的程度。</li></ul> |

完成圖面後，該圖形會被加入，並透過以下可用的 *合併模式*&#x200B;之一與目前選取的圖形合併：

| 合併模式 | 說明 |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-nomerge.png)**禁止合併** | 該圖形會以獨立物件&#x200B;*的形式繪*&#x200B;製在所選圖形&#x200B;*之上*。 |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-union.png)**工會** | 該圖形會 *被加入* 所選的圖形中。 |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-subtract.png)**減法** | 該形狀會從 *所選圖形中切割出來* 。 |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-intersection.png)**交會處** | 只 *保留新形狀與選取圖形中重* 疊的部分。 |

+++


## 形狀操作

![形狀操作](vector-editing-tools.resources/2dview-vectorediting-shape-operations.png "形狀操作"){zoomable="yes"}

除了上述工具外，還可透過點擊右鍵時的右鍵選單，對 *所選圖形*&#x200B;執行多項操作。 這些操作幾乎全都有鍵盤快速鍵（括號內），並依下列類別組織：

+++ 新增與移除圖形

| 動作 | 捷徑 | 說明 |
| :-- | :-- | :-- |
| **複製選取** | Ctrl + C | 將選取的圖形複製到剪貼簿 |
| **剪接選擇** | Ctrl + X | 將選取的圖形複製到剪貼簿並 *移除* 這些圖形 |
| **膏** | Ctrl + V | 在游標位置建立目前在剪貼簿 *中複製的圖形* |
| **貼上原位** | Ctrl + Shift + V | 在剪貼簿 *中，於複製的形狀位置建立目前已複製的形狀* |
| **刪除選取範圍** | 刪除 | 移除選取的圖形 |

+++

+++ 排列形狀

形狀被堆 *疊成一堆，*&#x200B;這 *決定了畫布上形狀的排列順序* ——也就是說，哪個形狀在上面。 預設情況下，新形狀會在畫布上&#x200B;*方建立*，以下控制項可讓您變更此排列：

| 動作 | 捷徑 | 說明 |
| :-- | :-- | :-- |
| **帶到前面** | 首頁 | *將*&#x200B;所選圖形提升至&#x200B;*圖形堆疊的最頂端* |
| **向前提出** | 翻頁 | *將*&#x200B;選取的形狀&#x200B;*在形狀堆疊中提升一級* |
| **往後傳送** | 向下翻頁 | *將*&#x200B;選取的形狀在形狀堆疊中向下降低&#x200B;*一級* |
| **返回** | 結束 | *將*&#x200B;所選圖形&#x200B;*降至形狀堆疊的最底部* |

+++

+++ 傳送到新的 SVG 影像

您可以使用目前影像中的圖形，在目前套件中建立&#x200B;*新的 [SVG 資源](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)*。[&#128279;](../../../before-you-start/overview/overview.md)為此，以下行動可行：

| 動作 | 說明 |
| :-- | :-- |
| **將選取內容複製到新的 SVG** | 建立新的 SVG 資源，並將選取的圖形&#x200B;**&#x200B;複製到此新影像中。 |
| **將選取範圍剪下至新的 SVG** | 建立新的 SVG 資源，將選取的圖形&#x200B;*複製到新影像中的原位*，並&#x200B;*從目前影像*&#x200B;中移除&#x200B;*。* |

+++
