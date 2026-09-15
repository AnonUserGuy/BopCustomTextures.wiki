Following the [[Getting Started|Getting Started#Folder Structure]] guide, you should have a similar folder structure as follows:
```
root/
└── resources/
    └── textures/
        ├── Bbot/
        ├── BbotSky/
        ├── MeetAndTweetSky/
        └── RockPaperShowdown/
```

Within these game specific subfolders is where you will add custom textures. You may also add additional subfolders within game folders for organizational purposes.
```
root/
└── resources/
    └── textures/
        └── Bbot/
            ├── background/
            ├── bbot/
            └── dancer/
```
> [!WARNING]
> Don't prefix organizational subfolders with "_"! This has special syntactic purposes covered [[here|Adding Texture Variants]].

There are currently two options for supplying custom textures: Separate Textures and Atlas Textures.

## Separate Textures
Separate textures correspond to the individual sprites the game uses. If you give an image file the same name as a sprite's name and place it in the appropriate game folder, it will be used as a separate texture and replace the texture of a single sprite. 
 - If you're downloading textures from [the Spriters Resource](https://www.spriters-resource.com/pc_computer/bitsbops/), sprites are already given in this format.
 - If you can't find a desired sprite there, [UnityPy](https://pypi.org/project/UnityPy/1.5.1/) can be used to extract them manually.

For *B-Bot & The Fly Girls*, your file structure may look as follows:
```
root/
└── resources/
    └── textures/
        └── Bbot/
            ├── background/
            │   ├── backboard_lights_tiles1.png
            │   ├── backboard_lights_tiles2.png
            │   └── background.png
            ├── bbot/
            │   ├── robot_bop_1.png
            │   ├── robot_bop_2.png
            │   └── robot_bop_3.png
            └── dancer/
                ├── dancer_bop_1.png
                ├── dancer_bop_2.png
                └── dancer_bop_3.png
```

## Atlas Textures
Atlas textures are a legacy means of storing custom textures. Instead of replacing individual sprites, they can replace entire sheets of sprites by the actual textures used in game. 

> [!CAUTION]
> Atlas textures are ***not*** recommended for use as they are slow to load, and susceptible to breaking across *Bits & Bops* updates. 

If you directly extract an atlas texture from *Bits & Bops*'s game files, you'll receive it with a name prefixed with `sactx-N`, `N` being some number specifying which atlas texture it was for the given game. if you name an image file such that it begins with `sactx-N` and place it in the appropriate game folder, it will be used as an atlas texture and replace an entire sprite atlas's texture.
<!-- this is actually the only example i have -->
```
root/
└── resources/
    └── textures/
        └── OcteapartyFire/
            └── sactx-0-4096x4096-DXT5_BC3-_OcteapartyFireAtlas-1f9ca162-sharedassets87.assets-2.png
```
