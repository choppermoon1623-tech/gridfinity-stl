# 🗃️ Gridfinity STLメーカー

サイズを指定するだけで [Gridfinity](https://gridfinity.xyz/) 互換の収納ビンSTLを生成するWebアプリ。

**▶ 使う: https://choppermoon1623-tech.github.io/gridfinity-stl/**

## 機能

- グリッドサイズ(X×Y、1〜6ユニット)・高さ(7mm単位)を指定
- 仕切り(縦横の分割数)
- スタッキングリップ / マグネット穴(⌀6.5×2.4mm)/ M3ネジ穴 の ON/OFF
- 壁厚・底厚の調整
- リアルタイム3Dプレビュー(Three.js)
- 水密なバイナリSTLを出力(CSG: [manifold-3d](https://github.com/elalish/manifold))

## 規格

寸法は [gridfinity-rebuilt-openscad](https://github.com/kennetek/gridfinity-rebuilt-openscad) 準拠:
ベースプロファイル 0.8/1.8/2.15mm(計4.75mm)、リップ 0.7/1.8/1.9mm(計4.4mm)、
グリッド42mmピッチ・ビン外形41.5mm角R3.75、マグネット穴26mm間隔。

Gridfinity は Zack Freedman 氏によるオープンな収納規格です。本ツールは非公式です。

## 開発

`index.html` 1枚のみ・ビルド不要。ライブラリはCDN(jsDelivr)から読み込み。
