All solid color rectangles use the same sprite, named "Square". It's a 4x4 white square, and it looks like this:<br>
<img width="4" height="4" alt="Square" src="https://github.com/user-attachments/assets/0f827876-66a7-48d2-99fb-68b8e1c7f1a6" />

Replacing it can be done like any other sprite, although the following must be considered: 
 - because the sprite is used for various different gameObjects, you'll have to use [[texture variants|Adding Texture Variants]] to make the sprite only apply to one gameObject.
 - because of how BopCustomTextures handles rescaled sprites it'll probably end up being huge in-game. As such, you'll probably have to rescale the associated gameObject afterward using [[scene mods|Modifying Components#Modifiable Components]].

An example of this for *Hammer Time!*'s background sprite can be seen in the example project [`./example/hammerTime custom bg texture`](https://github.com/AnonUserGuy/BopCustomTextures/tree/master/example/hammerTime%20custom%20bg%20texture). It replaces said sprite with one that has the same resolution as the foreground card sprite.

```js
{ // resources/hammerTime.json
    "Card/Card/Background": {
        "!Transform": {
            "LocalPosition": {
                "y": 5.3560
            },
            "LocalScale": {
                "x": 0.05026156941649899396378269617706,
                "y": 0.05026156941649899396378269617706
            }
        },
        "!SpriteRenderer": {
            "Color": "#FFFFFF"
        },
        "!CustomSpriteSwapper": {
            "Variants": "bg"
        }
    }
}
```