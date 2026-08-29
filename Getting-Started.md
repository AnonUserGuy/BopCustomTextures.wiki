## Installation
- Install [BepInEx 5.x](https://docs.bepinex.dev/articles/user_guide/installation/index.html) in Bits & Bops.
- Download `BopCustomTextures.dll` from the latest [release](https://github.com/AnonUserGuy/BopCustomTextures/releases/), and place it in ``<Bits & Bops Installation>/BepinEx/plugins/``.

<!-- If installed correctly, you should now see the menu options "Copy Customs from File" and "Copy Customs from Folder" in the mixtape editor under the usual menu options. From here, you're now free to start making mixtapes with custom assets!

<img width="299" height="345" alt="bits and bops mixtape editor's menu featuring options added by the plugin" src="https://github.com/user-attachments/assets/a5122dcf-2943-4fc6-b639-424a3fd61015" /> -->

If installed correctly, pressing F3 or F4 in the mixtape editor should now make an "open file/folder" dialogue box appear.

## Folder Structure
In order to apply custom assets, you'll have to structure your files in a manner such that the plugin can properly parse them. A typical folder structure looks as follows:
```
root/
└── resources/
    ├── textures/
    └── scenes/
```
`textures` will contain all custom texture files, while `scenes` will contain all JSON-defined scene mods. If a custom mixtape only features one of these, then the other's folder is not required.

Within `textures`, start adding subfolders for each separate game you wish to add custom textures to. The folder names must match the internal name of whatever game you wish to add custom textures to. In most cases, this is whatever the game is displayed as in the mixtape editor's *minigame* section without any punctuation or spaces, and "&"s replaced with "And". For example, a non-mixtape game like *Rock, Paper, Showdown!* will become ``RockPaperShowdown``, while a mixtape game like *Meet & Tweet (Sky)* will become ``MeetAndTweetSky``. There is one exception however: *B-Bot & The Fly Girls* is actually `Bbot` and `BbotSky` for it's main game and mixtape variant respectively.

If using such games, your folder structure should look as follows:
```
root/
└── resources/
    ├── textures/
    │   ├── Bbot/
    │   ├── BbotSky/
    │   ├── MeetAndTweetSky/
    │   └── RockPaperShowdown/
    └── scenes/
```

Said naming scheme is also used for scene mods. To add a scene mod file, name it the same as above, but with a `.json` extension.
```
root/
└── resources/
    ├── textures/
    │   ├── Bbot/
    │   ├── BbotSky/
    │   ├── MeetAndTweetSky/
    │   └── RockPaperShowdown/
    └── scenes/
        ├── Bbot.json
        ├── BbotSky.json
        ├── MeetAndTweetSky.json
        └── RockPaperShowdown.json
```

## Importing Custom Assets into Mixtape
To add custom assets into a custom mixtape, simply press F4 to open the "Copy Customs from Folder" selector, and select your `root` folder within the folder select screen that appears. If formatted correctly, your custom assets should start appearing in game. To reload quickly reload custom assets without reselecting the same folder, press F5.

To share your mixtape with custom assets, be sure to "Save" it before exiting, that way the custom assets can be added to the mixtape file!