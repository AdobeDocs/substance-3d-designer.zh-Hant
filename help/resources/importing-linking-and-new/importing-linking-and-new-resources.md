---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/resources/importing-linking-and-new-resources.html"
breadcrumb-title: ""
description: 了解如何在 Substance 3D Designer 中匯入、連結並建立新資源，以支援你的材料專案。
helpx_creative_field: ""
helpx_description: Designer > Resources > Importing, linking and new resources
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 匯入、連結與新資源
user-guide-description: ""
user-guide-title: ""
source-git-commit: 69c74526c4f4c672e998f67d950ec2a63ada08ae
workflow-type: tm+mt
source-wordcount: '643'
ht-degree: 0%
---

# 匯入、連結與新資源

Designer 支援三種模式來導入或建立用於專案的資源。

所有方法皆可從檔案管理器中套件或資料夾項目的情境選單存取。

[支援的資源](../resources.md#resource-types) 也可以放入套件中，以觸發匯入程序。
如果資源可以匯入，系統會提示您選擇匯入模式。 如果沒有，該資源將會被連結。

不支援或不支援[解壓](#extracted-resources)的檔案會作為通用資源[&#128279;](../resources.md#resource-types)連結。


## 新資源

建立新資源意味著套件中的資源將從零開始建立。

這些包括點陣圖、向量圖形以及 3D 場景資源。 新資源會在你的套件中建立，並可在 Designer 中編輯。

已建立的點陣圖與向量圖形與匯入的資源運作方式完全相同。 對於點陣圖，Designer 會在套件旁邊建立一個檔案 `<package_name>.resources` 。

可以使用動作 `Scene > Create 3D resource from current scene` 從 3D 檢視建立 3D 場景資源。\
該資源僅存在於套件資料中，作為場景描述，可能參考外部檔案，如 3D 場景與材質。


## 進口資源

匯入資源是指來源檔案會被複製到資料夾裡的 SBS 檔案 `<package_name>.resources` 旁（位圖），或直接序列化到套件資料中（向量圖形）。
該複本接著會被用作你套件中的資源。

匯入的點陣圖可以在 Designer 中使用 [2D 檢視中的點陣圖繪製工具](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) 進行編輯。 用 [向量編輯工具](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)匯入的 SVG 檔案也是一樣。

匯入的資源 **不再與其原始來源檔案連結** ：對來源檔案的變更不會帶到匯入的複本上。

以 AxF 檔案[&#128279;](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)為例，流程會稍微複雜一些;Substance 圖與點陣圖資源是從 AxF 套件建立的。不過這些都仍可在各自的編輯器中編輯：圖表檢視或 2D 檢視。

>[!WARNING]
>
> 對於新套件，匯入與新資源不會儲存到磁碟，直到您儲存套件。 在那之前，所有東西都暫時存放在一個地方，當 Designer 關閉時就會遺失。


## 連結資源

連結資源意味著 Designer 會參考原始檔案在磁碟上的原始位置。 該來源檔案為 **唯讀**，資源上會以掛鎖圖示標示表示。

連結的資源會 **與其來源檔案保持同步** ：如果來源檔案被修改，Designer 會自動重新載入並更新套件中的資源。

因此，Photoshop 中編輯的點陣圖、在 Illustrator 中編輯的向量圖形，或在 3D 應用程式中編輯的 3D 場景，都可以連結到您的套件，並在儲存原始檔案時自動在 Designer 中更新。


## 開採資源

部分檔案可以匯入 Designer，並將其內容擷取成可用於套件的資源。

這些包括：

* [Photoshop 檔案（PSD）：](../../resources/psd-resource/psd-resource.md)圖層中的點陣圖資源。
* [Illustrator 檔案（AI）：](../../resources/ai-artboard-resource/ai-artboard-resource.md)來自畫板的點陣圖資源。
* [AxF 檔案](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)：來自材質資料與材質貼圖的實體圖與點陣圖資源。


## 刪除資源

從套件中刪除資源時， **會顯示「確認項目移除** 」對話框。 如果正在移除過程中的任何項目被其他資源&#x200B;*（例如[&#128279;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)用於 [Substance 圖形](../../compositing-graphs/substance-compositing-graphs.md)的圖形實例與[點陣圖資源](../../resources/bitmap-resource/bitmap-resource.md)）所引用，對話框中會包含*&#x200B;警告及這些項目的清單&#x200B;*。*

>[!WARNING]
>
> 設計者無法追蹤目前未載入&#x200B;*的其他套件*&#x200B;中資源的參考。
>
> 因此，我們建議在刪除資源時要特別謹慎，並採取行動防止其他套件中斷依賴性。
> 這些行動包括 *在刪除前移除所有對這些資源的使用* 。

![「正在使用已刪除的資源」警告](importing-linking-and-new-resources.resources/confirm-item-removal.png "「正在使用已刪除的資源」警告"){width="512px" align="center" zoomable="yes"}
