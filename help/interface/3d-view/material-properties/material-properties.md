---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/3d-view/material-properties.html"
breadcrumb-title: ""
description: 在 3D 檢視中設定材料屬性，預覽並調整 Substance 材質在 3D 物件上的呈現方式。
helpx_creative_field: ""
helpx_description: Designer > Interface > 3D View > Material properties
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 材料性質
user-guide-description: ""
user-guide-title: ""
source-git-commit: 8c00de634e31b4f71866b51f65904f33d032fe70
workflow-type: tm+mt
source-wordcount: '1403'
ht-degree: 9%
---

# 材料性質

[3D 視圖](../../../interface/3d-view/3d-view.md)會使用一種稱為&#x200B;*著色器的*&#x200B;程式來渲染模型表面。著色器定義材質透過一系列屬性套用於模型，這些屬性會影響模型外觀的各個面向。

**3D 檢視的材質**&#x200B;選單讓你查看場景中每個材質使用的著色器。

## OpenPBR

Designer 預設使用 [OpenPBR](https://academysoftwarefoundation.github.io/OpenPBR/) 材質模型，支援多種複雜效果，例如各向異性，傳輸與模糊。

Designer [中預設的圖形範本](../../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md#graph-templates) 與 [材質範例](../../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md#material-samples) 皆基於 OpenPBR 模型。

此著色器的屬性遵循 [OpenPBR 參數參考](https://academysoftwarefoundation.github.io/OpenPBR/#parameterreference)，並在整個光柵化器中共享&#x200B;**，GPU 路徑追蹤器和 OpenGL [3D 渲染器](../3d-renderers/3d-renderers.md)。

+++ UV

| 參數 | 使用識別碼 | 類型 | 預設 | 說明 |
|---|---|---|---|---|
| 鋪磚 | `tiling` | 浮動 | 1.0 | 單一 UV 單元的紋理重複量，值越高<br/>，紋理重複次數越多。 |
| 從圖形中啟用實體大小 | N.A. | 布林 | 假 | 根據圖表的 [實體尺寸](../../../compositing-graphs/graph-parameters/graph-parameters.md)<br/>自動調整平鋪，以在適當比例下呈現材料。 |
| UV 尺度 | `uvScale` | Float2 | 1.0, 1.0 | 為 u 和 V 調整平鋪的縮放比例，<br/>數值越高，紋理重複次數越多。 |

+++

+++ 基底

| 參數 | 使用識別碼 | 類型 | 預設 | 說明 |
|---|---|---|---|---|
| 重量 | `baseWeight` | 浮動 | 1.0 | 反射強度的乘法器來自漫反射與金屬基底。 |
| 顏色 | `baseColor` | Float3（RGB） | 0.8, 0.8, 0.8 | 從漫射與金屬基底反射出來的顏色。 |
| 金屬性 | `metalness` | 浮動 | 0.0 | 指定基材呈現的金屬色澤。 （將基極從純介電質調到純金屬） |
| 漫射粗糙度 | `diffuseRoughness` | 浮動 | 0.0 | 漫反射的粗糙度。 較高的數值會使表面看起來更平坦。 |

+++

+++ 反射

| 參數 | 使用識別碼 | 類型 | 預設 | 說明 |
|---|---|---|---|---|
| 重量 | `specularWeight` | 浮動 | 1.0 | 將鏡面反射率乘以數值。 |
| 顏色 | `specularColor` | Float3（RGB） | 1.0, 1.0, 1.0 | 鏡面反射的顏色。 （控制金屬的物理邊緣色調，<br/>以及介質的非物理整體色調） |
| 粗糙度 | `specularRoughness` | 浮動 | 0.3 | 鏡面反射的粗糙度。 數字越低，反射越<br/>清晰，數字越多，反射越模糊。 |
| 異向性 | `specularAnisotropy` | 浮動 | 0.0 | 金屬/介電基底粗糙度的方向偏向，導致<br/>切線方向上的高光越來越被拉伸。 |
| IOR | `specularIOR` | 浮動 | 1.5 | 介電基底的折射率。 |

+++

+++ 傳輸

| 參數 | 使用識別碼 | 類型 | 預設 | 說明 |
|---|---|---|---|---|
| 重量 | `transmissionWeight` | 浮動 | 0.0 | 透明與不透明介電基座之間的混合重量。<br/>數值越大，材料越透明。 |
| 顏色 | `transmissionColor` | Float3（RGB） | 1.0, 1.0, 1.0 | 根據貝爾定律，透過表面下的體積<br/>吸收，控制透明底座的顏色。 |
| 深度 | `transmissionDepth` | 浮動 | 0.0 | 指定光線在透明基底內通過的距離，直到<br/>依比爾定律完全變為 。`transmission_color` |
| 散佈圖 | `transmissionScatter` | Float3（RGB） | 0.0, 0.0, 0.0 | 控制透明基座內部以體積散射的光線顏色。 |
| 異向性 | `transmissionAnisotropy` | 浮動 | 0.0 | 透明基底中體積散射<br/>的方向偏壓或各向異性程度。 |
| 色散尺度 | `transmissionDispersionScale` | 浮動 | 0.0 | 線性調整是色散量的縮放。 |
| 阿貝數 | `transmissionAbbeNumber` | 浮動 | 20.0 | 介質介質的物理阿貝數，描述<br/>介質折射率在不同波長間的變化程度。 |

+++

+++ 地下

| 參數 | 使用識別碼 | 類型 | 預設 | 說明 |
|---|---|---|---|---|
| 重量 | `subsurfaceWeight` | 浮動 | 0.0 | 混合配重，用以調整不透明介電基底在漫反射與次表面散射之間的<br/>平衡。 |
| 顏色 | `subsurfaceColor` | Float3（RGB） | 0.8, 0.8, 0.8 | 觀察到的次表面散射介質反射色。 |
| 半徑 | `subsurfaceRadius` | 浮動 | 1.0 | 地下散射平均自由程的長度尺度。 |
| 半徑縮放 | `subsurfaceRadiusScale` | Float3（RGB） | 1.0, 0.5, 0.25 | RGB 乘法器subsurface_radius，給出每個通道散射<br/>的平均自由路徑。 |
| 異向性 | `subsurfaceAnisotropy` | 浮動 | 0.0 | 控制次表面散射的相位函數，零<br/>點均勻散射光線，正值向前散射，負<br/>值向後散射。 |

+++

+++ 塗層

| 參數 | 使用識別碼 | 類型 | 預設 | 說明 |
|---|---|---|---|---|
| 重量 | `coatWeight` | 浮動 | 0.0 | 材料表面上有一層反光透明塗層的重量。<br/>適用於汽車油漆或油性層等材料。 |
| 顏色 | `coatColor` | Float3（RGB） | 1.0, 1.0, 1.0 | 透明層透明度的顏色，因被塗層吸收而產生。 |
| 粗糙度 | `coatRoughness` | 浮動 | 0.0 | 透明漆反射的粗糙度。<br/>數值越低，反射越清晰。 |
| 異向性 | `coatAnisotropy` | 浮動 | 0.0 | 透明層粗糙度的方向偏向，導致<br/>塗層切線方向的高光逐漸被拉伸。 |
| IOR | `coatIOR` | 浮動 | 1.6 | 透明層的折射率。 |
| 變暗 | `coatDarkening` | 浮動 | 1.0 | 調節毛髮的物理變深效果。 |

+++

+++ Fuzz

| 參數 | 使用識別碼 | 類型 | 預設 | 說明 |
|---|---|---|---|---|
| 重量 | `fuzzWeight` | 浮動 | 1.0 | 絨毛層的重量，可用於近似微纖維，<br/>適用於天鵝絨、緞面等布料以及塵粒。 |
| 顏色 | `fuzzColor` | Float3（RGB） | 1.0, 1.0, 1.0 | 毛躁層的顏色。 |
| 粗糙度 | `fuzzRoughness` | 浮動 | 0.5 | 模糊層的粗糙度。 |

+++

+++ 放射

| 參數 | 使用識別碼 | 類型 | 預設 | 說明 |
|---|---|---|---|---|
| 亮度 | `emissionLuminance` | 浮動 | 0.0 | 發射的光量，以亮度單位表示。 |
| 顏色 | `emissionColor` | Float3（RGB） | 1.0, 0.0, 0.0 | 發出的光的顏色。 |

+++

+++ 薄膜

| 參數 | 使用識別碼 | 類型 | 預設 | 說明 |
|---|---|---|---|---|
| 重量 | `thinFilmWeight` | 浮動 | 0.0 | 薄膜的覆蓋重量。<br/>適用於多色調汽車漆或肥皂泡等材料。 |
| 厚度 | `thinFilmThickness` | 浮動 | 0.5 | 底層薄膜的厚度。 （以微米為單位） |
| IOR | `thinFilmIOR` | 浮動 | 1.4 | 薄膜的折射率。 |

+++

+++ 幾何學

| 參數 | 使用識別碼 | 類型 | 預設 | 說明 |
|---|---|---|---|---|
| 不透明度 | `opacity` | 浮動 | 1.0 | 整個材料的不透明感。 |
| 薄壁 | `thinWalled` | 布林 | 假 | 若為真，該曲面為雙面，代表一個極為微薄的殼層。<br/>適用於極薄的幾何物體，如葉子或紙張。 |
| 正常 | `normal` | Float3（RGB） | 0.5, 0.5, 1.0 | 輸入曲面的幾何法線。 |
| 正切 | `tangent` | Float3（RGB） | 1.0, 0.5, 0.0 | 輸入幾何切線。 |
| 毛色正常 | `coatNormal` | Float3（RGB） | 0.5, 0.5, 1.0 | 塗層輸入為正常。 |
| 塗層切線 | `coatTangent` | Float3（RGB） | 1.0, 0.5, 0.0 | 為塗層輸入幾何切線。 |
| 高度 | `height` | 浮動 | 0.5 | 位移（或凸起）在法線方向上的量。<br/>當高度等於高度水平時，就不會有位移。<br/>位移是指表面位置向未受擾動、<br/>混合的法向表面的標量變化。<br/>在無法或不希望有平鋪位移的情況下，<br/>可以將高度實作為凸起貼圖。 |
| 身高 | `heightLevel` | 浮動 | 0.5 | 高度值對應於無位移（零層值）。<br/>高度層級會移動（但不會縮放或翻轉）相對於<br/>未位移物件表面的位移。<br/>若高度為0，表示所有位移均高於此。<br/>若高度為 1，所有位移都在表面以下，但仍<br/>保持相同的比例與方向。 |
| 高度比例尺 | `heightScale` | 浮動 | 1.0 | 場景空間單位中位移或凸起的比例。<br/>比例的大小與方向與高度值無關。 |

+++

### 與現有圖的相容性

部分 OpenPBR 材質屬性與 Designer 內建的其他模型有不同的使用識別碼。
Designer 會自動匹配部分識別碼，以確保與預設模型 OpenPBR 相容。

+++ 舊版至 OpenPBR 使用映射

| 遺產 | OpenPBR |
|---|---|
| 金屬 | 金屬性 |
| specularEdgeColor | specularColor |
| 粗糙度 | specularRoughness |
| 各向異性水準 | specularRoughness各向異性 |
| IOR | specularIOR |
| absorptionColor | 傳輸顏色 |
| 吸收距離 | 傳輸深度 |
| 半透明性 | subsurfaceWeight |
| scatteringColor | subsurfaceColor |
| scatteringDistance（散射距離） | subsurfaceRadius |
| scatteringDistanceScale | subsurfaceRadiusScale |
| coatOpacity | coatWeight |
| 光澤不透明度 | fuzzWeight |
| 光澤色彩 | fuzzColor |
| 光澤粗糙度 | fuzzRoughness |
| 發光/放射 | emissionColor |

+++

### 環境遮蔽

環境遮蔽屬性並非 **&#x200B; OpenPBR 模型的一部分，但仍支援在 Rasterizer &#x200B;** 與**&#x200B; OpenGL [**&#x200B;3D 渲染器](../3d-renderers/3d-renderers.md)中對 OpenPBR 材質**&#x200B;進行著色。

| 參數 | 使用識別碼 | 類型 | 預設 | 說明 |
|---|---|---|---|---|
| 環境遮蔽 | `ambientOcclusion` | 浮動 | 1.0 | 用於加深遮蔽區域的環境遮蔽圖。<br/>白色（1.0）表示完全亮起，黑色（0.0）表示完全遮蔽。 |

### 延伸閱讀

想進一步了解 OpenPBR，以下是一些資源：

* [Adobe 部落格文章](https://blog.adobe.com/en/publish/2023/08/08/openpbr-strengthens-interoperability-enabling-enhanced-creativity)
* [白皮書](https://academysoftwarefoundation.github.io/OpenPBR/)
* [Adobe 的 OpenPBR BSDF 在 GitHub 上](https://github.com/adobe/openpbr-bsdf)
* [Designer 16.0：支援 OpenPBR](../../../release-notes/version-16-0/version-16-0.md#openpbr-support)

<a name="adobe-standard-material"></a>

## Adobe 標準資料

Adobe 標準材質（ASM）模型於 Designer 11.2 中引入，並一直是 Designer 的預設著色器最高至 15.1 版本。

雖然 Designer 已轉為 OpenPBR 作為新的預設模型，但 ASM 仍然包含在內，且其屬性也被共享跨越 Rasterizer、GPU 路徑追蹤器以及 OpenGL [3D 渲染器](../3d-renderers/3d-renderers.md)。

此模型在此有文件說明[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/substance-3d/general-knowledge/asm/adobe-standard-material)。

<a name="usdpreviewsurface"></a>

## UsdPreviewSurface

UsdPreviewSurface 模型的目的是預覽具備基本功能集以促進相容性的材質跨越包含 USD 和/或 Hydra 的渲染器。

在 Designer 中，此材質模型僅支援 Rasterizer 與 GPU 路徑追蹤 [器的 3D 渲染器](../3d-renderers/3d-renderers.md)。

此模型在此有文件說明[&#128279;](https://openusd.org/dev/spec_usdpreviewsurface.html)。
