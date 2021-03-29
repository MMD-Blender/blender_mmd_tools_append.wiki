# mmd_uuunyaa_toolsのwikiへようこそ！
**[Click here for the English page!](./Home)**

mmd_uuunyaa_toolsは[powroupi/blender_mmd_tools](https://github.com/powroupi/blender_mmd_tools)と連携してシーン、モデル、マテリアルを調整するためのBlenderアドオンです。

## インストール

### アドオンのダウンロード
mmd_uuunyaa_tools は [github のリリースページ](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/releases) からダウンロードできます。
 - https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/releases

### アドオンのインストール

アドオンは1つのバージョンだけをインストールする必要があります。アドオンを新しいバージョンに更新する場合は、まず前のバージョンをアンインストールする必要があります。

mmd_uuunyaaa_toolsをインストールする最も簡単な方法は、Blenderの画面から直接インストールすることです。

1. Blenderプリファレンスを開き、アドオンタブを選択します。 (***編集 > プリファレンス... > アドオン***)
2. アドオンダイアログの上部にある ***インストール...*** ボタンを押します。ファイルビューダイアログが開くので、mmd_uuunyaa_toolsのアドオン .zip を選択します。
3. アドオン .zip のインストールが終わったら、mmd_uuunyaa_toolsアドオンだけが表示された状態になります。アドオン名の前の ***チェックボックスをクリック*** してアドオンを有効化します。
4. ***Blenderを再起動*** します。アドオンのインストールを完了するにはおそらくBlenderの再起動が必要です。

![Install video](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/wiki/images/install.gif)

### 動作環境
 - Blender **2.83** 以降
 - blender_mmd_tools **v0.7.0** 以降

#### (任意) 7-zipまたはp7zip-full
[アセット検索](#%E3%82%A2%E3%82%BB%E3%83%83%E3%83%88%E6%A4%9C%E7%B4%A2)で7-zipアーカイブを展開したいとき
| OS | インストール手順 |
|--|--|
| Windows | https://www.newsgroupreviews.com/7-zip-installation.html |
| Linux | `sudo {apt,yum,dnf,snap} install p7zip-full` コマンドを実行 |

#### (任意) WinRARまたはunrar
[アセット検索](#%E3%82%A2%E3%82%BB%E3%83%83%E3%83%88%E6%A4%9C%E7%B4%A2)でRARアーカイブを展開したいとき

| OS | インストール手順 |
|--|--|
| Windows | [WinRAR インストール方法](https://www.google.com/search?q=WinRAR+%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%96%B9%E6%B3%95)<br>そしてPATHに追加します。 |
| Linux | `sudo {apt,yum,dnf,snap} install unrar` コマンドを実行 |

## 使用方法
### YouTube 解説動画
| [![How to use MMD UuuNyaa Tools](https://img.youtube.com/vi/QJqfsohDzPs/0.jpg)](https://youtu.be/QJqfsohDzPs) |
|:--:|
| *MMD UuuNyaa Toolsの使い方* / *How to use MMD UuuNyaa Tools* |

### アセット検索
1. 3Dビューポート > サイドバー > Assets > **UuuNyaa Asset Search** パネルを開く
2. **検索条件と検索結果** を使う

![アセット検索パネル](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/wiki/images/UuuNyaaAssetSearchPanel.jpg)

#### 検索結果のアイコン
| アイコン | 状態 | 説明 | 保存パス [プリファレンス](#プリファレンス) |
|:--:|--|--|--|
| ⏳ | ダウンロード中 | アセットをダウンロードしています | Asset Cache Folder |
| ☆ | キャッシュ済 | アセットをダウンロードしキャッシュしました | Asset Cache Folder |
| ★ | 展開済 | アセットを展開しました (例. unzip, unrar). | Asset Extract Folder |

#### 非公式アセットの使い方
[利用可能なアセット一覧はこちら](/UuuNyaa/blender_mmd_assets/issues)
1. 3Dビューポート > サイドバー > Assets > **UuuNyaa Assets Operator** パネルを開く
2. **▼ Debug** ペインを開く
3. **Query を `{'state': 'open', 'milestone': 1}`** に編集
4. **Update Assets JSON by query** ボタンを押す
5. **Reload Asset JSONs** ボタンを押す

![UuuNyaa Assets Operator Panel](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/wiki/images/UuuNyaaAssetOperatorPanel-use_unofficial_assets.jpg)


### Eeveeレンダーの設定
1. 3Dビューポート > サイドバー > MMD > **UuuNyaa Operator** パネルを開く
2. **Setup Render Engine for Eevee** ボタンを押す

### 照明の設定
1. プロパティ > ワールドプロパティ > **MMD UuuNyaa Lighting** パネルを開く
2. **照明サムネイルアイコン** を選択する

#### 利用可能な照明
| <img alt="Left Accent" src="https://media.githubusercontent.com/media/UuuNyaa/blender_mmd_uuunyaa_tools/main/mmd_uuunyaa_tools/thumbnails/LIGHTING_LEFT_ACCENT.png" width="128" height="128"> | <img alt="Left Accent" src="https://media.githubusercontent.com/media/UuuNyaa/blender_mmd_uuunyaa_tools/main/mmd_uuunyaa_tools/thumbnails/LIGHTING_GOD_RAY.png" width="128" height="128"> | <img alt="Backlight" src="https://media.githubusercontent.com/media/UuuNyaa/blender_mmd_uuunyaa_tools/main/mmd_uuunyaa_tools/thumbnails/LIGHTING_BACKLIGHT.png" width="128" height="128"> |
|:--:|:--:|:--:|
| *Left Accent* / 左アクセント | *God Ray* / ゴッドレイ | *Backlight* / バックライト |

### マテリアルの設定
1. プロパティ > マテリアルプロパティ > **MMD UuuNyaa Material** パネルを開く
2. **マテリアルサムネイルアイコン** を選択する

#### Eevee用シェーダー変換
1. 対象のメッシュを選択する
1. 3Dビューポート > サイドバー > MMD > **UuuNyaa Operator** パネルを開く
3. **Convert Shaders for Eevee** ボタンを押す

#### 利用可能なマテリアル
| ![MATERIAL_RESET](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_RESET.png) | ![Transparent](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_TRANSPARENT.png) |
|:--:|:--:|
| *Reset* / リセット | *Transparent* / 透明 |

| ![Eye Highlight](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_EYE_HIGHLIGHT.png) | ![Eye White](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_EYE_WHITE.png) | ![Eye Iris](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_EYE_IRIS.png) | ![Eye Lash](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_EYE_LASH.png) |
|:--:|:--:|:--:|:--:|
| *Eye Highlight* / ハイライト | *Eye White* / 白目 | *Eye Iris* / 虹彩 | *Eye Lash* / まつ毛 |

| ![Hair Matte](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_HAIR_MATTE.png) |
|:--:|
| *Hair Matte* / 髪 つや消し |

| ![Skin Mucosa](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_SKIN_MUCOSA.png) | ![Skin Bump](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_SKIN_BUMP.png) |
|:--:|:--:|
| *Skin Mucosa* / 粘膜 | *Skin Bump* / 肌 凹凸 |

| ![Fabric Bump](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_FABRIC_BUMP.png) | ![Fabric Wave](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_FABRIC_WAVE.png) | ![Fabric Knit](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_FABRIC_KNIT.png) | ![Fabric Leather](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_FABRIC_LEATHER.png) |
|:--:|:--:|:--:|:--:|
| *Fabric Bump* / 布地 凹凸 | *Fabric Wave* / 布地 波形 | *Fabric Knit* / 編物 | *Fabric Leather* / 革 |

| ![Plastic Gloss](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_PLASTIC_GLOSS.png) | ![Plastic Emission](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_PLASTIC_EMISSION.png) |
|:--:|:--:|
| *Plastic Gloss* / 樹脂 光沢 | *Plastic Emission* / 樹脂 発光 |

| ![Liquid Water](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_LIQUID_WATER.png) | ![Liquid Cloudy](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/thumbnails/MATERIAL_LIQUID_CLOUDY.png) |
|:--:|:--:|
| *Liquid Water* / 水 | *Liquid Cloudy* / 液体 白濁 |

### プリファレンス
1. Blenderプリファレンスを開き、アドオンタブを選択する (***編集 > プリファレンス... > アドオン***)
2. アドオンダイアログの上部にある ***🔍 検索ボックスに "mmd"*** と入力する
3. ***Object: mmd_uuunyaa_tools*** を開く

![プリファレンス](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/wiki/images/Preferences.jpg)

## 貢献方法
mmd_uuunyaa_toolsにはあなたの貢献が必要です！

- 機能/アセットの要望 (マテリアル, 照明, など)
- ドキュメントの作成
- アセットの作成 (照明, マテリアル, アクセサリ, など)
- アセットの管理
- ソフトウェアの開発

もし、上記のいずれかに興味があれば[issues](/UuuNyaa/blender_mmd_uuunyaa_tools/issues)からご連絡ください。

## クレジット
- 照明サムネイル画像は[ピアプロ・キャラクター・ライセンス](http://piapro.jp/license/pcl/summary)に基づいてクリプトン・フューチャー・メディア株式会社のキャラクター「初音ミク」を描いたものです。
- アセット検索パネル画像はmiHoYo Limitedのキャラクター「空」、「蛍」、「ウェンティ」、「フィッシュル」を描いたものです。