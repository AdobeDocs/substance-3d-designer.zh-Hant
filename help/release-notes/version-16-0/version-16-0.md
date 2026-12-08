---
helpx_url: ""
breadcrumb-title: ""
description: 請檢視 Substance 3D Designer 16.0 版本的發行說明，了解新功能、改進與錯誤修正。
helpx_creative_field: ""
helpx_description: Designer > Release Notes > Version 16.0
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 版本 16.0
user-guide-description: ""
user-guide-title: ""
source-git-commit: c430e734c4e1174e6e2be3d59d2eca894de84264
workflow-type: tm+mt
source-wordcount: '2246'
ht-degree: 0%
---

# 版本 16.0

這個 16.0 版本透過全新的 Shape Splatter 和 SDF 節點，為圖案散射與操作帶來了更具創意的工作流程。 它也原生支援 OpenPBR，並改善 3D 視圖中的位移設定。

*發行日期：2026年4月14日*

<img src="./version-16-0.resources/version-16-0-banner.jpg" alt="Substance 3D Designer 16.0 版橫幅" style="margin-top: 32px; margin-bottom: 32px">

<a name="shape-splatter-v2-nodes"></a>

## 形狀濺射 v2 節點

### 形狀散射的新方法

新的 [Shape splatter v2](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) 節點解鎖了過去一直很棘手的複雜散射行為，包括&#x200B;**更多形狀分布方式**（如泊松盤、均勻）預設無&#x200B;**&#x200B;碰撞，並能透過密度貼圖&#x200B;**&#x200B;控制特定區域**&#x200B;形狀的&#x200B;*乾淨聚集*。\
進階使用者可以設定 *由功能圖定義的自訂發行版* 。

<table style="margin-top: 32px; margin-bottom: 32px">
    <tr style="border: 0">
        <td style="width: 33%; border: 0">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.resources/shape-splatter-v2-3d-distribution-poisson.gif" alt="形狀濺射 v2：泊松分布" /><br><i>泊松分布</i>
        </td>
        <td style="width: 33%; border: 0">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.resources/shape-splatter-v2-3d-distribution-uniform.gif" alt="形狀飛濺 v2：均勻分布" /><br><i>均勻分布</i>
        </td>
        <td style="width: 33%; border: 0">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.resources/shape-splatter-v2-density-map.gif" alt="密度圖" /><br><i>Shape Splatter v2：密度地圖</i>
        </td>
    </tr>
</table>

### 3D 形狀

散落的形狀現在 **是可以移動、旋轉與縮放所有 XYZ 軸的 3D 物件** 。

使用&#x200B;**簡單的基本元件**，例如立方體、球體和圓柱體，或&#x200B;**是透過&#x200B;*拉伸高度圖*或撰寫 *3D SDF 形狀*所形成的複雜自訂形狀**。（下文會詳細說明）

這解鎖了更動態、更多樣化且更真實的散佈。 現在可以透過翻轉三維形狀來重新利用它們來變化。 （我們看到你們了，環境藝術家們！）

<table style="margin-top: 32px; margin-bottom: 32px; border: none">
    <tr style="border: 0">
        <td style="width: 33%; border: 0">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.resources/shape-splatter-v2-3d-rotation.gif" alt="形狀飛濺 v2：隨機 3D 旋轉" /><br><i>隨機三維旋轉</i>
        </td>
        <td style="width: 33%; border: 0">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.resources/shape-splatter-v2-shape-extrusion.gif" alt="Shape Splatter v2：Shape 擠出" /><br><i>形狀擠出</i>
        </td>
        <td style="width: 33%; border: 0">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.resources/shape-splatter-v2-sdf.jpg" alt="Shape Splatter v2：3D SDF 形狀" /><br><i>3D SDF 形狀</i>
        </td>
    </tr>
</table>

### 伴隨節點

與 Shape Splatter v1 系列節點類似，Shape Splatter v2 也附帶了自己的一組夥伴節點。

[Shape Splatter v2 mapper](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2-mapper-color/shape-splatter-v2-mapper-color.md) 節點允許將紋理投影到散落的 3D 形狀上，並支援 *三平面投影* 及 *材質 ID* ，用於映射多個紋理。 結果可全域調整，或針對材質偏移與色彩變化調整。\
同樣地，進階使用者可以設定 *由功能圖定義的自訂貼圖貼圖* 。

[Shape splatter v2 用於遮罩](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2-to-mask/shape-splatter-v2-to-mask.md) 會為特定形狀和/或材質 ID 的選取建立遮色片，讓圖形下游的形狀能更細緻地使用。

<table style="margin-top: 32px; margin-bottom: 32px; border: none">
    <tr style="border: 0">
        <td style="width: 33%; border: 0">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2-mapper-color/shape-splatter-v2-mapper-color.resources/shape-splatter-v2-mapper-color-tiling.gif" alt="Shape splatter v2 色彩映射器：三平面映射" /><br><i>三平面映射</i>
        </td>
        <td style="width: 33%; border: 0">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2-mapper-color/shape-splatter-v2-mapper-color.resources/shape-splatter-v2-mapper-color-normal.gif" alt="Shape splatter v2 色彩貼圖器：法線貼圖" /><br><i>法線貼圖</i>
        </td>
        <td style="width: 33%; border: 0">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2-mapper-color/shape-splatter-v2-mapper-color.resources/shape-splatter-v2-mapper-color-matID-02.jpg" alt="Shape splatter v2 色彩映射器：從 SDF 形狀依材質 ID 進行對應" /><br><i>從 SDF 形狀中按材料 ID 進行對應</i>
        </td>
    </tr>
</table>

### 格網圖集

<table>
    <tr style="vertical-align: top; border: 0">
        <td style="border: 0">
            <p>自訂圖案可以單獨提供給 Shape splatter v2 節點，或打包在網格圖集中，以實現更精簡且高效的工作流程。</p><p>新的 <a href="../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/grid-atlas-color/grid-atlas-color.md">網格圖譜</a> 節點讓打包模式變得更為簡化。</p>
        </td>
        <td style="text-align: right; width: 33%; margin-left: 32px; border: 0">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/grid-atlas-color/grid-atlas-color.resources/grid-atlas-color-graph.png" alt="網格圖集色彩節點" />
        </td>
    </tr>
</table>

<a name="3d-sdf-nodes"></a>

### 材料樣品

<table style="border: none">
    <tr style="border: none">
        <td style="border: none; vertical-align: top">
            <p><b>Rusty bolts</b> <a href="../../compositing-graphs/creating-compositing-gra/material-samples/material-samples.md">材質範例</a>可用來跳轉 Shape Splatter v2 系列節點及其功能。</p><p>圖表經過組織與註解，引導您了解其結構、節點設定與技巧。</p><p>它也 <i>完全可</i> 編輯，因此可以當作沙盒，讓你更深入地了解 Shape splatter v2 的工具組。 你可以製作任意多的範例圖表，盡情嘗試！</p>
        </td>
        <td style="border: none; width: 20%; vertical-align: top; text-align: right">
            <img src="../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.resources/working-with-sdf-functions-material-sample.png" alt="3D 檢視器節點的邊界框架功能，用於 SDF 函數。" />
        </td>
    </tr>
</table>

## 3D SDF 節點（有符號距離場）

<table>
    <tr style="vertical-align: top; width: 75%; border: 0">
        <td style="border: 0">
            <p>Designer 16.0 新增了一套強大的方法，利用龐大的節點目錄在函數圖中生成 3D 形狀，用於撰寫 SDF 函數。</p><p>有符號距離場是將空間表示為數學上定義的曲面距離。 它們可以用來定義越來越複雜的形狀，因為這些表面會透過各種運算符被轉換與組合。</p>
        </td>
        <td style="text-align: right; width: 25%; margin-left: 32px; border: 0">
            <img src="./version-16-0.resources/version-16-0-SDFFunctionsBreakdown.gif" alt="使用 SDF 函數建立形狀" />
        </td>
    </tr>
</table>

### 撰寫 3D SDF 函數

SDF 函數涉及一 [組新的節點](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md#sdf-functions) ，分為四大類別：

* **基本元件** 是基本的建構元件，它們會產生簡單可調整的形狀，並有幾個控制點讓你依需求調整。
* **運算符依節點不同，以** 簡單或複雜的方式組合或複製形狀：從簡單的布林運算子到形態、殼層與對稱，它們大幅擴展了能實現的三維形狀的可能性
* **變形** 功能讓你能如預期般調整形狀的位置、旋轉與大小，並透過彎曲、扭轉與拉長等方式進行更多調整。
* **材質** 節點可讓您設定一些基本材質屬性——例如顏色與材質 ID——這些屬性可用於 [Shape splatter v2](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) 系列節點，用於遮罩或著色形狀。

>[!INFO]
> 
> 前往 [「使用 SDF 函數](../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md) 」頁面，開始使用這些節點。

<img style="display: block; margin: auto" src="../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.resources/working-with-sdf-mograph.gif" alt="SDF 功能節點" />

輕量化節點搭配清晰易讀的圖示，讓建構 3D SDF 函式比你想像中更容易，尤其是在這項新增工具集之後......

### 3D 檢視器節點

當您撰寫 3D SDF 函數時，您需要在 3D 空間中視覺化所產生的形狀。 [3D 檢視器節點](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md)將 3D SDF 或交集功能渲染為一個具備可調攝影機控制、自訂環境光源及基本材質渲染支援的 3D 場景。（顏色、粗糙度與金屬感）

該節點還包含詳細檢查生成形狀及除錯問題的功能：獨立渲染通道（AOV）、SDF 等值線與視覺輔助工具。 (E.g. Bbox出血著色、格線與旋轉弧線）

<table style="margin-top: 32px; margin-bottom: 32px">
    <tr style="width: 50%; border: 0">
        <td style="text-align: center; width: 50%; border: 0; padding: 15px">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.resources/3d-viewer-example-01.jpg" alt="範例 1" />
        </td>
        <td style="width: 50%; border: 0; padding: 0">
            <table>
                <tr style="vertical-align: top; border: 0">
                    <td style="text-align: center; border: 0">
                        <img src="../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.resources/3d-viewer-example-02a.jpg" alt="範例 1" />
                    </td>
                    <td style="text-align: center; border: 0">
                        <img src="../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.resources/3d-viewer-example-02b.jpg" alt="範例 2" />
                    </td>
                </tr>
                <tr style="vertical-align: top; border: 0; background: transparent">
                    <td style="text-align: center; border: 0; background: transparent">
                        <img src="../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.resources/3d-viewer-example-02c.jpg" alt="範例 3" />
                    </td>
                    <td style="text-align: center; border: 0; background: transparent">
                        <img src="../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.resources/3d-viewer-example-02d.jpg" alt="範例 4" />
                    </td>
                </tr>
            </table>
    </tr>
</table>

<a name="openpbr-support"></a>

## OpenPBR 支援

[OpenPBR Surface](https://academysoftwarefoundation.github.io/OpenPBR/) 是一個表面著色模型的規範，旨在作為電腦圖形的標準，能夠精確建模絕大多數材質。

這個材質模型現在在整個應用程式中都受到支援，並且在我們的新渲染器（Rasterizer、GPU Pathtracer）以及 OpenGL 渲染器中都有 [專用著色器](../../interface/3d-view/material-properties/material-properties.md#openpbr) 。

<img style="display: block; margin: auto" src="./version-16-0.resources/OpenPBRShort.gif" alt="Substance 3D Designer 中的 OpenPBR 支援及與其他 DCC 的比較" />

用全新的圖形範本開始使用這個廣泛採用的業界標準，或是瀏覽基於 OpenPBR 的內建範例。

<table style="border: none; margin-top: 32px; margin-bottom: 32px">
    <tr style="vertical-align: top; border: 0">
        <td style="text-align: center; border: 0">
            <img src="./version-16-0.resources/version-16-0-openpbr-01.png" alt="OpenPBR 範本" />
        </td>
        <td style="text-align: center; border: 0">
            <img src="./version-16-0.resources/version-16-0-openpbr-02.png" alt="OpenPBR 材質範例" />
        </td>
    </tr>
</table>

OpenPBR 著色器現已成為 3D 檢視的預設，並原生支援舊版本的圖形，將舊有 PBR 使用方式與 OpenPBR 的使用方式相匹配。

OpenPBR 著色器支援的效果比現有著色器更多，例如薄膜和薄壁。 所有效果都支援光柵化（Rasterizer、OpenGL），終於包含折射功能！

<table style="border: none;">
    <tr style="vertical-align: top; border: 0">
        <td style="border: 0">同時，透過新增 <a href="../../compositing-graphs/graph-parameters/graph-parameters.md#attributes">的 Substance 圖表「材質模型」屬性</a> ，確保在 3D 檢視中檢視的圖形使用與該圖表材質模型相符的著色器，也更容易同步使用相關工作流程。
        </td>
        <td style="text-align: right; margin-left: 32px; border: 0">
            <img src="./version-16-0.resources/version-16-0-materialModel.png" alt="OpenPBR 材質範例" />
        </td>
    </tr>
</table>

>[!NOTE]
> 
>該屬性也會包含在已發佈的 SBSAR 檔案中，以便整合到您的材料工作流程中。

<a name="displacement-popup"></a>

## 3D 視圖中的位移控制

現在在 3D 視圖中調整位移與分片變得更快更簡單，且在 3D 視圖工具列中新增的位移彈出視窗[&#128279;](../../interface/3d-view/displacement/displacement.md)中提供直接存取。

在材質屬性與渲染器設定中，無需反覆來回調整 **高度縮放**、 **高度等級** 與 **鑲嵌** 值。

這些控制項適用於我們的新渲染器（Rasterizer、GPU Pathtracer）以及 OpenGL 渲染器。

<img style="display: block; margin: auto" src="../../interface/3d-view/displacement/displacement.resources/3d-view-displacement-popup-mograph.gif" alt="3D 檢視中的位移彈出視窗" />

如果場景包含多個材質，請按住 <code>Shift 鍵事先選取您想要調整的場景物件</code> 然後點擊它（僅限 Rasterizer 和 GPU Pathtracer）或在場景瀏覽器中選取它。

>[!NOTE]
> 
>在 Rasterizer 和 GPU Pathtracer *中，分區是按物件*&#x200B;進行，而在 OpenGL 中則是&#x200B;*按材質*&#x200B;計算。

<a name="other-changes"></a>

## 其他變更

### 常數值節點

<table style="border: none; margin-top: 32px; margin-bottom: 32px">
    <tr style="vertical-align: top; border: 0">
        <td style="border: 0">
            <p>為了更容易存取 Substance 圖中的常數值，<a href="../../compositing-graphs/nodes-reference-for-com/node-library/values/constant.md"></a>新增節點以產生每種類型的簡單值。</p><p>您可以在函式庫的「值&gt;常數</b>」區段中找到所有這些工具<b>。</p>
        </td>
        <td style="width: 60%; border: 0">
            <img src="../../compositing-graphs/nodes-reference-for-com/node-library/values/constant.resources/constants-float-01.png" alt="常數「浮點」節點" />
        </td>
    </tr>
</table>

### MDL 圖與 Iray 生命週期終止

正如您在 15.1 版本中所通知的，MDL 圖形功能集與 Iray 渲染器現已從 Designer 中移除。\
我們自家的 GPU Pathtracer 是 Designer 中高品質寫實渲染的首選渲染器。

Designer 正逐漸放棄 MDL，轉而使用 MaterialX 作為其可互換且廣泛支援材質定義的著色語言。\
MaterialX 在電腦圖形產業迅速獲得關注，並可透過 USD 檔案攜帶，實現跨 DCC 與渲染器的完整場景可攜性。

>[!NOTE]
> 
>MDL 圖與 Iray 渲染器的文件可透過其 [專門的終止服務頁面](../../technical-issues/mdl-graph-iray-eol/mdl-graph-iray-eol.md)取得。

### VFX 平台升級與 macOS 簡易版本

以下函式庫已升級以符合最新的視覺特效平台標準：

* C++ 20
* Python 3.13
* Qt 6.8
* Boost 1.88
* OpenColorIO 2.5
* OpenSubDiv 3.7
* OpenEXR 3.4
* oneTBB 2022

對最低支援版本的 macOS 要求已更新至 macOS 14 Sonoma。

<a name="release-notes"></a>

## 發行說明

### 16.0.0

*（2026年4月14日發布）*

### 新增

* [內容]形狀濺射 v2 節點
* [內容]形狀濺射 v2 映射器色彩/灰階節點
* [內容]形狀濺射 v2 到遮罩節點
* [內容]網格圖集節點
* [內容] 3D 檢視器節點
* [內容] 3D SDF 操作員節點
* [內容] 3D SDF 原始節點
* [內容] 3D SDF 轉換節點
* [內容] 3D SDF 材質節點
* [內容]向量節點的角度
* [內容]常數值節點
* [3D 視圖]OpenGL 渲染器的 OpenPBR 著色器
* [3D 視圖]用於光柵化器與 GPU Pathtracer 渲染器的 OpenPBR 著色器
* [3D 視圖]位移視窗可設定高度縮放、高度水平與鑲嵌
* [3D 檢視]重新組織工具列項目
* [3D 視圖]在 3D 檢視中將 OpenPBR 設定為預設材質模型
* [3D 視圖]讓 3D 視圖考慮「材料模型」圖形屬性
* [3D 視圖]切換 Rasterizer/GPU Pathtracer 與 OpenGL 渲染器時同步材質模型
* [3D 視圖]確保在切換 3D 渲染器與材質定義變更時，材質模型是持久存在的已同步
* [3D 視圖]GPU Pathtracer：啟用藍噪點像素循環
* [3D 視圖]顯示環境遮蔽透明度控制
* [3D 檢視]將所有著色器的「平鋪」參數範圍設為 [0， 10]
* [3D 檢視]將「聚焦」動作重新命名為「框架」
* [3D 視圖]處理取代 tessellationFactor 的新 refineLevel 參數
* [3D 視圖]新增 FPS 計數器
* [3D 檢視]將進度條移至與底部色彩空間相同的水平工具列
* [烘焙師]在預覽中顯示所選烘焙師的 UV
* [圖表]為 Substance 圖表新增新的「材料模型」屬性
* [NewGraph]在縮圖檢視中新增分隔符
* [參數]使用「函數」編輯器定義輸入參數的預設常數值
* [參數]將可用變數填充 和 `Is defined` 節點參數的組合框`Set`
* [偏好設定]移除「3D 檢視」標籤中過時的「縮尺因子」選項
* [發佈]發佈對話框：在圖表資訊中包含材料模型
* [Python]新增類別 SDMaterialModelDescription 以取得材料模型的資訊
* [Python]允許取得/設定 SDSBSCompGraph 物件的材質模型屬性
* [Python 編輯器]將字型大小增加到 12
* [範本]新增 OpenPBR 範本
* [範本]將材質樣本轉換為 OpenPBR
* [第三方]更新 Boost 至 1.88 版本
* [第三方]將 C++ API 更新至 C++20
* [第三方]更新 NGL 至 1.42
* [第三方]更新 oneTBB 至 2022.x 版本
* [第三方]將 OpenColorIO 更新至 2.5.x 版本
* [第三方]將 OpenEXR 更新至 3.4.x 版本
* [第三方]將 Qt 與 QtForPython 更新至 6.8.x，Python 更新至 3.13.x
* [第三方]將 TBB 更新至 oneTBB 2021.x
* [已棄用]移除 Iray 與 MDL 編輯器

### 修正

* [2D 視圖]當小工具寬度變小時，直方圖選取範圍不會被保留
* [3D 匯出]從 Designer 匯出的網格在 usdview 中呈現的效果並不相同
* [3D 視圖]將非 udim 的項目指派到 3D 視圖會留下單圖塊渲染模式
* [3D 視圖]使用 OCIO 時的夾合結果
* [3D 視圖]在特定場景的未覆寫材質上套用圖形貼圖時會當機
* [3D 檢視]建立影格緩衝區時當機
* [3D 視圖]Eclair GPU Pathtracer：渲染特定模型時幾何結構損壞且效能低
* [3D 視圖]特定場景的貼圖轉換錯誤
* [3D 視圖]使用固定渲染解析度時場景/選取範圍的框架不一致
* [3D 視圖]渲染某些 GLTF 檔案時出現錯誤的漫反射色彩
* [3D 視圖]在特定情況下切換渲染器時出現的隱形環境
* [3D 視圖]匯入某些 .fbx 檔案時，材質無法正確偵測
* [3D 檢視]覆蓋材質超過一次會將平鋪重設為 1
* [3D 檢視]「UVs」類別中的屬性不會儲存到 SBSSCN 檔案中
* [3D 視圖]單輸出圖表中的「重設並以 3D 檢視輸出」不會重設材料
* [3D 檢視]「儲存渲染」：編輯後的影像格式不會被保留
* [3D 視圖]AMD GPU 上的選取功能無法運作
* [3D 視圖]自成一體的 3D 場景在磁碟上修改時不會重新更新
* [3D 視圖]當覆寫時，某些色彩材質屬性的色彩管理不正確
* [3D 視圖]UDIM 貼圖未正確套用在特定網格上
* [3D 視圖]使用 MaterialX 材質的 USD 場景不再正確渲染
* [Bakers]與某些網格碰撞
* [Bakers]材質傳輸：bkBufferViewCopy 當機
* [Cooker]無限迴圈在 While 迴圈節點，在一個可以避免的情況下
* [引擎]關閉應用程式時停止物質引擎
* [一般]避免退出應用程式時的隨機當機（僅限 Windows）
* [圖譜]函數圖：型別傳播在某些情況下無法正常運作
* [圖譜]當影像輸入節點重新命名時，圖譜連結會被刪除
* [圖表]連結與釘選有時會顯示瑕疵
* [偏好設定]「視窗縮放」被反轉
* [屬性]在修改圖形輸入調整時，顯示其實例參數時會當機
* [Python]無法匯入 PySide6 模組（可能與現有 PySide6 安裝衝突）
* [Python]現有的 PySide 與 Shiboken 模組與 Designer 的模組相互衝突
* [UI]滑鼠懸停樣式在特定情況下會消失（僅限 Windows）
* [UI]點擊下拉按鈕時，滑鼠懸停樣式不會顯示（僅限 macOS）
* [UI]「？」中的「了解更多」按鈕在提示視窗外時無法使用（僅限 Windows）

### 已知問題

* [圖表]OpenPBR 圖表產生的圖示不準確
* [3D 視圖]帶有動畫原意的場景未獲得適當支援
* [3D 視圖]並非所有 AMD 顯示卡都支援 Pathtracer

