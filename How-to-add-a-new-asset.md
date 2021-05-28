## Overview
You can register your models and other assets to be used by the Asset Search feature.
The procedure is shown below.

- [Create a issue](#create-a-issue)
- [Download the asset for debug](#download-the-issue-for-debug)
- [Debug the asset](#debug-the-asset)
- [Delete the asset for debug](#debug-the-asset-for-debug)

If you want to get all the assets that have not been debugged, see [All Assets Debugging](#all-assets-debugging).

### YouTube video available
| [![How to use Asset Search feature](https://img.youtube.com/vi/KYtEmL_sKm0/0.jpg)](https://youtu.be/KYtEmL_sKm0) |
|:--:|
| *How to use Asset Search feature* / *アセット検索機能の使い方* |

## Create a issue
1. ***Create a issue*** to https://github.com/UuuNyaa/blender_mmd_assets/issues
2. Write first name on the ***issue title***
3. Fill in the ***following sections***

### thumbnail_url
You **MUST** write in the following format
```
![thumbnail_url](https://thumnail.url/here.jpg)
```
Images can be pasted using the clipboard.

### source_url
You **MUST** write in the following format
<pre>
https://model/source/url
</pre>

### download_action
You **MUST** write in the following format

<pre><code>```python
get('https://model.url/here.zip')
```</code></pre>

#### Available actions
<table>
<thead>
<tr><th>Action</th><th>Arguments</th><th>Description</th>
</thead>
<tbody>
<tr><td>get</td><td>url</td><td>Specify the URL for download.</td>
<tr><td rowspan=2>tstorage</td><td>url</td><td>Specify the tstorage URL for download</td>
<tr><td>password</td><td>Specify the password for download.</td>
<tr><td>smutbase</td><td>url</td><td>Specify the SmutBase URL for download</td>
<tr><td rowspan=2>bowlroll</td><td>url</td><td>Specify the BowlRoll URL for download</td>
<tr><td>password</td><td>Specify the password for download.</td>
<tr><td>gdrive</td><td>url</td><td>Specify the Google Drive URL for download</td>
<tr><td rowspan=2>uploader</td><td>url</td><td>Specify the uploader.jp URL for download</td>
<tr><td>password</td><td>Specify the password for download.</td>
</tbody>
</table>


### import_action
You **MUST** write in the following format

<pre><code>```python
unzip(arguments); import_pmx('path/to.pmx',scale=0.08)
```</code></pre>

#### Available actions
<table>
<thead>
<tr><th>Action</th><th>Arguments</th><th>Description</th>
</thead>
<tbody>
<tr><td>link</td><td></td><td>Specify the extract destination filename.</td>
<tr><td rowspan=2>unzip</td><td>encoding</td><td>Specify the encoding of file names in the zip. <a href="https://docs.python.org/3.7/library/codecs.html#standard-encodings">Click here for Available encodings</a></td>
<tr><td>password</td><td>Specify the password for the zip.</td>
<tr><td>un7zip</td><td>password</td><td>Specify the password for the 7-zip.</td>
<tr><td>unrar</td><td>password</td><td>Specify the password for the RAR.</td>
<tr><td rowspan=2>import_pmx</td><td></td><td>Specify the path of the model file. Corresponding file formats are .pmd and .pmx .</td>
<tr><td>scale</td><td>Specify the import scale. If you are not sure, set it to 0.08.</td>
<tr><td rowspan=2>import_vmd</td><td></td><td>Specify the path of the model file. Corresponding file format is .vmd .</td>
<tr><td>scale</td><td>Specify the import scale. If you are not sure, set it to 0.08.</td>
<tr><td rowspan=2>import_vpd</td><td></td><td>Specify the path of the model file. Corresponding file format is .vpd .</td>
<tr><td>scale</td><td>Specify the import scale. If you are not sure, set it to 0.08.</td>
<tr><td rowspan=2>import_collections</td><td></td><td>Specify the path of the model file. Corresponding file format is .blend .</td>
<tr><td>collection_names</td><td>Specify the import collection names.</td>
<tr><td rowspan=2>import_world</td><td></td><td>Specify the path of the world file. Corresponding file format is .blend .</td>
<tr><td>world_name</td><td>Specify the import world name.</td>
<tr><td rowspan=2>delete_objects</td><td>prefix</td><td>Specify the prefix of delete target object. If you want to target Rigify widget objects, specify <code>'WGT-'</code>.</td>
<tr><td>suffix</td><td>Specify the suffix of delete target object.</td>
</tbody>
</table>

### aliases
You **MUST** write in the following format
```
| en | English name, alias1, alias2, ... |
|--|--|
| ja | Japanese name, alias1, alias2, ... |
```
Fill in English and Japanese as much as possible.
Use the [ISO 639-1 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) when appending in other languages.

### note
You should write in the following format
```
Birthday: January 1, Age: 99, Height: 1.000 m
and your favorite information
```

Height is a particularly important piece of information.
Use metric units for height.

## Download the issue for debug
1. Goto 3D Viewport > Sidebar > Assets > ***UuuNyaa Assets Operator*** Panel
2. Specify ***issue #***
3. Press ***Update Debug Asset JSON***
4. Press ***Reload Asset JSONs***

![UuuNyaa Assets Operator panel](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/wiki/images/UuuNyaaAssetOperatorPanel-fetch_an_asset_for_debug.jpg)

## Debug the asset
1. Goto 3D Viewport > Sidebar > Assets > ***UuuNyaa Asset Search*** Panel
2. ***Search*** target asset
3. ***Download*** target asset
4. ***Import*** target asset

![UuuNyaa Asset Search panel](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/wiki/images/UuuNyaaAssetSearchPanel.jpg)

If an error occurs, return to [Create a issue](#create-a-issue).

## Delete the asset for debug
1. Goto 3D Viewport > Sidebar > Assets > ***UuuNyaa Assets Operator*** Panel
2. Press ***Delete Debug Asset JSON***

![UuuNyaa Asset Search panel](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/wiki/images/UuuNyaaAssetOperatorPanel-delete_debug_asset_json.jpg)

## Open to the public
1. Make the issue belong to the ***[Public Assets](https://github.com/UuuNyaa/blender_mmd_assets/milestone/1)*** milestone
2. Give the issue the ***"Official"*** label<br>If the model is officially distributed

To retrieve assets that are not labeled "Official", see "All Assets Debugging".

# All Assets Debugging
For debugging purposes, you can update with any filter condition in UuuNyaa Asset Operator panel.
1. Goto 3D Viewport > Sidebar > Assets > ***UuuNyaa Assets Operator*** Panel
2. Specify ***Query***
3. Press ***Update Assets JSON***

![UuuNyaa Asset Search panel](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/wiki/images/UuuNyaaAssetOperatorPanel-update_assets_json_for_debug.jpg)

### Query Examples
| Query | Assets to be retrieved |
|--|--|
| `{'state': 'open', 'milestone': 1, 'labels': 'Official'}` | **Default**: Official debugged assets. |
| `{'state': 'open', 'milestone': 1}` | **Recommended**: Debugged assets. |
| `{'state': 'open'}` | **May crash**: Not debugged assets. |
| `{}` | **⚠** ALL assets. **⚠** |

## Security considerations
As you can see, you can write code for a subset language of Python in [download_action](#download_action) and [import_action](#import_action).
I strictly [limit the statements](https://github.com/UuuNyaa/blender_mmd_uuunyaa_tools/blob/main/mmd_uuunyaa_tools/asset_search/assets.py#L254) that can be executed.
If you find a bug, please report it via the [issues](/UuuNyaa/blender_mmd_uuunyaa_tools/issues).