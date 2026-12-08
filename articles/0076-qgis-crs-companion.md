---
title: "QGIS CRS companion (CRSさん) が提供する空間参照系の識別能力 (うそです)"
emoji: "💕"
type: "tech"
topics: [QGIS]
published: false
---

# はじめに

CRS companion (CRSさん) という QGIS プラグインを出しています。本稿は CRS companion の紹介です。

空間参照系は EPSG などの作成者と番号とでコード化されています。この短い数字の羅列では空間参照系も覚えにくくなっていると思います。

本プラグインは**イラスト表示**することにより、現在プロジェクトで使用している空間参照系が何かを分かりやすくしたものですと言い切ってみましたがいかがでしょうか?


## CRS companion

右側のペインに、プロジェクト空間参照系に、その空間参照系を示す画像とごく簡単な説明を記載するものです。

QGISサイトは次の通りです。

https://plugins.qgis.org/plugins/crs_companion/

ここで出ているので、QGIS Desktop から簡単に導入することができます。

ソースは GitHub で公開しています (MIT Licensse)。

https://github.com/boiledorange73/qgis-crs_companion/

# 使い方

インストールしてすぐには、CRS companion のペインは出ていません。

![CRSさん が出ていない状態](https://github.com/boiledorange73/zenn-content/raw/main/articles-images/0076/08-unavailable.png)


次のようなアイコンがメニューに出ていると思いますので、そこをクリックすると、ペインがトグルされます。

![CRSさん のアイコン](https://github.com/boiledorange73/zenn-content/raw/main/articles-images/0076/09-enabling.png)

また、メニューアイテムからもトグルできます。

![CRSさん の切り替えメニュアイテム](https://github.com/boiledorange73/zenn-content/raw/main/articles-images/0076/10-enabling2.png)

# どういう画像が表示されるか

## WGS84 地理座標系

WGS84 は、アーミーグリーンのジャンパーを着ています。米軍が制定したことに関係します。ややラフなのは、WGS84 の特性なのでしょう。

![CRSさん WGS84 地理座標系](https://github.com/boiledorange73/zenn-content/raw/main/articles-images/0076/04-wgs84-geog-4326.png)

## JGD2011 地理座標系

JGD2011 は、桜色のジャケットを着て、桜の髪飾りを付けています。また、地理座標系は大学生という設定です。

![CRSさん JGD2011 地理座標系](https://github.com/boiledorange73/zenn-content/raw/main/articles-images/0076/05-jgd2011-geog-6668.png)

## Tokyo1918 平面直角座標系

Tolyo1918 は、大正時代から21世紀のごく初期まで続いた測地系ですので、落ち着いた焦げ茶色にしました。平面直角座標系は中学生という設定です。

![CRSさん Tokyo1918 平面直角座標系 V系](https://github.com/boiledorange73/zenn-content/raw/main/articles-images/0076/06-tokyo-jpr5-30165.png)

## JGD2000 UTM

JGD2000 は、期間が短いものの、準拠回転楕円体を GRSS80 にするなどしています。緑のジャケットを着ているのは、少し WGS84 が入っているためです (というか GRS80 から両方とも出てきたと考えるべきかと)。UTMは高校生という設定です。

![CRSさん JGD2000 UTM 53N](https://github.com/boiledorange73/zenn-content/raw/main/articles-images/0076/07-jgd2000-utm53n-6690.png)

# なぜこんなものを

もともともは https://plugins.qgis.org/plugins/fun_reprojector/ の後追いです。悪いのはあっちです。

冗談はともかく、ひとつ考えられるのは、空間参照系コードは数字なのでイマイチ分かりにくいため、色、服装などで、測地系と座標系の系統が読み取れます。

たとえば「JGD2000 ですか？JGD2011 ですか？」と聞く代わりに「ジャケットの色は緑ですか？桜色ですか？」と尋ねられるわけです。こんな世界見たくありませんね。

# 0.1.0 から 0.2.0 にバージョンを上げました

今回、思うところがあってバージョンを上げました。

これは https://plugins.qgis.org/plugins/QGISDresser/ を魔改造したものを自分で使っているためです。

具体的には、画像をタイル敷き詰めしたりウィンドウ幅に合わせたりできるようにしています。

![QGIS Dresserで Tokyo1918 地理座標系 をタイル表示しているところ](https://github.com/boiledorange73/zenn-content/raw/main/articles-images/0076/01-qgisdresser.png)

これだと、CRS Companion の画像と QGIS Dresser とで干渉し合います。

![QGIS Dresser と干渉しているところ](https://github.com/boiledorange73/zenn-content/raw/main/articles-images/0076/02-0.1.0.png)

これではいけないので、画像を表示する QLabel を ``RGBA(255,255,255, 0.6)`` の半透明にしました。

![Ver 0.2.0の場合](https://github.com/boiledorange73/zenn-content/raw/main/articles-images/0076/03-0.2.0..png)

このバージョンではあまり干渉しません。

そのほか、画像サイズを 512x512 にするなどの変更もあります。

# おわりに

いかがだったでしょうか。**このプラグインを使うことで**、空間参照系をイラストで表示することができるようになり、**単なる数字の羅列よりも各段に分かりやすくなる**ことが示せました。

…すみません、**言い過ぎました**。可能性もないことはないと思いますが、そこまでしか私は言えません。

ぜひ職場で、展示会のブースで、学会発表で、使ってみてください、勇気があるならね。

# 本記事のライセンス

![クリエイティブ・コモンズ・ライセンス](https://i.creativecommons.org/l/by/4.0/88x31.png)
この記事は [クリエイティブ・コモンズ 表示 4.0 国際 ライセンス](http://creativecommons.org/licenses/by/4.0/">) の下に提供されています。
