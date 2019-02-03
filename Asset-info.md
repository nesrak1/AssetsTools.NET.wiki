In an assets file, an info explains data about an asset file. Most of the time, `AssetFileInfoEx` will be used.

# Notable fields:
## `absoluteFilePos`/`curFileSize`
Position and size in assets file. File pos is useful for input into the `AssetTypeInstance` which is already handled by the `AssetsHelper`.
## `curFileType`/`curFileTypeOrIndex`
Holds the type. `curFileType` can be used to determine the type of the asset. `MonoBehaviour`s will be listed as 0x72. To get the MonoBehaviour type info, you'll need to use `curFileTypeOrIndex` as an index into the asset file's type info (`assetsFile.typeTree.pTypes_Unity5[index]`), then get its `scriptIndex`.
## `index`
The asset's "path ID" (as shown in UABE).
## `name`
This doesn't work right now. Instead, use `AssetHelper.GetAssetNameFast()`.