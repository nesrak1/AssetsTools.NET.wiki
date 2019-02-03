The asset helper has a few miscellaneous functions that might be useful.
## `FindAssetClassByID`/`FindAssetClassByName`
Not really needed anymore, but can help you get a class by id or name. This would be useful if type IDs were changing, but Unity probably wouldn't do that for backwards compatibility. For example, instead of checking if an ID was `== 0x01` (a GameObject), you would use `FindAssetClassByName` would allow you to get the class database. Usually only needed for `FromClassDatabase` which the asset manager uses already.
## `GetAssetNameFast`
Gets a name from an asset quicker by using manual binary reading instead of loading a type instance. Doesn't work on shaders yet.
## `GetAssetsOfType`
Gets a list of assets of the type. Useful for searching for a specific thing. For example, searching for all GameObjects for one of a specific name.