A more fledgling feature of this plugin is the ability to modify the scenes of rhythm games, a feature dubbed "scene mods". Scene mods can be used to move game objects around, change the tint color of sprite renderers, etc. Scene mods are described using JSON.

To start, you will need your JSON file in the proper location as described by [[Getting Started|Getting Started#Folder Structure]].
```
root/
└── resources/
    ├── textures/
    └── scenes/
        └── Bbot.json
```

Then, in your scene mod file, you will need to follow the proper scene mod syntax to select then modify gameObjects. A scene mod file might look as follows:
```js
{
  "parent_object/child_object": {
    "!Transform": {
      "LocalPosition": {
        "x": 0.0 // new X-coordinate position
        // other coordinate positions unmodified
      }
    },
    "grandchild_object": {
      "!SpriteRenderer": {
        "Color": {
          // makes it magenta
          "r": 1.0,
          "g": 0.0,
          "b": 1.0
        }
      }
    }
  }
}
```
> [!TIP]
> [`example/`](https://github.com/AnonUserGuy/BopCustomTextures/tree/master/example) contains various example scene mod files for achieving basic effects.

## Including Comments in a Scene Mod File
While the JSON specification doesn't define any way to add comments to a JSON file, the JSON parser used by *Bits & Bops* still supports them if included in JS syntax. as such, feel free to include `/* inline comments */` and `// postfix comments.` 

If your text editor flags the comments as errors and its bothering you, you can also give scene mod files the ".jsonc" extension, indicating it is a JSON file with comments. Both .json and .jsonc files are read by *Bop Custom Textures*.