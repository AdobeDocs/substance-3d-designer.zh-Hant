---
helpx_url: ""
breadcrumb-title: ""
description: 使用位移快顯視窗快速調整套用於 3D 場景中網格的位移與分身。
helpx_creative_field: ""
helpx_description: ""
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 3D 視圖 - 位移彈出視窗
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '501'
ht-degree: 0%
---

# 位移彈出視窗

<table style="margin-top: 32px; margin-bottom: 32px">
    <tr style="vertical-align: top; border: 0">
        <td style="border: 0">
            <p>3D 檢視工具列中的位移快顯視窗可直接控制網格的位移與分列。</p>
            <p>有三個參數：<ul>
                <li>高度比例尺</li>
                <li>身高</li>
                <li>無鑲嵌</li></ul>
        </td>
        <td style="width: 60%; margin-left: 32px; border: 0">
            <img src="./displacement.resources/3d-view-displacement-popup-mograph.gif" alt="3D 檢視中的位移彈出視窗" />
        </td>
    </tr>
</table>

## 高度比例尺

網格頂點沿其法線的最大位移距離，以場景單位為單位。<br>
這是高度地圖中值為 1.0 時的行駛距離。

當一個 Substance 圖連接到某個材料，且該圖包含 [一個輸出節點](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) 時heightScale <code></code>使用時，彈出視窗中的高度比例參數將被&#x200B;*該材質禁用*&#x200B;因為目前它是由圖驅動的。

>[!TIP]
> 
>使用 [「高度至正常世界單位](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/normal-map/height-normal-world-units/height-to-normal-world-units.md) 」節點，並讓其「高度深度」參數與「高度縮放」值相符
>以確保在使用位移時的正確陰影。

## 身高

高度地圖中用作 *位移高度中點* 的灰階值。
也就是以0.0 elevation為基準的閾值。

低於該閾值的值會導致頂點向後移位，而高於該閾值的值則會導致頂點被向前移位。

## 無鑲嵌

鑲嵌是指在網格的各個部分上加一個頂點，然後再連接起來，將各個網格面細分起來所有頂點都指向中心的新頂點，使得 1 個面變成 **6**。

該參數定義了面應遞迴細分的次數。

*鑲嵌參數的範圍*&#x200B;會依&#x200B;*目前使用的渲染器*&#x200B;而異：它可以被套用每網目或每種材料。

### 每網格

使用 [光柵化器](../3d-renderers/3d-renderers.md#rasterizer) 或 [GPU 路徑追蹤](../3d-renderers/3d-renderers.md#gpu-path-tracer) 渲染器時，場景中的每個網格物件都有 *獨立的*&#x200B;細分值。

細分是情境性的：其優化方式是僅呈現高度 *值* 不均勻的表面，或&#x200B;*非平面高度映射*&#x200B;將被細分，不論參數值為何。

>[!TIP]
>
>鑲嵌技術包含一個準備步驟，無論實際是否進行鑲嵌都會持續進行。 （也就是說） `Tessellation factor = 1`
>對於高多邊形網格，此步驟可能耗時且在使用位移時對效能產生顯著影響。
>
>如果不需要鑲嵌，你可以在場景瀏覽器[&#128279;](../scene-browser/scene-browser.md#scene-tree)中列出的`Mesh`物件屬性中，將 Refine level **參數設定**&#x200B;為 ，`0`完全停用此技術。

### 每種材料

使用 [OpenGL](../3d-renderers/3d-renderers.md#opengl) 渲染器時，場景中的每個材質都有 *獨立* 的細分值，該值為套用 *到所有使用該材質*&#x200B;的面。

細分並非情境性：曲面會被指定次數細分，不論其目前情況如何高度值或材質。

## 視覺化鑲嵌

你可以透過檢查 **網格的線框** 來視覺化分片的結果。<br>
以下說明顯示每個渲染器線框的步驟：

### 光柵化器/GPU 路徑追蹤器

使用 <img src="../3d-view.resources/3d-view-scene-toolbar-render-settings.png" width="22" /> **渲染器設定**&#x200B;按鈕，然後在屬性停靠中前往&#x200B;**診斷模式**>渲染設定，選擇線框圖&#x200B;**（世界空間）** 選項。

### OpenGL

使用 <img src="../3d-view.resources/3d-view-scene-toolbar-wireframe.png" width="22" /> **線框圖**&#x200B;按鈕。
