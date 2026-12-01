---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/working-with-3d-scenes.html"
breadcrumb-title: ""
description: 學習如何在 Substance 3D Designer 中匯入、編輯及操作 3D 場景，以預覽與測試你的材質。
helpx_creative_field: ""
helpx_description: Designer > Working with 3D scenes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 處理 3D 場景
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '864'
ht-degree: 0%
---

# 處理 3D 場景

![處理 3D 場景](working-with-3d-scenes.resources/workingWith3DScenes.png "處理 3D 場景"){zoomable="yes"}

Designer 讓你載入 [3D 場景](../../essentials/glossary/glossary.md#0-9) ，在情境中處理材質。 您可以在此[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/substance-3d/general-knowledge/ecosystem/import-and-export-formats)找到支援的 3D 場景檔案格式清單。

在情境中工作涉及 [覆](overriding-scene-materials/overriding-scene-materials.md) 寫場景中的 [某個材質](../../essentials/glossary/glossary.md#m) ，以 Designer 撰寫的材質取代它。\
你可以從頭開始，使用 Designer 中可用的任何 Substance 圖表範本，或 [從 3D 場景的材質中擷取數值與紋理](extracting-materials/extracting-materials.md) 作為起點。

完成 3D 場景後，您可以 [將其匯出](exporting-scenes/exporting-scenes.md) 為新檔案，以便在其他應用程式中匯入。

匯出為 USD 格式時，此工作流程可完全 <b>非破壞</b>性，僅匯出編輯與新增內容。

首先，你需要載入一個 3D 場景來處理，並且能在 Designer 中跨次工作階段保留其狀態。

## 3D 場景內容

載入 3D 場景時，Designer 會自行建立場景來承載它。

您可以與場景中的下列內容互動：

* <b>材質：</b> 場景中使用的所有材質都可以被 [Designer 建立的複本覆蓋](overriding-scene-materials/overriding-scene-materials.md) 。 你可以編輯 [該複本的材質屬性](../../../interface/3d-view/material-properties/material-properties.md) ，使用來自 Substance 圖表的原始值或紋理。
* <b>網格：</b> 幾何體可以直接在視窗中選擇，或從 [場景瀏覽器](../../../interface/3d-view/scene-browser/scene-browser.md)中選取，以存取其材質操作（[覆蓋](overriding-scene-materials/overriding-scene-materials.md)、 [重置](overriding-scene-materials/overriding-scene-materials.md)、 [擷取至實體圖](extracting-materials/extracting-materials.md)）。
* <b>燈光：</b>場景瀏覽器中可[&#128279;](../../../interface/3d-view/scene-browser/scene-browser.md)停用場景中的所有燈光。
* <b>攝影機：</b> 在場景中偵測到的任何攝影機，都會作為預設加入設計師新增的攝影機。

![3D 場景](working-with-3d-scenes.resources/loaded3DScene.png "內容 3D 場景內容"){zoomable="yes"}

Designer 對其 3D 場景使用美元描述。 其版面配置可在場景瀏覽器中瀏覽，每種 [USD 預設](https://openusd.org/release/glossary.html#usdglossary-prim) 類型都有自己的圖示（幾何、材質、著色器、攝影機、變換等）。

[場景瀏覽器](../../../interface/3d-view/scene-browser/scene-browser.md)可用來選取、啟用及停用場景內容。因此，我們建議您在處理自訂 3D 場景時保持顯示。

## 載入場景

在 3D 檢視中載入 3D 場景有幾種路徑：

1. 雙擊或拖曳 [3D 場景資源](../../../resources/3d-scene-resource/3d-scene-resource.md) 從 [套件](../../essentials/glossary/glossary.md#p) 中移至 3D 檢視
2. 將 3D 場景項目 [從資料庫](../../../interface/the-library/the-library.md) 拖曳到 3D 檢視中（前提是您已 [將自己的內容加入資料庫](../../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)）
3. 將系統檔案瀏覽器中的 3D 場景檔案拖曳至 3D 檢視中
4. 載入 3D 場景狀態檔（SBSSCN）及其參考網格

請注意，只有方法1和4允許你完全以上次作業時的方式重新載入場景，因為場景的狀態會寫入3D場景資源和場景狀態檔，並儲存在套件中。 方法二和三則像載入其他場景一樣載入場景。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![從 3D 場景資源](working-with-3d-scenes.resources/load3DScene-3DSceneResource.gif "載入 3D 場景 - 從 3D 場景資源載入 3D 場景"){zoomable="yes"}

載入 3D 場景資源

</td>
<td style="border: 0;" valign="top">

![從函式庫載入 3D 場景 - 從函式庫](working-with-3d-scenes.resources/load3DScene-Library.gif "載入 3D 場景"){zoomable="yes"}

從庫載入 3D 場景

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![從 3D 場景檔案載入 3D 場景 從 3D 場景檔案](working-with-3d-scenes.resources/load3DScene-3DSceneFile.gif "載入 3D 場景"){zoomable="yes"}

載入 3D 場景檔案

</td>
<td style="border: 0;" valign="top">

![從場景狀態檔載入 3D 場景 - 從場景狀態檔](working-with-3d-scenes.resources/load3DScene-sceneStateFile.gif "載入 3D 場景"){zoomable="yes"}

載入場景狀態檔案

</td>
</tr>
</table>

>[!NOTE]
>
> 在 3D 檢視中導航與視覺化場景的說明，請參閱 [3D 檢視文件](../../../interface/3d-view/3d-view.md)。

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

設計師總是會建立自己的環境（以美金計價的 DomeLight）和攝影機，除了場景中可能存在的場景之外。

由 Designer 建立的任何項目會在場景瀏覽器中以 <b>粗體標籤</b> 列出。

>[!NOTE]
>
> 當載入的場景至少有一個環境（DomeLight）時，由 Designer 建立的環境預設&#x200B;*會*&#x200B;被停用，以免干擾場景的環境光照。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![場景瀏覽器 - 由設計師](working-with-3d-scenes.resources/sceneBrowser-createdByDesigner.png "建立的元素 場景瀏覽器 - 由設計師建立的元素"){zoomable="yes"}

</td>
</tr>
</table>

## 場景狀態檔案

在 3D 檢視中設定好材質、攝影機、燈光等後，該狀態可以儲存為場景狀態檔（.sbsscn），之後可載入以還原該狀態。 例如，您可能想設定幾個場景來預覽不同材質或特定的光照環境。

![載入場景狀態檔案](working-with-3d-scenes.resources/loadSceneStateFile.gif "載入場景狀態檔案"){zoomable="yes"}

儲存的場景狀態也可以作為 3D 視圖的預設狀態，因此每當建立新的 3D 視圖時，該狀態都會被使用。 如果你想在 Sphere 2-Tiles 網格上預設預覽材質，且平鋪值為 2 且有特定環境貼圖，這很有用。

與場景狀態檔相關的動作位於 3D 檢視的場景選單中，並在此處有[&#128279;](../../../interface/3d-view/3d-view.md)詳細說明。

場景狀態檔案使用 XML 格式，若專案設定中有別名，則會使用[別名](../../../pipeline-and-project-con/project-configuration-fil/project-configuration-files-sbsprj.md)。[&#128279;](../../../interface/preferences-window/project-settings/project-settings.md)

>[!NOTE]
>
> 渲染器不會儲存到場景狀態檔。
