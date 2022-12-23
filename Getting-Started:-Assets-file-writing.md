## Note: this documentation applies to AT3 which hasn't been released yet. Make sure to read `Getting Started: Assets file reading` first.

Any code shown here is subject to change.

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

Now it's time to save the asset into the assets file, then to save the assets file. To do this, we first need to make a list of `AssetsReplacer`s. Replacers are objects that tell AssetsTools.NET what assets to update and how. For example, one replacer is `AssetsRemover` which, as you can guess, removes an asset from an assets file. In our case, we want to modify an existing asset from memory (as opposed to , so we'll use `AssetsReplacerFromMemory`.

```cs
var replacers = new List<AssetsReplacer>();

var goBase = manager.GetBaseField(afileInst, goInfo);
goBase["m_Name"].AsString = "New GameObject Name";

replacers.Add(new AssetsReplacerFromMemory(afileInst.file, goInfo, goBase));
```

The constructor for `AssetsReplacerFromMemory` tells AssetsTools.NET to copy the information from goInfo and use the updated fields from goBase.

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

It is not mandatory to set every field of an object create with `ValueBuilder`. `ValueBuilder` initializes all fields to 0 or empty string depending on the type. In the above example, we could delete the line setting m_FileID and it would work the same.

## Adding new assets to assets files

Adding new assets is roughly the same. `ValueBuilder` can also create entire new assets instead of just array items.

```cs
var textAssetClassId = (int)AssetClassID.TextAsset;
var templateField = new AssetTypeTemplateField();

// if from a bundle, prefer using the bundle's type tree for the template
if (afile.Metadata.TypeTreeEnabled)
{
    var typeTreeType = AssetHelper.FindTypeTreeTypeByID(afile.Metadata, textAssetClassId);
    templateField.FromTypeTree(typeTreeType);
}
else
{
    var cldbType = AssetHelper.FindAssetClassByID(am.classDatabase, textAssetClassId);
    templateField.FromClassDatabase(am.classDatabase, cldbType);
}

var newBaseField = ValueBuilder.DefaultValueFieldFromTemplate(templateField);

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

todo