---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/technical-issues/application-does-not-start.html"
breadcrumb-title: ""
description: 排除阻礙 Substance 3D Designer 啟動的問題，並尋找啟動應用程式的解決方案。
helpx_creative_field: ""
helpx_description: Designer > Technical issues > Application does not start
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 應用程式無法啟動
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '828'
ht-degree: 0%
---

# 應用程式無法啟動

本頁列出 Substance 3D Designer 無法正確啟動的常見原因，並依作業系統分類提供各項故障排除步驟：

[設計師 15.0 及以上版本](#designer-150-and-higher)

[Windows 10/11](#windows-1011)

[Windows 7/8/8.1](#windows-7881)

[Linux](#linux)

## 設計師 15.0 及以上版本

<b>![（錯誤）](application-does-not-start.resources/error.svg)問題</b>

Designer 15.0 及以上版本無法在同時搭載整合式 GPU（iGPU）與獨立式 GPU（dGPU）的系統上啟動。

<b>![（勾選）](application-does-not-start.resources/check.svg)建議步驟</b>

更新 iGPU 的顯示驅動程式。 您可以在此找到最新驅動程式：  [Intel](https://downloadcenter.intel.com/product/80939/Graphics-Drivers)  |  [AMD](https://www.amd.com/en/support/download/drivers.html)

## Windows 10/11

**![（錯誤）](application-does-not-start.resources/error.svg) 問題**

Substance 3D Designer 在使用 Windows 10 或 Windows 11 的系統上無法啟動。

**![（勾選）](application-does-not-start.resources/check.svg) 建議步驟**

舊版 Designer 可能因授權驗證過程中使用的函式庫過時而無法在 Windows 10 或 Windows 11 ** `libeay32.dll` 上啟動。

您可以嘗試以&#x200B;*更新版本*&#x200B;取代函式庫，例如此[&#128279;](https://support.networkoptix.com/hc/en-us/articles/115015730007-Nx-Software-crashes-due-to-libeay32-dll-on-Windows)處所提供版本（請選擇 32 位元 Windows 的檔案），依照以下步驟操作：

1. 在 Designer 的安裝目錄中找到該 `libeay32.dll` 檔案
1. 若未來需要還原，請將檔案備份到安全位置
1. 以更新版本取代檔案
1. 啟動設計師

>[!WARNING]
>
> 不支援的配置
> 
> 不支援 Windows 10。 您可以在系統需求[&#128279;](../../before-you-start/system-requirements/system-requirements.md)頁面了解更多資訊。
> 
> 已過維護期的 Designer 版本不予支援。 若系統進行重大變更，例如作業系統升級，這些版本可能無法穩定執行。

## Windows 7/8/8.1

**![（錯誤）](application-does-not-start.resources/error.svg) 問題**

Substance 3D Designer 在使用 Windows 7、Windows 8 或 Windows 8.1 的系統上無法啟動。

**![（勾選）](application-does-not-start.resources/check.svg) 建議步驟**

作為 11.3.0 版本&#x200B;**更新的一部分，我們升級了多個圖書館、工具與 SDK，導致&#x200B;*與 Windows 10 以下版本的 Windows 相容性受損*。**

我們 *強烈* 建議升級到 Windows 10，因為 Microsoft 本身已不再支援主流使用的舊版本 Windows（請參見 [這裡](https://www.microsoft.com/en-us/windows/windows-7-end-of-life-support-information) 和 [這裡](https://docs.microsoft.com/en-us/lifecycle/faq/windows#windows-8.1)）。 因此，持續使用這些版本會 *帶來安全問題*。\
如果無法升級至 Windows 10，*請勿將* Designer *安裝更新至 11.2.2 **版本**&#x200B;以上*。

>[!WARNING]
>
> 不支援的配置
> 
> 請注意，Windows 7、Windows 8 和 Windows 8.1 並不 *被官方支援*。 您可以在系統需求[&#128279;](../../before-you-start/system-requirements/system-requirements.md)頁面了解更多資訊。

## Linux

<b>![（錯誤）](application-does-not-start.resources/error.svg)問題</b>

關閉主畫面並顯示主視窗時會當機。

<b>![（勾選）](application-does-not-start.resources/check.svg)建議步驟</b>

Designer 無法載入 Python 元件，因為它載入的是系統的 <b>libffi.so</b> 函式庫，而非自身函式庫。

為確保 Designer 載入自己的函式庫，請在 Designer 安裝目錄中使用此指令，並以執行 Designer 的指令替換 `%command%` ：

```
LD_PRELOAD=./plugins/pythonsdk/lib/python3.11/lib-dynload/libffi.so.6 %command%
```


請注意，Python 版本號會依執行的 Designer 版本而有所不同：

* 低於 14.0.0：python3.9
* 低於 12.1.0：python3.7

+++Steam 啟動選項
Linux 使用者若從 Steam 啟動 Designer，可以在 Designer 的啟動選項中設定 LD\_PRELOAD 指令，如下所示。

完成後，Designer 就可以正常從 Steam 啟動，用於所有未來的遊戲。

![Steam 啟動選項](application-does-not-start.resources/steam_linux_launch_option.jpg "Steam 啟動選項")



+++

**![（錯誤）](application-does-not-start.resources/error.svg) 問題**

Steam 版 Designer 無法啟動，且不會出現錯誤訊息。

**![（勾選）](application-does-not-start.resources/check.svg) 建議步驟**

你可以透過記錄 Steam 應用程式來取得錯誤訊息。

如同此處[&#128279;](https://github.com/ValveSoftware/steam-for-linux/issues/7114#issuecomment-629634260)建議，請完全關閉 Steam，然後從終端機執行以下指令（或為此指令建立捷徑）：

```
steam 2>&1 | tee /path/to/logfile
```


<b>![（錯誤）](application-does-not-start.resources/error.svg) Issu</b><b>e</b>

`<b>xcb</b>`外掛無法載入。命令列中會顯示以下訊息：

```
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found. 

This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem. 

 

Available platform plugins are: minimal, offscreen, xcb. 

 

Aborted (core dumped)
```


**![（勾選）](application-does-not-start.resources/check.svg) 建議步驟**

有些必需的套件遺失了。 從 Designer 的安裝目錄執行以下指令：

```
ldd libQt5XcbQpa.so.5
```


檢查列印清單中任何標示為 `not found`的套件，然後對每個缺少的套件執行以下指令：

```
apt-get install <package-name>
```


E.g.

```
apt-get install libxcb-xinput0
```


<b>![（錯誤）](application-does-not-start.resources/error.svg)問題</b>

啟動 Designer 時會提出此錯誤：

```
error while loading shared libraries: libcrypt.so.1: cannot open shared object file: No such file or directory
```


由 Designer 載入的系統函式庫與 Designer 自家 <b>的 libcrypto.so.1.1</b> 函式庫不相容。

<b>![（勾選）](application-does-not-start.resources/check.svg)建議步驟</b>

從 Designer 的安裝目錄中移除該 <b>`libcrypto.so.1.1`</b> 函式庫，以便改用系統的函式庫。

>[!NOTE]
>
> 這個變通方法僅在系統擁有自身 libcrypto.so.1 函式庫時有效。 在較新的發行版中，可能需要安裝像 <b>libxcrypt-compat</b> 這樣的相容性套件。

<b>![（錯誤）](application-does-not-start.resources/error.svg)問題</b>

Substance 3D Designer 在使用 *Arch* 基礎的 Linux 發行版的系統上無法啟動。

**![（勾選）](application-does-not-start.resources/check.svg) 建議步驟 *（![（警告）](application-does-not-start.resources/warning.svg) 不穩定，僅限 AMD 顯示卡！）***

試著安裝 **progl** （ [AMDGPU-PRO](https://wiki.archlinux.org/title/AMDGPU_PRO) 驅動程式的一部分），然後透過它啟動 Designer。 您可以使用 `progl` 應用程式啟動指令中的前綴來完成此操作：

```
progl <designer-application-path>
```


要注意這 `progl` 可能不穩定。 因此，這應作為最後手段&#x200B;*嘗試*。

>[!WARNING]
>
> 請注意，不支援&#x200B;*基於 Arch 的 Linux*&#x200B;發行版。您可以在系統需求[&#128279;](../../before-you-start/system-requirements/system-requirements.md)頁面了解更多資訊。
