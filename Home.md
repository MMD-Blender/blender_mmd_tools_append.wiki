# Welcome to the mmd_tools_append wiki!
**[日本語ページはこちら！](./Home.ja)**

mmd_tools_append is a blender addon for adjust scenes, models and materials in concert with [MMD Tools](https://mmd-blender.fandom.com/wiki/MMD_Tools).

## Installation

### Download
Download mmd_tools_append from [the github release page](https://github.com/MMD-Blender/blender_mmd_tools_append/releases)
 - https://github.com/MMD-Blender/blender_mmd_tools_append/releases

### Installing the Addon
Only one version of the addon should be installed at a time. If you are updating the addon to a new version, the previous version must be first uninstalled.

The easiest way to install the mmd_tools_append is to do so through directly through Blender:

1. Open the Blender User Preferences menu and select the Add-ons tab (***Edit > Preferences... > Add-ons***)
2. Click the ***Install...*** button at the top of the Add-ons menu. This will open a file menu where you can select the mmd_tools_append addon .zip file.
3. After installing the addon .zip file, Blender will filter the addons list to only show the mmd_tools_append addon. ***Click the checkbox*** next to the title to enable the addon.
4. ***Restart Blender***. A Blender restart is maybe required to complete the installation.

![Install video](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/install.gif)

### Requirements
 - Blender **4.2 LTS** or later
 - blender_mmd_tools **v4.2.1** or later

#### (Optional) Rigify add-on
If you want to use [MMD Rigify Integration](#mmd-rigify-integration) feature.
1. Open Blender and go to **Preferences** then the **Add-ons** tab.
2. Click **Rigging** then **Rigify** to enable the script.

#### (Optional) 7-zip or p7zip-full
If you want to extract 7-zip archives in [Asset search](#asset-search) feature.
| OS | Installation instructions |
|--|--|
| Windows | https://www.newsgroupreviews.com/7-zip-installation.html<br>Then add to the PATH, and then reboot the OS. |
| Linux | Run command `sudo {apt,yum,dnf,snap} install p7zip-full` |
| macOS | Run command `{sudo port,brew} install p7zip` |

#### (Optional) WinRAR or unrar
If you want to extract RAR archives in [Asset search](#asset-search) feature.
| OS | Installation instructions |
|--|--|
| Windows | https://www.newsgroupreviews.com/winrar-installation.html<br>Then [add to the PATH](https://www.sqlshack.com/compress-and-split-sql-database-backups-using-winrar/), and then reboot the OS. |
| Linux | Run command `sudo {apt,yum,dnf,snap} install unrar` |
| macOS | Run command `{sudo port,brew} install unar` |

## Usage
### YouTube video available
| [![How to use MMD UuuNyaa Tools](https://img.youtube.com/vi/QJqfsohDzPs/0.jpg)](https://youtu.be/QJqfsohDzPs) |
|:--:|
| *How to use MMD UuuNyaa Tools* / *MMD UuuNyaa Toolsの使い方* |

### MMD Rigify Integration
| [![How to use MMD UuuNyaa Tools's MMD Rigify integration feature](https://img.youtube.com/vi/av9rYRu0F8c/0.jpg)](https://youtu.be/av9rYRu0F8c) |
|:--:|
| *MMD Rigify integration feature* / *MMD Rigify統合機能の使い方* |

#### Convert a MMD armature to Rigify compatible
1. Select a target **MMD armature**
2. Goto 3D Viewport > Sidebar > MMD > **Append Operator** Panel
3. Press **Add Metarig**
    * check the **Clean Koikatsu Armature** if you want to use koikatsu export models [#23](/MMD-Blender/blender_mmd_tools_append/issues/23#issuecomment-840535061)
4. Select the **Metarig** that was added
5. Goto Properties > Object Data Properties > **Rigify Buttons** Panel
6. Press **Generate Rig**
7. Remove (or Hide) unnecessary **Metarig**
8. Select the **MMD and Rigify armatures**
9. Press **Integrate Armatures**

#### Convert a Rigify armature to MMD compatible
1. Select a target **Rigify armature**
2. Goto 3D Viewport > Sidebar > MMD > **Append Operator** Panel
3. Press **Convert to MMD compatible**
4. Press **Apply MMD rest pose**

#### Rigify de-rigger

<img src="https://github.com/user-attachments/assets/3f7e00fa-c60d-40fc-950f-f25bbcc1acc0" alt="preview_derigger" width=50%>

You can de-rig Rigify to remove control bones automatically (only DEF- bones will remain.) This will come in handy when converting Rigify models to MMD.

#### Control the armature properties
1. Select a target **Armature**
2. Goto 3D Viewport > Sidebar > Item > **MMD Append Rigify** Panel

![MMD Append Rigify Panel](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaMMDRigifyPanel.jpg)

| Property | Range | Description |
|--|:--:|--|
| MMD-Rigify > Bind | Weak 0⇔1 Strong | The binding strength of MMD bones to Rigify bones |
| MMD-Rigify > Eyes | MMD 0⇔1 Rigify | Eyes control switch |
| MMD-Rigify > Leg.L/R | MMD 0⇔1 Rigify | Legs control switch |
| MMD-Rigify > Toe.L/R | MMD 0⇔1 Rigify | Toes control switch |
| IK-FK > Arm.L/R | IK 0⇔1 FK | Arms IK-FK control switch |
| IK-FK > Leg.L/R | IK 0⇔1 FK | Legs IK-FK control switch |

### Asset search
1. Goto 3D Viewport > Sidebar > Assets > **Append Asset Search** Panel
2. Use **Query and Results**

![Append Asset Search Panel](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaAssetSearchPanel.jpg)

#### Icons in the search results
| Icon | State | Description | Storage path in [Preferences](#Preferences) |
|:--:|--|--|--|
| ⏳ | Downloading | The asset is downloading | Asset Cache Folder |
| ☆ | Cached | The asset has been downloaded and is being cached | Asset Cache Folder |
| ★ | Extracted | The asset is unpacked (eg. unzip, unrar). | Asset Extract Folder |

#### How to use unofficial assets
[Click here for the list of available assets](/MMD-Blender/blender_mmd_assets/issues).
1. Goto 3D Viewport > Sidebar > Assets > **Append Assets Operator** Panel
2. Open **▼ Debug** pane
3. Edit **Query to `{'state': 'open', 'milestone': 1}`**
4. Press **Update Assets JSON by query**
5. Press **Reload Asset JSONs**

![Append Assets Operator Panel](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaAssetOperatorPanel-use_unofficial_assets.jpg)

#### Asset Browser integration

1. Goto 3D Viewport > Sidebar > Assets > **Append Assets Operator** Panel
2. Press **Sync to Asset Library**
3. Open Asset Browser and select **MMD Append Assets**

<img src="https://github.com/user-attachments/assets/f8d3dfd7-1251-428a-98dc-5d46c5077078" alt="library" width=50%>

### Setup Eevee render
1. Goto 3D Viewport > Sidebar > MMD > **Append Operator** Panel
2. Press **Setup Render Engine for Eevee**

<!--### Convert shaders for Eevee
1. Select target mesh
2. Goto 3D Viewport > Sidebar > MMD > **Append Operator** Panel
3. Press **Convert Shaders for Eevee**-->

### Setup ligihting
1. Goto Properties > World Properties > **MMD Append Lighting** Panel
2. Choose **lighting thumbnail icon**

#### Available lighting presets
| <img alt="Left Accent" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_LEFT_ACCENT.png" width="128" height="128"> | <img alt="Double Side Accent" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_DOUBLE_SIDE_ACCENT.png" width="128" height="128"> | <img alt="God Ray" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_GOD_RAY.png" width="128" height="128"> | <img alt="Backlight" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_BACKLIGHT.png" width="128" height="128"> | <img alt="Shadowless" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_SHADOWLESS.png" width="128" height="128"> | <img alt="Light Probe Grid" src="https://media.githubusercontent.com/media/MMD-Blender/blender_mmd_tools_append/main/mmd_tools_append/thumbnails/LIGHTING_LIGHT_PROBE_GRID.png" width="128" height="128"> |
|:--:|:--:|:--:|:--:|:--:|:--:|
| *Left Accent* | *Double Side Accent* | *God Ray* | *Backlight* | *Shadowless* | *Light Probe Grid* |

### Setup materials
1. Goto Properties > Material Properties > **MMD Append Material** Panel
2. Choose **material thumbnail icon**

| ![Example of Metal Noble and Gem](https://user-images.githubusercontent.com/70152495/117554687-29ed5480-b094-11eb-879a-62f6499cc44c.gif) |
|:--:|
| *Example of Metal Noble and Gem* |

#### Available material presets
| ![MATERIAL_RESET](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_RESET.png) | ![Transparent](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_TRANSPARENT.png) |
|:--:|:--:|
| *Reset* | *Transparent* |

| ![Eye Highlight](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_EYE_HIGHLIGHT.png) | ![Eye White](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_EYE_WHITE.png) | ![Eye Iris](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_EYE_IRIS.png) | ![Eye Lash](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_EYE_LASH.png) |
|:--:|:--:|:--:|:--:|
| *Eye Highlight* | *Eye White* | *Eye Iris* | *Eye Lash* |

| ![Hair Matte](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_HAIR_MATTE.png) |
|:--:|
| *Hair Matte* |

| ![Skin Mucosa](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_SKIN_MUCOSA.png) | ![Skin Bump](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_SKIN_BUMP.png) |
|:--:|:--:|
| *Skin Mucosa* | *Skin Bump* |

| ![Fabric Cotton](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_COTTON.png) | ![Fabric Silk](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_SILK.png) | ![Fabric Bump](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_BUMP.png) | ![Fabric Wave](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_WAVE.png) | ![Fabric Knit](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_KNIT.png) | ![Fabric Leather](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FABRIC_LEATHER.png) |
|:--:|:--:|:--:|:--:|:--:|:--:|
| *Fabric Cotton* | *Fabric Silk* | *Fabric Bump* | *Fabric Wave* | *Fabric Knit* | *Fabric Leather* |

| ![Plastic Gloss](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_PLASTIC_GLOSS.png) | ![Plastic Gloss](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_PLASTIC_MATTE.png) | ![Plastic Emission](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_PLASTIC_EMISSION.png) | ![Plastic Bump](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_PLASTIC_BUMP.png) | ![Figure](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_FIGURE.png) |
|:--:|:--:|:--:|:--:|:--:|
| *Plastic Gloss* | *Plastic Matte* | *Plastic Emission* | *Plastic Bump* | *Figure* |

| ![Metal Noble](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_METAL_NOBLE.png) | ![Metal Base](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_METAL_BASE.png) |
|:--:|:--:|
| *Metal Noble* | *Metal Base* |

| ![Stone Gem](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_STONE_GEM.png) |
|:--:|
| *Stone Gem* |

| ![Liquid Water](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_LIQUID_WATER.png) | ![Liquid Cloudy](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_LIQUID_CLOUDY.png) |
|:--:|:--:|
| *Liquid Water* | *Liquid Cloudy* |

#### Artistic materials

| [![How to use Watercolor material](https://img.youtube.com/vi/UkefaCNpmeU/0.jpg)](https://youtu.be/UkefaCNpmeU) |
|:--:|
| *Watercolor material* / *水彩画マテリアル* |

| ![Artistic Watercolor](https://github.com/MMD-Blender/blender_mmd_tools_append/blob/main/mmd_tools_append/thumbnails/MATERIAL_ARTISTIC_WATERCOLOR.png) |
|:--:|
| *Artistic Watercolor* |


### Setup material adjuster
| [![How to use Material Adjust feature](https://img.youtube.com/vi/LCd-8kv3utQ/0.jpg)](https://youtu.be/LCd-8kv3utQ) |
|:--:|
| *Material Adjust feature* / *マテリアル調整機能の使い方* |

1. Goto Properties > Material Properties > **MMD Append Material Adjuster** Panel
2. Choose **Adjuster**

![Append Material Adjuster Panel](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaMaterialAdjusterPanel.jpg)

This feature only supports materials that are output from a Principled BSDF.

<!--#### Subsurface Adjuster
This adjuster uses Ambient Occlusion to apply a strong subsurface effect to thin areas of the mesh.

| Property | Description |
|:--:|:--:|
| Min | Specify the minimum Subsurface value |
| Max | Specify the maximum Subsurface value |
| Blood Color | Specify the Subsurface Color |-->

#### Wet Adjuster
This adjuster uses vertex color to apply a wetting effect.
The red channel of the vertex color corresponds to the wet 0 ⇔ 1 dry state. This means cyan (opposite color of red in RGB) represents wetness.
| !["Wet" vertex color](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaMaterialAdjuster-wet_adjuster-vertex_color.jpg) | ![Result](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/UuuNyaaMaterialAdjuster-wet_adjuster-result.jpg) |
|:--:|:--:|
| "Wet" vertex color | Result |

You can also switch between multiple vertex colors.

| Property | Description |
|:--:|:--:|
| Specular | Specify the base Specular |
| Roughness | Specify the base Roughness |

### Physics Converter
| [![How to use Physics Adjuster feature](https://img.youtube.com/vi/pRJNJDFSYfk/0.jpg)](https://youtu.be/pRJNJDFSYfk) |
|:--:|
| *How to use Physics Adjuster feature/物理調整機能の使い方* |

1. Goto 3D Viewport > Sidebar > MMD > **Append Physics** Panel
2. Select **rigid bodies** to be converted<br>You can select the related rigid bodies
3. Select **a mesh** to be deformed
4. Press **Rigid Body to Cloth**

### MMD Humanoid rig generator

<img src="https://github.com/user-attachments/assets/124bb48f-2a6e-4754-bca5-fcc996183aa8" alt="rig_generator" width=50%>

Automatically generate an MMD compatible rig in one-click, complete with leg IK and English names.

### Humanoid Renamer

<img src="https://github.com/user-attachments/assets/4e381723-92a7-4d12-89ee-2ac385dec6b5" alt="renamer" width=25%>

Select bones that correspond to MMD, and the tool will automatically rename the bones to MMD-compatible names.

### Generate Skin Hair
| [![How to use Skin hair generate feature](https://img.youtube.com/vi/sNPoXB1eVlQ/0.jpg)](https://youtu.be/sNPoXB1eVlQ) |
|:--:|
| *How to use Skin hair generate feature/体毛生成機能の使い方* |

1. Select 3D View > Add > Mesh > Append Extras > **Skin Hair**

### Preferences
1. Open the Blender User Preferences menu and select the Add-ons tab (***Edit > Preferences... > Add-ons***)
2. Type ***"mmd" to 🔍 search box*** at the top of the Add-ons menu.
3. Open the ***MMD Tools Append***

![Preferences](https://github.com/MMD-Blender/blender_mmd_tools_append/wiki/images/Preferences.jpg)

## Contribution
mmd_tools_append needs your contribution!

- Feature/Asset requests (material, lighting, etc)
- Document writing / translation
- Asset creation (lighting, materials, accessories, etc)
- Asset maintenance
- Software development

If you are interested in any of the above, please contact me via the [issues](/MMD-Blender/blender_mmd_tools_append/issues).

## Credits
- Lighting thumbnail images depict the character "Hatsune Miku" of Crypton Future Media, Inc. under the [Piapro Character License](http://piapro.jp/license/pcl/summary).
- Append Asset Search Panel image depict the character "Aether", "Lumine", "Venti", "Fischl" of miHoYo Limited.
- Rigid body Physics to Cloth Physics feature is the work of [小威廉伯爵](https://github.com/958261649/Miku_Miku_Rig). It was ported with his permission.
- Leg IK maker in MMD Humanoid Generator was ported from [MMD Tools Helper (by Hogarth-MMD)](https://github.com/Hogarth-MMD/mmd_tools_helper) (GPLv3).