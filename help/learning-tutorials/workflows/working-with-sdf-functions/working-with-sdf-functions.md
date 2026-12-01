---
helpx_url: ""
breadcrumb-title: ""
description: 了解 Designer 中可用的 SDF 函數節點，這些節點可讓您撰寫 SDF 函數，在 Shape splatter v2 和 3D 檢視器節點中產生 3D 形狀。
helpx_creative_field: ""
helpx_description: ""
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 使用 SDF 函數
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '2573'
ht-degree: 0%
---

# 使用 SDF 函數

在 16.0.0 版本中，Substance 3D Designer 引入了一套強大的節點，用來撰寫 SDF 函數，這些函數可用於創建與操作程序化的 3D 形狀。

SDF 函數是 Substance 函數圖，將工具組中可用的 SDF 節點組合在一起，並套用於支援 SDF 函數的節點中的專用參數。

作為起點，請記住基本工作流程如下：

1. 在 3D 檢視[&#128279;](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md)器節點中撰寫 SDF 函數以視覺化結果。
2. 將最終函數圖複製（或 [實](../../essentials/glossary/glossary.md#i)例化）到支援 SDF 函數的節點（例如 [Shape splatter v2](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md)）的 SDF 函數參數中。

<img style="display: block; margin: auto;" src="working-with-sdf-functions.resources/working-with-sdf-mograph.gif" alt="Substance 3D Designer 中 3D SDF 功能節點的動態圖" />

## 什麼是 SDF 功能？

<table style="border: none">
    <tr style="border: 0">
        <td style="border: 0; vertical-align: top">
            <p>就像數學函數可以在二維中繪製曲線一樣，它們也可以在三維中繪製為曲面。</p><p>有符號距離場是一種數學函數，透過計算空間中任一點到曲面上最近點的距離，來定義三維空間中的曲面。</p><p>讓我們來拆解一下「有符號距離場」這個名稱，以更好地理解它：<ul><li><b>有符號</b> 表示，當該點位於曲面外側或前方時，函數回傳正值;若點位於曲面內側或後方，則回傳負值;若該點正好在曲面上，則回傳為零。</li><li><b>距離</b> 指的是該函數計算空間中任意一點到表面上*最近*點的距離。</li><li><b>場（field</b> ）是指函數描述一個值域，因為空間中的每個點都有對應的值，代表其與最近曲面的距離。</li></ul></p>
        </td>
        <td style="border: 0; width: 33%; vertical-align: top">
            <img src="working-with-sdf-functions.resources/working-with-sdf-what-is-an-sdf.gif" alt="視覺化由 SDF 函數產生的形狀，並搭配掃掠等值線。" />
        </td>
    </tr>
</table>

這些功能在電腦圖形中有許多應用，例如繪製表面、陰影投射、輪廓遮罩、碰撞偵測等。

在 Substance 3D Designer 中，SDF 函數用於以程序化的方式創建與操作 3D 形狀。

### SDF 函數的輸出與預期用途

SDF 函數節點輸出單一浮點數值：即最近曲面的有符號距離。

但它們還有更多功能：它們內部取得並設定宿主節點需要定義和/或知道的變數值，以便操作和繪製結果形狀。

這表示這些節點必須在支援 *SDF 函數* 的節點中使用，因為它已知這些變數並原生整合它們。

這些節點包含 [Shape splatter v2](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) 和 [3D 檢視器](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md)。

### Substance 函數圖

SDF 函數節點設計用於專用的 Substance 函數圖，因此僅在該圖類型中可用。
要以函數形式表達的節點參數會使用「編輯函數」按鈕。

你需要知道關於 Substance 函數圖表的事項：
* 與 Substance 圖類似，節點連接器是&#x200B;*專門化*&#x200B;的，也就是說它們只能連接到其他顏色&#x200B;*相符[*、代表其類型的](../../../function-graphs/nodes-reference-for-fun/function-nodes-overview/function-nodes-overview.md#color-coding)連接器。
* 節點沒有參數，只能有輸入。 （少數特定例外）
* 該圖只有一個輸出節點。 在某個節點上按右鍵並選擇 `Set as output` ，將其指定為輸出節點。
* 同樣地，與 Substance 圖相似，還有 *原子* 節點——也就是基礎的基礎組件——以及 *代表其他 Substance 函數圖的實例* 節點。
* 有獨立運算符（代數運算符、邏輯運算符和比較運算符）可以讓你對圖中的值執行運算，但 SDF 節點有 [自己的運算符](#operators)

+++ 定義 SDF 函數的函數圖範例

![working-with-sdf-function-graph.png](working-with-sdf-functions.resources/working-with-sdf-function-graph.png)

+++

## 開始

要撰寫 SDF 函數，我們首先需要將它們視覺化，這樣才能理解我們調整的節點與參數的影響。

[3D 檢視](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md)器節點有專用模式，用於視覺化使用 SDF 函數撰寫的形狀：將節點的<b>場景類型</b>參數設定為，`SDF function`然後點擊&#x200B;**編輯功能**&#x200B;按鈕以開啟將承載 SDF 函數本身的功能圖。

該節點提供專用功能，用於視覺化 SDF 函數的各個面向，讓我們能更直覺且有效地建構它們，例如邊界框架與等值線。

[實體太陽/天空](../../../compositing-graphs/nodes-reference-for-com/node-library/3d-view-library/hdri-tools/physical-sun-sky/physical-sun-sky.md)節點可用於快速設定 3D 檢視器中的環境光照。

<img style="margin-top: 32px; margin-bottom: 32px;" src="working-with-sdf-functions.resources/working-with-sdf-setup.gif" alt="設定 3D 檢視器節點以進行 SDF 函數視覺化。" />

>[!TIP]
> 
> <table style="border: none"><tr style="border: none"><td style="border: none; vertical-align: top"><p>所有 SDF 功能節點及其輸入連接器都有工具提示，讓你更了解它們的用途以及如何使用。</p><p>一定要去看看！</p></td><td style="border: none; width: 33%; vertical-align: top"><img src="working-with-sdf-functions.resources/working-with-sdf-tooltips.png" alt="SDF 功能節點上輸入連接器的工具提示。" /></td></tr></table>

### 設定節點值

與 Substance 函數圖中的所有節點一樣，SDF 函數節點沒有參數，只有作為參數使用的輸入連接器。

要設定這些輸入的值，可以使用 Float、Float3 **和** Integer3 **等常數節點[&#128279;](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/constant-nodes/constant-nodes.md)**。 **&#x200B;**\
您可以透過節點選單以慣常方式建立這些，或是從連接器拖曳新連線，以利用篩選出符合類型節點的清單。

大多數 SDF 函數節點的輸入連接器都有預設值，並會在其工具提示中揭露。

<img style="margin-top: 32px; margin-bottom: 32px" src="working-with-sdf-functions.resources/working-with-sdf-constants.gif" alt="用於編輯 SDF 原始碼的常數節點。" />

>[!TIP]
> 
> <table style="border: none"><tr style="border: none"><td style="border: none; vertical-align: top"><p>如果你不需要隨時保持某些數值可見，可以用鍵來停靠節點 <code>D</code> ，以節省空間並清理圖表。</p><p>您也可以使用註解來追蹤這些數值。</p></td><td style="border: none; width: 67%; vertical-align: top"><img src="working-with-sdf-functions.resources/working-with-sdf-docked-nodes.png" alt="SDF 功能節點上輸入連接器的工具提示。" /></td></tr></table>


### 邊界框架

<table style="border: none">
    <tr style="border: none">
        <td style="border: none; vertical-align: top">
            <p>邊界框架是三維空間中的一個框，用來定義 <i>SDF 函數在 Shape splatter v2</a> 節點中評估並繪製<a href="../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md">的邊界</i>。</p><p>如果邊界框架太小，形狀的部分可能會被修剪。 如果容量過大，可能會導致不必要的計算和更長的處理時間。</p><p>「Bounding Frame</b>」<b>參數可讓您啟用該邊界框架的視覺化。接著，您可以透過變更「圍界框架大小</b>」參數的<b>值來調整邊界框架的大小。</p><p>使用 <b>「著色出框</b> 」參數，將邊界框外的區域以鮮紅色呈現，以便調整框架。</p>
        </td>
        <td style="border: none; width: 33%; vertical-align: top">
            <img src="working-with-sdf-functions.resources/working-with-sdf-bounding-frame.jpg" alt="3D 檢視器節點的邊界框架功能，用於 SDF 函數。" />
        </td>
    </tr>
</table>

### 等值線

<table style="border: none">
    <tr style="border: none">
        <td style="border: none; vertical-align: top">
            <p>因為變形涉及實際*變換它們所處的空間*，經過某些轉換後所用節點的結果可能會令人驚訝。<br>在這些情況下，視覺化空間本身會很有幫助，而這可以透過 <i>視覺化形狀的距離場</i> 來達成。</p><p>為此，3D 檢視節點使用 <i>等值線</i>，這些等高線代表與形狀表面的指定距離。 <b>SDF 等值線</b>參數可啟用此視覺化。<br>等值線會在 SDF 等值線位置</b>參數指定的<b>高度下，繪製在水平平面上。</p><p>觀察等值線如何因對形狀施加的變換而變形，有助於理解形狀本身是如何變換的，並相應調整節點參數。</p>
        </td>
        <td style="border: none; width: 33%; vertical-align: top">
            <img src="working-with-sdf-functions.resources/working-with-sdf-isolines.jpg" alt="3D 檢視器節點的邊界框架功能，用於 SDF 函數。" />
        </td>
    </tr>
</table>

## SDF 功能節點類別

SDF 函數節點會在函式庫中依其功能與用途進行分類。

您可以建立任意數量的資料庫檢視，以使 SDF 函數工具組依類別排列，同時保持所有工具隨手可得。 前往 **Windows >「新增資料庫** 檢視」以新增獨立且獨立的資料庫檢視。

+++ 範例工作區

![working-with-sdf-workspace.png](working-with-sdf-functions.resources/working-with-sdf-workspace.png)

+++

### 基本體

SDF 函數的基本組件，讓你能創造基本形狀，如球體、方框、圓柱體等。

+++ 節點

[有帽錐體](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-capped-cone/3d-sdf-capped-cone.md)\
[有帽錐（2分）](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-capped-cone-2-points/3d-sdf-capped-cone-2-points.md)\
[有帽環](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-capped-torus/3d-sdf-capped-torus.md)\
[膠囊](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-capsule/3d-sdf-capsule.md)\
[錐體](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-cone/3d-sdf-cone.md)\
[立方體](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-cube/3d-sdf-cube.md)\
[圓柱體](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-cylinder/3d-sdf-cylinder.md)\
[圓柱（2點）](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-cylinder-2-points/3d-sdf-cylinder-2-points.md)\
[橢球體](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-ellipsoid/3d-sdf-ellipsoid.md)\
[長柱體](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-elongated-cylinder/3d-sdf-elongated-cylinder.md)\
[接地平面](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-ground-plane/3d-sdf-ground-plane.md)\
[Helix](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-helix/3d-sdf-helix.md)\
[六角柱](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-hexagonal-prism/3d-sdf-hexagonal-prism.md)\
[無限平面](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-infinite-plane/3d-sdf-infinite-plane.md)\
[飛機](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-plane/3d-sdf-plane.md)\
[金字塔](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-pyramid/3d-sdf-pyramid.md)\
[金字塔正方形](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-pyramid-square/3d-sdf-pyramid-square.md)\
[搖滾](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-rock/3d-sdf-rock.md)\
[球體](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-sphere/3d-sdf-sphere.md)\
[環面](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-torus/3d-sdf-torus.md)

+++

### 營運商

這些節點讓你能組合並修改使用原語建立的形狀。 它們包括：
* **直布林** 運算子，如 [Union](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-union/3d-sdf-op-union.md)、 [Intersection](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-intersection/3d-sdf-op-intersection.md) 和 [Subtraction](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-subtraction/3d-sdf-op-subtraction.md) ，讓你以不同方式組合形狀。
* **變形布林** 運算子，如 [圓角](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-rounding/3d-sdf-op-rounding.md) 與 [變形](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-morph/3d-sdf-op-morph.md) ，讓你能將形狀與混合效果結合。
* **其他專門**&#x200B;操作工具，如 [&#128279;](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-symmetry/3d-sdf-op-symmetry.md)Shell 和 [Symmetry](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-shell/3d-sdf-op-shell.md)，讓你修改和/或複製形狀。

+++ 節點

[交會處](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-intersection/3d-sdf-op-intersection.md)\
[交點平滑](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-intersection-smooth/3d-sdf-op-intersection-smooth.md)\
[交點曲面](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-intersection-surface/3d-sdf-op-intersection-surface.md)\
[Morph](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-morph/3d-sdf-op-morph.md)\
[重複鏡像](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-repeat-mirror/3d-sdf-op-repeat-mirror.md)\
[四捨五入](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-rounding/3d-sdf-op-rounding.md)\
[貝殼](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-shell/3d-sdf-op-shell.md)\
[減法](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-subtraction/3d-sdf-op-subtraction.md)\
[減法平滑](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-subtraction-smooth/3d-sdf-op-subtraction-smooth.md)\
[對稱性](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-symmetry/3d-sdf-op-symmetry.md)\
[工會](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-union/3d-sdf-op-union.md)\
[聯合倒角](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-union-chamfer/3d-sdf-op-union-chamfer.md)\
[聯合光滑](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-union-smooth/3d-sdf-op-union-smooth.md)

+++

### 變換

形狀可以透過多種方式變換，例如平移、旋轉、縮放、[扭曲](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-twist/3d-sdf-transform-twist.md)等。[&#128279;](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-scale/3d-sdf-transform-scale.md) [&#128279;](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-rotate/3d-sdf-transform-rotate.md) [&#128279;](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-offset/3d-sdf-transform-offset.md)
這些節點讓你透過變換定義曲面的空間*本身來執行這些轉換*。

這個空間被稱為 ，請 `P`繼續閱讀下一節，以進一步了解這代表什麼以及空間轉換是如何運作的。

+++ 節點

[彎曲](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-bend/3d-sdf-transform-bend.md)\
[拉長](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-elongate/3d-sdf-transform-elongate.md)\
[翻轉](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-flip/3d-sdf-transform-flip.md)\
[偏移](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-offset/3d-sdf-transform-offset.md)\
[偏移 P](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-offset-p/3d-sdf-transform-offset-p.md)\
[旋轉](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-rotate/3d-sdf-transform-rotate.md)\
[旋轉 P](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-rotate-p/3d-sdf-transform-rotate-p.md)\
[規模](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-scale/3d-sdf-transform-scale.md)\
[轉折](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-twist/3d-sdf-transform-twist.md)

+++

### 材質

使用 SDF 函數撰寫的圖形可使用基本材質管理。

您可以定義基本材質屬性：顏色、粗糙度與金屬度，用於 3D 檢視器節點的直接視覺化，或作為 Shape splatter v2 節點材質工作的基礎。\
您也可以為形狀的不同部分指派材料 ID，以區分它們。

以下了解更多[&#128279;](#material-id)關於這些節點應用的資訊。

+++ 節點

* [設定材料 ID](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-id/set-id.md)
* [舞台佈景材料](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-material/set-material.md)
* [設定顏色](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-color/set-color.md)
* [設定金屬性](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-metalness/set-metalness.md)
* [設定粗糙度](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-roughness/set-roughness.md)

+++

## 「P」輸入

當我們對形狀套用變換，例如偏移或旋轉時，實際上是在變換該形狀所處的空間。

如果我們希望一個變換能傳播到其他形狀——例如，我們想以相同方式旋轉多個形狀——就必須確保它們都使用相同的變換空間。

轉換後的空間會透過節點 `P` 專用輸入來共享，這在大多數 SDF 節點中都能找到。\
「P」代表世界空間 **P** osition：一個表示世界空間中某點座標的三維向量。

[Offset P](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-offset-p/3d-sdf-transform-offset-p.md) 和 [Rotate P](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-rotate-p/3d-sdf-transform-rotate-p.md) 節點會變換空間，並讓你能將這個轉換傳播到所有應該繼承它的節點。\
例如，多個圖形可以透過將輸入連接到 `P` 同一個 Rotate P 節點來旋轉。

這不僅僅是為了方便，而是確保SDF節點在空間中能以相同位置運作。

這裡有一個例子：

![working-with-sdf-p-input.gif](working-with-sdf-functions.resources/working-with-sdf-p-input.gif)

球體被重複使用，以視覺化空間為三維網格。 透過重複該空格&#x200B;*來重複*。\
若沒有共享 `P`的 ，彎曲的圓柱會使用球體所使用的重複空間。\
透過共享 `P`的 ，可以在共享旋轉空間中正確定義形狀。</p>

## 在「Shape splatter v2」節點中使用 SDF 函數

在 3D 檢視器節點的情境下完成 SDF 函式後，你可以複製整個函式並貼到 [Shape splatter v2](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) 節點，作為該節點的形狀產生器。

將 Shape type **參數設**&#x200B;為 `SDF function`，然後前往 **Pattern SDF 函數**&#x200B;參數，點擊&#x200B;**編輯函數**&#x200B;按鈕以開啟該參數的功能圖。
接著你可以將從 3D 檢視器節點複製的函式貼到該圖表中。 （別忘了再次設定函數圖的輸出節點！）

請確保調整 **SDF 邊界框架大小**&#x200B;參數，使其與你在 3D 檢視器節點中使用的邊界框架[&#128279;](#the-bounding-frame)相符，並確保形狀繪製正確。

![working-with-sdf-shape-splatter-v2.png](working-with-sdf-functions.resources/working-with-sdf-shape-splatter-v2.png)\
*形狀濺射 v2，且形狀&#x200B;**類型**&#x200B;設為 `SDF function`。 請注意&#x200B;**，SDF 的邊界框架尺寸**&#x200B;已調整以符合該形狀。*

>[!TIP]
> 
> 若要輕鬆重複使用 SDF 函數，請將其複製到新的 Substance 函數圖中，並在 3D 檢視器與 Shape splatter v2 節點中作為實例節點&#x200B;**使用該圖**。
> 
> 這帶來多項好處：
> * 你對函式所做的任何更新都會反映在兩個節點上，無需再複製貼上。 這對於複雜形狀來說，是一大提升生活品質的好方法。
> * 圖表可以有一個描述性的名稱，在實例節點中可見，這會讓你使用自己的 SDF 形狀庫更易管理，圖表也更易讀。
> * 你可以為函數圖建立輸入，並搭配 Get[&#128279;](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md) 節點使用。這些輸入會在實例節點中以輸入連接器的形式顯示，讓你輕鬆做出形狀的變化。

### 材料識別碼

SDF 形狀可以被指派一個材質 ID，這是一個整數值，可以用來區分形狀的各部分，並在 3D 檢視器和[&#128279;](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md) [Shape splatter v2](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) 節點中為它們指派不同的材質。

請注意，具有不同材質 ID 的表面會在混合形狀上以硬邊分割，如下範例所示。

在您想要標記特定材質 ID 的形狀部分後面使用 [「設定材料 ID](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-id/set-id.md) 」節點，並使用 [整數](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/constant-nodes/constant-nodes.md) 常數節點設定所需的材料 ID 值。\
在 3D 檢視器節點中，設定 **Output** 參數以 `Material ID` 視覺化形狀的材質 ID。

![working-with-sdf-material-id.png](working-with-sdf-functions.resources/working-with-sdf-material-id-01.png)\
*右側則將兩個 3D 檢視器節點的輸出合成，顯示形狀（左）及其材質 ID（右），以說明在混合形狀中，材質如何插值，而材質 ID 則被分割。*

材質 ID 可由 Shape splatter v2 伴隨節點利用：
* [Shape splatter v2 的映射節點](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2-mapper-color/shape-splatter-v2-mapper-color.md) 可以使用這些材質 ID 來指派不同的圖案。
* [Shape Splatter v2 用於遮罩](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2-to-mask/shape-splatter-v2-to-mask.md) ，可以根據材質 ID 遮罩部分形狀。

<table style="border: none; margin-top: 32px">
    <tr style="border: 0">
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-material-id-06.jpg" alt="Shape splatter v2 mapper 色彩節點中用於色彩映射的 SDF 材質 ID。"/><i>用於 Shape splatter v2 mapper color 色彩映射<br>的材質 ID</i>
        </td>
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-material-id-04.jpg" alt="Shape splatter v2 mapper 色彩節點中用於三平面映射的 SDF 材質 ID。"/><i>在 Shape splatter v2 mapper color 中用於三平面映射<br>的材質 ID</i>
        </td>
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-material-id-05.jpg" alt="在 Shape splatter v2 中遮罩到遮罩節點的 SDF 材質 ID。"/><br><i>在 Shape splatter v2 中用於遮罩<br>的材質 ID</i>
        </td>
    </tr>
</table>

### 顏色、粗糙度與金屬質感

[設定顏色](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-color/set-color.md)、[設定粗糙度](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-roughness/set-roughness.md)與[設定金屬度](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-metalness/set-metalness.md)節點可讓您在 SDF 函數中為形狀定義這些材質屬性。

接著，當該 SDF 函式作為 Shape splatter v2[&#128279;](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) 節點的形狀類型時，這些材質屬性將以 SDF 顏色&#x200B;**、** SDF 粗糙度&#x200B;**及** SDF 金屬度&#x200B;**輸出的映射**&#x200B;形式提供。這些地圖可以作為使用其他節點進行更複雜材料工作的基礎。

請注意，與材質 ID 不同，數值會 *以漸層形式在* 混合形狀間插值，如下方範例所示。

<table style="border: none; margin-top: 32px">
    <tr style="border: 0">
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-color.jpg" alt="Shape splatter v2 節點的 SDF 色彩輸出。"/><i>SDF 色彩輸出</i>
        </td>
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-roughness.jpg" alt="SDF 形狀濺射 v2 節點的粗糙度。"/><br><i>SDF 粗糙度輸出</i>
        </td>
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-metalness.jpg" alt="Shape splatter v2 節點的 SDF 金屬性。"/><i>SDF 金屬性輸出</i>
        </td>
    </tr>
</table>

### 材料樣品

<table style="border: none">
    <tr style="border: none">
        <td style="border: none; vertical-align: top">
            <p><b>Rusty bolts</b> <a href="../../../compositing-graphs/creating-compositing-gra/material-samples/material-samples.md">材質範例</a>可供跳入 Shape splatter v2 節點中應用的 SDF 函數。</p><p>圖表經過組織與註解，引導您了解其結構、節點設定及 SDF 函數設定。</p><p>它也 <i>完全可</i> 編輯，因此可以當作沙盒，讓你更深入地了解 Shape splatter v2 和 SDF 功能組。 你可以製作任意多的範例圖表，盡情嘗試！</p>
        </td>
        <td style="border: none; width: 20%; vertical-align: top; text-align: right">
            <img src="working-with-sdf-functions.resources/working-with-sdf-functions-material-sample.png" alt="3D 檢視器節點的邊界框架功能，用於 SDF 函數。" />
        </td>
    </tr>
</table>
