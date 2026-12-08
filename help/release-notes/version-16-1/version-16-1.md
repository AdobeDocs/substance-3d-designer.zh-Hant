---
title: 版本 16.1
description: 請檢視 Substance 3D Designer 16.1 版本的發行說明，了解新功能、改進與錯誤修正。
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '1737'
ht-degree: 0%
---

# 版本 16.1

這個 16.1 版本帶來了全新的圖表設計以提升可讀性，並支援原生 MaterialX 匯出，讓你的材質能在任何相容的管道中使用，並且匯入 Illustrator 檔案，可直接在圖表中重複使用向量圖稿。 它也新增了點陣圖的調整大小選項。

*發行日期：2026 年 12 月 8 日*

<img src="./version-16-1.resources/version-16-1-banner.png" alt="Substance 3D Designer 16.1 版橫幅" style="margin-top: 32px; margin-bottom: 32px">


## 全新圖形設計

圖表是每個 Designer 工作流程的核心，而它剛剛換上了全新面貌！

節點、連接器與顏色都已重新設計，使圖表 **更易閱讀**，無論您是經驗豐富的使用者，無論是瀏覽大型圖表的老手，還是剛開始使用 Designer 的初學者都能輕鬆使用。 建材從未感覺這麼好過。

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-graph-before-after.png" alt="Designer 16.0 與 16.1 中的圖形設計" />

### 現代化的外觀

* **節點** 現在採用圓角、更細邊框以及更清晰的標題。
* **連接器** 已重新設計，包括摺疊、群組及「新增輸入」連接器。
* **選取狀態和懸停狀態** 都重新設計過，讓你隨時知道自己在跟什麼互動。
* **停用、停靠及空節點** 會有專屬外觀，一眼就能辨識。
* **全新色彩調色盤**&#x200B;幫助你快速區分節點類型，且項目狀態顏色在縮小時仍能完全顯示。

新設計適用於所有圖形類型：實體圖、函數圖及 FX-Map 圖。

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-substance.png" alt="Substance 圖表的新設計" /><br><i>Substance 圖</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-function.png" alt="函數圖的新設計" /><br><i>函數圖</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-fxmap.png" alt="FX-Map 圖表的新設計" /><br><i>FX-Map 圖表</i>
        </td>
    </tr>
</table>

### 更順暢的互動

搜尋也重新設計了： [搜尋欄](../../interface/the-graph-view/node-finder/node-finder.md) 現在 **總是** 位於圖表右上角，模糊搜尋會回傳更相關的結果。
幾項生活品質提升也讓日常圖表編輯更快速：

* 新增的快捷鍵節點現在會在游標位置&#x200B;**建立**。
* 懸停時項目會被高亮顯示，懸停節點則會顯示在重疊節點之上。
* 以 `F` 金鑰框架會忽略所選連線，並聚焦於特定節點。
* 新框架可以用隨機顏色&#x200B;**建立**。
* 繪製選取框時按住 `Alt` ，可將框架排除在選取範圍之外。
* **「顯示連接器名稱**」選項現在可在 FX-Map 圖表中使用。


## MaterialX 匯出

[MaterialX](https://materialx.org/) 是一個開放標準，用於呈現豐富的素材與外觀開發內容，廣泛支援於 DCC、遊戲引擎與渲染器，並可透過 USD 進行可攜式傳輸。

依照 [Designer 16.0](../version-16-0/version-16-0.md#openpbr-support) 引入的 OpenPBR 支援，您現在 **可以將 Substance 圖表匯出為 MaterialX 材質**。 在 Designer 裡完成你的素材創作後，只需幾個點擊就能把它帶進任一 MaterialX 管線。

<img style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-materialx-render.png" alt="從 Designer 匯出為 MaterialX 並在其他應用程式中渲染的材質" />

### 將圖表匯出為 MaterialX

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="50%" style="border: 0">
            <p>在檔案總管中右鍵點擊 Substance 圖表，選擇 <b>「匯出為 MaterialX</b>」，或在「匯出輸出」視窗中開啟新的 <a href="../../compositing-graphs/export-materialx/export-materialx.md">MaterialX 標籤</a> 。</p>
            <p>Designer 會 <code>.mtlx</code> 產生一個檔案，連同圖表上的所有紋理：</p>
            <ul>
                <li>請為材質貼圖選擇 <b>專用資料夾</b> 。</li>
                <li>輸出會與 <b>圖表的材質模型</b> 進行比對，以確保匯出的材料有效。</li>
                <li><b>支援遷移</b> 。</li>
            </ul>
        </td>
        <td width="50%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-export-tab.png" alt="在瀏覽器情境選單中匯出為 MaterialX" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>為了騰出空間給新分頁，匯出輸出視窗中現有的分頁已重新命名： **從圖表** 改 **為貼圖**， **批次** 改為 **批次貼圖**。

<img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-comp.png" alt="從 Designer 匯出為 MaterialX 並在其他應用程式中渲染的材質" />
<i>OpenPBR 材質在 Designer 中渲染，匯出為 .matx 檔案，然後在 Autodesk Maya 中與 Arnold 一同渲染。</i>


## Illustrator 檔案匯入

直接將您的向量藝術作品帶到 Designer 中！ Adobe Illustrator 檔案（`.ai`）現在[可以像 Photoshop 文件](../../resources/psd-resource/psd-resource.md)一樣，作為點陣圖資源[&#128279;](../../resources/ai-artboard-resource/ai-artboard-resource.md)使用。

標誌、貼紙、標籤、圖案......繼續在 Illustrator 中設計，並以你的作品作為無盡材質變化的起點。

### 連結 Illustrator 檔案

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p><a href="../../resources/importing-linking-and-new/importing-linking-and-new-resources.md#linked-resources">透過<b>檔案總管中的 Link &gt; Illustrator 檔案</b>連結</a><code>.ai</code>檔案，或直接將檔案拖放到檔案總管或圖表中。</p>
            <p>如果檔案包含多個畫板， <b>選取影像</b> 對話框可讓您選擇所需的畫板。 每個畫板都成為獨立的資源，嵌套在 <code>.ai</code> 檔案總管的檔案底下，就像現在 Photoshop 文件的圖層一樣。</p>
            <p>專案設定</a>中「資料庫」區段<a href="../../interface/preferences-window/project-settings/project-settings.md">中的<b>「在 Photoshop 文件</b>中顯示圖層」選項現在也套用於 Illustrator 畫板。</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-illustrator-explorer.png" alt="Explorer 中的 Illustrator 畫板" />
        </td>
    </tr>
</table>

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-illustrator-select-artboards.png" alt="選取影像對話框，列出 Illustrator 檔案的畫板" />

### 在圖表中使用畫板

畫板會在點陣節點中進行點陣化，這些節點以畫板的原生解析度&#x200B;**建立**，並依&#x200B;**節點格式**&#x200B;渲染。結合新的 [點陣圖調整選項](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md#parameters)，您的作品會完全按照您想要的方式放置。

當 `.ai` 檔案被連結時，在 Illustrator 中儲存的變更會 **自動** 在 Designer 中重新載入，因此您可以持續迭代作品而不必重新匯入。 Photoshop 文件的圖層也同樣如此。

>[!NOTE]
>
>Illustrator 檔案匯入僅支援 Windows 與 macOS。


## 點陣圖調整大小選項

點陣圖很少能和你的圖表大小相符。 [點陣](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)圖節點現在讓你完全掌控點陣圖如何嵌入輸出中，因此標誌、貼花及其他非方形圖像都能保持比例。

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-stretch.png" alt="點陣圖節點：拉伸調整大小模式" /><br><i>拉伸</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-keep-aspect-ratio.png" alt="點陣圖節點：維持長寬比調整模式" /><br><i>保持長寬比</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-no-resize.png" alt="點陣節點：無調整大小模式" /><br><i>無調整大小</i>
        </td>
    </tr>
</table>
<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>點陣圖節點新增了參數：</p>
            <ul>
                <li><b>調整大小模式</b> 控制點陣圖在輸出中的大小： <i>拉伸</i> 會完全填滿輸出（先前的行為與預設 <i>），保持寬高比</i> 會縮放位圖以符合其比例， <i>而不調整大小</i> 則維持位圖原始大小。</li>
                <li><b>當點陣圖未填滿輸出時，對齊</b> 會將位圖定位在 <i>輸出的中心</i> 或 <i>左</i> 上角。</li>
                <li><b>填充顏色</b> 會填滿點陣圖周圍的空白。</li>
            </ul>
            <p><b>「調整大小」方法</b>參數仍允許您在「平滑</i>」與<i>「</i>最近篩選」之間<i>選擇，若未進行調整大小，則會停用。</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-fabric.png" alt="布料" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>由 Photoshop 圖層和 Illustrator 畫板建立的點陣圖節點，現在會採用與圖層或畫板原生解析度相匹配的二倍解析度，這與其他點陣圖已經相同。


## 其他變更

### 向量圖形編輯

[SVG 資源的向量編輯工具](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)已透過改良的形狀與路徑產生器、新的建構筆行為、精煉的形狀與路徑修改器，以及完整支援鎖定形狀的寬高比而獲得強化。

### 圖表圖示

圖形圖示現在是透過我們全新自家 [3D 渲染器](../../interface/3d-view/3d-renderers/3d-renderers.md) 產生，以提供更精準的預覽，而在屬性中將圖示滑停時，會顯示更大的預覽。


## 發行說明

### 16.1.0

*（2026年12月8日發布）*

### 新增

* [3D 視圖]在平移攝影機時，保持場景位於滑鼠游標下方
* [3D 檢視]以 OpenPBR 材質取代 ASM 載入場景檔案
* [3D 檢視]將「GPU Pathtracer」重新命名為「GPU 路徑追蹤器」
* [位圖]為點陣圖節點新增調整大小選項（調整大小模式、對齊方式、內距顏色）
* [點陣圖]更新點陣圖節點參數說明
* [引擎]更新至版本 9.7.0
* [匯出]將物質圖表匯出為 MaterialX
* [匯出]隱藏色彩空間組合框
* [匯出]將「批次」標籤重新命名為「批次紋理」
* [匯出]將「From graph」標籤重新命名為「Textures」
* [圖表]現代化圖形的外觀與互動方式
* [圖表]更新 Substance 圖表外觀
* [圖表]更新函數圖形外觀
* [圖表]更新 FX-Map 圖形外觀
* [圖表]使用捷徑時，在游標位置新增節點
* [圖表]允許在建立框架時使用隨機顏色（色相）
* [圖表]縮小時顯示完整項目狀態顏色
* [圖表]將懸浮節點顯示在其他節點之上
* [圖表]按住 Alt 鍵時，不要將框架包含在選取框中
* [圖表]懸停時標示項目
* [圖表]使用「F」鍵框定物件時忽略選取的連接
* [圖表]搜尋欄永遠顯示在右上角
* [圖表]啟用 FX-Map 圖表的「顯示連接器名稱」圖表資訊選項
* [匯入]匯入 Illustrator .ai 檔案並在點陣圖節點中點陣化畫板
* [匯入]渲染 Illustrator 畫板時請使用節點格式
* [匯入]讓使用者介面中連結點陣圖資源保持一致
* [匯入]將「在 Photoshop 文件中顯示圖層」設定擴展至 Illustrator 畫板
* [匯入]改善 Explorer 中父/子資源的版面配置（Photoshop 圖層、Illustrator 畫板）
* [匯入]當來源檔案變更時，自動重新載入 Illustrator 畫板與 Photoshop 圖層資源
* [參數]允許列舉參數並排按鈕
* [玩家]支援 Illustrator 資源
* [屬性]在圖表圖示中新增工具提示以放大預覽
* [屬性]使用全新的 3D View 渲染器產生圖表圖示
* [屬性]將「NormalXYZ」色彩空間屬性重新命名為「DirectX/OpenGL」
* [搜尋]讓搜尋工具在圖表中始終顯示
* [SVG]變形裝置的游標回饋
* [SVG]強化路徑產生器
* [SVG]強化形狀產生器
* [SVG]完全支援鎖定形狀的寬高比
* [第三方]更新至 Qt 6.8.9
* [USD 匯出]使用材質來源來命名匯出的材質，而非通用名稱

### 修正

* [2D 檢視]「維持縮放」選項未正確還原
* [2D 檢視]切換 UDIM 以取得無法使用的點陣圖時會當機
* [3D 檢視]「Refine level」值為 0 與 1 會產生相同的結果
* [3D 檢視]關閉 Designer 時當機
* [3D 視圖]匯出的 GLB/GLTF 場景出現故障
* [3D 視圖]由「從目前場景建立 3D 資源」所建立的資源不會被放入「&lt;pkg>/資源」&lt;/pkg>中
* [3D 視圖]在特定情況下，初始化時會以記憶體垃圾繪製視窗
* [無障礙功能]狀態訊息未在匯出輸出對話框中自動公告（僅限 Windows）
* [無障礙功能]在匯出輸出對話框中，「圖案」旁的選單按鈕缺少標籤（僅限 Windows）
* [內容]高度擠出：「Normal format」參數的編輯器類型錯誤
* [當機]匯入 Python 內建模組時啟動當機（僅限 Windows）
* [引擎]混合節點：HDR 遮色片被夾在 GPU 引擎上，並編輯過裁切區域
* [Explorer]「新增 &lt;resource>」會在「資源」中建立該資源，不論點擊的是哪個資料夾&lt;/resource>
* [匯出]開啟時，「匯出輸出」對話框會顯示「載入失敗」訊息
* [圖表]當調整大小方法為「最近」時，位圖節點以兩資源的冪次方出現錯誤結果
* [圖表]取消重新命名可能會觸發幽靈實例的更新路徑對話框
* [I/O]在「選取影像」對話框中，.webp 和 .surface 檔案沒有縮圖
* [匯入]縮圖在「選取圖片」對話框中不會居中（僅限 macOS）
* [Library]計算圖形縮圖時的隨機當機
* [PSD]副檔名為.PSD（大寫）的檔案不會以.psd方式匯入
* [資源]將套件連結為資源也會連結其內容
* [搜尋]修正模糊搜尋問題
* [SVG]形狀與路徑繪製預覽會忽略目前的填色與描邊顏色
* [UI]「外掛管理員」對話框沒有標題列，且無法移動（僅限 macOS）
* [UI]在情境中編輯時，曲線鍵卡住
