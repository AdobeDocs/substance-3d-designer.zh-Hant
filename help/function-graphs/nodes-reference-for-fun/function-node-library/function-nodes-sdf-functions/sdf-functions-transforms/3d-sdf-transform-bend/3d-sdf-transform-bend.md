---
title: 彎曲（不確定）
description: Designer > Substance 合成圖>節點參考 Substance 合成圖>節點函式庫> SDF 函式> Transform > Bend（不精確）
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '174'
ht-degree: 1%
---

# 彎曲（不確定）

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![彎曲（不確定）圖示](./3d-sdf-transform-bend.png "彎曲（不確定）")

**收錄於：** SDF 函數> 轉換

</td>
<td width="70%" style="border: 0;" valign="top">

## 說明

將 SDF 形狀繞其局部 Y 軸彎曲，位於起點與終點之間，並以一定角度彎曲。<br><br><i>注意：</i>由於此轉換函數不精確，渲染時可能會出現瑕疵。

</td>
</tr>
</table>

>[!INFO]
> 
> 欲進一步了解與 SDF 函數相關的概念與工作流程，請前往專頁： [使用 SDF 函數](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 輸入

| 名稱 | 說明 |
| :--- | :--- |
| **SDF** *浮動* | 輸入的 SDF 形狀。 |
| **角度***浮球* | 彎曲結束時施加旋轉的角度依次計算。 |
| **啟動***浮動* | 彎曲開始的 Z 軸世界位置。 下面的所有體積都沒有彎曲。 |
| **終點***浮點* | 彎曲終止處的 Z 軸世界位置。 上述所有體積均以指定角度均勻旋轉。 |
| **P** *Float3* | 轉換後的世界空間位置。 使用此輸入可使用偏 <b>移 P</b> 與 <b>旋轉 P</b> 節點套用額外變換。<br><br><i>預設值：未轉換的世界空間位置。</i> |
