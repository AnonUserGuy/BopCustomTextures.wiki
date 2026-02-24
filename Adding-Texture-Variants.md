With custom textures you can already customize things a lot, but what if you wanted to go a step further? What if you wanted to have multiple sets of custom textures for a game, and swap between them as the mixtape plays? That's what texture variants are for! Texture variants are named sets of textures that can be applied to games as they are playing, done using events available under the new "Bop Custom Textures" category. 

## Folder Structure
In order to specify that a group of textures are part of a texture variant, you'll have to put them in a folder with a special syntax. There are two options in this regard: sibling folders and subfolders.

### Sibling Folders
A sibling folder refers to a folder next to the game-specific folder within the `textures` folder. To create a sibling folder, make another folder within the `textures` folder that starts with the internal name of a game, and ends with the name of the variant. The game name and variant name can be separated by either a space or an underscore.
```
root/
└── resources/
    └── textures/
        ├── Bbot/
        ├── Bbot_variant1/ *
        └── Bbot_variant2/ *
```
> \*variant folders
### Subfolders
A subfolder refers to a folder within the game-specific folder. To denote that a subfolder is one for texture variants, put an underscore at the beginning of its name. This variant subfolder can exist anywhere within the game-specific folder, even within a subfolder that exists purely for organizational purposes.

The underscore is **not** part of the variant name internally. a variant folder named `_variant`'s name will be `variant`.
```
root/
└── resources/
    └── textures/
        ├── Bbot/
        │   ├── _variant3/ *
        │   └── background/
        │       └── _variant4/ *
        ├── Bbot_variant1/ *
        └── Bbot_variant2/ *
```
> \*variant folders

## Texture Variant Events
To apply a texture variant, use any of the following events under the "Bop Custom Textures" category: 
 - Set Texture Variant
 - Add Texture Variant
 - Remove Texture Variant

### Set Texture Variant
Will set the game's variant to whatever is specified, replacing whatever was being used before. Useful if a texture variant includes every texture you want to use.
### Add Texture Variant
Will add onto the list of variants a game uses. The last added variant takes precedent. If said variant doesn't have a texture, it'll use one from an older variant, iterating backwards. Useful if a variant only contains a handful of textures that only replace one object or something similar.

Adding when a variant is already in the variant list will move said variant to the end.
### Remove Texture Variant
Will remove from the list of variants a game uses. Useful for reversing the "Add Texture Variant" event.

## Texture Variant Event Properties
The Texture Variant events all have the following properties: 
 - `scene`
 - `variant`
### `scene`
Specifies which game to apply the texture variant to. Click to cycle through all games that have custom textures, or select "all" to apply to all games that have a variant of the given name.
### `variant`
Specifies the name of the variant to use. Can also use multiple variants separated by commas, and can optionally surround a variant name with quotes for clarity.
 - `variant1` — use just `variant1`.
 - `variant1, variant2` — use `variant2`, or if `variant2` is missing a texture, `variant1`.
 - `""` *(or empty)* — specifies to use the set of custom textures not explicitly part of a variant.
 - `"", variant1` — use `variant1`, or if `variant1` is missing a texture, the custom textures not explicitly part of a variant.

## The Default Variant
Internally, everything not in a named variant folder is still considered a variant, it just has an empty name ("") and is applied by default. To return to it without explicitly removing every added variant, use "Set Texture Variant" with the `variant` property left empty. 

The default variant can be removed with the "Remove Texture Variant" event to have an empty list of variants -- thus only vanilla textures -- but its more efficient to just use the "Toggle Custom Textures" event instead.