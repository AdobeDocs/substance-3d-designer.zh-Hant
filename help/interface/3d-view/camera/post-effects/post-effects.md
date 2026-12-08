---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-designer/interface/3d-view/camera/post-effects.html"
breadcrumb-title: ""
description: 將後製效果套用到 3D 檢視攝影機，以提升材質預覽與視覺化效果。
helpx_creative_field: ""
helpx_description: Designer > Interface > 3D view > Camera > Post effects
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 後續效果
user-guide-description: ""
user-guide-title: ""
source-git-commit: 8c00de634e31b4f71866b51f65904f33d032fe70
workflow-type: tm+mt
source-wordcount: '727'
ht-degree: 1%
---

# 後續效果

![後期效果後期效果](post-effects.resources/postEffects.png ""){zoomable="yes"}

在相機屬性中，你可以啟用後製效果以強化渲染效果或檢查特定材質屬性。

這些效果由內部開發，僅適用於光柵化器與 GPU 路徑追蹤 [渲染器](../../../../interface/3d-view/3d-renderers/3d-renderers.md)。

儲存 3D 場景資源[&#128279;](../../../../resources/3d-scene-resource/3d-scene-resource.md)或[場景狀態檔案](../../../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md)時啟用的任何後製效果，都會作為場景狀態的一部分被儲存。

## 色調對應

根據特定演算法和/或查找表（LUT）重新映射渲染的顏色。

這讓您能改善應用程式間的色彩一致性。 例如，AgX 色調映射器也可在 Blender 中使用。

+++Reinhard


<table>
  <tr>
    <td>
      <img src="post-effects.resources/PostFXDisabled.jpg" alt="FXDisabled 後期">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/PostFXReinhard.jpg" alt="PostFXReinhard">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![後特效後](post-effects.resources/PostFXDisabled.jpg "可視後特效（PostFXDisable）")

![PostFXReinhard](post-effects.resources/PostFXReinhard.jpg "PostFXReinhard")

+++

+++阿坦


<table>
  <tr>
    <td>
      <img src="post-effects.resources/PostFXDisabled.jpg" alt="FXDisabled 後期">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/PostFXAtan.jpg" alt="FXAtan 之後">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![後特效後](post-effects.resources/PostFXDisabled.jpg "可視後特效（PostFXDisable）")

![PostFXAtan](post-effects.resources/PostFXAtan.jpg "PostFXAtan")

+++

+++經驗


<table>
  <tr>
    <td>
      <img src="post-effects.resources/PostFXDisabled.jpg" alt="FXDisabled 後期">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/PostFXExp.jpg" alt="後期FXExp">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![後特效後](post-effects.resources/PostFXDisabled.jpg "可視後特效（PostFXDisable）")

![PostFXExp](post-effects.resources/PostFXExp.jpg "PostFXExp")

+++

+++日誌


<table>
  <tr>
    <td>
      <img src="post-effects.resources/PostFXDisabled.jpg" alt="FXDisabled 後期">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/PostFXLog.jpg" alt="PostFXLog">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![後特效後](post-effects.resources/PostFXDisabled.jpg "可視後特效（PostFXDisable）")

![PostFXLog](post-effects.resources/PostFXLog.jpg "PostFXLog")

+++

+++As


<table>
  <tr>
    <td>
      <img src="post-effects.resources/PostFXDisabled.jpg" alt="FXDisabled 後期">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/PostFXAces.jpg" alt="FXAces 之後">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![後特效後](post-effects.resources/PostFXDisabled.jpg "可視後特效（PostFXDisable）")

![後 FXAce](post-effects.resources/PostFXAces.jpg "後 FXAces")

+++

+++Hejl


<table>
  <tr>
    <td>
      <img src="post-effects.resources/PostFXDisabled.jpg" alt="FXDisabled 後期">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/PostFXHejl.jpg" alt="PostFXHejl">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![後特效後](post-effects.resources/PostFXDisabled.jpg "可視後特效（PostFXDisable）")

![PostFXHejl](post-effects.resources/PostFXHejl.jpg "PostFXHejl")

+++

+++中性


<table>
  <tr>
    <td>
      <img src="post-effects.resources/PostFXDisabled.jpg" alt="FXDisabled 後期">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/PostFXNeutral.jpg" alt="PostFXNeutral">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![後特效後](post-effects.resources/PostFXDisabled.jpg "可視後特效（PostFXDisable）")

![PostFXNeutral](post-effects.resources/PostFXNeutral.jpg "PostFXNeutral")

+++

+++Agx


<table>
  <tr>
    <td>
      <img src="post-effects.resources/PostFXDisabled.jpg" alt="FXDisabled 後期">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/PostFXAgx.jpg" alt="FXAgx 之後">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![後特效後](post-effects.resources/PostFXDisabled.jpg "可視後特效（PostFXDisable）")

![PostFXAgx](post-effects.resources/PostFXAgx.jpg "之後FXAgx")

+++

+++PBR 中性線


<table>
  <tr>
    <td>
      <img src="post-effects.resources/PostFXDisabled.jpg" alt="FXDisabled 後期">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/PostFXPbrNeutral.jpg" alt="PostFXPbrNeutral">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![後特效後](post-effects.resources/PostFXDisabled.jpg "可視後特效（PostFXDisable）")

![PostFXPbrNeutral](post-effects.resources/PostFXPbrNeutral.jpg "PostFXPbrNeutral")

+++

## 光暈

模擬鏡頭內光線從非常亮區域向外擴散至光線較弱區域的效果。

這種效果會受到場景光線、相機曝光以及發射材質的影響。

+++臨界值
亮度值，超過該亮度時光暈應該可見。

*左：1.0 / 右：4.0*



<table>
  <tr>
    <td>
      <img src="post-effects.resources/bloomThreshold1.jpg" alt="bloomThreshold1">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/bloomThreshold4.jpg" alt="bloomThreshold4">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![bloomThreshold1](post-effects.resources/bloomThreshold1.jpg "bloomThreshold1")

![bloomThreshold4](post-effects.resources/bloomThreshold4.jpg "bloomThreshold4")

+++

+++衰減
暈眩衰減漸進，值越低會產生較短的暈收半徑。

*左：1.0 / 右：0.6*



<table>
  <tr>
    <td>
      <img src="post-effects.resources/bloomFalloff1.jpg" alt="bloomFalloff1">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/bloomFalloff0-6.jpg" alt="bloomFalloff0-6">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![bloomFalloff1](post-effects.resources/bloomFalloff1.jpg "bloomFalloff1")

![bloomFalloff0-6](post-effects.resources/bloomFalloff0-6.jpg "bloomFalloff0-6")

+++

+++等級
花朵的強烈程度。 較高的數值會帶來更明亮、更明顯的光條紋。

*左：8.0 / 右：2.0*



<table>
  <tr>
    <td>
      <img src="post-effects.resources/bloomLevel8.jpg" alt="bloomLevel8">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/bloomLevel2.jpg" alt="bloomLevel2">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![bloomLevel8](post-effects.resources/bloomLevel8.jpg "bloomLevel8")

![bloomLevel2](post-effects.resources/bloomLevel2.jpg "bloomLevel2")

+++

+++顏色偏移
將受花朵影響區域的色調偏向較暖色調。

*左：0.0 / 右：0.8*



<table>
  <tr>
    <td>
      <img src="post-effects.resources/bloomColorShift0.jpg" alt="bloomColorShift0">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/bloomColorShift0-8.jpg" alt="bloomColorShift0-8">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![bloomColorShift0](post-effects.resources/bloomColorShift0.jpg "bloomColorShift0")

![bloomColorShift0-8](post-effects.resources/bloomColorShift0-8.jpg "bloomColorShift0-8")

+++

## 景深

模擬相機鏡頭所造成的光學現象，即比對焦距離更近或更遠的物體會變得模糊。

這個效果會受到相機的「光圈」與「對焦距離」參數的影響。

>[!TIP]
>
> 若要快速調整相機焦點，請將游標放在您想要聚焦的場景位置，然後按 Ctrl+LMB（Windows）或 Cmd+LMB（macOS）自動設定對焦距離至該位置。

+++最大半徑
模糊效果的最大半徑。

*左：32.0 / 右：4.0*



<table>
  <tr>
    <td>
      <img src="post-effects.resources/depthOfFieldMaxRadius32.jpg" alt="景深最大半徑32">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/depthOfFieldMaxRadius4.jpg" alt="景深最大半徑4">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![景深最大半徑32](post-effects.resources/depthOfFieldMaxRadius32.jpg "景深最大半徑32")

![景深最大半徑4](post-effects.resources/depthOfFieldMaxRadius4.jpg "景深最大半徑4")

+++

+++複合強度
從對焦距離向外擴散的模糊效果大小。

*左：0.2 / 右：0.05*



<table>
  <tr>
    <td>
      <img src="post-effects.resources/depthOfFieldCompositeStrength0-2.jpg" alt="景深複合強度0-2">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/depthOfFieldCompositeStrength0-05.jpg" alt="景深複合強度0-05">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![景深複合強度0-2](post-effects.resources/depthOfFieldCompositeStrength0-2.jpg "景深複合強度0-2")

![景深複合強度0-05](post-effects.resources/depthOfFieldCompositeStrength0-05.jpg "景深複合強度0-05 景深複合強度0-05")

+++

+++縱向像差
在對焦距離以外發生的像差強度。

像差模擬不同波長光的焦距略有差異，導致顏色看起來偏移，且焦點呈現微妙差異。

*左：0.0 / 右：1.0*



<table>
  <tr>
    <td>
      <img src="post-effects.resources/depthOfFieldLongitudinalAberration0.jpg" alt="景深縱向像差0">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/depthOfFieldLongitudinalAberration1.jpg" alt="景深縱向像差1">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![景深縱向像差0景深縱向像差](post-effects.resources/depthOfFieldLongitudinalAberration0.jpg "0 景深縱向像差0")

![景深縱向像差1](post-effects.resources/depthOfFieldLongitudinalAberration1.jpg "景深縱向像差1 景深縱向像差1")

+++

+++消差差
指定色差是否應為無色差，意即部分或全部顏色具有相同的焦距。

這讓模糊效果看起來更均勻分布。

*左：真 / 右：假*



<table>
  <tr>
    <td>
      <img src="post-effects.resources/depthOfFieldAchromaticAberrationYes.jpg" alt="景深無色差 是">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/depthOfFieldAchromaticAberrationNo.jpg" alt="景深色差像差">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![景深消差差是](post-effects.resources/depthOfFieldAchromaticAberrationYes.jpg "景深 場深 消差差 是")

![景深色差像差無](post-effects.resources/depthOfFieldAchromaticAberrationNo.jpg "景深色差像差無")

+++

+++貓眼
啟用場景中的貓眼效果，模擬斜角入射的光線不會進入圓盤，而是進入不均勻的橢圓形，造成失真。

這種效果在較大光圈時更為明顯——也就是較低的光圈值。

*左：真 / 右：假*



<table>
  <tr>
    <td>
      <img src="post-effects.resources/depthOfFieldAchromaticCatsEyeYes.jpg" alt="景深變色貓眼是">
      <br><i>之前</i>
    </td>
    <td>
      <img src="post-effects.resources/depthOfFieldAchromaticCatsEyeNo.jpg" alt="景深無色貓眼 無">
      <br><i>之後</i>
    </td>
  </tr>
</table>



![景深變色貓眼是](post-effects.resources/depthOfFieldAchromaticCatsEyeYes.jpg "景深全色差貓眼是")

![景深消色貓眼無](post-effects.resources/depthOfFieldAchromaticCatsEyeNo.jpg "景深消色貓眼無景深")

+++
