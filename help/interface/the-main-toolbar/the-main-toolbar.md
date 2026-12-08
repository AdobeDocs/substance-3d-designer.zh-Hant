---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/the-main-toolbar.html"
breadcrumb-title: ""
description: 了解 Substance 3D Designer 的主要工具列，以存取工作流程中的常用工具與指令。
helpx_creative_field: ""
helpx_description: Designer > Interface > Main toolbar
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 主要工具列
user-guide-description: ""
user-guide-title: ""
source-git-commit: dc5c3de1463b822490c6c4270642b7f6fcbbafd3
workflow-type: tm+mt
source-wordcount: '876'
ht-degree: 1%
---

# 主要工具列

![interface-main-toolbar.png](the-main-toolbar.resources/interface-main-toolbar.png)

設計師主視窗頂端的主工具列包含兩部分：主選單與快速存取按鈕。 所有快速存取按鈕功能也可以透過「檔案」和&#x200B;**「編輯**」選單存取&#x200B;**。**

>[!NOTE]
>
> 在 macOS *上*，主選單會移到 macOS 選單列。


## 快速存取按鈕

| 圖示 | 動作 | 說明 |
|:--|:--|:--|
| ![](the-main-toolbar.resources/newsubstance.png) | **新物質圖表** | 開啟 [「新增圖表](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md) 」視窗。 |
| ![](the-main-toolbar.resources/open.png) | **開啟** | 開啟現有[的 Substance 套件（。SBS， .SBSAR， .SBSASM）。](../../before-you-start/overview/overview.md) |
| ![](the-main-toolbar.resources/saveall.png) | **全部儲存** | 儲存檔案 [總管](../../interface/the-explorer-window/the-explorer-window.md)中列出的所有套件。 |
| ![](the-main-toolbar.resources/undo.png) | **復原** | 撤銷上一次操作。 |
| ![](the-main-toolbar.resources/redo.png) | **重做** | 重做上一次未完成的行動。 |

## 檔案

| 動作 | 說明 |
|:--|:--|
| **新** | 開啟子選單以建立圖表或套件。 <ul><li><b>新增實體圖表：</b> 顯示「 <a href="../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md">新增圖表</a> 」視窗，讓您設定新的 <a href="../../compositing-graphs/substance-compositing-graphs.md">實體圖表</a></li><li><b>新增 Substance 函數圖：</b> 建立一個包含 <a href="../../function-graphs/function-graphs.md">函數圖的新套件</a></li><li><b>Empty：</b> 建立一個空的封包。</li></ul> |
| **開啟** | 開啟現有[的 Substance 套件（。SBS， .SBSAR， .SBSASM）。](../../before-you-start/overview/overview.md) |
| **近期套件** | 顯示最近開啟的套件清單。 點擊某個條目以開啟它。 |
| **開啟上次會話套件** | 開啟上次工作階段關閉或結束時所有開啟的套件。 |
| **全部儲存** | 儲存所有開啟的套件，包括在背景載入的套件。 |
| **全部關閉** | 關閉所有未開啟的包裹。 |
| **重新載入資源** | 強制 Designer 重新載入 [所有資源，包括點陣圖與 SVG 資料](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)。 |
| **退出** | 關閉 Substance 3D 設計師。 |

## 編輯

| 動作 | 說明 |
|:--|:--|
| **復原** | 復原上一次操作。 |
| **重做** | 重做上次未完成的行動。 |
| **偏好設定** | 開啟 [偏好設定](../preferences-window/preferences-window.md)。 |

## 工具

| 動作 | 說明 |
|:--|:--|
| **取消渲染** | 停止 Substance 引擎的當前運作。 可用來中止不受歡迎且繁重的作業。 |
| **暫停引擎** | 暫停 Substance 引擎。 這能加快複雜 Substance 圖表[&#128279;](../../compositing-graphs/substance-compositing-graphs.md)的編輯速度。 |
| **開關引擎** | 開啟視窗以選取渲染引擎。 選項包括：<ul><li><b>GPU 引擎：</b> DirectX（Windows）/ OpenGL（macOS、Linux）。</li><li><b>CPU 引擎：</b> NEON（Apple Silicon）/ SSE（其他所有）</li></ul> |
| **Substance Player** | 管理 Designer 與 Substance Player 的整合： <ul><li><b>尋找玩家：</b> 讓設計師知道播放器安裝的位置。</li><li><b>下載播放器：</b> 開啟 Substance Player 文件 <a href="https://helpx.adobe.com/substance-3d-player/home.html"> 頁面</a>，可下載播放器。</li></ul> |
| **外掛管理員** | 開啟 [外掛管理員](../../scripting/plugin-manager/plugin-manager.md) 視窗，您可以在此安裝、載入及卸載 [Substance 3D Designer 的 Python 外掛。](../../scripting/scripting.md) |


## Windows

| 動作 | 說明 |
|:--|:--|
| **新 Explorer** | 開啟新的 Explorer 擴充基座。 你可以同時開啟多個 Explorer 擴充底座。 |
| **全新 3D 視圖** | 開啟新的 3D 檢視停靠區。 您可以同時開啟多個 3D 檢視停靠座。 |
| **全新資料庫檢視** | 開啟新的資料庫停靠區。 你可以同時開啟多個 Library 停靠點。 |
| **Python 編輯器** | 開啟用於 [評估與建立腳本](../../scripting/scripting.md)的 Python 編輯器。 |
| **重設版面配置** | 將工作區重設為預設版面配置。 所有視窗都會重新排列，有些視窗可能會再次隱藏。 在程式版面配置出現問題時使用。 |
| **取消最大化視窗** | 當任何面板被&#x200B;*最大化*&#x200B;時，此選項會將其取消最大化，並恢復視窗最大化前&#x200B;*的版面配置* |
| **探險者** | 顯示/隱藏 [Explorer](../the-explorer-window/the-explorer-window.md)。 |
| **圖表** | 顯示/隱藏 [圖表視窗](../../interface/the-graph-view/the-graph-view.md)。 |
| **參數** | 顯示/隱藏屬性[&#128279;](../properties/properties.md)。 |
| **主機** | 顯示/隱藏主控台視窗。 |
| **3D 視圖** | 顯示/隱藏 [3D 視圖](../../interface/3d-view/3d-view.md)。 |
| **相依管理工具** | 顯示/隱藏 [依賴管理器](../../interface/dependency-manager/dependency-manager.md)。 |
| **2D 視圖** | 顯示/隱藏 [2D 視圖](../2d-view/2d-view.md)。 |
| **圖書館** | 顯示/隱藏 [資料庫視窗。](../../interface/the-library/the-library.md) |
| **主要工具列** | 顯示/隱藏主工具列（僅限快速存取按鈕）。 |

>[!NOTE]
>
> 若要進一步了解 Designer 的面板管理、自訂功能以及提升工作流程的功能，請前往 [本文件中的「自訂您的工作區](../../interface/customizing-your-wor/customizing-your-workspace.md)」頁面。

## 說明

| 動作 | 說明 |
|:--|:--|
| **教學** | 開啟 [Substance 3D 教學](https://substance3d.adobe.com/tutorials/) 網站（前稱 Substance Academy）。 |
| **發行說明** | 開啟一個視窗，顯示最新版本的變更記錄。 |
| **技術需求** | 顯示執行應用程式所需的技術需求。 |
| **文件** | 在此文件[&#128279;](https://www.adobe.com/go/Substance-3D-doc-Designer)中開啟您的預設網頁瀏覽器。 |
| **腳本文件** | 在本地的 Python API 文件中開啟你的網頁瀏覽器。 |
| **論壇** | 開啟您的網頁瀏覽器，進入我們的 [支援社群](https://forum.substance3d.com/) 論壇，與社群聯繫並提出問題。 |
| **回報錯誤** | 開啟錯誤回報視窗。 |
| **匯出日誌** | 將目前的日誌檔案匯出為壓縮（.zip）檔案，以提供技術支援。 |
| **給予回饋** | 在 Adobe [支援社群](https://www.adobe.com/go/Substance-3D-feedback-Designer) 首頁開啟您的網頁瀏覽器。 |
| **Substance 3D 資產** | 瀏覽 [訂閱者的高級 3D 內容](https://substance3d.adobe.com/assets) （前稱 Substance Source）。 |
| **Substance 3D 社群資產** | 讓你瀏覽 [免費的社群資產](https://substance3d.adobe.com/community-assets/) （前稱 Substance Share）。 |
| **管理我的帳戶** \* | 開啟您 Adobe 帳戶的網頁。 |
| **登入/登出** \* | 允許您登入或登出您的 Adobe 帳戶。 |
| **主畫面** | 顯示 [「主畫面](../../interface/home-screen/home-screen.md) 」對話方塊。 |
| **有什麼新意** | 顯示一個畫面，突出顯示 Designer 最新版本新增的功能 |
| **歡迎畫面** \* | 顯示一個畫面，引導新使用者了解 Designer 的用途及其在 Substance 3D 生態系統中 [的位置](https://helpx.adobe.com/tw/substance-3d.html) |
| **合作夥伴** | 讓您在 Designer 中存取來自合作夥伴的第三方整合免責聲明與通知。 |
| **關於 Substance 3D Designer** | 顯示關於應用程式及其元件的資訊，例如版本號。 |

\*：這些選項僅在透過 [Adobe Creative Cloud Desktop](https://creativecloud.adobe.com/en/apps/download/creative-cloud) 安裝的 Designer 版本中提供，該版本需要訂閱 [&#128279;](https://www.adobe.com/tw/creativecloud/plans.html?amp%3Bplan=individual#filter=3dar)Substance 3D。
