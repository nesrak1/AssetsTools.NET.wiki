## Note: this documentation applies to AT3 which hasn't been released yet.

Let's say you've written code to modify the assets file in a bundle and want to insert the changes back into a bundle. There are two options: either to use `BundleReplacerFromAssets` or `BundleReplacerFromMemory`. If you use the FromAssets version, you can skip writing to a `MemoryStream`.

Example to add a string to the end of every TextAsset's name (this is pretty worthless but makes for an easy example).

```cs
using AssetsTools.NET;
using AssetsTools.NET.Extra;

void PatchBundle(string filePath)
{
    var manager = new AssetsManager();

    var bunInst = manager.LoadBundleFile(args[0], true);
    var bun = bunInst.file;
    var afileInst = manager.LoadAssetsFileFromBundle(bunInst, 0, false);
    var afile = afileInst.file;

    var bundleReplacers = new List<BundleReplacer>();
    var assetsReplacers = new List<AssetsReplacer>();

    foreach (var texInfo in afile.GetAssetsOfType(AssetClassID.TextAsset))
    {
        var texBase = manager.GetBaseField(afileInst, texInfo);
        texBase["m_Name"].AsString += " abcdefg";
        assetsReplacers.Add(new AssetsReplacerFromMemory(afile, texInfo, texBase));
    }

    bundleReplacers.Add(new BundleReplacerFromAssets(afileInst.name, null, afile, assetsReplacers));

    using (AssetsFileWriter writer = new AssetsFileWriter(args[0] + ".mod"))
    {
        bun.Write(writer, bundleReplacers);
    }
}

if (args.Length < 1)
{
    Console.WriteLine("need a file argument");
    return;
}

PatchBundle(args[0]);
```

Looking at the code closer:

```cs
var manager = new AssetsManager();

var bunInst = manager.LoadBundleFile(args[0], true);
var bun = bunInst.file;
var afileInst = manager.LoadAssetsFileFromBundle(bunInst, 0, false);
var afile = afileInst.file;

var bundleReplacers = new List<BundleReplacer>();
var assetsReplacers = new List<AssetsReplacer>();
```

This is the usual setup, except we now have two lists of replacers: one for bundles and one for assets files.

```cs
foreach (var texInfo in afile.GetAssetsOfType(AssetClassID.TextAsset))
{
    var texBase = manager.GetBaseField(afileInst, texInfo);
    texBase["m_Name"].AsString += " abcdefg";
    assetsReplacers.Add(new AssetsReplacerFromMemory(afile, texInfo, texBase));
}
```

This is some pretty basic editing code that adds onto a string field.

```cs
bundleReplacers.Add(new BundleReplacerFromAssets(afileInst.name, null, afile, assetsReplacers));
```

Now we add two the bundle replacers with our AssetsFile. The first parameter represents the original name (i.e. which file we should be updating.) The second parameter is what we should rename it to. Setting it to the same name or null will keep it the same name. The third parameter is the assets file and the fourth is the replacers list. Because we pass the replacers list in here, there's no need to write the assets file to memory first.

```cs
using (AssetsFileWriter writer = new AssetsFileWriter(args[0] + ".mod"))
{
    bun.Write(writer, bundleReplacers);
}
```

Here we write the bundle with the changes made in the replacers to file. Pretty easy.

---

If you wanted to write to file first for whatever reason (maybe the file is very large), you can do that as well.

```cs
var tmpFileName = args[0] + ".tmp";

using (AssetsFileWriter writer = new AssetsFileWriter(tmpFileName))
{
    afile.Write(writer, 0, replacers);
}

bundleReplacers.Add(new BundleReplacerFromStream(afileInst.name, null, true, File.OpenRead(tmpFileName), 0, -1));

using (AssetsFileWriter writer = new AssetsFileWriter(args[0] + ".mod"))
{
    bun.Write(writer, bundleReplacers);
}
```

The arguments are a bit different for FromStream (FromMemory is very similar too). The third argument should be true for any serialized (assets) files. Since we are importing an assets file, this should be true. The fourth argument is the stream to read from. The fifth and sixth arguments are the start position in the file and the size. The size is set to -1 here to read the entire file.

## Compressing the bundle

When you write a bundle, it will be uncompressed. You can compress the bundle after writing it to disk or memory. If the bundle is large, I suggest writing it to file first, reopening it, then packing it.

```cs
// ...

using (AssetsFileWriter writer = new AssetsFileWriter(args[0] + ".mod.uncompressed"))
{
    bun.Write(writer, bundleReplacers);
}

var newUncompressedBundle = new AssetBundleFile();
newUncompressedBundle.Read(new AssetsFileReader(File.OpenRead(args[0] + ".mod.uncompressed")));

using (AssetsFileWriter writer = new AssetsFileWriter(args[0] + ".mod.compressed"))
{
    newUncompressedBundle.Pack(newUncompressedBundle.Reader, writer, AssetBundleCompressionType.LZ4);
}

newUncompressedBundle.Close();
```