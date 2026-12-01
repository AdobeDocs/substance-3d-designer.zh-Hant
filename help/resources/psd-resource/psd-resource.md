---
hold: true
title: 匯入 Photoshop 檔案
description: Designer > 資源 >匯入 Photoshop 檔案
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 0%
---

# 匯入 Photoshop 檔案

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="psd-resource.resources/psd-filetype-icon.png" alt="Adobe Illustrator 檔案圖示">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer 支援將 Adobe Photoshop 檔案（`.psd`）的畫布與圖層解壓成 [點陣圖資源](../../resources/bitmap-resource/bitmap-resource.md)。

[圖層](https://helpx.adobe.com/tw/photoshop/desktop/create-manage-layers/get-started-layers/layers-overview.html) 是 Photoshop 檔案中藝術作品的個別組件。 每個圖層都被擷取到獨立的點陣圖資源中。

</td>
</tr>
</table>


## 匯入圖層

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

層擷取可由以下任一方式觸發：
* 將 `.psd` 檔案放入檔案總管中的套件或資料夾
* 將 `.psd` 檔案放入 Substance 圖表
* 在檔案>管中套件或資料夾的情境選單中使用 **「連結點陣圖** 」動作

**「選取影像**」對話框會開啟，讓您選擇要擷取到位圖資源中的圖層。\
Photoshop 檔案的最上方項目是畫布，也就是畫作的扁平化版本。 其他項目是各個層。

全 **畫面** 選項允許在整個畫布的邊界內擷取圖層，而非其獨立的邊界框。\
這對於保留到達畫布邊界的圖層之間的相對位置非常有用。

>[!INFO]
> 
> 層擷取由一個稱為 `psdparse`的專用工具完成。 它會在載入 `.psd` 檔案時被呼叫，並會列在系統上正在執行的程序中。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-import-dialog.png" alt="「選取影像」對話框中的圖層擷取">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### 圖層到點陣圖資源

點陣圖資源會建立在以檔案名稱命名 `.psd` 的資料夾中，並附有專用圖示，並以 Photoshop 檔案中的圖層命名。

每個位圖資源都是 [對應圖層的光柵化，](../../learning-tutorials/essentials/glossary/glossary.md#r) 解析度為該圖層。 也就是說，向量圖和文字會被渲染成像素。\
這同樣適用於以檔案命名 `.psd` 的扁平畫布。

當將 Substance 圖中的點陣圖資源作為 [點陣圖節點](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)時，您可以使用節點的 **Resize mode** 參數來控制圖層如何以二的冪次方解析度映射到貼圖。

點陣圖節點會自動以能容納該圖層的最小二冪次方解析度建立，且其&#x200B;**調整大小模式**&#x200B;參數預設為`Stretch`

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-explorer.png" alt="「選取影像」對話框中的圖層擷取">

</td>
</tr>
</table>

>[!NOTE]
> 
> 如果 Photoshop 檔案使用 *系統中未安裝的字型* ，圖層會被點陣化，缺少字形。\
> 在這種情況下，您可能需要先安裝字型，或在匯入前先在 Photoshop 中將文字點陣化成像素。

### 圖層檔案作為識別碼

點陣圖資源會依檔名指向該圖層的光柵化版本。 E.g. 點陣圖資源以路徑 `<psd_file_path>/my_layer.png`來參考圖層`my_layer`。

這表示這些資源的運作方式與一般點陣圖資源相同，且在檔案中 `.psd` 重新排序圖層不會切斷與其對應點陣圖資源的連結。

請參閱下方的 [自動重新整理](#auto-refresh) 章節，以了解 Designer 如何處理檔案變更 `.psd` 的更多資訊。


## 自動重新整理

當來源 `.psd` 檔案在 Photoshop 中編輯並儲存時，其圖層會自動重新解壓，對應的點陣圖資源也會自動更新。

然而，圖層數量或名稱的變更則不予考慮。 更具體來說：
* 點陣圖資源的名稱會在初次匯入時設定，當圖層名稱變更時不會更新。
* 刪除或重新命名圖層會導致 `Linked file not found` 對應的位圖資源發出警告。 該資源仍可手動刪除。
* 新增的圖層不會自動匯入。 您可以重新匯入檔案 `.psd` ，將新圖層解壓到點陣圖資源中。

## 資料庫中的 Photoshop 檔案

當 Photoshop 檔案存在於新增至 [資料庫](../../interface/preferences-window/project-settings/project-settings.md#library) 的位置時，可以列入 Designer 的資料庫，並設定資料庫篩選 [器以讓它們變得可](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)被發現。

如果在專案設定中新增位置清單上方的「 **在 Photoshop 文件** 中顯示圖層」設定，Photoshop 檔案的圖層也會被列出。
