You can also apply scene mods to a custom mixtape using events. However, doing so requires a bit of a rewrite on your scene mod definition. Start with the following json file:
``` js
{
  "init": {}
  "events": {}
}
```

Instead of placing all your scene mods applied initially at the root of the object, put them under `init` instead.
``` js
{ // file : resources/scene/FlowWorms.json
  "init": {
    "Background": {
      "!Transform": {
        "LocalPosition": {
          "x": 0.0 // sets the background's x-coordinate position to 0.0
          // other coordinate positions unmodified
        }
      }
    }
  },
  "events": {}
}
```

Then, under the new `events` key, make keys with names of your choosing.
``` js
{ // file : resources/scene/FlowWorms.json
  "init": {
    "Background": {
      "!Transform": {
        "LocalPosition": {
          "x": 0.0 // sets the background's x-coordinate position to 0.0
          // other coordinate positions unmodified
        }
      }
    }
  },
  "events": {
    "moveAgain": { }
  }
}
```

Assign to these keys the list of modifications to make, the same as with `init`.

``` js
{ // file : resources/scene/FlowWorms.json
  "init": {
    "Background": {
      "!Transform": {
        "LocalPosition": {
          "x": 0.0 // sets the background's x-coordinate position to 0.0
          // other coordinate positions unmodified
        }
      }
    }
  },
  "events": {
    "moveAgain": {
      "Background": {
        "!Transform": {
          "LocalPosition": {
            "x": 999.0 // sets the background's x-coordinate position to 999.0
          }
        }
      }
    }
  }
}
```

Then, in the mixtape editor, use the "Apply Scene Mod" event in the new "Bop Custom Textures" category, set its `scene` property to whatever scene to apply the scene mod to, and its `key` value to whatever named scene mod to apply. Following the example above, we would make it "moveAgain".

To apply the initial scene mod again, leave `key` as blank.

> [!WARNING]
> There's no way to reverse scene mods, their changes are permanent. If you need to reverse a scene mod, you will have to make another scene mod that's explicitly for reversing the first one.