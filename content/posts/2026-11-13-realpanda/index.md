---
title: "四足歩行のパンダアバター「RealPANDA」を作りました【Resonite版無料】"
date: 2026-11-13T00:00:00+09:00
lastmod: 2026-12-06T01:30:13+09:00
draft: false
tags: ["Resonite", "制作物"]
thumbnail: "thumbnail.webp"
description: "四足歩行のジャイアントパンダアバター「RealPANDA」を作りました。クマ3種類への切り替えにも対応し、Resonite版では背中に8人まで乗れます。Resonite向けは無料配布中です。"
---

「ぱんだアバター集会」に合わせて、四足歩行のジャイアントパンダアバター「RealPANDA」を作りました！

https://wondernote.net/event/55547685-7409-4151-91b9-f0863827a0ee

Resonite・VRChat・VRMに対応しています。**Resonite向けは無料**で配布しています。

## 紹介動画

Resoniteで撮った紹介動画です。

https://www.youtube.com/watch?v=Imq85HnQ1gY

## パンダ以外のクマにもなれます

おまけで、次の3種類のクマにも切り替えられます。

- ツキノワグマ
- ヒグマ
- ホッキョクグマ

Resonite版とVRChat版ではリングメニューから切り替えられます。VRM版はクマの種類ごとにファイルが分かれています。

## Resonite版では背中に乗れます

パンダの背中には **フレンドが8人まで乗れます。** パンダを操作するときの視点も、背中の上にあります。

## 配布場所

### Resonite向け：無料

ユニポケットから取得できます。

https://uni-pocket.com/ja/items/3d05224e-6a39-4ecc-8afe-df774175e679

### VRChat・VRM向け

VRChat版とVRM版はBOOTHで販売しています。VRChat版はPC・Quest共通のPrefabで、QuestでのパフォーマンスランクはGoodです。

**VRM版はclusterやXRiftでも使えます。** 四足歩行の仕組みにはVRM 1.0を使っているので、利用先もVRM 1.0に対応している必要があります。

見た目や動きはプラットフォームによって異なります。詳しい仕様と利用規約はBOOTHの商品ページに載せています。

https://booth.pm/ja/items/9050362

## Resonite版の仕組み

2026年12月6日 1:30（日本時間）に、Resonite版の解説と四足歩行の動画を追記しました。

### 四足歩行

<video controls playsinline preload="metadata" style="max-width: 100%; height: auto" aria-label="RealPANDAの四足歩行">
  <source src="https://s3.resonite.love/resonite/bda28551-f465-4b5a-b6aa-02c91be9c2cc.mp4" type="video/mp4">
  <a href="https://s3.resonite.love/resonite/bda28551-f465-4b5a-b6aa-02c91be9c2cc.mp4">四足歩行の動画を見る</a>
</video>

もとになっているのは、人型リグの2本の足の動きです。左足が前に出るとパンダの左前脚と右後ろ脚が動き、右足が前に出ると右前脚と左後ろ脚が動きます。

前脚の足先が向かう位置は `RelativePositioner` で決めています。同じ側の人型リグの足を基準に、`ReferenceOffset` で外側・上・前にずらしたところが目標です。足先の向きは `CopyGlobalTransform` で人型リグの足に合わせています。

後ろ脚の目標は、反対側の前脚の目標をもとにFluxで作っています。胴体の後ろ寄りを基準にして、上下と前後の動きはそのまま使い、横方向だけ左右を反転させています。

4本の脚には、Resoniteの新しいIKコンポーネント `TrigonometricIK` を使っています。

[ResoniteのIKアップデート（Steam）](https://store.steampowered.com/news/app/2519830/view/670618513200644294)

IKで、脚先が目標に届くように関節の角度を計算します。曲げる方向も指定していて、前脚の関節は後ろへ、後ろ脚の関節は前へ曲がります。

### 頭の動き

頭を横に向けると、パンダも首を曲げてそちらを向きます。

`CopyGlobalTransform` で、人型リグの頭の回転だけをパンダ側の基準点にコピーしています。その基準点の前に口の目標を置いているので、顔を横に向けると目標も横に動きます。脚と同じ `TrigonometricIK` で、口がその位置に届くように首と頭を動かしています。
