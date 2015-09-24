Assets folder organization
==========================

A clear structure/tree should be kept in order to avoid conflicts and reach some standarization.

We propose the following general tree:

```
+Assets
|--- Plugins
|--- Scenes
|--- Scripts
|--- Standard Assets
|--- Units
```

Where:

* `Plugins`: Contains .NET DLLs libraries
* `Scenes`: Unity 3D scene assets
* `Scripts`: All C# code structured in subdirectories acording to each function/namespace
* `Standard Assets`: Artwork, materials, textures... Organized in subfolders
* `Units`: JSON files describing all unit types

Groups should talk among them and within themselves to organize subfolders on each of this general folder. Those decisions should be written below.

### Scripts
```
+Assets
| ...
|--- Scripts
     |--- Storage
     |--- Utils
| ...
```

Where:

* `Storage`: Contains Unit loaders and stores its information
* `Utils`: Wide variaty of auxiliary classes