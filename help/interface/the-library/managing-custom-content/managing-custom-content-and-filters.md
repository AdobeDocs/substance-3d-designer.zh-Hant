---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/the-library/managing-custom-content-and-filters.html"
breadcrumb-title: ""
description: 了解如何在 Substance 3D Designer Library 中管理自訂內容與篩選器，以便有組織地存取資產。
helpx_creative_field: ""
helpx_description: Designer > Interface > The Library > Managing custom content and filters
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 管理自訂內容與篩選條件
user-guide-description: ""
user-guide-title: ""
source-git-commit: 6fd5e0c050832186f4395b8b2e99b252b47d6c4b
workflow-type: tm+mt
source-wordcount: '912'
ht-degree: 0%
---

# 管理自訂內容與篩選條件

本頁說明建立分類與篩選器以管理資料庫中自訂內容的方法。 它也包含針對專案式工作流程的建議。

## 概觀

在將自訂內容加入資料庫[&#128279;](../../../interface/preferences-window/project-settings/project-settings.md)後，您需要讓它&#x200B;*變得可*&#x200B;被發現。

圖書館使用多項 *資料點* 來識別內容，以便篩選內容並在搜尋中呈現。 這些數據點包括：

* 名稱
* 延伸
* URL（即 *檔名*）
* 屬性

您可以將 <b>資料庫</b> 組織成包含特定篩選條件的類別，並依專案需求調整。\
確實，自訂類別與篩選器可以針對專案特定，*並儲存在[專案檔案](../../../interface/preferences-window/project-settings/project-settings.md)（\*.sbsprj）*中。這些檔案接著可以組合成 [設定檔](../../../interface/preferences-window/project-settings/project-settings.md) （\*.sbscfg），並分發給團隊，讓藝術家能在任何專案中使用*&#x200B;相同的 <b>資料庫</b> 分類* 。

這表示，只要有一個或多個專案檔案，你可以設定要加入 <b>資料庫</b>的內容資料夾，以及分類與篩選器，用來排序和整理這些內容。

![資料庫](managing-custom-content-and-filters.resources/library-filters.png "中的自訂內容資料庫中的自訂內容")

## 圖屬性

SBS 和 SBSAR 檔案中的[圖表可&#x200B;*透過圖屬性區段中的](../../../compositing-graphs/graph-parameters/graph-parameters.md) [資料集進行篩選與搜尋*。](../../../before-you-start/overview/overview.md) [&#128279;](../../../before-you-start/overview/overview.md)這些屬性中有些也可以設定在其他 [資源類型](../../../resources/resources.md)上。

## 自訂篩選器與資料夾

篩選器是簡單的布林（True/False）搜尋參數，當選取該 <b>篩選條件</b> 時，該資源會顯示在函式庫內。 資源可以是包裹內的任何東西。 請記住以下幾點：

* 過濾器<b></b>會針對所有資源、所有監控路徑下的&#x200B;*資源進行*&#x200B;匹配。
* 一個 <b>篩選</b> 器可以包含多個條件， *所有條件都必須評估為 True* （AND 條件），資源才會顯示在該篩選條件下。
* 一個 [資源](../../../resources/resources.md) 可以同時出現在多個篩選條件之下，它並不專 *屬於* 任何一個篩選條件。
* [即使未在任何&#x200B;**&#x200B;篩選</b>條件下<b>，來自監控路徑的資源](../../../resources/resources.md)仍可&#x200B;*透過<b>搜尋</b>功能在<b>資料庫</b>中找到*。

### 如何建立篩選器和資料夾

類別（例如資料夾）和篩選器是透過以下按鈕建立與編輯的：

<b>![](managing-custom-content-and-filters.resources/library-icon-new-folder.png) 新增資料夾：</b> 在資料庫檢視中建立可擴充的資料夾。 您 *無法* 建立子資料夾。

<b>![](managing-custom-content-and-filters.resources/library-icon-new-filter.png) 新增篩選器：</b> 在所選資料夾中新增一個新的篩選器。 您 *無法* 將篩選器新增至現有的預設資料夾。

<b>![](managing-custom-content-and-filters.resources/library-icon-edit.png) 編輯項目：</b> 編輯目前選取的資料夾或篩選器。 您 *無法* 編輯預設資料夾與篩選器的任何屬性。

若要 *移除* 資料夾或篩選器，請 *在該資料夾上按* 右鍵，並從快顯選單中選擇 <b>「移除</b> 」選項。

### 編輯篩選器和資料夾

<b>資料夾</b> 與 <b>篩選</b> 器可透過下列資料識別：

* <b>在資料庫樹狀檢視中顯示的名稱</b> 。
* [此項目所儲存的專案設定檔（SBSPRJ](../../../pipeline-and-project-con/project-configuration-fil/project-configuration-files-sbsprj.md) ）。

>[!WARNING]
>
> 正確設定這些非常重要&#x200B;**，以確保你編輯&#x200B;*的是正確的專案*！

![自訂篩選版本](managing-custom-content-and-filters.resources/library-filters-edit.png "自訂篩選版本")

**過濾器**&#x200B;通常需要設定&#x200B;**&#x200B;條件以達成其過濾目的。這些條件是依據下列條件進行設定：

* **資源類型**：設定特定的 [資源類型](../../../resources/resources.md)，例如 [圖表](../../../compositing-graphs/substance-compositing-graphs.md)
* **要套用條件的屬性** – 詳見上方清單
* **條件邏輯**：讓篩選器包含正、負、部分及整體匹配結果
* **Condition 關鍵字：** 用來 **測試屬性** 與 **條件邏輯** 條件的字串。 若留空，則包含任何符合這兩個條件的資源

您可以使用 *Condition 關鍵字最右側的「**+**」和「**x**」按鈕新增或移除*&#x200B;條件。

>[!NOTE]
>
> 若未設定任何條件，則所有資料庫&#x200B;**內容都會&#x200B;**&#x200B;**&#x200B;顯示。  

## 最佳實務

### 建議指引

* 預設函式庫的一般規則是， <b>資料夾</b> 會列在 <b>Category</b> 屬性中，而 <b>Filter</b> 名稱則由 <b>Tag</b> 屬性決定
* 除非你 *明確* 希望，否則不要建立與預設函式庫混合的自訂節點。 如果你的節點 *符合，它們會出現* 在預設篩選條件下，所以你必須確保使用 *不同的標籤/命名系統* 以避免這種情況
* 使用&#x200B;*每個專案*&#x200B;唯一的&#x200B;**&#x200B;識別碼。只要在所有專案間保持一致&#x200B;*，這些欄位可以放在你想要的任何地方（例如</b><b>描述、<b>分類</b>或<b>使用者資料</b>）。*&#x200B;這讓依專案&#x200B;*搜尋與篩選內容*&#x200B;變得容易許多
* 使用 <b>Author</b> 屬性來追蹤最初負責內容的人，無需翻查版本控制紀錄
* 建立<b>圖示的一種有效率方式，是使用<b>圖示[&#128279;](../../../compositing-graphs/graph-parameters/graph-parameters.md)圖形屬性中的「產生</b>」選項，或建立用於產生圖示</b>的圖形[範本](../../../interface/preferences-window/project-settings/project-settings.md)。這樣你才能確保一致性，也能省下製作它們的工作量。 所有預設的圖書館圖示都是透過這種方式在 Designer 中建立的！

### 管理不同範圍的內容

* 如果這樣比較合理，你可以將資源加入 *現有分類* 。 這樣管理和維護濾鏡的工作量會比較少，而且你可以用特殊的圖示樣式來 *區分*&#x200B;它們。
* 您可以在全域&#x200B;*（工作室層級）[專案設定檔](../../../pipeline-and-project-con/project-configuration-fil/project-configuration-files-sbsprj.md)中定義資料夾與篩選*&#x200B;器，然後只需從連續&#x200B;*[的專案檔案新增已觀看的路徑*&#x200B;即可將內容加入其中](../../../interface/preferences-window/project-settings/project-settings.md)
* 您可以為每個專案&#x200B;*定義特定的資料夾與篩選*&#x200B;器，以保持它們的分離
* 你可以混合搭配並使用上述三種方法：使用現有篩選條件、定義新的全域篩選條件，以及建立每個專案獨一無二的篩選條件
