---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/release-notes/version-15-0.html"
breadcrumb-title: ""
description: 請參閱 Substance 3D Designer 15.0 版本的發行說明，了解全新的 3D 渲染器與原生 USD 支援。
helpx_creative_field: ""
helpx_description: Designer > Release Notes > Version 15.0
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 版本 15.0
user-guide-description: ""
user-guide-title: ""
source-git-commit: c430e734c4e1174e6e2be3d59d2eca894de84264
workflow-type: tm+mt
source-wordcount: '1894'
ht-degree: 0%
---

# 版本 15.0

這次更新帶來了全新的 3D 渲染器，具備光柵化與路徑追蹤模式，並原生支援 [USD](https://openusd.org/release/index.html) ，讓你能在不損失資料的情況下編輯與匯出場景。

*發行日期：2025年7月15日*

![橫幅](version-15-0.resources/banner-47.png "15.0 版橫幅")

## 全新 3D 渲染器

### 全新光柵化器與路徑追蹤器

這次新版本讓你能使用進階 [的 3D 渲染器](../../interface/3d-view/3d-renderers/3d-renderers.md)，具備光柵化模式（可在處理材質時即時預覽）以及路徑追蹤模式（光線追蹤模式，以獲得完美且精確的渲染效果）。 這款新渲染器透過光柵化模式中的陰影等功能強化，提升品質與效能，並專為支援像 MaterialX[&#128279;](https://materialx.org/) 這類未來技術而設計。它補充了 Designer 中現有的 OpenGL 與 Iray 渲染器，並與 Substance 3D Viewer 和 Substance 3D Sampler 中的渲染器相呼應，確保整個生態系統的使用體驗一致。

![光柵化器中的陰影與半透明](version-15-0.resources/feature_1b.png)

[3D 檢視工具列](../../interface/3d-view/3d-view.md)已更新，可快速存取此渲染器中部分新功能：

* <b>選取工具：</b> 選取場景中的子網格。 選取子網格後，你可以聚焦在它（F）或進入其材質屬性（右鍵點擊）。
* <b>啟用 pathtracer：</b> 快速切換 pathtracer 與 rasterizer 模式。
* <b>啟用陰影：</b> 在場景中啟用陰影，有助於觀察材質在光線下的表現。
* <b>啟用地面平面：</b> 用來啟用或停用場景中的地面平面。

此外，旋轉環境燈的快捷鍵也改成與其他 Substance 應用程式一致，現在改為 *<b>Shift-Shift 右鍵</b>* ，而非 *<b>ctrl-shift-右鍵</b>*。

### 後續效果

[後期效果又回來](../../interface/3d-view/camera/post-effects/post-effects.md)了！ 它們現在可以透過相機選單取得，且已由內部開發。

* <b>Bloom：</b> 模擬亮點（如燈光與反射）周圍的眩光，讓你能更清楚地看到有發射的表面。
* <b>色調映射： </b>透過設定檔調整色彩範圍，以達到高動態範圍（HDR）效果。
* <b>景深：</b> 模擬相機鏡頭的對焦特性（僅限光柵化器）。

![Designer 15.0 中的 FX 後續](version-15-0.resources/postfx.gif)

## 資產編輯在脈絡中的情境

當你處理材質時，可能會想 [在特定 3D 場景](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md)的脈絡中預覽它。 這也是為什麼我們加入了匯入並渲染完整場景的功能，包含所有材質、攝影機和燈光。 更棒的是，如果這個場景引用了 MaterialX 著色器，它們會被光柵化器正確渲染出來！

![在 Designer 中載入並渲染的 USD 場景](version-15-0.resources/feature_2.png)

匯入後，你可以透過選取網格（用 SHIFT + 點擊或透過場景瀏覽器）來處理場景，並 [覆蓋其任何材質](../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)。 接著你可以：

* 建立或載入圖表並將其套用到場景材質上。
* 透過 [將現有材質的貼圖](../../learning-tutorials/workflows/working-with-3d-scenes/extracting-materials/extracting-materials.md) 擷取到新的圖形中來調整。

最後，當你的 3D 場景編輯完成後，你可以 [將其匯出](../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md) 為新檔案，或作為原始檔案的新圖層，避免資料遺失（僅限 USD 格式）。

最後但同樣重要的是，現在更多 3D 格式支援進出口：USD（+ usda、usdc、usdz）、STL、PLY 和 GLTF，以及已提供格式的 FBX 和 OBJ。

## 豐富的提示

為更清楚說明每個節點的用途，已引入豐富的提示。 這些提示目前僅適用於 [原子節點](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)，包含示範節點效果的視覺效果，並提供直接連結至文件，提供詳細資訊，包括參數列表、技巧與技巧。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![混合節點](version-15-0.resources/blend.gif)

</td>
<td style="border: 0;" valign="top">

![模糊節點](version-15-0.resources/blur.gif)

</td>
<td style="border: 0;" valign="top">

![距離節點](version-15-0.resources/distance.gif)

</td>
</tr>
</table>

## 改善非方形支撐

如果你需要處理非正方形材質，這個新選項非常適合你。 在 [3D 視圖的材質屬性](../../interface/3d-view/material-properties/material-properties.md) 中，透過 UV 控制平鋪的選項，您現在可以為兩軸設定不同的數值。

![不同的 U V 比例](version-15-0.resources/nonsquare.png){zoomable="yes"}

## 烘焙師

雖然烘焙介面僅進行過少量更新（詳情請參閱下方詳細列表），但烘焙函式庫已完全重建以使用 GPU 為基礎的烘焙器，帶來大幅提升的效能。 與上述新增支援的檔案格式一起，這次更新對從事烘焙工作流程的使用者來說，是一項重大進展。

注意：如果您之前使用 sbsbaker.exe 來自動化流程，該工具已改名為 substance3d\_baker.exe（請使用 substance3d-baker -- help 以取得更多資訊）。

## VFX 平台需求更新

每年， [VFX 參考平台](https://vfxplatform.com/) 都會發布一份工具與函式庫版本清單，供 VFX 產業的每款軟體使用，以減少軟體間的不相容性。 一如往常，我們 *會* 更新所有相依關係，以尊重所有這些建議。

## 影片

[![Substance 3D Designer 更新：全新渲染器、後期特效與情境編輯 |Adobe Substance 3D](version-15-0.resources/video_15.png)](https://www.youtube.com/watch?v=6EkXxu-0Q_E)

## 發行說明

### 15.0.0

*（2025年7月15日發行）*

### 新增

* [3D 視圖]全新渲染器，具備光柵化與路徑追蹤模式
* [3D 視圖]新增選取工具以選取 3D 場景中的物件
* [3D 視圖]新增「帶圖層匯出場景...」 「場景」選單中的動作
* [3D 視圖]新增工具列按鈕
* [3D 視圖]新增可在 USD 場景中切換多個攝影機的功能
* [3D 視圖]在視窗中按下「F」時，允許對所選物件進行聚焦
* [3D 視圖]允許從現有材質產生物質合成圖
* [3D 視圖]允許在 3D 檢視中傳送 SBS 合成圖，並將其唯一輸出指派給環境/全景使用量
* [3D 檢視]按下 Esc 鍵清除目前的選取範圍
* [3D 檢視]顯示匯入的 3D 場景及貼圖
* [3D 視圖]區分 X 與 Y 紋理重複控制項
* [3D 視圖]啟用/停用陰影
* [3D 視圖]啟用/停用地面平面
* [3D 視圖]在「材質」選單中，僅為已手動新增且未使用的材質新增「移除」
* [3D 視圖]在「材質」選單中，移除「全部移除」動作
* [3D 視圖]讓匯出的 USDZ 檔案成為獨立完整
* [3D 檢視]切換渲染模式時，讓渲染器屬性保持持久
* [3D 視圖]覆寫材料時保留現有的材料輸入
* [3D 檢視]重新排列相機屬性
* [3D 視圖]移除動作「相機/儲存截圖...」 以及「相機/截圖複製到剪貼簿」
* [3D 視圖]移除選單動作「全部重製材質/重建全部」
* [3D 檢視]移除預設相機標籤上的前綴「Default」
* [3D 視圖]將選單動作「重設為預設值」設為材質輸入屬性漢堡選單的最後一個
* [3D 視圖]快速鍵調整
* [3D 視圖]即時模式下支援陰影與半透明
* [3D 視圖]支援匯入 USD 場景中的 MaterialX 著色器
* [3D View / OpenGL]將「UV Scale Enabled」參數重新命名為「從圖形啟用實體尺寸」
* [3D 視圖 / 後效]Bloom
* [3D 視圖/後期效果]景深
* [3D 視圖/後期效果]色調映射
* [3D 檢視 / 場景瀏覽器]允許在場景瀏覽器中選取材質屬性時顯示該屬性
* [3D 檢視 / 場景瀏覽器]隱藏欄位「材質」
* [3D 檢視 / 場景瀏覽器]請以粗體標示由預先定義實體控制的 USD 原語
* [烘焙師]在樹狀檢視中新增一個帶有「全部選取」/「全部取消選取」操作的情境選單
* [Bakers]新增控制雙切插值的選項
* [烘焙師]在圖形介面中新增水平分配器
* [Bakers]當場景為 udim 時，預設在輸出名稱中加入 UDIM 巨集
* [Bakers]允許重新計算切線
* [烘焙師]允許在不中斷連結的情況下重新命名烘焙師
* [烘焙師]變更中間面板的預設大小
* [Bakers]UDIM 工作流程的輸入材質
* [Bakers]讓 2D 視圖地圖的列表順序符合 Bakers 渲染列表的順序
* [烘焙師]讓烘焙視窗變成模態
* [Bakers]管理色調映射參數
* [Bakers]移除切線空間外掛的選取
* [烘焙師]儲存預設時，烘焙師的狀態會顯示為「啟用」或「停用」
* [烘焙師]在選擇元件中預設選擇材料
* [烘焙師]設定法線輸出紋理相對於偏好設定的預設方向
* [烘焙師]預設將 UV 圖塊設為「全部」
* [烘焙師]WordSpaceDirection 新增選項 FromTexture/FromValue
* [Bakers]世界切線：將預設輸入設為「From texture」
* [SBSBaker]建立一個選項來控制後端訂單
* [SBSBaker]改善 StringList 參數的使用
* [SBSBaker]將「match\_source\_instance」重新命名為「match\_mesh\_name」
* [SBSBaker]將「Submesh」重新命名為「GeomSubset」
* [SBSBaker]重新命名為 substance3d\_baker
* [內容]在產生器節點中新增「半球」形狀，以暴露象限形狀
* [互操作性]支援 GLTF 檔案格式
* [互操作性]支援 PLY 檔案格式
* [互操作性]支援 STL 檔案格式
* [函式庫]統一原子節點的工具提示
* [Mac]停止支援 MacIntel 平台
* [節點]為原子節點新增豐富的提示
* [參數]預設關閉「屬性」區段
* [參數]讓使用者為新實例指定基本參數的預設值
* [偏好設定]Bakers：新增布林值選項以計算每個片段的切線空間
* [偏好設定]移除切線空間外掛
* [偏好設定]依次要版本的 SD （XX.X） 儲存偏好設定
* [VFX]更新 Boost 至 1.85.0
* [視覺特效]將 MacOS 最小版本更新至 12.0
* [VFX]更新 OpenColorIO 至 2.4.2
* [VFX]將 OpenColorIO 更新至 2.4.x
* [VFX]將 OpenExr 更新至 3.3.x
* [VFX]更新Qt至6.5.8

### 修正

* [3D 視圖]匯出的 USD 場景中的貼圖未正確套用
* [3D 檢視]&#x200B;[UDIM]在圖表偏好設定中關閉「自動開啟圖表」時，無法在 3D 檢視中檢視 UDIM 圖表輸出
* [Bakers]「反別名。」以及「Avg. 非適用烘焙師的法線儲存格為空白且可編輯
* [Bakers]「重新整理」動作在偏好設定中停用時會使用光線追蹤後端
* [烘焙師]在「重新整理所有烘焙地圖」過程中失敗後，烘焙師被封鎖為忙碌
* [烘焙師]在特定網格上烘焙 OpenGL 位置圖時，於 180+ UDIM 時當機
* [烘焙師]連續多次開啟「烘焙模型資訊」對話框時會當機（僅限 macOS）
* [Bakers]在 JSON 預設匯出中，當 &#39;udim&#39; 值設為 &#39;All&#39; 時，會被替換成 &#39;1001&#39;
* [Bakers]Linux 上的記憶體無法正確偵測
* [Bakers]缺少地圖輸入依賴不會觸發警告和/或區塊渲染
* [Bakers]當輸出名稱為空時，沒有錯誤標籤
* [Bakers]從檔案切換高多邊形網格不會有效果
* [烘焙師]使用「重新烘焙」動作時，目標烘焙器預設不會被選取
* [引擎]距離：在某些情況下可見「切斷」
* [引擎]效果貼圖：當位元深度為 8 位元時不支援負色（僅限 GPU 引擎）
* [本地化]節點選單中的字元輸入會從日文切換回拉丁文
* [安全性]USDC 檔案解析超出界線寫入漏洞
* [安全性]解析 NEF 檔案時的出界寫入漏洞 II。
* [安全性]解析 DNG 檔案時的界外讀取漏洞 III
* [偏好設定]唯讀專案專案設定中的使用者體驗問題
* [資源]開啟 FBX 檔案時不會顯示多個 UV 集合
* [UI]狀態列中重疊的標籤
* [UI]「連結建立模式」下拉選單的工具提示未顯示

### 已知問題

* [Bakers]使用某些特定 NVidia 驅動程式烘焙時當機
* [3D 視圖]OpenGL：部分匯入的場景可能無法渲染
* [3D 視圖]光柵化器：在平面場景中使用位移時的陰影雜訊
* [3D 視圖]Pathtracer：啟用鑲嵌/位移後更新貼圖時效能變慢
* [3D 視圖]當覆寫時，某些色彩材質屬性的色彩管理不正確
* [3D 視圖]帶有動畫原意的場景未獲得適當支援
* [3D 視圖]多重 UDim 網格尚未支援
* [3D 視圖]包含多個 UV 的網格不被支援，可能導致材質渲染無效
* [3D 視圖]AMD 顯示卡不支援 Pathtracer
