By utilizing both [[texture variants|Adding Texture Variants]] and scene mods, GameObjects that use the same base textures can be given different sets of textures. 

Whenever a game features custom textures, every GameObject with a SpriteRenderer will be given an addition component, CustomSpriteSwapper. This additional component is responsible for swapping the game's vanilla textures to our custom textures every frame. It can also be modified with scene mods with one notable field: `Variants`.

## The `Variants` Field
The CustomSpriteSwapper field `Variants` can be supplied with either:
- A single string, which will be used as the one variant to apply to an object.
- An array of strings, which will be used to apply multiple variants in the same manner as a [[comma-delimited list of variants|Adding Texture Variants#variant]] supplied in a texture variant mixtape event.
  - Supplying an empty array `[]` will remove all GameObject specific variants.

## Order of Precedence 
This list is iterated through *before* the one applied to the scene as a whole. If you apply a variant to some GameObjects like so:
``` js
{ // file : resources/scenes/PantryParade.json
  "Background": {
    "Ant1/Grape": {
      "!CustomSpriteSwapper": {
        "Variants": "variant1"
      }
    },
    "Ant3/Grape": {
      "!CustomSpriteSwapper": {
        "Variants": "variant2"
      }
    }
  }
}
```

Then separately apply the variant `variant3` to the whole scene with the "Add Texture Variant" event, the GameObject `Background/Ant1/Grape` will search for textures in the following order:

***variant1 -> variant3 -> default variant -> vanilla texture***