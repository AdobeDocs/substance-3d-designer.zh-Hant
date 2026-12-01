---
hold: true
title: 匯入 Illustrator 檔案
description: 設計師>資源>匯入 Illustrator 檔案
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 0%
---

# 匯入 Illustrator 檔案

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="ai-artboard-resource.resources/ai-filetype-icon.png" alt="Adobe Illustrator 檔案圖示">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer 支援將 Adobe Illustrator 檔案（`.ai`）的畫板擷取成 [點陣圖資源](../../resources/bitmap-resource/bitmap-resource.md)。

[畫板](https://helpx.adobe.com/tw/illustrator/desktop/create-manage-artboards/add-edit-artboards/introduction-to-artboards.html) 是 Illustrator 檔案中的各個畫布。 每個畫板都被擷取成獨立的點陣圖資源。

</td>
</tr>
</table>

>[!NOTE]
>
> 此功能在 Linux 上無法使用。\
> 在該平台上， `.ai` 檔案會以通用資源形式匯入，而參考畫板的現有套件會載入點陣圖資源，並引發 `Linked file not found` 警告。

## 匯入畫板

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

畫板擷取可由以下任一方式觸發：
* 將 `.ai` 檔案放入檔案總管中的套件或資料夾
* 將 `.ai` 檔案放入 Substance 圖表
* 在檔案總管中套件或資料夾的情境選單中使用「 **連結 >Illustrator 檔案** 」動作

**「選取影像**」對話框會開啟，讓你選擇要將哪些畫板擷取到點陣圖資源中。

>[!INFO]
> 
> 畫板擷取是由一個名為 `aiserver`的專用工具完成。 它會在第一次載入 `.ai` 檔案時呼叫，並會列在系統中正在執行的程序中。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-import-dialog.png" alt="「選取圖片」對話框中的畫板擷取">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### 畫板轉點陣圖資源

點陣圖資源會建立在以檔案名稱 `.ai` 命名、並附有專用圖示的資料夾中，並以 Illustrator 檔案中的畫板命名。

每個位圖資源都是 [對應畫板的點陣化，](../../learning-tutorials/essentials/glossary/glossary.md#r) 解析度為該畫板。 也就是說，向量被渲染成像素。

當在 Substance 圖中將資源作為 [點陣圖節點](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)使用時，您可以使用節點的 **Resize mode** 參數來控制畫板如何以二的冪次方解析度映射到材質。

點陣圖節點會自動以能容納畫板的最小二冪次方解析度建立，且其&#x200B;**調整大小模式**&#x200B;參數預設為`Stretch`

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-explorer.png" alt="「選取圖片」對話框中的畫板擷取">

</td>
</tr>
</table>

>[!NOTE]
> 
> 如果 Illustrator 檔案使用 *系統中未安裝的字型* ，畫板將會以點陣化方式呈現，缺少字形。\
> 在這種情況下，您可能需要先安裝字型，或在匯入前先在 Illustrator 中將文字轉換為輪廓。

### 索引作為識別碼

點陣圖資源會透過索引指向檔案中的 `.ai` 畫板。\
這代表兩件事：
* 在 Illustrator 檔案中重新命名畫板不會變更 Designer 中點陣圖資源的名稱。
* 重新排序或刪除檔案中的 `.ai` 畫板會導致點陣圖資源指向不同的畫板，這會造成混淆，因為點陣圖資源名稱不會改變。

請參閱下方的 [自動重新整理](#auto-refresh) 章節，以了解 Designer 如何處理檔案變更 `.ai` 的更多資訊。

## 自動重新整理

當原始 `.ai` 檔案在 Illustrator 中編輯並儲存時，其畫板會自動重新解壓，對應的點陣圖資源也會自動更新。

然而，畫板數量或名稱的變更則不予考量。 更具體來說：
* 點陣圖資源的名稱會在初次匯入時設定，畫板名稱變更時不會更新。
* 刪除的畫板會導致 `Linked file not found` 對應的點陣圖資源出現警告。 該資源仍可手動刪除。
* 新增的畫板不會自動匯入。 您可以重新匯入檔案 `.ai` ，將新的畫板擷取到點陣圖資源中。

## Library中的 Illustrator 檔案

當 Illustrator 檔案存在於新增至 [資料庫](../../interface/preferences-window/project-settings/project-settings.md#library) 的位置時，可以列在 Designer 的資料庫中，並設定了資料庫篩選 [器以使其可](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)被發現。

如果在專案設定中新增位置清單上方的「 **在 Photoshop 文件** 中顯示圖層」設定，Illustrator 檔案的畫板也會被列出。
