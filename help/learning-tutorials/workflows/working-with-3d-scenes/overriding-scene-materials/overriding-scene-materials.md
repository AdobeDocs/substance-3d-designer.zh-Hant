---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/working-with-3d-scenes/overriding-scene-materials.html"
breadcrumb-title: ""
description: 在 3D 場景中覆寫現有材質，以您自己的 Substance 材質進行測試與預覽。
helpx_creative_field: ""
helpx_description: Designer > Working with 3D scenes > Overriding scene materials
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 覆寫場景材質
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '889'
ht-degree: 0%
---

# 覆寫場景材質

在處理已有材質的 3D 場景時，必須先覆寫這些材質，才能用自己的材質取代。

你的素材可以從零開始建立，或是經過調整後的場景材質，再 [被擷取成 Substance 圖表](../extracting-materials/extracting-materials.md)。

![覆寫場景材質、調整並重設為場景狀態](overriding-scene-materials.resources/tweakOverriddenMaterial.gif "覆寫場景材質、微調並重設為場景狀態"){zoomable="yes"}

## 覆寫場景素材

場景中使用的任何材質都可以被你自己的版本覆蓋，無論是新材質或現有素材的編輯版本。

「覆蓋材質」動作可在兩個地方找到：

* 打開「材質」選單，進入所需材質的子選單
* 按 Shift+LMB 選取場景物件，然後按 RMB 開啟其情境選單

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![覆寫材質 - 「3D 檢視」](overriding-scene-materials.resources/overrideMaterialActionViewport.png "視窗中的動作 覆寫材質 - 「3D 檢視」視窗中的動作"){zoomable="yes"}

*3D 檢視視窗中的動作*

</td>
<td style="border: 0;" valign="top">

![覆寫材質 - 「材質」選單](overriding-scene-materials.resources/overrideMaterialActionMaterials.png "中的動作 覆寫素材 - 「材質」選單中的動作"){zoomable="yes"}

*材料選單中的動作*

</td>
</tr>
</table>

在使用 USD 作為內部場景描述的 Designer 中，覆寫指 *的是盡可能與原始材質相符的材質複製* 品，並將 *場景網格的材質綁定* 從原始變更為複製品。

>[!NOTE]
>
> 這些複本會在場景根目錄下的「<b>material</b>」資料夾（「Scope」以美元計）中建立，並使用與原始相同的識別碼加上數字後綴（例如：&#39;rustedMetal\_0&#39;）

這代表兩個重要的事情：

1. 原始素材從未以任何方式被更改。
2. 在 Designer 中完成的任何工作都會套用到文案上。

你可以在同一個「覆蓋素材」動作中隨時開關任何覆蓋，或是想恢復原始場景的素材，或是邊做快速前後檢查

考慮到複製品是依照原始資料建立，覆蓋材質在大多數情況下不應該改變其外觀（見下方註解），除非你將實體圖連接到該材質或編輯其屬性。

>[!NOTE]
>
> 套用覆寫時，Designer 會計算受影響網格的切線與雙法線，這可能需要一些時間並改變這些網格的比例，特別是當這些網格沒有定義法線縮放與偏向，或使用不同的法線時。

>[!IMPORTANT]
>
> <b>AdobeStandardMaterial</b> 著色模型在整個 Substance 3D 生態系統中都受到支援，但並非業界標準，因此&#x200B;*第三方應用程式（如 Blender）可能不支援*。
> 
> 為了在 Substance 3D 應用程式之外達到最佳的互通性，目前建議使用 <b>UsdPreviewSurface</b> 著色模型，即使該模型支援的材質屬性與效果遠低於此。

## 重設為場景狀態

如果你需要回到材質的初始狀態，同時保持覆蓋狀態且仍能編輯，任何材質副本都可以被重置為初始值。

如果材質屬性值被修改，或從圖表中套用到該材質上，該屬性會回復到初始值或材質。

材質可以完全重置，或是針對每個屬性重置。

在材質子選單或網格的情境選單中，使用「重設材質至場景狀態」動作，完全重置材質。

這個動作可以在三個地方找到：

* 打開「材質」選單，進入所需材質的子選單
* 按 Shift+LMB 選取場景物件，然後按 RMB 開啟其情境選單
* 該材料屬性頂端的漢堡菜單

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![將材質重設為場景狀態 - 在「3D VIew」視窗](overriding-scene-materials.resources/resetMaterialToSceneStateActionViewport.png "中的動作 將材質重設為場景狀態 - 在「3D VIew」視窗中的動作"){zoomable="yes"}

*3D 檢視視窗中的動作*

</td>
<td style="border: 0;" valign="top">

![將材質重設為場景狀態 - 「材質」選單](overriding-scene-materials.resources/resetMaterialToSceneStateActionMaterials.png "中的動作 將材質重設為場景狀態 - 「材質」選單中的動作"){zoomable="yes"}

*材料選單中的動作*

</td>
<td style="border: 0;" valign="top">

![將材質重設為場景狀態 - 在「屬性」停靠](overriding-scene-materials.resources/resetMaterialToSceneStateActionProps.png "中的動作將材料重設為場景狀態 - 在「屬性」停靠中的動作"){zoomable="yes"}

*材料性質中的作用*

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

在材料屬性中，該動作也可依每個屬性&#x200B;*設定使用*，以備您只想重設材料的部分部分時使用。

打開材質屬性的漢堡選單，尋找「重設為預設場景狀態」動作。

</td>
<td style="border: 0;" valign="top">

![重設為場景狀態 - 材料屬性](overriding-scene-materials.resources/resetPropertyToSceneStateAction.png "中的動作重設為場景狀態 - 材料屬性中的動作"){zoomable="yes"}

</td>
</tr>
</table>

## 相關材料

再說一次：Designer 不會直接修改場景的材質，它會在場景中建立一份副本，並將網格綁定到那份副本，而不是原本的。

另一方面，設計師在「材質」選單中有 *自己的* 獨立材質清單，預設會與場景的材質清單相符。 您可以隨時在該清單中新增資料。

這是 *另一* 組資料，僅在 Designer 中撰寫和管理。 這些素材接著 *與複本連結，複本會* 覆蓋場景的原始素材。

![覆寫材料 - 資料示意圖](overriding-scene-materials.resources/overridingMaterialsSchematic.png "覆寫材料 - 資料示意圖"){zoomable="yes"}

你可以將「材質」選單中列出的任何材質連接到場景中設計師建立的複本：在場景瀏覽器中點選複製品的右鍵，然後前往「連接材質」子選單。

子選單會列出場景中的所有材質，以及你可能從「材質」選單手動建立的任何材質。

![連接材料](overriding-scene-materials.resources/connectMaterials.gif "連接材料"){zoomable="yes"}
