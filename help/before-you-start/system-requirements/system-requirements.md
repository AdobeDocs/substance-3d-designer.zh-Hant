---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/getting-started/system-requirements.html"
breadcrumb-title: ""
description: 請檢視 Substance 3D Designer 的系統需求，確保您的電腦符合所需規格。
helpx_creative_field: ""
helpx_description: Designer > Getting started > System requirements
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 系統需求
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 9463bc7f8ff0056e1c1b958251f69a70873b2885
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 0%
---

# 系統需求

以下是該應用程式所支援的硬體與系統清單：

## 依平台配置系統

### Windows

|  | 最低 | 推薦 | 最佳 |
| --- | --- | --- | --- |
| **作業系統** | Windows 11 64 位元版本 23H2 | Windows 11 64 位元版本 24H1 | Windows 11 64 位元版本 24H2 |
| **CPU** | Intel Core i5<br>AMD Ryzen 5 | Intel Core i7<br>AMD Ryzen 7 | Intel Core i9<br>AMD Ryzen 9 |
| **GPU** | NVIDIA GeForce RTX 2060 Super<br>NVIDIA Quadro RTX 4000<br>AMD Radeon RX 5700 XT<br>AMD Radeon Pro W5700 | NVIDIA GeForce RTX 3080<br>、NVIDIA Quadro RTX A4000<br>、AMD Radeon RX 6800 XT<br>、AMD Radeon Pro W7700 | NVIDIA GeForce RTX 4090<br>、NVIDIA Quadro RTX 5000、Ada 世代、<br>AMD Radeon RX 7900、XTX<br>AMD Radeon Pro W7800 |
| **VRAM** | 8 GB | 16 GB | 24 GB |
| **RAM** | 16 GB | 32 GB | 64 GB |
| **儲存** | SSD 擁有 30 GB 可用空間 | SSD 配備 50 GB 可用空間 | SSD 配備 70 GB 可用空間 |

### macOS

|  | 最低 | 推薦 | 最佳 |
| --- | --- | --- | --- |
| **作業系統** | macOS 15 Sequoia | macOS 27 Golden Gate | macOS 27 Golden Gate |
| **CPU** | Apple M1 | Apple M2 Pro | Apple M4 Pro |
| **GPU** | Apple M1 | Apple M2 Pro | Apple M4 Pro |
| **RAM** | 16 GB | 32 GB | 64 GB |
| **儲存** | SSD 擁有 30 GB 可用空間 | SSD 配備 50 GB 可用空間 | SSD 配備 70 GB 可用空間 |

>[!WARNING]
>
> 針對以 [VFX Reference Platform](https://vfxplatform.com/) 為目標打造的管線，Substance 3D Designer 仍可安裝於 macOS 14 Sonoma 上。 然而，Designer 不再在低於最低系統需求的作業系統版本上進行測試，因此穩定性並不保證。 建議更新至較新的作業系統版本。

### Linux

| 企業 | 蒸汽 |
| --- | --- |
| RHEL 8<br>RHEL 9 | Ubuntu 22.04 |

## 一般建議

* 在舒適環境下工作時，我們建議使用解析度超過 100 萬像素且寬度超過 1280 像素的螢幕。
* 許多 Substance 應用程式依賴 OpenSSL 1.1.1 來支援 RHEL8/9。 對於使用較新版本 OpenSSL 的系統，您需要手動提供。
* *只有* 2019.x **及以上版本**&#x200B;已公證，才能在 **macOS 10.15 Catalina** 上運行。
* **若有 OpenGL 3.3 環境，則可進行遠端桌面** 連線。 它在 Nvidia Quadro **上可以運作**，但在 *Nvidia GeForce 上不*&#x200B;行，因為它只提供 OpenGL 1.4 的上下文。如果這是個問題，我們建議使用像 VNC/Teamviewer **這類替代解決方案**。
* **Steam** 版本使用者應 *關閉* **Steam Designer 覆蓋** 層，因為啟用時可能會造成效能問題。

## 支援的 GPU

以下是與該應用程式相容的 GPU 清單：

* NVIDIA GeForce GTX 1060 及以上
* NVIDIA Quadro P2200 及以上版本
* AMD Radeon RX 580 及以上
* AMD Radeon Pro 5300 M

>[!TIP]
>
> **TDR（僅限 Windows）**
>
> 為了在 GPU 上執行大量運算時達到最佳整體穩定性——例如渲染複雜圖表、以 3D 視圖渲染、從 3D 視圖匯出場景等——強烈建議確保&#x200B;**逾時偵測與恢復（TDR）**&#x200B;值符合本頁[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/substance-3d-painter/using/technical-support/technical-issues/gpu-issues/gpu-drivers-crash-with-long-computations-tdr-crash)文件中的建議。

## 不支援的配置

**Windows**

* 不支援虛擬機。
* 不支援 Windows Server。

**macOS**

* 不支援基於 Intel 的 macOS 系統。
* 僅支援官方 Apple 配置。
* 目前不支援 eGPU，且可能存在穩定性問題。

**Linux**

* Linux 上的 Mesa 驅動程式不被支援。

**任何平台**

* 整合式 GPU 不支援 x86-64（Intel、AMD）CPU 上。
* 不支援將 Designer 與截取 Designer 呼叫至顯示驅動程式的第三方軟體結合使用。 此類軟體包括：
  * 後製注入器，例如可套用色彩分級、攝影機效果等的重著色器......
  * 螢幕上的覆蓋層，例如自訂準星、GPU 效能指標、影片串流介面......

## 最低 GPU 驅動程式版本

以下是應用程式無問題執行所需的最低 GPU 驅動程式版本清單。 隨著新版本推出，此清單可能會有所變動。

要下載新驅動程式，請參考： [GPU 的驅動程式](https://experienceleague.adobe.com/zh-hant/docs/substance-3d-painter/using/technical-support/technical-issues/gpu-issues/gpu-has-outdated-drivers)已過時。

| 作業系統 | NVIDIA | AMD | Intel |
| --- | --- | --- | --- |
| **Windows** | GeForce 451.48 Quadro 451.48 | Radeon 19.7.1 Radeon Pro / FirePro 18.Q4 | 15.33 |
| **Linux** | 535.129.03 | Radeon 23.20 Pro 23.Q3 | 未支援 |

>[!NOTE]
>
> 在 macOS **上**，GPU 驅動程式是由作業系統本身提供的。更新至作業系統最新版本以存取最新驅動程式。

## 用於烘焙的 GPU 光線追蹤

若要透過 Optix 或 DXR 啟用 GPU 光線追蹤，必須安裝上述建議的驅動程式。

**DXR** 要求以下最低配置：

* **Windows 10** 版本 1809，請參閱 [此頁面](https://experienceleague.adobe.com/zh-hant/docs/substance-3d/bakers/features/gpu-raytracing) 以取得更多資訊
* **搭載 Pascal 架構** 的 GPU（Nvidia GeForce 10XX）

>[!TIP]
>
> GPU 光線追蹤在專用光線追蹤硬體上運行最佳，例如 NVIDIA GeForce RTX 或 NVIDIA Quadro RTX GPU。

## 使用平板

Windows 平&#x200B;**&#x200B;**&#x200B;板使用者應套用以下頁面所述的設定，以獲得最可靠的使用體驗：[設定筆與平板](https://experienceleague.adobe.com/zh-hant/docs/substance-3d-painter/using/technical-support/configuring-pens-and-tablets)。

## 語言

軟體介面提供以下語言版本：

* Deutsch（Deutschland）
* 英語（美國）
* Español（España）
* 法蘭西（法國）
* 義大利語（Italia）
* 葡萄牙（巴西）
* 日本語（日本）
* 한국어(한국)
* 简体中文（中国)
