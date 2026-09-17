If you're having issues with the "Copy Customs from Folder" feature, then you can simply just add your custom assets to your mixtape directly. Adding custom textures to a mixtape directly requires editing the .bop file outside of *Bits & Bops* using some sort of file archiver program. Bop files are actually just .zip archives with a different extension, so about any program will do.
 - [7-Zip](https://www.7-zip.org/) is my go to choice for a program like this.
 - [WinRAR](https://www.rarlab.com/download.htm) is another popular choice, although its *technically* paid software.
 - If you're desperate, you can just rename a .bop file to have a .zip extension instead so your file explorer will recognize it as a zip archive. For example, ``my_mixtape.bop`` would become ``my_mixtape.zip``. It might just be more annoying opening the file in Bits & Bops later on if you do so.

With a file archiver program available, now open any mixtape file as a file archive. You'll see the following contents:
```
mixtape.bop
├── mixtape.json 
├── song.bin 
└── preview.bin 
```
``mixtape.json`` (or ``remix.json`` in .riq files) contains all the Bits & Bops specific data for your mixtape, ``song.bin`` is the audio file for the song used in the mixtape with a generic file extension, and ``preview.bin`` is the image file for the preview image for the mixtape also with a generic file extension.

## Adding Custom Assets
To add your custom assets to the mixtape, just copy your `resources` folder into the archive. With *7-Zip*, you can simply drag-and-drop the folder into the directory, although other archivers may require you to unpack the archive, add the folder, then repack it.

```
mixtape.bop
├── resources/
│   ├── textures/
│   └── scenes/
├── mixtape.json 
├── song.bin 
└── preview.bin 
```

## Adding a `BopCustomTextures.json` File

The resulting mixtape will also need to include a ``BopCustomTextures.json`` file, which contains the version of BopCustomTextures this mixtape was made for. This file should be added automatically if you save a mixtape with custom assets, but if you would prefer to make it manually, make it at the root of the mixtape archive.
```
mixtape.bop
├── resources/
│   ├── textures/
│   └── scenes/
├── BopCustomTextures.json 
├── mixtape.json 
├── song.bin 
└── preview.bin 
```

Then include `version` and `release` properties in the file as such.
```js
{
  // Version - Lowest version of BopCustomTextures needed to play this mixtape. 
  // Only used to indicate to the user what version is needed, doesn't do anything programmatically. 
  "version": "0.2.1", // Current value in latest release
  
  // Release - Lowest release number of BopCustomTextures needed to play this mixtape. 
  // What is actually used internally.
  "release": 3 // Current value in latest release
}
```

| Version   | Release | Changelog |
| --------- | ------- | --------- |
| `"0.1.1"` | `1`     | [v0.1.1](https://github.com/AnonUserGuy/BopCustomTextures/releases#release-v0.1.1) |
| `"0.2"`   | `2`     | [v0.2](https://github.com/AnonUserGuy/BopCustomTextures/releases#release-v0.2) |
| `"0.2.1"` | `3`     | [v0.2.1](https://github.com/AnonUserGuy/BopCustomTextures/releases#release-v0.2.1) |