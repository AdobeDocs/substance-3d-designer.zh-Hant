---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/working-with-3d-scenes/exporting-scenes.html"
breadcrumb-title: ""
description: 使用 3D 檢視場景選單中的匯出場景動作，匯出所有編輯皆在 Designer 中完成的 3D 場景。
helpx_creative_field: ""
helpx_description: Designer > Working with 3D scenes > Exporting scenes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 匯出場景
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '367'
ht-degree: 0%
---

# 匯出場景

當你需要匯出包含 Designer 中所有編輯的場景時，請使用「匯出場景...」在 3D 檢視[&#128279;](../../../../interface/3d-view/3d-view.md)的「場景」選單中執行操作。

對於匯出為 USD 格式，場景內容將與場景瀏覽器[&#128279;](../../../../interface/3d-view/scene-browser/scene-browser.md)中顯示的樹狀結構相符。

對於其他格式，場景內容及其內部結構會依所選檔案格式所支援的功能而有所不同。

>[!NOTE]
>
> Designer 新增到場景的所有項目都會包含在匯出場景中：預設攝影機、預設環境，所有材質都會複製任何額外的燈光。

![場景匯出動作](exporting-scenes.resources/exportActions.png "場景匯出動作"){zoomable="yes"}

## 匯出場景

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

「匯出場景...」「場景」選單中的動作會對已編輯的 3D 場景進行破壞性匯出：場景會被&#x200B;**&#x200B;扁平化，且任何對原始場景的參考都會消失。

這表示對原始場景的編輯完全不會影響匯出的場景。

</td>
<td style="border: 0;" valign="top">

![匯出的場景檔案 - 扁](exporting-scenes.resources/exportFlattened.png "平化匯出的場景檔案 - 已扁平化"){zoomable="yes"}

</td>
</tr>
</table>

## 將場景匯出為圖層

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

「匯出場景為圖層......」動作匯出為 <b>USD</b> 格式（.usd、.usda、.usdc、.usdz），且非 *破壞*&#x200B;性：主匯出檔案會引導一條 *參考* 鏈，將新場景中所有編輯的部分儲存在獨立的 USD 檔案中。

這表示原始場景的編輯會套用到匯出的場景。

</td>
<td style="border: 0;" valign="top">

![匯出的場景檔案 - 分](exporting-scenes.resources/exportLayered.png "層匯出的場景檔案 - 分層"){zoomable="yes"}

</td>
</tr>
</table>

匯出的檔案結構如下：

* <b>主檔案</b>
  * <b>.layers</b>：參考下方的子圖層，並宣告材料覆寫，這些覆蓋將幾何體綁定到 Designer 所建立的材質複本。
    * <b>.assembly</b>：參照 .scene# 檔案並宣告幾何覆寫，這些覆寫會帶來設計師重新計算出受覆寫材質影響的幾何體資料。
      * <b>.scene#</b>：參考原始場景。
    * <b>.camera</b>：宣告設計師新增至場景的攝影機。
    * <b>.light</b>：宣告設計師新增到場景中的燈光。
    * <b>.material</b>：宣告由 Designer 新增至場景的材質複本，這些材質使用匯出的貼圖。

## 材質

貼圖會匯出到匯出檔案旁的目錄，並以該檔案命名，並加上 &#39;<b>\_textures</b>&#39; 後綴。

它們使用 <b>PNG</b> 格式，唯獨 HDR 材質（浮點數）則使用 <b>EXR</b> 格式。
