## Installation
- Install [BepInEx 5.x](https://docs.bepinex.dev/articles/user_guide/installation/index.html) in *Bits & Bops*.
- Download `BopCustomTextures.dll` from the latest [release](https://github.com/AnonUserGuy/BopCustomTextures/releases/), and place it in ``<Bits & Bops Installation>/BepinEx/plugins/``.

If installed correctly, you should now see a mixtape event category for "Bop Custom Textures" in the mixtape editor, alongside stuff like "Visual Effects" and "Accessibility".  From here, you're now free to start making mixtapes with custom assets!

<!-- <img width="299" height="345" alt="bits and bops mixtape editor's menu featuring options added by the plugin" src="https://github.com/user-attachments/assets/a5122dcf-2943-4fc6-b639-424a3fd61015" /> -->

<img alt="bits and bops mixtape editor's category menu featuring bop custom textures icon" src="https://github.com/user-attachments/assets/3e33a919-dbf1-47cb-b4e6-339d54982307" />

> [!NOTE]
> If the new button isn't appearing, its possible the plugin was installed correctly, and is just experiencing compatibility issues with the version of *Bits & Bops* you're using. Try pressing **F3** or **F4** while in the editor, which should make a "open file/folder" dialogue box appear. If this box appears, the plugin was installed correctly, it just isn't accessibly visibly in the editor. *(These keys can be configured! See [[Configs]].)*

## Enabling Console
This plugin has thorough error reporting for when custom assets aren't properly formatted and such. However, this error reporting is currently only done through the console. If you intend to create modded mixtapes, then it may be advisable to enable it if it isn't already enabled. To enable the console:
- Open the BepInEx configuration file at `BepinEx\config\BepInEx.cfg`.
- Locate, under `[Logging.Console]`, the setting `Enabled`. 
- Set `Enabled` to true.
- Setting will apply next time you open the game.

## Folder Structure
The typical workflow when creating mixtapes with custom assets (or "modded mixtapes") is to create a project folder from which the plugin can import the assets. This requires structuring your files in a manner such that the plugin can properly parse them. A typical folder structure looks as follows:
```
root/
└── resources/
    ├── textures/
    └── scenes/
```
`textures` will contain all custom texture files, while `scenes` will contain all JSON-defined scene mods. If a custom mixtape only features one of these, then the other's folder is not required.

Within `textures`, start adding subfolders for each separate game you wish to add custom textures to. The folder names must match the internal name of whatever game you wish to add custom textures to. The list of all internal names is as follows:
| Common Name                       | Internal Name             |
| --------------------------------- | ------------------------- |
| *Flipper Snapper*                 | `flipperSnapper`          |
| *Flipper Snapper (Jungle)*        | `flipperSnapperJungle`    |
| *Sweet Tooth*                     | `sweetTooth`              |
| *Sweet Tooth (Jungle)*            | `sweetToothJungle`        |
| *Rock, Paper, Showdown!*          | `rockPaperShowdown`       |
| *Rock, Paper, Showdown! (Jungle)* | `rockPaperShowdownJungle` |
| *Pantry Parade*                   | `pantryParade`            |
| *Pantry Parade (Jungle)*          | `pantryParadeJungle`      |
| *B-Bot & the Fly Girls*           | `bBot`                    |
| *B-Bot & the Fly Girls (Sky)*     | `bBotSky`                 |
| *Flow Worms*                      | `flowWorms`               |
| *Flow Worms (Sky)*                | `flowWormsSky`            |
| *Meet & Tweet*                    | `meetAndTweet`            |
| *Meet & Tweet (Sky)*              | `meetAndTweetSky`         |
| *Steady Bears*                    | `steadyBears`             |
| *Steady Bears (Sky)*              | `steadyBearsSky`          |
| *Pop-Up Kitchen*                  | `popUpKitchen`            |
| *Pop-Up Kitchen (Ocean)*          | `popUpKitchenOcean`       |
| *Firework Festival*               | `fireworkFestival`        |
| *Firework Festival (Ocean)*       | `fireworkFestivalOcean`   |
| *Hammer Time!*                    | `hammerTime`              |
| *Hammer Time! (Ocean)*            | `hammerTimeOcean`         |
| *Molecano*                        | `molecano`                |
| *Molecano (Ocean)*                | `molecanoOcean`           |
| *President Bird*                  | `presidentBird`           |
| *President Bird (Fire)*           | `presidentBirdFire`       |
| *Snakedown*                       | `snakedown`               |
| *Snakedown (Fire)*                | `snakedownFire`           |
| *Octeaparty*                      | `octeaparty`              |
| *Octeaparty (Fire)*               | `octeapartyFire`          |
| *Globe Trotters*                  | `globeTrotters`           |
| *Globe Trotters (Fire)*           | `globeTrottersFire`       |

As you can see, this is usually the name of the game in the mixtape editor's *minigame* section without any punctuation or spaces, and "&"s replaced with "And". There is one exception however: *B-Bot & The Fly Girls* is actually `Bbot` and `BbotSky` for it's main game and mixtape variant respectively.

For textures, your folder structure may look as follows:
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
From here, follow [[Adding Custom Textures]] to add custom textures.

Said naming scheme is also used for scene mods. To add a scene mod, create a `.json` file with the same name as above.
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
From here, follow [[Adding Scene Mods]] to add scene mods.

## Importing Custom Assets into Mixtape
To add custom assets into a custom mixtape, select the "Bop Custom Textures" category in the mixtape editor, then select the "Editor Properties" event. This should bring up various buttons, including "Copy from folder". 

<img alt="in mixtape editor, bop custom textures / editor properties / copy from folder" src="https://github.com/user-attachments/assets/f45da041-53d6-4136-8db8-148d08d5ea48" />

Press "Copy from folder", then select your `root` folder within the folder select screen that appears. If formatted correctly, your custom assets should start appearing in game. To reload custom assets without reselecting the same folder, press "Reload".

> [!TIP]
> You can also quickly access "Copy from file" by pressing **F3**, "Copy from folder" by pressing **F4**, and "Reload" by pressing **F5**. *(These keys can be configured! See [[Configs]].)*

To share your mixtape with custom assets, be sure to "Save" it before exiting, that way the custom assets can be added to the mixtape file!