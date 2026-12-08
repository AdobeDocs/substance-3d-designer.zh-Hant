---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/technical-issues/3d-view-issues.html"
breadcrumb-title: ""
description: 排除 Substance 3D Designer 中 3D View 的問題，包括渲染、顯示及效能問題。
helpx_creative_field: ""
helpx_description: Designer > Technical issues > 3D View issues
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 3D 檢視問題
user-guide-description: ""
user-guide-title: ""
source-git-commit: 8c00de634e31b4f71866b51f65904f33d032fe70
workflow-type: tm+mt
source-wordcount: '1727'
ht-degree: 0%
---

# 3D 檢視問題

本頁列出與 [Substance 3D Designer 中 3D 檢視](../../interface/3d-view/3d-view.md) 相關的技術問題，並提供各項故障排除步驟。

## 低效能：未使用獨立顯示卡

![（錯誤）](3d-view-issues.resources/error.svg)**問題**

Substance 3D Designer 不使用系統的 *獨立* GPU（<b>dGP</b>），而是使用 *整合* 式 GPU（<b>iGP</b>）。 這導致渲染圖表和/或 [3D 視圖](../../interface/3d-view/3d-view.md)時效能較低。

![（勾選）](3d-view-issues.resources/check.svg)**建議步驟**

具備可切換顯示卡的系統會強制 *使用獨立顯示卡（dGPU），而該 dGPU* 應在專用軟體中用於 *特定應用* ，視 GPU 製造商而定。

例如，使用 <b>Nvidia dGPU</b> 的使用者可以做以下操作：

1. Close Substance 3D Designer
2. 開啟 <b>NVIDIA 控制台</b>
3. 前往「管理 3D 設定</b>」畫面，在 3D 設定</b>區段中<b><b>
4. 在程式 <b>設定</b> 標籤中尋找「Substance 3D Designer」項目
5. 在「首選 GPU</b> 下拉框」<b>中選擇<b>「高效能 NVIDIA 處理器</b>」
6. 啟動 Substance 3D Designer

>[!WARNING]
>
> 請注意，不支援&#x200B;*內建 GPU（iGPU）。*&#x200B;您可以在系統需求[&#128279;](../../before-you-start/system-requirements/system-requirements.md)頁面了解更多資訊。

## 低效能：高多邊形網格上的位移

![（錯誤）](3d-view-issues.resources/error.svg)**問題**

使用新的 3D 渲染器（光柵化器和 GPU 路徑追蹤器）時，在高多邊形網格上使用位移時，3D 視圖的效能可能會較低。

![（勾選）](3d-view-issues.resources/check.svg)**建議步驟**

3D 視圖中可用的分片技術，透過細分網格以在位移時提供更多細節，這包含一個無論實際有沒有鋪砌都執行的準備步驟。
本節[&#128279;](../../interface/3d-view/displacement/displacement.md#per-mesh)的提示透過停用場景中每個`Mesh`物件的鑲嵌處理來解決效能問題。

## 3D 物件是平面的

![（錯誤）](3d-view-issues.resources/error.svg)**問題**

一個在某次工作階段有詳細體積的 3D 物件，在下一個工作階段會變成平坦，但圖表並未改變，且高度地圖所載資料相同。

![（勾選）](3d-view-issues.resources/check.svg)**建議步驟**

根據高度圖對三維物體產生變形效果，是透過一種稱為 **「鑲嵌位移」（Tessellation displacement**）的技術來實現的。 此技術包含兩個步驟：

1. **鑲嵌：**&#x200B;將 *物件幾何細分為* 頂點，形成 *更密集的幾何* 結構以支持更細緻的體積細節
2. **位移**：頂點沿著其&#x200B;*法向量*&#x200B;移動&#x200B;**——也就是位移。法向量會跟隨多邊形所面向的方向，其大小（即長度）為 1

位移 *方向* 已知：法向量的方向。\
頂點移動的位移 *距離* 計算方式如下： `Distance = Height scale * Height map`。 由於圖表中的高度地圖未 *改變* ，所以只剩 **下高度刻度**。

預設的高度縮放值為 **1.0**，這可能會導致位移效果，但視 3D 視圖中顯示的網格及其所套用的高度貼圖而定，這些效果並不&#x200B;**&#x200B;明顯。

此值可透過以下方式修改：

| 在 3D 視圖中 | 在圖表檢視中 |
|:--------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 請使用 **左側工具列中的位移彈出視窗** 。<br>在專屬頁面[&#128279;](../../interface/3d-view/displacement/displacement.md)了解更多資訊。 | 建立一個 [輸出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) 節點，並在其屬性中設定 `heightScale` 使用量。<br>為此輸出提供一個值，例如使用 [常數浮點](../../compositing-graphs/nodes-reference-for-com/node-library/values/constant.md#floats) ，然後 *在 3D 視圖中重新套用該圖表* 。 |

{style="table-layout:fixed"}

>[!TIP]
>
> 透過此方法，您可以為每張圖表&#x200B;*設定自訂的高度比例值*，讓您調整以符合該圖表的特定材質。

## 3D 視圖完全是黑色

![（錯誤）](3d-view-issues.resources/error.svg)**問題**

在 15.0.0 版本及以上版本中，3D 視圖的視窗為平面黑色。 我看到一些文字疊加層（例如取樣和渲染時間），但 3D 場景看不到。

![（勾選）](3d-view-issues.resources/check.svg)**建議步驟**

版本 15.1 及以上

新的 3D 渲染器在 15.1 版本中升級，需要更新的 GPU 驅動程式。 請將系統的 GPU 驅動程式更新至最新版本。

您可以在這裡找到驅動程式：   [NVIDIA](https://www.nvidia.com/Download/index.aspx?lang=en-us)  |  [AMD](https://www.amd.com/en/support)  |  [Intel](https://downloadcenter.intel.com/product/80939/Graphics-Drivers)

版本 15.0 及以上

Designer [15.0.0](../../release-notes/version-15-0/version-15-0.md) 推出了我們全新的自家 [3D 渲染器，這些渲染器](../../interface/3d-view/3d-renderers/3d-renderers.md)採用現代技術，因此舊款 GPU 並不支援。

支援的 GPU 包括 NVIDIA RTX 20 系列（Turing）或更高版本，依據 Designer 的 [系統需求](../../before-you-start/system-requirements/system-requirements.md)。

您可以預設繼續使用 OpenGL 渲染器，方法是使用 [專案設定](../../interface/preferences-window/project-settings/project-settings.md)中的新選項：

1. 前往「編輯>偏好設定>專案」
2. 選取清單中最後一個專案檔案
3. 在專案檔案清單下，選擇 3D 檢視標籤
4. 將「預設渲染器」選項設為「OpenGL（已棄用）」
5. 按一下「確定」以驗證變更

現在，所有新的 3D View 預設都會使用 OpenGL 渲染器，讓你能像以前一樣繼續工作。

>[!NOTE]
>
> 同樣的問題與故障排除步驟適用於大多數 AMD 和 Intel 顯示卡，目前 *這些顯示卡尚未被我們新的 3D 渲染器支援* 。

>[!IMPORTANT]
>
> OpenGL 渲染器已 *被棄用* ，未來可能會從 Designer 中移除。 我們建議升級系統的 GPU，以避免工作流程中斷並確保持續的支援。

## 顯示「渲染器不支援」訊息

![（錯誤）](3d-view-issues.resources/error.svg)**問題**

在 15.0.0 及以上版本中，使用新 3D 渲染器（Rasterizer、GPU 路徑追蹤器）時，視窗右下角會出現「不支援渲染器」的訊息。 3D 場景是看不到的。

![（勾選）](3d-view-issues.resources/check.svg)**建議步驟**

Designer [15.0.0](../../release-notes/version-15-0/version-15-0.md) 推出了我們全新的自家 [3D 渲染器，這些渲染器](../../interface/3d-view/3d-renderers/3d-renderers.md)採用現代技術，因此舊款 GPU 並不支援。

支援的 GPU 包括 NVIDIA RTX 20 系列（Turing）或更高版本，依據 Designer 的 [系統需求](../../before-you-start/system-requirements/system-requirements.md)。

在預設設定下，若專案設定[&#128279;](../../interface/preferences-window/project-settings/project-settings.md)中將「預設渲染器」選項設為「預設（預設渲染器）」，3D 檢視會自動回退至 OpenGL 渲染器。

您可以依照以下步驟找到並調整該選項：

1. 前往「編輯>偏好設定>專案」
2. 選取清單中最後一個專案檔案
3. 在專案檔案清單下，選擇 3D 檢視標籤
4. 「預設渲染器」選項會列在標籤中的設定中

>[!NOTE]
>
> 目前只有 NVIDIA GTX 系列</b>的 GPU <b>會被偵測為不支援。
> 
> 然而，大多數 AMD 和 Intel 顯示卡也不支援，會產生黑色渲染且無訊息。 參考上方「3D 視圖全黑」那一節，針對這些 GPU 的操作。

>[!IMPORTANT]
>
> OpenGL 渲染器已 *被棄用* ，未來可能會從 Designer 中移除。 我們建議升級系統的 GPU，以避免工作流程中斷並確保持續的支援。

## 3D 物件看起來完全平滑

![（錯誤）](3d-view-issues.resources/error.svg)**問題**

處理送入&#x200B;**高度**&#x200B;[輸出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)的資料後，物件看起來有些體積，但&#x200B;*看起來完全平滑*，彷彿陰影中忽略了高度資訊。

<table style="margin-left: 0; margin-right: 0;">
<tr style="border: 0;">
<td style="border: 0; width: 60%; vertical-align: top">

![（勾選）](3d-view-issues.resources/check.svg)**建議步驟**

請確保高度資料已&#x200B;*轉換為連接至&#x200B;**法線**&#x200B;[輸出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)的法線。*

使用 **鑲嵌位移技術（Tessellation Displacement** ）時——見上文「3D 物件是平面」——物件可能會 *為了配合高度資料而變形* ，但其表面 *對光的反應不會改變* ，直到 *法線* 也被修改以反映高度資料。

解決方法相當簡單：將通往 Height 輸出 [的串流最後一個節點連接到一個 Normal](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/normal/normal.md) 節點。 根據你正在處理的材質調整該節點的 **強度** 參數，並將 Normal 節點連接到 **Normal** 輸出。

</td>
<td style="border: 0; width: 40%; vertical-align: top">

![](3d-view-issues.resources/3dview-height-without-normals.gif){width="256px"}

</td>
</tr>
</table>

## 渲染畫面模糊/像素化

![（錯誤）](3d-view-issues.resources/error.svg)**問題**

當系統使用 *顯示縮放*&#x200B;時，渲染出來的影像會顯得模糊或像素化。

<table style="margin-left: 0; margin-right: 0;">
<tr style="border: 0;">
<td style="border: 0; width: 60%; vertical-align: top">

![（勾選）](3d-view-issues.resources/check.svg)**建議步驟**

預設情況下，Designer 使用 *縮放後* 的顯示解析度來定義 [3D 視圖](../../interface/3d-view/3d-view.md)的渲染解析度。 你可以調整這個設定，讓 *渲染變得清晰，而是使用原生* 顯示解析度。

開啟 **「編輯** 」選單，並選擇「 **偏好設定...」** 選項。 在[偏好設定](../../interface/preferences-window/preferences-window.md)視窗中，開啟 **3D 檢視**&#x200B;區段，並將視窗縮放&#x200B;**參數設**&#x200B;為&#x200B;*「無*」。

</td>
<td style="border: 0; width: 40%; vertical-align: top">

![](3d-view-issues.resources/demo-viewport-scaling-option.png){width="256px"}

</td>
</tr>
</table>

## 我找不到「Tessellation factor」這個屬性

![（錯誤）](3d-view-issues.resources/error.svg)**問題**

在將 Designer 升級到 15.0.0 版本後，我在原本存在的材質屬性中找不到「Tessellation factor」參數。

![（勾選）](3d-view-issues.resources/check.svg)**建議步驟**

使用新的渲染器（光柵化器和 GPU 路徑追蹤器）時，「鑲嵌因子」會發現在這些渲染器的屬性中。 在 3D 檢視中，前往 <b>「渲染器」>「編輯設定</b>」。 該屬性將會列在屬性擴充功能中。

>[!NOTE]
>
> 鑲嵌的範圍會依渲染器而異：
> 
> * 光柵化器/GPU 路徑追蹤器：一個套用到整個場景全域的獨特值。
> * OpenGL：每種材料只有一個值。
> * Iray：每個網格一個數值。

## 3D 物件看起來不對勁：它們的陰影與光線不相稱

![（錯誤）](3d-view-issues.resources/error.svg)**問題**

物體的陰影依賴於其法向量、切向量和雙法向量。 它們的座標使用範圍，`[-1, 1]`而法線貼圖在大多數情況下使用範圍。`[0, 1]`為了將數值從一種調整到另一種 <b>，需要套用偏向與尺度</b> ： `value * scale + bias`。

例如，刻度為 2 且偏向為 -1，會將 x 值 `[0, 1]` 從 調整到 `[-1, 1]` 如下： `x * 2 - 1`。

除非由 3D 網格指定，否則 Designer 不會套用正常比例與偏壓。 若缺少該資訊，當覆寫任何內容[&#128279;](../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)時，主控台會顯示警告：

```
[SceneGraph]No 'scale' or 'bias' defined on the UsdUVTexture shader '/root/material/<materialName>' (the rendering may be incorrect)
```


![（勾選）](3d-view-issues.resources/check.svg)**建議步驟**

對於近期匯出為 USD 格式的場景：使用最新版本的 USD（包含必要資料）重新匯出場景。 如果有與正常比例和偏壓相關的屬性，請留意，這會依匯出場景所使用的軟體而異。

當覆寫材質[&#128279;](../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)時，Designer 會處理網格，並計算與其法線、切線和雙法線相關的任何缺失資料。如果 Designer 預設的縮放與偏向剛好符合網格所需的設定，那麼當被覆寫時，網格看起來就會正確。

## 啟動 3D 檢視時當機

![（錯誤）](3d-view-issues.resources/error.svg)**問題**

在啟動 3D 檢視時、建立專案、載入專案或手動啟動 3D 檢視時，設計器會當機。

![（勾選）](3d-view-issues.resources/check.svg)**建議步驟**

首先，請確保您的系統符合 Designer 的 [系統需求](../../before-you-start/system-requirements/system-requirements.md)。

接著，更新你的顯示卡驅動程式。 您可以透過以下連結找到您 GPU 的最新驅動程式：   [NVIDIA](https://www.nvidia.com/Download/index.aspx?lang=en-us)  |  [AMD](https://www.amd.com/en/support)  |  [Intel](https://downloadcenter.intel.com/product/80939/Graphics-Drivers)

如果你的系統同時包含整合式 GPU（iGPU）和獨立式 GPU（dGPU），務必更新 *兩者*&#x200B;的驅動程式！

接著，停用任何可能在 3D 圖形流程中注入或疊加資料的軟體。 例子包括：

* 後製注射器，如 ReShade
* 如自訂準星或 GPU 效能指標等疊加層
* 用於即時錄製、串流或分享 3D 圖形的螢幕擷取軟體
