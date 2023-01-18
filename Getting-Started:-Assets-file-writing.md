## Note: this documentation applies to AT3 which hasn't been released yet.

Any code shown here is subject to change. Make sure to read `Getting Started: Assets file reading` first.

There are many different ways to modify an assets file. We'll start with modifying a field of a single asset. Let's say we have a GameObject like this:

```
GameObject Base
 vector m_Component
  Array Array (2 items)
   int size = 2
   [0]
    ComponentPair data
     PPtr<Component> component
      int m_FileID = 0
      SInt64 m_PathID = 123
   [1]
    ComponentPair data
     PPtr<Component> component
      int m_FileID = 0
      SInt64 m_PathID = 234
 unsigned int m_Layer = 0
 string m_Name = "Example GameObject"
 UInt16 m_Tag = 0
 bool m_IsActive = true
```

### Basic writing

We'll start off simple with a single field change. We can change `m_Name` like so:

```cs
var goBase = manager.GetBaseField(afileInst, goInfo);
goBase["m_Name"].AsString = "New GameObject Name";
```

That's all it takes to replace a field. Again, make sure you use the correct AsXXX property for the type.

Now it's time to save the asset into the assets file, then to save the assets file. To do this, we first need to make a list of `AssetsReplacer`s. Replacers are objects that tell AssetsTools.NET what assets to update and how. For example, one replacer is `AssetsRemover` which, as you can guess, removes an asset from an assets file. In our case, we want to modify an existing asset from memory, so we'll use `AssetsReplacerFromMemory`.

```cs
var replacers = new List<AssetsReplacer>();

var goBase = manager.GetBaseField(afileInst, goInfo);
goBase["m_Name"].AsString = "New GameObject Name";

replacers.Add(new AssetsReplacerFromMemory(afileInst.file, goInfo, goBase));
```

The constructor for `AssetsReplacerFromMemory` tells AssetsTools.NET to copy the information from `goInfo` and use the updated fields from `goBase`.

Now we can save the assets file with changes from the replacers list.

```cs
using (AssetsFileWriter writer = new AssetsFileWriter("sharedassets0.assets.mod"))
{
    afile.Write(writer, 0, replacers);
}
```

Make sure that you save with a different filename than the file currently open. AssetsTools.NET copies unmodified assets from the original file and writing is not possible when the original file is already open for reading.

## Adding to arrays in assets

Adding new array items can be made easy with `ValueBuilder`. Here's an example of adding new components to the `m_Component` array.

```cs
var m_Component = goBase["m_Component.Array"];
// create the new array item with the type of this array
var newArrayItem = ValueBuilder.DefaultValueFieldFromArrayTemplate(m_Component);
// fill in the fields
newArrayItem["component.m_FileID"].AsInt = 0;
newArrayItem["component.m_PathID"].AsLong = 345;
// add new item into m_Component
m_Component.Children.Add(newArrayItem);
```

It is not mandatory to set every field of an object created with `ValueBuilder`. `ValueBuilder` initializes all fields to 0 or empty string depending on the type. In the above example, we could delete the line setting m_FileID and it would work the same.

## Adding new assets to assets files

Adding new assets is roughly the same. `ValueBuilder` can also create entire new assets instead of just array items. A shortcut with ValueBuilder is `manager.CreateValueBaseField` which lets you skip making the template field.

```cs
var textAssetClassId = (int)AssetClassID.TextAsset;
var newBaseField = manager.CreateValueBaseField(afileInst, textAssetClassId);

// set fields
newBaseField["m_Name"].AsString = "interesting_textasset";
newBaseField["m_Script"].AsString = "interesting text";

// write asset
var newPathId = 12345L;
reps.Add(new AssetsReplacerFromMemory(0, newPathId, textAssetClassId, 0xffff, newBaseField.WriteToByteArray()));
```

You might notice we use a different constructor for `AssetsReplacerFromMemory` here. Because we don't have an info to copy from, we need to put everything in ourselves. Here's what those parameters represent:

* `0`: File ID. You can leave this at 0. Originally it was intended in case you wanted to write multiple assets files with one replacers list. I expect to remove this before v3 release.
* `newPathId`: Path ID. Pick any path ID that currently isn't being used (including the new ones in your replacer list). In level files, all path IDs need to be consecutive. For bundles, any random path ID is probably fine.
* `textAssetClassId`: The class/type ID of the new asset.
* `0xffff`: The mono script index. This is a lookup into the `afile.Metadata.ScriptTypes`. If your asset is not a MonoBehaviour, leave this at 0xffff.
* `newBaseField.WriteToByteArray()`: The bytes for this asset.

## Adding new MonoBehaviour assets

MonoBehaviours are a complicated issue. To add them depends on if your game is before Unity 5.5 or at/after and whether the script is being used in this file yet.

### Adding MonoBehaviours U5.5+ (when a MonoBehaviour of the same class exists in file)

If a MonoBehaviour of the same class exists already, you're a bit in luck. You can find the script index you want by looking in `metadata.ScriptTypes` or by using the helper method `AssetHelper.GetAssetsFileScriptInfos`. Whatever the index into that list is, that will be your script index. You'll also need to set the MonoBehaviour's `m_Script` field to the pointer to the MonoScript.

If you don't have a full type tree enabled, you'll need to manually call your temp generator for the template fields for your new MonoBehaviour. Here's some basic code to find a class called "Test123" and create a new MonoBehaviour of it.

```cs
var monoBehaviourClassId = (int)AssetClassID.MonoBehaviour;

var scriptTypeInfos = AssetHelper.GetAssetsFileScriptInfos(manager, afileInst);
var testScriptIndex = (ushort)scriptTypeInfos.FindIndex(s => s.className == "Test123");
var testMonoScriptPPtr = afile.ScriptTypes[testScriptIndex];
    
var newBaseField = manager.CreateValueBaseField(afileInst, monoBehaviourClassId, testScriptIndex);

newBaseField["m_Script.m_FileID"].AsInt = testMonoScriptPPtr.FileId;
newBaseField["m_Script.m_PathID"].AsLong = testMonoScriptPPtr.PathId;

// ...

reps.Add(new AssetsReplacerFromMemory(0, newPathId, monoBehaviourClassId, testScriptIndex, newBaseField.WriteToByteArray()));
```

### Adding MonoBehaviours U5.5+ (when a MonoBehaviour of the same class doesn't exist in file)

If a MonoBehaviour of the same class is not in the file you're editing, you'll have to add it (and this is not very easy).

If the script was originally in the game and the file is not from a standalone bundle, you can find the MonoScript you want to reference in the globalgamemanagers file. You'll need to manually iterate through the MonoScript assets to find the one that matches the class name and namespace and whatnot that you want. Take note of its path id. To find the relative file id to globalgamemanagers, check `afile.Metadata.Externals` for the index and add one. For example, if globalgamemanagers is the second external (`afile.Metadata.Externals[1]`) then its file id is 2. With those two values in mind, create a new entry in `afile.Metadata.ScriptTypes` with a new AssetPPtr with the file id and path id you just found. Then, do the previous method with the script index being the index into the ScriptTypes list.

If you want to add into a standalone bundle, you'll also need to make the additional step of creating the MonoScript. To do this, you need to fill out all the fields in it including the hash, which I do not yet know how to generate. Your best bet is to copy it from another MonoScript in a different bundle/globalgamemanagers.