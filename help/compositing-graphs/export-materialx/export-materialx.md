---
title: 匯出至 MaterialX
description: Designer > Substance 合成圖>匯出至 MaterialX
source-git-commit: 9df21860b983579a237f73a2de3cf3cec43f02e5
workflow-type: tm+mt
source-wordcount: '1243'
ht-degree: 0%
---

# 匯出至 MaterialX


<table style="border: 0;">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Designer 可以將 Substance 圖表的輸出匯出成 MaterialX 檔案。

MaterialX 是一個標準，用來描述表面或體積的外觀，以可攜式、可交換的格式呈現，供 3D 渲染器用於著色。\
外觀由一個具有標準節點庫的圖形定義，該庫可展開。

它採用 XML[&#128279;](../../learning-tutorials/essentials/glossary/glossary.md#x) 格式，並支援多種應用程式與渲染器，包括 Autodesk Maya、Pixar RenderMan 和 NVIDIA Omniverse。

了解更多： [官方網站](https://materialx.org/)

</td>
<td width="25%" style="border: 0;" valign="top">

![MaterialX 標誌](export-materialx.resources/materialx-logo.png){width="256"}

</td>
</tr>
</table>


## 如何匯出至 MaterialX

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

匯出至 MaterialX 可從 [「匯出輸出](../exporting-bitmaps/exporting-bitmaps.md#displaying-the-export-outputs-dialog) 」對話框中完成。\
`MaterialX`該分頁可直接從檔案管理器中的專用動作存取。

所選的圖形輸出將包含在匯出的 MaterialX 檔案中，前提是它們符合 *以下所有* 條件：

1. 輸出已啟用
2. 輸出連接到圖中的某個節點
3. 輸出至少有一項定義的使用方式，並包含在目標材料定義中
4. 輸出會提供一個類型，該類型可由目標材質定義中的使用方式所支援

對於未符合這些要求的啟用輸出，系統會發出警告。 將滑鼠懸停警告以了解更多相關資訊。

要求 3 與 4 將在下一節中更詳細說明。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-explorer.png" alt="Explorer 中的 MaterialX 匯出選項" />

</td>
</tr>
</table>

### 匯出對話框

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

`MaterialX`匯出輸出&#x200B;**對話框的**&#x200B;標籤允許您設定將所選圖表輸出匯出至 MaterialX 檔案。

匯出選項如下所示。

本 `Outputs` 區段列出圖表輸出，並置於其群組之下。\
每個輸出依其識別碼列出，任何不符合上述要求的輸出旁都會顯示警告圖示。 將滑鼠移至圖示以了解更多相關資訊。

如果沒有輸出被勾選，或沒有任何輸出符合要求，按鈕 `Export MaterialX` 就會被停用。

與 and `Batch textures` 分頁類似`Textures`，設定會儲存在承載圖表的 SBS 檔案中，因此匯出選項在不同工作階段和系統間都能保留。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-dialog.png" alt="MaterialX 匯出對話框" />

</td>
</tr>
</table>

| 選項 | 說明 |
|:--|:--|
| **MaterialX 檔案** | 要匯出的 MaterialX 檔案路徑。<br><br>欄位可手動編輯，若路徑無效則會報錯並停用按鈕 `Export MaterialX` 。<br>`.mtlx`副檔名會自動加到檔名上。 |
| **地圖資料夾** | 將匯出材質貼圖的資料夾名稱。<br>若留空，預設名稱會以 MaterialX 檔案命名。<br><br>此路徑為 *相對* 路徑，支援以下運算子：<br>`/` 向下移動資料夾階層、<br>`../` 向上移動、<br>`.` 指定目前位置。<br><br>如果指定的位置目前不存在，系統會自動建立該位置。<br>路徑無效會產生錯誤並停用按鈕 `Export MaterialX` 。 |
| **節目形式** | 匯出的材質貼圖的檔案格式。 務必選擇能支援貼圖所需精度的格式。 |
| **模式** | 用於命名匯出材質貼圖的圖案。<br><br>點擊欄位的箭頭按鈕即可取得巨集。<br><br>預設設定的`{usages}`巨集會附加所有輸出使用，並以底線`_`<br><br>分隔。下方的&#x200B;**圖案**&#x200B;欄位提供匯出材質名稱的預覽，且不需副檔名。選擇輸出以顯示其檔名預覽。 |

## 遵守目標材料定義

為了確保與目標渲染器的相容性，匯出的 MaterialX 檔案必須定義符合指定材質定義的材質屬性。

這是透過對每個輸出檢查下列事項來強制執行的：

>[!INFO]
>
>目前，Designer *僅* 支援 [OpenPBR](../../learning-tutorials/essentials/glossary/glossary.md#o) 作為 MaterialX 匯出的材質定義。

### 用途

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

[輸出節點](../nodes-reference-for-com/atomic-nodes/output/output.md) 有一個 `Usages` 屬性，定義該輸出應連接哪些材料屬性。

對於 OpenPBR，這些屬性的使用識別碼列於 [此](../../interface/3d-view/material-properties/material-properties.md#openpbr)。

例如，要將輸出與 OpenPBR 材質的「鏡面粗糙各向異性」特性連結，必須具備該 `specularRoughnessAnisotropy` 用途。

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-usages.png" alt="MaterialX 匯出對話框中的輸出使用情況" />

</td>
</tr>
</table>

如果輸出有 *多種* 支援的使用方式，只要其值類型相容，它就會與匯出的 MaterialX 檔案中所有對應屬性相連。 （見下文）\
如果輸出 *沒有* 支援的使用方式，該輸出將完全不存在於匯出的 MaterialX 檔案中。

如果多個輸出使用 *相同* ，只有 *第一個* 輸出會連接到匯出的 MaterialX 檔案中對應的屬性。\
輸出的順序在圖屬性[&#128279;](../graph-parameters/graph-parameters.md#outputs)中定義。

### 價值類型

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

輸出的值由它所連接的節點所定義。

此值的類型必須 *與輸出所連接的材料特性類型相容* 。\
對於 OpenPBR，這些類型列於 [此](../../interface/3d-view/material-properties/material-properties.md#openpbr)。

對於影像，數值可映射為以下類型：
* 顏色： `float3`， `vector3`
* 灰階： `float`

對於原始值（例如來自 [常數](../nodes-reference-for-com/node-library/values/constant.md) 節點），該型別會嚴格原樣套用。

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-value-type.png" alt="MaterialX 匯出中的輸出值類型" />
<i>MaterialX 匯出中的輸出值類型： <code>Color</code> 可映射為基底色類型， <code>float</code> 與金屬度類型相符， <code>Color</code> 無法映射為鏡面粗糙度類型，且會發出警告。</i>

</td>
</tr>
</table>


## 技術規格

Designer 使用 MaterialX **版本 1.38**。

材料是以一個「材質」 `surfacematerial` 定義，並以「表面」 `surfaceshader` 作為輸入。\
那個著色器有一個專用 `SurfaceGraph` 的輸入，裡面包含匯出的輸出。

### 紋理與明暗

對於每個圖形輸出，會加入 `surfaceshader` an`input`，並依據材料特性進行型別。

如果圖形輸出附有&#x200B;*紋理*，該輸入會連接到子圖中的`SurfaceShader_ND_open_pbr_surface_surfaceshader`一個`UsdUVTexture`節點，該子圖會參考該紋理。

+++ 材質輸入範例

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_color" type="color3" output="base_color_rgb" nodegraph="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
</open_pbr_surface>
<nodegraph name="SurfaceShader_ND_open_pbr_surface_surfaceshader">
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
    <input name="file" type="filename" value="openpbr_coat/baseColor.png" />
    <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
</UsdUVTexture>
<geompropvalue name="base_color_PrimvarReader" type="vector2" nodedef="ND_geompropvalue_vector2">
    <input name="geomprop" type="string" value="st" />
</geompropvalue>
<output name="base_color_rgb" type="color3" output="rgb" nodename="base_color_ImageTexture" />
```

+++

如果圖輸出是原始 *值*，則該輸入會直接以常數提供。

+++ 值輸入範例

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_metalness" type="float" value="0.65" />
</open_pbr_surface>
```

+++

### 置換

如果一個圖形有輸出，其 `height` 值是 *紋理*，則「材質」 `surfacematerial` 會有額外的「幾何」 `displacementshader` 輸入。\
那個著色器有一個專用 `DisplacementGraph` 的輸入，裡面包含匯出的輸出和使用情況 `height` 。

+++ DisplacementGraph 範例

```
  <displacement name="Geometry" type="displacementshader" nodedef="ND_displacement_float">
    <input name="displacement" type="float" output="displacement_out" nodegraph="DisplacementGraph" />
  </displacement>
  <nodegraph name="DisplacementGraph">
    <subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
      <input name="in2" type="float" value="0.5" />
      <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
    </subtract>
    <UsdUVTexture name="geometry_height_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openpbr_coat/height.png" />
      <input name="st" type="vector2" nodename="geometry_height_Place2d" />
    </UsdUVTexture>
    <place2d name="geometry_height_Place2d" type="vector2" nodedef="ND_place2d_vector2">
      <input name="offset" type="vector2" value="0, 0" />
      <input name="pivot" type="vector2" value="0, 0" />
      <input name="rotate" type="float" value="0" />
      <input name="scale" type="vector2" value="1, 1" />
      <input name="texcoord" type="vector2" nodename="geometry_height_PrimvarReader" />
    </place2d>
    <texcoord name="geometry_height_PrimvarReader" type="vector2" nodedef="ND_texcoord_vector2" />
    <output name="displacement_out" type="float" nodename="geometry_height_subtract" />
  </nodegraph>
```

+++

>[!NOTE]
>
>用來控制位移效果強度的材質 `Height scale` 屬性目前尚未匯出至 MaterialX，詳見 [下方的限制](#limitations) 。

### 色彩管理

為確保不同渲染器間的視覺一致性，Designer 匯出的 MaterialX 檔案會為材質與數值定義色彩空間。

#### 工作色彩空間

它在標頭中定義，並用於所有未指定明確色彩空間的輸入。

```
<materialx version="1.38" colorspace="lin_rec709_scene">
```

#### 紋理與數值的色彩空間

在大多數情況下，輸入會定義 `colorspace` 一個屬性，用來指定值或材質的色彩空間。\
此屬性會覆寫標題中定義的工作色彩空間。

對於 **貼圖**，它定義在 `UsdUVTexture` 輸入層級，緊鄰檔案路徑。

```
# Base color
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
  <input name="file" type="filename" value="openPBRCoat/baseColor.tif" colorspace="srgb_rec709_scene" />
  <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
(...)
# Metalness
<UsdUVTexture name="base_metalness_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openPBRCoat/metalness_metallic.tif" colorspace="raw" />
      <input name="st" type="vector2" nodename="base_metalness_PrimvarReader" />
    </UsdUVTexture>
```

對於&#x200B;**數值**，它會在輸入層級與常數值相鄰處定義，且僅&#x200B;*對*&#x200B;渲染後的顏色進行`surfaceshader`定義。（也就是 `raw` 說，色彩空間被省略了。）

```
<open_pbr_surface name="Surface" type="surfaceshader">
  <input name="base_color" type="color3" value="0.2, 0.35, 0.6" colorspace="srgb_rec709_scene" />
  <input name="base_metalness" type="float" value="0.65" />
```

#### 色彩空間與色彩管理系統

紋理與數值主要有兩種色彩空間，取決於它們是代表 *原始資料* （例如法線、粗糙度、金屬度）還是 *渲染顏色* （例如基底色、發射色）。\
雖然 `raw` 始終用於原始資料，但渲染色彩的色彩空間取決於 Designer 中使用的色彩管理系統（CMS）。

匯出 MaterialX 檔案所使用的色彩空間摘要：

| CMS | 工作色彩空間 | 資料輸入 | 色彩輸入 |
|:--|:--|:--|:--|
| **遺產** | `lin_rec709_scene` | `raw` | `srgb_rec709_scene` |
| **OCIO** | 從設定檔 | `raw` | 從設定檔 |


### 限制

**高度比例尺**

如果圖表定義了使用法的`heightScale`輸出，Designer 目前無法將此值匯出到「Geometry」`displacementshader`的輸入。`scale`\
因此，目前應在檔案中手動設定此值，或在使用該檔案的 MaterialX 圖形編輯器中設定。
