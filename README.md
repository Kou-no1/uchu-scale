# 宇宙のものさし / Cosmic Scale Lab

まなびたねの宇宙学習用 Web アプリ。34の天体・人工衛星・宇宙の広がりを、数値に基づく共通縮尺で体感します。

## 機能
- 10 m〜10^28 m の対数スケール・自動探検・ジャンプ
- 任意の2項目を選択する同一縮尺比較、地球・太陽との倍率
- 天体図鑑（検索・分類）と大きさクイズ
- 極超巨星・候補（VY星、ウェスタールンド1-26）、太陽との直径比と推定値の注意
- スマートフォン、タブレット、PC に対応。依存ライブラリ・APIキー・ログイン不要

## 起動・公開
index.html をブラウザーで開きます。

公開元は [Kou-no1/kou-no1.github.io の uchu-scale/](https://github.com/Kou-no1/kou-no1.github.io/tree/main/uchu-scale) のみです。
このリポジトリの GitHub Pages は有効にしないでください（Branch は None）。

公開URLは https://manabitane.jp/uchu-scale/ です。
画像はNASA等の公開URLへの参照であり、通信が必要です。画像が読めない環境でも数値と縮尺図は動作します。

## データ・画像の注意
惑星は平均直径、土星は環を除く本体、人工衛星は全長または全幅。銀河、恒星、観測可能な宇宙には推定値を使用。太陽系の項目は海王星の軌道直径であり太陽系の境界ではありません。
画像は縮尺の測定用ではありません。実寸比は表示枠で示します。NASA公開画像と想像図には各項目に出典・クレジットを記載。局所銀河群と観測可能な宇宙は写真ではなく広がりの縮尺図です。

- [NASA Solar System Sizes](https://science.nasa.gov/resource/solar-system-sizes/)
- [NASA Voyager Fact Sheet](https://science.nasa.gov/mission/voyager/fact-sheet/)
- [NASA Galaxy Sizes](https://science.nasa.gov/universe/exoplanets/our-milky-way-galaxy-how-big-is-space/)
- [NASA Media Usage Guidelines](https://www.nasa.gov/nasa-brand-center/images-and-media/)

NASAによる承認・推奨を意味しません。

極超巨星の出典: [VY CMa の半径推定（2012年）](https://doi.org/10.1051/0004-6361/201219126)、[NASA Westerlund 1-26 の解説（2017年）](https://science.nasa.gov/missions/hubble/hubble-homes-in-on-a-hypergiants-home/)。画像はVY星の想像図とウェスタールンド1星団の観測写真。恒星本体の直径は画像ではなく数値による縮尺図で表示。

## v1.2.0 — ISS・JWST
- ISSの外観写真はNASA公式JPEG（2021年11月8日撮影のモザイク）を参照。
- JWST本体、南のリング星雲、創造の柱、宇宙の崖、車輪銀河、パンドラ銀河団を追加。
- 図鑑内の「JWSTが見た宇宙」は7件の観測画像、拡大表示、分類、公式出典・高画質版リンクを収録。観測範囲と実寸を区別。
- 画像は外部参照（NASA・ESA/Webb共同公開資料）。画像のダウンロード保存は未実施。

## v1.3.0 — 局所銀河群とハッブルの観測図鑑
- 局所銀河群には NASA GSFC Imagine the Universe! の合成図を掲載。位置関係の目安で、正確な縮尺図ではない。
- 宇宙図鑑を天体・人工衛星、JWST、ハッブルの3タブに拡張。HDF・HUDF・XDFを収録。
- 観測画像は異なる距離の銀河を含むため、一つの天体の直径として扱わない。
- 公式資料: https://imagine.gsfc.nasa.gov/features/cosmic/local_group_info.html 、https://esahubble.org/science/deep_fields/ 。
