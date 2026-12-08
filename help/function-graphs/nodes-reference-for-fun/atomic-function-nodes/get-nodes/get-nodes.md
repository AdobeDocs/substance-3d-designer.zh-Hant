---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/get-nodes.html"
breadcrumb-title: ""
description: 存取 Substance 3D Designer 函數圖表中的 Get 節點，以擷取變數值與資料。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Variables
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 變數
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 0%
---

# 變數

變數是一種儲存數值的方式，以便&#x200B;**日後**&#x200B;擷取（Get **）和/或修改（** Set **）。**

![Substance 函數圖 - 取得 float](get-nodes.resources/assign-getfloat.gif "Substance 函數圖 - 取得 float"){width="80%" zoomable="yes" align="center"}

Get 節點基本上就是抓取一個動態變數，然後從 Get Nodes 的輸出中回傳它，用於函式。 這些 Get 節點構成圖參數中定義[&#128279;](../../../../compositing-graphs/graph-parameters/graph-parameters.md)的輸入參數與[參數函數](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)之間的連結。

每次使用 Get 節點時，必須從下拉選單中選擇一個可用的值。 Get 節點會 **擷取對應類型的**&#x200B;值。 這表示你只會在 Get 節點的選單中看到有效的選項，永遠不能選擇無效的選項。 如果變數無法使用，代表存在型別不匹配

有許多 **內建變數**：預先定義的特殊變數，你無法自行宣告。 這些都非常重要，而在下方的節點中，會列出可用的系統變數。

當參數被 [暴露](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)時，會對其套用一個參數函數，該函數只包含正確類型的 Get 節點。


## 取得

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![取得 float2 - 圖示取得](get-nodes.resources/fn_variables_getfloat2.png "float2 - 圖示"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

這些節點讓您擷取目前作用域&#x200B;*中存在*&#x200B;的變數值。

要擷取的變數名稱會在屬性停靠區中設定。

</td>
</tr>
</table>

「取得」節點 你需要注意的一些限制：

* **它們是有型**&#x200B;別的，因此你需要確保變數的值與節點類型相同。 類型不符會在主控台中回報。
* **它們不會檢查目前作用域中變數** 是否存在。 未找到變數會在主控台中回報。
* 在使用像 Sequence 這類控制流程節點的複雜函數中，要注意 **你設定和取得變數**&#x200B;的順序。 當 Designer 偵測到「Get Before Set」的情況時，會在主控台中回報。

>[!NOTE]
>
> 多個「Get」節點會根據當前情境提供內建變數，以存取現有值——例如：Pixel 處理器中的當前像素位置、節點目前的平鋪模式，......
> 
> 所有內建變數都列在這個 [專屬頁面](../../../../function-graphs/variables/system-variables/system-variables.md)中。

### 取得節點

+++ 浮車

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![取得浮動 - 圖示](get-nodes.resources/fn_variables_getfloat.png "取得浮動圖示 - 圖示"){width="200px"}\
**Get Float**

</td>
<td width="25%" style="border: 0;" valign="top">

![取得 float2 - 圖示取得](get-nodes.resources/fn_variables_getfloat2.png "float2 - 圖示"){width="200px"}\
**取得 Float2**

</td>
<td width="25%" style="border: 0;" valign="top">


![取得 float3 - 圖示取得](get-nodes.resources/fn_variables_getfloat3.png "float3 - 圖示"){width="200px"}\
**取得 Float3**

</td>
<td width="25%" style="border: 0;" valign="top">

![取得 float4 - 圖示](get-nodes.resources/fn_variables_getfloat4.png "取得 float4 - 圖示"){width="200px"}\
**取得 Float4**

</td>
</tr>
</table>

+++

+++ 整數

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![取得整數 - 圖示取得](get-nodes.resources/fn_variables_getint.png "整數 - 圖示"){width="200px"}
**取得整數**

</td>
<td width="25%" style="border: 0;" valign="top">

![取得 integer2 - 圖示取得](get-nodes.resources/fn_variables_getint2.png "integer2 - 圖示"){width="200px"}\
**取得 Integer2**

</td>
<td width="25%" style="border: 0;" valign="top">

![取得 integer3 - 圖示](get-nodes.resources/fn_variables_getint3.png "取得 integer3 - 圖示"){width="200px"}\
**取得 Integer3**

</td>
<td width="25%" style="border: 0;" valign="top">

![取得 integer4 - 圖示](get-nodes.resources/fn_variables_getint4.png "取得 integer4 - 圖示"){width="200px"}\
**取得 Integer4**

</td>
</tr>
</table>

+++

+++ 其他

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![取得布林值 - 圖示取得](get-nodes.resources/fn_variables_getboolean.png "布林值 - 圖示"){width="200px"}\
**取得布林值**

</td>
<td width="25%" style="border: 0;" valign="top">

![取得字串 - 圖示](get-nodes.resources/fn_variables_getstring.png "取得字串 - 圖示"){width="200px"}\
**取得 String**

</td>

<td width="25%" style="border: 0;" valign="top">
</td>
<td width="25%" style="border: 0;" valign="top">
</td>
</tr>
</table>

+++

## Set

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![組：節點圖示](get-nodes.resources/fn_variables_set.png "組別：節點圖示"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

描述尚未提供。

</td>
</tr>
</table>

## 定義為

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![已定義：節點圖示](get-nodes.resources/fn_variables_isdefined.png "已定義：節點圖示"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

描述尚未提供。

</td>
</tr>
</table>
