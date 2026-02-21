To modify a GameObject, you'll have to specify its position in the GameObject hierarchy relative to the root of the scene.

Take for example, the following basic scene:
```
FlowWormsMixtape (Scene)
├── Background
└── Guys
    ├── Guy
    ├── Guy (1)
    └── Guy (2)
```

Let's say you wanted to select `Background` for modifying. Background isn't the child of any other GameObject in the scene, it is a root GameObject. So, to select it, simply use the key `"Background"`.
```js
{ // file : resources/scene/FlowWorms.json
  "Background": {
    /* component definitions go here */
  }
}
```

Meanwhile, `Guy` is not a root GameObject, it is the child of `Guys`. In order to select it, we'll have to use the key `"Guys/Guy"`, slashes indicating parent/child relationships similar to that seen for folders in a directory.
```js
{ // file : resources/scene/FlowWorms.json
  "Background": {
    /* component definitions go here */
  },
  "Guys/Guy": {
    /* component definitions go here */
  }
}
```

If you wanted to select both `Guys` and `Guy`, you can include both keys `"Guys"` and `"Guys/Guy"`, but there is also a simpler way. Instead, you can first select `Guys` with the key `"Guys"`. Then, in `"Guys"`, use the key `"Guy"` to perform another selection.
```js
{ // file : resources/scene/FlowWorms.json
  "Background": {
    /* component definitions go here */
  },
  "Guys": {
    /* component definitions for "Guys" go here */
    "Guy": {
      /* component definitions for "Guy" go here */
    }
  }
}
```

You can include as many nested GameObjects as you need for this. You can also use the separate `"Guys"` and `"Guys/Guy"` syntax if you prefer, whichever makes the most sense to you.

## Special Characters
There are a handful of characters that denote a special operations rather than just being characters within the name of a GameObject. Those characters are as follows:
 - `!` — Component Selector
 - `~` — Deferred Selector
 - `?` — Single Character Wildcard
 - `*` — Multi-Character Wildcard


### `!` — Component Selector
if a key begins with `!`, that specifies that instead of a GameObject, you're actually selecting a component on a GameObject. For more information, visit [[Modifying Components]].

### `~` — Deferred Selector
If a key begins with `~`, that specifies that the given GameObject may not exist at the given position in the GameObject hierarchy immediately. This prevents the plugin from logging a "GameObject missing" warning message and, more important for [[Applying Scene Mods with Events]], performs the search for the GameObject at invocation rather than mixtape start.

AFAIK, the only GameObjects that require this are the nails in *Hammer Time* and the marchers in *Globe Trotters*.

### `?` — Single Character Wildcard
The wildcard character `?` will match 1 of any character in the given position. Referring back the scene from before:
```
FlowWormsMixtape (Scene)
├── Background
└── Guys
    ├── Guy
    ├── Guy (1)
    └── Guy (2)
```

Say we wanted to select both `Guy (1)` and `Guy (2)` and perform the same modifications to both of them. While we could include both `"Guys/Guy (1)"` and `"Guys/Guy (2)"` separately, we can more efficiently do it by using `"Guys/Guy (?)"`. The `?` will match with both the `1` and the `2`.
```js
{ // file : resources/scene/FlowWorms.json
  "Guys/Guy (?)": { }
}
```

### `*` — Multi-Character Wildcard
The wildcard character `*` will match any amount of any characters. Referring back to the scene from before, again:
```
FlowWormsMixtape (Scene)
├── Background
└── Guys
    ├── Guy
    ├── Guy (1)
    └── Guy (2)
```

Say we wanted to select all the guys under `Guys`. A simple way to do this is to use `Guys/Guy*`.
```js
{ // file : resources/scene/FlowWorms.json
  "Guys/Guy*": { }
}
```

You can also make a name just `*` to select every child of a GameObject.
```js
{ // file : resources/scene/FlowWorms.json
  "Guys/*": { }
}
```

***(Note: Currently the typical wildcard pattern `**` is unsupported. Additionally, using `**` anywhere is NOT recommended as it will currently perform the same action as `*`, but might do something else in a future update.)***