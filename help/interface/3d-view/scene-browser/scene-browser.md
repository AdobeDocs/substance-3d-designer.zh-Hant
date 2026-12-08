---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/3d-view/scene-browser.html"
breadcrumb-title: ""
description: 使用場景瀏覽器來瀏覽和管理視窗中的 3D 場景元素、材質與物件。
helpx_creative_field: ""
helpx_description: Designer > Interface > 3D view > Scene browser
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 場景瀏覽器
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '789'
ht-degree: 0%
---

# 場景瀏覽器

3D 視圖的場景瀏覽器會列出場景中的所有元素及其階層結構。

它提供選取物件、切換可見性，以及選擇哪些材質要 [覆蓋場景材質](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)的控制。

由於 Designer 使用 [USD](https://openusd.org/release/index.html) 來描述和管理其場景，其術語與概念都可在該場景樹中找到。

透過點擊 3D 視圖場景工具列[&#128279;](../../../interface/3d-view/3d-view.md)中專屬的切換按鈕![](scene-browser.resources/sceneBrowser-toggleButton.png)來顯示。

![場景瀏覽器 - 已載入的 3D 場景](scene-browser.resources/loaded3DScene.png "場景瀏覽器 - 已載入的 3D 場景"){zoomable="yes"}

## 場景樹

<table>
<tr style="border: 0;">
<td width="70.00%" style="border: 0;" valign="top">

場景瀏覽器會顯示以階層樹狀排列的物件清單。

物件會被父子化到其他物件，直到場景根節點。 父物件有一個箭頭按鈕，用來展開或摺疊其子物件的清單。

部分物件具有可在屬性停靠中選取時顯示與編輯[&#128279;](../../../interface/properties/properties.md)的屬性：環境、攝影機、燈光、`Mesh`物件及材質[覆寫](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)。

</td>
<td width="30.00%" style="border: 0;" valign="top">

![場景瀏覽器 - 場景樹](scene-browser.resources/sceneBrowser-sceneTree.png "場景瀏覽器 - 場景樹"){zoomable="yes"}

</td>
</tr>
</table>

將游標停留在樹狀結構中的任一項目上幾秒鐘，即可顯示包含以下資訊的工具提示：

* <b>路徑：</b> 場景中物件的完整路徑。
* <b>TypeName：</b> 物件的 USD 類型。
* <b>文件說明：</b> 關於物件作為 USD 場景元素的詳細資訊。

網格還有額外資訊：頂點數、面數和 UV 數。

### 設計師新增的物件

<table>
<tr style="border: 0;">
<td width="70.00%" style="border: 0;" valign="top">

設計師會為任何已載入的場景新增一些物件。 由 Designer 新增的物件會以粗體</b>標示<b>。

在使用「編輯...」時在「燈光」、「相機」和「環境」選單中操作，這些物件即為正在編輯的物件，無論場景中是否存在其他燈光、相機或環境。

這些物件在匯出[&#128279;](../../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md)時會包含在場景中。

</td>
<td width="30.00%" style="border: 0;" valign="top">

![場景瀏覽器 - 設計師新增的物件以粗](scene-browser.resources/sceneBrowser-addedByDesigner.png "體列出場景瀏覽器 - 由設計師新增的物件以粗體列出"){zoomable="yes"}

</td>
</tr>
</table>

* <b>攝影機：</b> 場景的預設攝影機。 這是你在 Designer 中唯一可以互動的相機。 載入場景中包含的任何攝影機都會被加入預設攝影機的預設值。
* <b>環境：</b> 場景的預設環境。 套用到場景環境的任何貼圖，只會套用到該環境。 同樣地，旋轉環境只會影響該環境。\
  當載入的場景包含一個或多個環境燈（[以 USD 為 DomeLight](https://openusd.org/release/user_guides/schemas/usdLux/DomeLight.html) ）時，預設環境會自動停用，以免干擾場景的環境光照。
* <b>點燈 #：</b> 如果在「燈光」>「編輯」屬性中啟用了 Designer 的任何一點燈，每個點燈都會被加入場景中。

## 切換場景中的物件

### 所有類型

場景中任何物件都可以啟用或停用。 停用後，物件不再對場景有貢獻：不會投射陰影、發射或反射光線。

父物件的狀態會延續到其子物件，因此停用父物件也會使其子物件失效。

物件的可見性可以透過點擊其眼睛按鈕 ![](scene-browser.resources/sceneBrowser-eyeButton.png) 或從其情境選單切換。 選單中提供更多管理場景物件可見性的操作：

* <b>隱藏：</b> 停用所選物件。
* <b>顯示：</b> 啟用所選物件。

某些動作特別會影響網格的可見性：

* <b>僅顯示：</b> 停用所有網格，僅關閉所選網格及其子網格。
* <b>顯示全部：</b> 啟用所有網格。

父物件具有以下額外動作：

* <b>隱藏子項：</b> 遞迴停用所選物件的所有子項。
* <b>顯示子項：</b> 以遞迴方式啟用所選物件的所有子項。
* <b>展開所有子項：</b> 遞迴展開所選物件下所有子項清單。
* <b>摺疊所有子項：</b> 遞迴地摺疊所選物件下所有子項清單。

![場景瀏覽器 - 切換物件可見](scene-browser.resources/sceneBrowser-toggleVisibility.gif "性場景瀏覽器 - 切換物件可見性"){zoomable="yes"}

### 環境

任何環境燈（DomeLight）的可見性都可以像其他物件一樣啟用或停用。

當環境燈被關閉時，其對場景的照明貢獻也會被停用。

如果啟用多個環境燈，它們的燈光貢獻會&#x200B;*累積。*

![場景瀏覽器 - 切換環境可見](scene-browser.resources/sceneBrowser-toggleEnvLights.gif "性場景瀏覽器 - 切換環境可見性"){zoomable="yes"}

### 光源

場景中的任何燈光也是一樣：每個燈都能單獨切換。

![場景瀏覽器 - 切換燈光可見](scene-browser.resources/sceneBrowser-toggleLights.gif "度場景瀏覽器 - 切換燈光可見度"){zoomable="yes"}

## 連網材料

場景瀏覽器也允許您將任何被覆寫的材質與 3D 檢視的 [材質選單](../../../interface/3d-view/3d-view.md)中由設計師列出的另一個材質連結。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Designer 列出的材質是場景樹中至少用於某個網格的材質物件。

當 [覆](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md) 寫這些材質時，Designer 會建立一份複本，並加上數字後綴。

被覆寫的材質會在其情境選單中提供額外項目：「[已連接材質](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)」子選單列出所有可用可用材料，這些材質可用來覆寫此材質。

</td>
<td style="border: 0;" valign="top">

![場景瀏覽器 - 連接材質](scene-browser.resources/sceneBrowser-connectedMaterial.png "場景瀏覽器 - 連接材質"){zoomable="yes"}

</td>
</tr>
</table>
