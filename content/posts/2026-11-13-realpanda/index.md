---
title: "四足歩行のパンダアバター「RealPANDA」を作りました【Resonite版無料】"
date: 2026-11-13T00:00:00+09:00
lastmod: 2026-12-06T01:30:13+09:00
draft: false
tags: ["Resonite", "制作物"]
thumbnail: "thumbnail.webp"
description: "四足歩行のジャイアントパンダアバター「RealPANDA」を作りました。クマ3種類への切り替えにも対応し、Resonite版では背中に8人まで乗れます。Resonite向けは無料配布中です。"
---

四足歩行のジャイアントパンダアバター **「RealPANDA」** を作りました！

https://wondernote.net/event/55547685-7409-4151-91b9-f0863827a0ee

[ぱんだアバター集会](https://wondernote.net/event/55547685-7409-4151-91b9-f0863827a0ee)用に作ったアバターです。

Resonite・VRChat・VRMに対応しています。**Resonite向けは無料**で配布しています。

## 紹介動画

実際の見た目や動きはこちら。動画はResoniteで撮影したものです。

https://www.youtube.com/watch?v=Imq85HnQ1gY

## パンダ以外のクマにもなれます

メインはジャイアントパンダですが、おまけで以下の3種類にも切り替えられます。

- ツキノワグマ
- ヒグマ
- ホッキョクグマ

Resonite版とVRChat版はリングメニューからスキンを変更できます。VRM版はそれぞれ別のファイルになっています。

## Resonite版では背中に乗れます

**背中に8人まで乗れます。** パンダになって、フレンドを乗せて遊んでみてください。自分の視点はパンダの背中の上にあります。

## 配布場所

### Resonite向け：無料

ユニポケットから取得できます。

https://uni-pocket.com/ja/items/3d05224e-6a39-4ecc-8afe-df774175e679

### VRChat・VRM向け

BOOTHで販売しています。VRChat版はPC・Quest共通のPrefabで、QuestのパフォーマンスランクはGoodです。

VRM版は**clusterやXRiftでも使えます。** 四足歩行ギミックの都合で**VRM 1.0**なので、VRM 0.0のみに対応したサービスでは使用できません。

https://booth.pm/ja/items/9050362

この記事のサムネイルと紹介動画はResoniteで撮影したもので、他のプラットフォームでは見た目や動きが異なります。詳しい仕様や利用規約はBOOTHの商品ページを確認してください。

## Resonite版の仕組み

2026年12月6日 1:30更新（日本時間）。四足歩行と頭の動きの解説、歩き方が分かる動画を追記しました。

### 四足歩行

4本の脚がどう動くかは、この動画がわかりやすいです。

<video controls playsinline preload="metadata" style="max-width: 100%; height: auto" aria-label="RealPANDAの四足歩行">
  <source src="https://s3.resonite.love/resonite/bda28551-f465-4b5a-b6aa-02c91be9c2cc.mp4" type="video/mp4">
  <a href="https://s3.resonite.love/resonite/bda28551-f465-4b5a-b6aa-02c91be9c2cc.mp4">四足歩行の動画を見る</a>
</video>

パンダの4本の脚は、もとになっている人型リグの2本の足の動きから作っています。たとえば人型リグの左足が上がって前に出ると、パンダの左前脚と右後ろ脚も上がって前に出ます。右足なら、右前脚と左後ろ脚が動きます。

前脚の目標位置は `RelativePositioner` で作っています。同じ側の人型の足を基準にして、`ReferenceOffset` で外側・上・前にずらした位置を追います。前脚の足先の向きは `CopyGlobalTransform` で、人型の足の回転に合わせています。

後ろ脚には、反対側の前脚の動きをFluxで写しています。後ろ脚の基準位置を胴体の後ろ寄りに置いて、上下と前後の動きはそのまま、横方向の動きだけ左右を反転させています。

4本の脚には、Resoniteの新しいIKコンポーネント `TrigonometricIK` を使っています。

[ResoniteのIKアップデート（Steam）](https://store.steampowered.com/news/app/2519830/view/670618513200644294)

脚先の目標が決まったら、そこに届くようにIKで関節の角度を計算します。曲げる方向も指定していて、前脚の関節は後ろへ、後ろ脚の関節は前へ曲がるようにしています。

### 頭の動き

頭を横に向けると、パンダも首を曲げてそちらを向きます。人型リグの頭の回転だけを `CopyGlobalTransform` でパンダ側の基準点にコピーしています。基準点の前に口の目標を置いてあるので、基準点が回ると口の目標も横に動きます。あとは脚と同じ `TrigonometricIK` で、口がそこに届くように首と頭を動かしています。
