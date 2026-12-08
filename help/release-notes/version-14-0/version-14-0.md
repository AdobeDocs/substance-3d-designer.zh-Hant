---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/release-notes/version-14-0.html"
breadcrumb-title: ""
description: 請參閱 Substance 3D Designer 14.0 版本的發行說明，了解新增節點、圖形導覽及效能改進。
helpx_creative_field: ""
helpx_description: Designer > Release Notes > Version 14.0
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 版本 14.0
user-guide-description: ""
user-guide-title: ""
source-git-commit: 6fd5e0c050832186f4395b8b2e99b252b47d6c4b
workflow-type: tm+mt
source-wordcount: '1626'
ht-degree: 0%
---

# 版本 14.0

<b>Substance 3D Designer 14.0 </b>帶來多項生活品質提升（圖表導覽、效能等） 但最重要的是，它包含許多新節點（色彩操控、桑原濾鏡、直方圖工具、斜角平滑、方向距離等）。 以下有關這些變更的更多細節。

*發行日期：2024年7月30日*

![](version-14-0.resources/2024-BannerRN.png)

## 新內容

這個 14.0 版本帶來了許多新內容，包括以下列出的新節點：

* <b>專用於色彩操作的節點： </b>一個節點 <b>（</b>[Quantize color](../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/quantize-color/quantize-color.md)<b>） </b>用於<b> </b>減少影像中的顏色數量並從中擷取調色盤，這是一系列工具節點，用來建立你自己的色彩調色盤（[檢視](../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/view-color-palette/view-color-palette.md) / [建立](../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/create-color-palette-16/create-color-palette-16.md) / [修改](../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/modify-color-palette/modify-color-palette.md)<b> </b>其中一個則是透過 ID 映射套用到另一張影像（[套用色彩調色盤](../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/apply-color-palette/apply-color-palette.md)）。 你也會找到 [用來遮罩灰階](../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/id-to-mask/id-to-mask.md) 的 ID 節點，將你的 ID 映射（由 Quantize 色彩計算）轉換為灰階遮色片。 有了這整套節點，你就擁有利用色彩創造風格化效果所需的一切。

![](version-14-0.resources/GIF2_2.gif){zoomable="yes"}

![量化顏色 2](version-14-0.resources/GIF3_2.gif){zoomable="yes"}

* <b>桑原濾鏡</b>：如果你想在風格化上更進一步，可以透過各向異性桑原色彩[&#128279;](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/anisotropic-kuwahara/anisotropic-kuwahara.md)/[灰階](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/anisotropic-kuwahara-gra/anisotropic-kuwahara-grayscale.md)濾鏡，產生一些繪畫般的效果。在細節上，它會套用各向異性的方向模糊，以符合影像的細節。 結果是一幅看起來沿著內部形狀方向流動的影像。

這些節點（Quantize color與Anisotropic Kuwahara）在本教學[&#128279;](https://www.adobe.com/go/designer-tutorial-quantize)中有說明。它示範如何用它們來風格化材質，以及更有效率且直覺地處理顏色！

其他強大的節點也加入了隊伍：

* [<b>曲率平滑</b>](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/curvature-smooth/curvature-smooth.md)：這個新版本現在正確支援所有平鋪模式，新增兩種輸出（凸與凹），並在準確度與效能上都有所提升。
* <b>[直方圖平衡](../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/histogram-equalize/histogram-equalize.md)：</b> 此節點透過調整數值以取得均勻分布，使灰階影像的直方圖得到均衡。 此節點附有兩個伴隨節點： [直方圖渲染（Histogram render](../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/histogram-render/histogram-render.md) ）輸出影像直方圖，以及 [直方圖運算（Histogram compute）](../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/histogram-compute/histogram-compute.md)<b> </b>將直方圖編碼為一列像素。
* <b>[斜角平滑](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/bevel-smooth/bevel-smooth.md)：</b> 多虧了他的那個，你可以從遮色片的邊界（向外、向內或兩者）繪製漸層或平面色彩。 節點 [方向距離](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/directional-distance/directional-distance.md)<b> </b>也會繪製漸層，但會朝特定方向。
* <b>[正常解體](../../compositing-graphs/nodes-reference-for-com/node-library/filters/normal-map/normal-uncombine/normal-uncombine.md)：</b> 此節點與 [法線結合](../../compositing-graphs/nodes-reference-for-com/node-library/filters/normal-map/normal-combine/normal-combine.md) 節點相反，它會從法線貼圖中移除高度圖所描述的表面細節。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

曲率平滑

<table>
  <tr>
    <td>
      <img src="version-14-0.resources/curvature_smooth_example_1_before.jpg" alt="curvature_smooth_example_1_before">
      <br><i>之前</i>
    </td>
    <td>
      <img src="version-14-0.resources/curvature_smooth_example_1_after.jpg" alt="curvature_smooth_example_1_after">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
<td style="border: 0;" valign="top">

直方圖等化

<table>
  <tr>
    <td>
      <img src="version-14-0.resources/histogram_equalize_example_1_before.jpg" alt="histogram_equalize_example_1_before">
      <br><i>之前</i>
    </td>
    <td>
      <img src="version-14-0.resources/histogram_equalize_example_1_after.jpg" alt="histogram_equalize_example_1_after">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

斜角平滑

<table>
  <tr>
    <td>
      <img src="version-14-0.resources/bevel_smooth_example_6_before.jpg" alt="bevel_smooth_example_6_before">
      <br><i>之前</i>
    </td>
    <td>
      <img src="version-14-0.resources/bevel_smooth_example_6_after.jpg" alt="bevel_smooth_example_6_after">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
<td style="border: 0;" valign="top">

正常的解合

<table>
  <tr>
    <td>
      <img src="version-14-0.resources/normal_uncombine_example_3_before.jpg" alt="normal_uncombine_example_3_before">
      <br><i>之前</i>
    </td>
    <td>
      <img src="version-14-0.resources/normal_uncombine_example_3_after.jpg" alt="normal_uncombine_example_3_after">
      <br><i>之後</i>
    </td>
  </tr>
</table>

</td>
</tr>
</table>

## 生活品質改善

* <b>在大型專案中，效能 </b>與 <b>反應</b> 速度都有所提升。 例如，移除節點的速度可能快多達 75 倍。 [對於參考同一個位圖的圖形，烹調](../../learning-tutorials/essentials/glossary/glossary.md#c) 時間也有所縮短。
* <b>繼承的參數</b>：當參數被 [繼承](../../learning-tutorials/essentials/glossary/glossary.md#i)時，我們不再顯示預設值，而是顯示繼承的值，讓您知道目前使用的值。 在我們文件[&#128279;](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)中這個專門頁面中，了解更多關於繼承的資訊。
* <b>MacOS 上的觸控板支援</b> 已經完全重新設計，使其更自然，也與其他軟體保持一致。 在將節點移出圖視圖[&#128279;](../../interface/the-graph-view/the-graph-view.md)邊界方面也經過重新思考，以在所有作業系統間更流暢且一致。

* <b>2D 視圖：</b>啟用 2D 視圖[&#128279;](../../interface/2d-view/2d-view.md)中平鋪顯示時，即使像素不在原始圖塊上，也能取得數值：檢查[跨圖塊的取樣](../../learning-tutorials/essentials/glossary/glossary.md#t)與數值轉換非常有幫助。

![2D 視角](version-14-0.resources/2dview.gif){width="320px" zoomable="yes"}

* <b>漸層地圖</b>：使用滑鼠中鍵將所有 [漸層鍵](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/gradient-map/gradient-map.md) 向左或向右移動（如此即可保留所有鍵之間的空隙）。
* <b>參數</b>：若要透過參數注入自訂函數，您現在可以使用編輯函數元件。 這是一個強大的解決方案，讓你能建立自訂工具，讓你想用 [Substance 函數圖](../../function-graphs/the-function-graph/the-function-graph.md)來驅動參數。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![編輯函數](version-14-0.resources/functionedit.png){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![編輯函數 2](version-14-0.resources/functionedit2.png){zoomable="yes"}

</td>
</tr>
</table>

## API 改進

腳本 API 包含四種新方法：

* 取得並設定 Substance 合成圖類型的方法：myGraph.setGraphType（“newType”）;myGraph.getGraphType（）
* 在編輯器中開啟套件資源的方法（例如，圖視圖中的實體圖）：myUIManager.openResourceInEditor（myResource）
* 在 Explorer 中選取套件資源的方法（例如，Substance 圖表）：myUIManager.setExplorerSelection（myResource）
* 在圖視圖中為特定節點構圖的方法：myUIManager.focusGraphNode（myGraphViewID， myNode）

## VFX 平台需求

每年， [VFX 參考平台](https://vfxplatform.com/) 都會發布一份工具與函式庫版本清單，供 VFX 產業的每款軟體使用，以減少軟體間的不相容性。 一如往常，我們 *會* 更新所有相依關係，以尊重所有這些建議。

請注意，這些更新帶來兩大主要影響：

* <b>Linux 需求</b> 已改變，Designer 現在要求 RHEL 版本 8 或 9（CentOS 已不再支援）。 所有詳細資訊可在系統需求[&#128279;](../../before-you-start/system-requirements/system-requirements.md)頁面找到。
* <b>Designer 的外掛程式必須更新 </b>，因為 Qt6 中部分函式已被棄用。 你可以在 [社群論壇](https://community.adobe.com/t5/substance-3d-designer-discussions/plugins-required-updates-in-designer-14-0/td-p/14768559)中找到更新外掛所需的所有資訊。

## 發行說明

### 14.0.0

*（2024年7月30日發布）*

### 新增

* [內容]新型各向異性桑原濾波器
* [內容]新斜面平滑節點
* [內容]全新 Curvature Smooth v2 節點
* [內容]新的方向距離節點
* [內容]全新直方圖工具：計算、均衡、渲染
* [內容]新的遮罩 ID 節點
* [內容]新常態解合節點
* [內容]新調色盤節點：建立、套用、修改、檢視
* [內容]新的量化色彩節點
* [內容]非均勻方向扭曲：將預設強度貼圖值設為 1
* [內容]在所有具有上述版本的節點標籤上加入「Color」或「Grayscale」後綴
* [內容]棄用「White Noise」只保留「White Noise Fast」
* [內容]棄用 Substance 函數圖中的「Negate Float1」節點
* [內容]將「Quantize Color」重新命名為「Quantize Color（簡單）」
* [2D 檢視]資訊面板中顯示 0-1 範圍外像素的數值
* [引擎]&#x200B;[文字]部分字型的新字距調整
* [圖]在使用上下文編輯時，可縮短編輯深度子圖時的失效時間
* [連結器]請勿在 SBSASM 中重複點陣圖
* [參數]為所有輸入參數類型新增一個新的「函數」元件
* [屬性]改善繼承參數的顯示
* [UX]提升觸控板支援（僅限 Mac）
* [UX]在選取時達到圖表邊界時，現代化平移
* [UX]移除「停用高DPI」功能
* [品牌塑造]Splash Screen 與 About 視窗的新品牌形象
* [漸層地圖]新增移動所有鍵與循環的方法
* [資料庫]將所有預設篩選器切換為句子大小寫
* [API]新增方法以框定圖形檢視視窗中的特定節點
* [API]新增方法以在其編輯器中開啟套件資源（例如，圖譜檢視中的 Substance 圖表）
* [API]新增方法以在檔案總管中選取套件資源（例如，Substance 圖表）
* [API]新增方法以取得並設定 Substance 合成圖的圖形類型
* [第三方]遵循 2023 年 VFX 平台推薦
* [第三方]遵循 2024 VFX 平台推薦
* [第三方]升級提升至 1.82.0 + 美元至 23.08
* [第三方]更新 NGL 至 1.38
* [第三方]將 OpenColorIO 更新至 2.3.x
* [第三方]將 OpenExr 更新至 3.2.x
* [第三方]更新 OpenSubdiv 至 3.6.x
* [第三方]將 Python 更新至 3.11.x
* [第三方]更新 Qt 至 6.5.x
* [第三方]更新 gcc 至 11.2.1
* [第三方]更新 glibc 至 2.28
* [第三方]將 libstdc++ ABI 更新至 C++11 版本
* [文件說明]全新「詞彙表」頁面

### 修正

* [Bakers]重新烘焙已更改檔名的場景時當機
* [Bakers]將 Baker 預設儲存為 JSON 檔案時當機
* [內容]「樣條線上散佈」：顯示輸入影像 alpha 參數
* [內容]「Tile Sampler Color」：缺少 visibleif 表達式
* [內容]各向異性雜訊：X/Y 值為負值會產生錯誤結果
* [內容]各向異性雜訊：使用奇數值作為 X 值且無平滑性時的平鋪問題
* [內容]正常分配函數：錯誤放置 max（） 可能導致 NaN
* [內容]RTAO、彎曲普通與RT陰影在某些平台無法正常運作
* [內容]形狀濺射混合顏色：OpenGL 法線貼圖未正確混合
* [內容]節點標籤中「Multi」前綴後的不合理空間
* [相依關係]在套件內或跨套件移動圖表時當機
* [引擎]曲速節點的精度誤差影響斜坡模糊節點
* [引擎]SD 中的 SBSAR 層無法讀取 2GB > SBSASM 內容的 SBSAR
* [函數圖]0^n 的結果錯誤
* [圖表]「顯示節點大小」選項標示錯誤
* [圖表]將已為父的註解複製到另一個圖表時會當機
* [圖表]在 Alt-DRIT 節點時會凍結
* [圖表]節點搜尋在某些情況下可能會錯過明顯的匹配
* [圖]在多次實例化且開啟上圖時編輯函數圖時的效能問題
* [圖表]建立輸出時無效次數過多
* [安全性]ICO 解析越界寫入漏洞
* [安全性]棄用某些未使用的影像格式
* [參數]點陣圖 PKG 資源路徑不應可編輯
* [參數]修正與揭露/批次揭露值處理器參數相關的問題
* [參數]批次公開時，字串參數會被忽略
* [屬性]在多次實例化且開啟屬性時編輯函數圖時的效能問題
* [SVG]在點陣化影像中，對形狀的編輯不會套用
* [UI]修正可捲動小工具的一些錯誤/不一致（僅限 Windows）
* [UI]匯入/匯出清單中 3D 場景檔案格式的順序不一致
* [UI]視窗的動作會在使用者介面中重複出現
* [版本控制]&#39;perforce.py&#39; 腳本在 Python 3 上無法運作
