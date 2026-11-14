# mmd_tools_appendのwikiへようこそ！
**[Click here for the English page!](./Home)**

mmd_tools_appendは[MMD Tools](https://mmd-blender.fandom.com/ja/wiki/MMD_Tools)と連携してシーン、モデル、マテリアルを調整するためのBlenderアドオンです。

## インストール

### アドオンのダウンロード
mmd_tools_append は [github のリリースページ](https://github.com/MMD-Blender/blender_mmd_tools_append/releases) からダウンロードできます。
 - https://github.com/MMD-Blender/blender_mmd_tools_append/releases

### アドオンのインストール
アドオンは1つのバージョンだけをインストールするようにしてください。アドオンを新しいバージョンに更新する場合は、まず前のバージョンをアンインストールする必要があります。

mmd_tools_appendをインストールする最も簡単な方法は、Blenderの画面から直接インストールすることです。

1. Blenderプリファレンスを開き、アドオンタブを選択します。 (***編集 > プリファレンス... > アドオン***)
2. アドオンダイアログの上部にある ***インストール...*** ボタンを押します。ファイルビューダイアログが開くので、mmd_tools_appendのアドオン .zip を選択します。
3. アドオン .zip のインストールが終わったら、mmd_tools_appendアドオンだけが表示された状態になります。アドオン名の前の ***チェックボックスをクリック*** してアドオンを有効化します。
4. ***Blenderを再起動*** します。アドオンのインストールを完了するにはおそらくBlenderの再起動が必要です。

![Install video](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/install.gif)

### 動作環境
 - Blender **4.2 LTS** 以降
 - blender_mmd_tools **v4.2.1** 以降

#### (任意) Rigifyアドオン
[MMD Rigify統合](#mmd-rigify統合)機能を使いたいとき
1. Blenderプリファレンスを開き、アドオンタブを選択する (***編集 > プリファレンス... > アドオン***)
2. **リギング**を選択し、**Rigify**を有効化する

#### (任意) 7-zipまたはp7zip-full
[アセット検索](#%E3%82%A2%E3%82%BB%E3%83%83%E3%83%88%E6%A4%9C%E7%B4%A2)で7-zipアーカイブを展開したいとき
| OS | インストール手順 |
|--|--|
| Windows | https://www.newsgroupreviews.com/7-zip-installation.html<br>そしてPATHに追加し、OSを再起動してください。 |
| Linux | `sudo {apt,yum,dnf,snap} install p7zip-full` コマンドを実行 |
| macOS | `{sudo port,brew} install p7zip` コマンドを実行 |

#### (任意) WinRARまたはunrar
[アセット検索](#%E3%82%A2%E3%82%BB%E3%83%83%E3%83%88%E6%A4%9C%E7%B4%A2)でRARアーカイブを展開したいとき
| OS | インストール手順 |
|--|--|
| Windows | [WinRAR インストール方法](https://www.google.com/search?q=WinRAR+%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%96%B9%E6%B3%95)<br>そしてPATHに追加します。 |
| Linux | `sudo {apt,yum,dnf,snap} install unrar` コマンドを実行 |
| macOS | `{sudo port,brew} install unar` コマンドを実行 |

## 使用方法
### YouTube 解説動画
| [![How to use MMD UuuNyaa Tools](https://img.youtube.com/vi/QJqfsohDzPs/0.jpg)](https://youtu.be/QJqfsohDzPs) |
|:--:|
| *MMD UuuNyaa Toolsの使い方* / *How to use MMD UuuNyaa Tools* |

### MMD Rigify統合
| [![How to use MMD UuuNyaa Tools's MMD Rigify integration feature](https://img.youtube.com/vi/av9rYRu0F8c/0.jpg)](https://youtu.be/av9rYRu0F8c) |
|:--:|
| *MMD Rigify integration feature* / *MMD Rigify統合機能の使い方* |

#### MMDアーマチュアをRigify互換化
1. 対象とする **MMDアーマチュア** を選択する
2. 3D Viewport > Sidebar > MMD > **Append Operator** パネルを開く
3. **Add Metarig** ボタンを押す
    * コイカツから書き出したモデルを使いたい時は**コイカツアーマチュアを整理**を有効にしてください [#23](/MMD-Blender/blender_mmd_tools_append/issues/23#issuecomment-840535061)
4. 追加された **Metarig** を選択する
5. Properties > Object Data Properties > **Rigify Buttons** パネルを開く
6. **Generate Rig** ボタンを押す
7. 不必要になった **Metarig** を削除(または非表示に)する
8. **MMDとRigifyアーマチュア** を両方選択する
9. **Integrate Armatures** ボタンを押す

#### RigifyアーマチュアをMMD互換化
1. 対象とする **Rigify armature** を選択する
2. 3D Viewport > Sidebar > MMD > **Append Operator** パネルを開く
3. **Convert to MMD compatible** ボタンを押す
4. **Apply MMD rest pose** ボタンを押す

#### Rigifyリグを解除

<img src="https://github.com/user-attachments/assets/3f7e00fa-c60d-40fc-950f-f25bbcc1acc0" alt="preview_derigger" width=50%>

Rigifyリグを解除してコントロールボーンを自動的に削除します (変形ボーンのみ残ります)。RigifyモデルをMMDに変換するときに便利です。

#### アーマチュアプロパティの制御
1. 対象とする **アーマチュア** を選択する
2. 3D Viewport > Sidebar > Item > **MMD Append Rigify** パネルを開く

![MMD Append Rigify Panel](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaMMDRigifyPanel.jpg)

| プロパティ | 値域 | 説明 |
|--|:--:|--|
| MMD-Rigify > Bind | 弱 0⇔1 強 | MMDボーンのRigifyボーン束縛強度 |
| MMD-Rigify > Eyes | MMD 0⇔1 Rigify | 目制御切替 |
| MMD-Rigify > Leg.L/R | MMD 0⇔1 Rigify | 足制御切替 |
| MMD-Rigify > Toe.L/R | MMD 0⇔1 Rigify | つま先制御切替 |
| IK-FK > Arm.L/R | IK 0⇔1 FK | 腕 IK-FK 制御切替 |
| IK-FK > Leg.L/R | IK 0⇔1 FK | 足 IK-FK 制御切替 |

### アセット検索
1. 3Dビューポート > サイドバー > Assets > **Append Asset Search** パネルを開く
2. **検索条件と検索結果** を使う

![アセット検索パネル](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaAssetSearchPanel.jpg)

#### 検索結果のアイコン
| アイコン | 状態 | 説明 | 保存パス [プリファレンス](#プリファレンス) |
|:--:|--|--|--|
| ⏳ | ダウンロード中 | アセットをダウンロードしています | Asset Cache Folder |
| ☆ | キャッシュ済 | アセットをダウンロードしキャッシュしました | Asset Cache Folder |
| ★ | 展開済 | アセットを展開しました (例. unzip, unrar). | Asset Extract Folder |

#### 非公式アセットの使い方
[利用可能なアセット一覧はこちら](/UuuNyaa/blender_mmd_assets/issues)
1. 3Dビューポート > サイドバー > Assets > **Append Assets Operator** パネルを開く
2. **▼ Debug** ペインを開く
3. **Query を `{'state': 'open', 'milestone': 1}`** に編集
4. **Update Assets JSON by query** ボタンを押す
5. **Reload Asset JSONs** ボタンを押す

![Append Assets Operator Panel](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaAssetOperatorPanel-use_unofficial_assets.jpg)

#### アセットブラウザー統合

1. 3Dビューポート > サイドバー > Assets > **Append Assets Operator** パネルを開く
2. **アセットライブラリに同期** ボタンを押す
3. アセットブラウザーを開き **MMD Append Assets** を選択する

<img src="https://github.com/user-attachments/assets/f8d3dfd7-1251-428a-98dc-5d46c5077078" alt="library" width=50%>

### Eeveeレンダーの設定
1. 3Dビューポート > サイドバー > MMD > **Append Operator** パネルを開く
2. **レンダーエンジンをEevee用に設定** ボタンを押す

<!--#### Eevee用シェーダー変換
1. 対象のメッシュを選択する
2. 3Dビューポート > サイドバー > MMD > **Append Operator** パネルを開く
3. **Convert Shaders for Eevee** ボタンを押す-->

### 照明の設定
1. プロパティ > ワールドプロパティ > **MMD Append Lighting** パネルを開く
2. **照明サムネイルアイコン** を選択する

#### 利用可能な照明
| <img alt="Left Accent" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_LEFT_ACCENT.png" width="128" height="128"> | <img alt="Double Side Accent" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_DOUBLE_SIDE_ACCENT.png" width="128" height="128"> | <img alt="God Ray" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_GOD_RAY.png" width="128" height="128"> | <img alt="Backlight" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_BACKLIGHT.png" width="128" height="128"> | <img alt="Shadowless" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_SHADOWLESS.png" width="128" height="128"> | <img alt="Light Probe Grid" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_LIGHT_PROBE_GRID.png" width="128" height="128"> |
|:--:|:--:|:--:|:--:|:--:|:--:|
| *Left Accent* / 左アクセント | *Double Side Accent* / 両サイドアクセント | *God Ray* / ゴッドレイ | *Backlight* / バックライト | *Shadowless* / 影なし | *Light Probe Grid* / ライトプローブグリッド |

### マテリアルの設定
1. プロパティ > マテリアルプロパティ > **MMD Append Material** パネルを開く
2. **マテリアルサムネイルアイコン** を選択する

| ![Example of Metal Noble and Gem](https://user-images.githubusercontent.com/70152495/117554687-29ed5480-b094-11eb-879a-62f6499cc44c.gif) |
|:--:|
| *貴金属と宝石の利用例* |

#### 利用可能なマテリアル
| ![MATERIAL_RESET](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_RESET.png) | ![Transparent](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_TRANSPARENT.png) |
|:--:|:--:|
| *Reset* / リセット | *Transparent* / 透明 |

| ![Eye Highlight](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_EYE_HIGHLIGHT.png) | ![Eye White](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_EYE_WHITE.png) | ![Eye Iris](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_EYE_IRIS.png) | ![Eye Lash](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_EYE_LASH.png) |
|:--:|:--:|:--:|:--:|
| *Eye Highlight* / ハイライト | *Eye White* / 白目 | *Eye Iris* / 虹彩 | *Eye Lash* / まつ毛 |

| ![Hair Matte](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_HAIR_MATTE.png) |
|:--:|
| *Hair Matte* / 髪 つや消し |

| ![Skin Mucosa](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_SKIN_MUCOSA.png) | ![Skin Bump](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_SKIN_BUMP.png) |
|:--:|:--:|
| *Skin Mucosa* / 粘膜 | *Skin Bump* / 肌 凹凸 |

| ![Fabric Cotton](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_COTTON.png) | ![Fabric Silk](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_SILK.png) | ![Fabric Bump](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_BUMP.png) | ![Fabric Wave](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_WAVE.png) | ![Fabric Knit](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_KNIT.png) | ![Fabric Leather](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_LEATHER.png) |
|:--:|:--:|:--:|:--:|:--:|:--:|
| *Fabric Cotton* / 綿 コットン | *Fabric Silk* / 絹 シルク | *Fabric Bump* / 布地 凹凸 | *Fabric Wave* / 布地 波形 | *Fabric Knit* / 編物 | *Fabric Leather* / 革 |

| ![Plastic Gloss](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_PLASTIC_GLOSS.png) | ![Plastic Gloss](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_PLASTIC_MATTE.png) | ![Plastic Emission](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_PLASTIC_EMISSION.png) | ![Plastic Bump](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_PLASTIC_BUMP.png) | ![Figure](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FIGURE.png) |
|:--:|:--:|:--:|:--:|:--:|
| *Plastic Gloss* / 樹脂 光沢 | *Plastic Matte* / 樹脂 つや消し | *Plastic Emission* / 樹脂 発光 | *Plastic Bump* / 樹脂 凹凸 | *Figure* / フィギュア |

| ![Metal Noble](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_METAL_NOBLE.png) | ![Metal Base](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_METAL_BASE.png) |
|:--:|:--:|
| *Metal Noble* / 貴金属 | *Metal Base* / 卑金属 |

| ![Stone Gem](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_STONE_GEM.png) |
|:--:|
| *Stone Gem* / 石 宝石 |

| ![Liquid Water](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_LIQUID_WATER.png) | ![Liquid Cloudy](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_LIQUID_CLOUDY.png) |
|:--:|:--:|
| *Liquid Water* / 水 | *Liquid Cloudy* / 液体 白濁 |

#### 芸術的マテリアル

| [![水彩画マテリアルの使い方](https://img.youtube.com/vi/UkefaCNpmeU/0.jpg)](https://youtu.be/UkefaCNpmeU) |
|:--:|
| *Watercolor material* / *水彩画マテリアル* |

| ![Artistic Watercolor](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_ARTISTIC_WATERCOLOR.png) |
|:--:|
| *Artistic Watercolor* / *表現手法 水彩画* |


### マテリアル調整器を設定する
| [![マテリアル調整機能の使い方](https://img.youtube.com/vi/LCd-8kv3utQ/0.jpg)](https://youtu.be/LCd-8kv3utQ) |
|:--:|
| *マテリアル調整機能の使い方* / *Material Adjust feature* |

1. プロパティ > マテリアルプロパティ > **MMD Append Material Adjuster** パネルを開く
2. **調整器**を選ぶ

![Append Material Adjuster Panel](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaMaterialAdjusterPanel.jpg)

プリンシプルBSDFから出力されているマテリアルでのみ使えます。

<!--#### Subsurface Adjuster
This adjuster uses Ambient Occlusion to apply a strong subsurface effect to thin areas of the mesh.

| Property | Description |
|:--:|:--:|
| Min | Specify the minimum Subsurface value |
| Max | Specify the maximum Subsurface value |
| Blood Color | Specify the Subsurface Color |-->

#### ウェット調整
頂点カラーを使用して潤いエフェクトを適用します。
頂点カラーの赤チャンネルが ウェット 0 ↔︎ 1 ドライに対応しています。つまりシアン (赤のRGBにおける反対色) が潤い度に対応します。
| !["Wet" vertex color](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaMaterialAdjuster-wet_adjuster-vertex_color.jpg) | ![Result](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaMaterialAdjuster-wet_adjuster-result.jpg) |
|:--:|:--:|
| "Wet" vertex color | Result |

複数の頂点カラーを切り替えることもできます。

| プロパティ | 説明 |
|:--:|:--:|
| スペキュラー | ベーススペキュラーを指定 |
| 粗さ | 粗さを指定 |

### 物理変換
| [![物理調整機能の使い方](https://img.youtube.com/vi/pRJNJDFSYfk/0.jpg)](https://youtu.be/pRJNJDFSYfk) |
|:--:|
| *How to use Physics Adjuster feature/物理調整機能の使い方* |

1. 3D Viewport > Sidebar > MMD > **Append Physics** パネルを開く
2. 変換する**剛体**を選ぶ<br>関連剛体を選択できます
3. 変形させる**メッシュ** を選択する
4. **リジッドボディをクロスに** ボタンを押す

### MMDヒューマノイドを生成

<img src="https://github.com/user-attachments/assets/124bb48f-2a6e-4754-bca5-fcc996183aa8" alt="rig_generator" width=50%>

MMD互換のリグを自動で簡単に生成できます。足IKや英語名も設定されます。

### ヒューマノイド名称変更

<img src="https://github.com/user-attachments/assets/4e381723-92a7-4d12-89ee-2ac385dec6b5" alt="renamer" width=25%>

MMDに対応するボーンを選択すると、MMD互換の名前に自動で変更できます。

### 体毛生成
| [![体毛生成機能の使い方](https://img.youtube.com/vi/sNPoXB1eVlQ/0.jpg)](https://youtu.be/sNPoXB1eVlQ) |
|:--:|
| *How to use Skin hair generate feature/体毛生成機能の使い方* |

1. 3Dビュー > 追加 > メッシュ > Appendその他 > **体毛** を選択してください

### プリファレンス
1. Blenderプリファレンスを開き、アドオンタブを選択する (***編集 > プリファレンス... > アドオン***)
2. アドオンダイアログの上部にある ***🔍 検索ボックスに "mmd"*** と入力する
3. ***Object: mmd_tools_append*** を開く

![プリファレンス](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/Preferences.jpg)

## 貢献方法
mmd_tools_appendはあなたの貢献が必要です！

- 機能/アセットの要望 (マテリアル, 照明, など)
- ドキュメントの作成 / 翻訳
- アセットの作成 (照明, マテリアル, アクセサリ, など)
- アセットの管理
- ソフトウェアの開発

もし、上記のいずれかに興味があれば[issues](/MMD-Blender/blender_mmd_tools_append/issues)からご連絡ください。

## クレジット
- 照明サムネイル画像は[ピアプロ・キャラクター・ライセンス](http://piapro.jp/license/pcl/summary)に基づいてクリプトン・フューチャー・メディア株式会社のキャラクター「初音ミク」を描いたものです。
- アセット検索パネル画像はmiHoYo Limitedのキャラクター「空」、「蛍」、「ウェンティ」、「フィッシュル」を描いたものです。
- リジッドボディ-クロス変換機能は[小威廉伯爵](https://github.com/958261649/Miku_Miku_Rig)によって開発されました。作者の許可を受けて移植されました。
- MMDヒューマノイド生成に内蔵されている足IK生成機能は[MMD Tools Helper (Hogarth-MMD)](https://github.com/Hogarth-MMD/mmd_tools_helper) (GPLv3) から移植されました。