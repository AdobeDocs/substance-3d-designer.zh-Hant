---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/pipeline-and-project-configuration/environment-variables.html"
breadcrumb-title: ""
description: 了解如何在 Substance 3D Designer 中使用環境變數來設定路徑與系統設定。
helpx_creative_field: ""
helpx_description: Designer > Pipeline and Project Configuration > Environment variables
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 環境變數
user-guide-description: ""
user-guide-title: ""
source-git-commit: 6fd5e0c050832186f4395b8b2e99b252b47d6c4b
workflow-type: tm+mt
source-wordcount: '145'
ht-degree: 0%
---

# 環境變數

本頁面列出可用來覆寫應用程式預設行為的環境變數。

| 變數 | 說明 |
| --- | --- |
| **SBS\_DESIGNER\_PYTHON\_PATH** | Designer 將從哪裡載入 [Python 外掛](../../scripting/plugin-basics/plugin-basics.md)的路徑。 |
| **內容\_DESIGNER\_LICENSE** | Designer 應使用的授權檔案（*license.key*）位置。   覆寫設計師啟用精靈[&#128279;](../../before-you-start/activation-and-licenses/activation-and-licenses.md)中設定的路徑。**注意：**  舊版本可能需要使用替代變數名稱：<ul data-preserve-html="true"><li data-preserve-html="true"><strong>SUBSTANCE_DESIGNER_6_LICENSE</strong></li><li data-preserve-html="true"><strong>SUBSTANCE_DESIGNER_5_LICENSE</strong></li></ul> |
| <b>OCIO</b> | 使用 OpenColorIO [色彩管理](../../color-management/color-management.md)時應使用的 OCIO 設定檔路徑。   覆寫 Designer 在專案設定[&#128279;](../../interface/preferences-window/project-settings/project-settings.md)中色彩管理設定中所設定的路徑。 |
| **ALLEGO\_LICENSE\_IDLE\_DELAY** | 在多使用者配置情況下，釋放授權席位的延遲時間（以秒為單位）預設為 7200 秒（2 小時）。 |
