This scene mod system is good and all, but there's no way to make use of it without knowing the scene structure of *Bits & Bops*'s minigames. Thankfully there are a handful of ways to figure this out, with the most useful one I've found being to use the separate BepInEx mod [Runtime Unity Editor](https://github.com/ManlyMarco/RuntimeUnityEditor).

## Installing
Installing is pretty easy given its another BepInEx mod.
- If you haven't already, install [BepInEx 5.x](https://docs.bepinex.dev/articles/user_guide/installation/index.html) in Bits & Bops.
- Download `RuntimeUnityEditor.Bepin5_vx.x.zip` from Runtime Unity Editor's latest [release](https://github.com/ManlyMarco/RuntimeUnityEditor/releases).
- Extract it's contents into `<Bits & Bops installation>`. Its contents should merge automatically with what's there and place it in the right location.

## Configuration
### BepInEx
In order for Runtime Unity Editor to work properly, you'll have to make one small change to the default configs of BepInEx at `<Bits & Bops installation>/BepInEx/config/BepInEx.cfg`. Within here, locate the setting `HideManagerGameObject` and set it to `true`.
 
### Runtime Unity Editor
After launching Bits & Bops for the first time with Runtime Unity Editor installed, a configuration file will be generated for it at `<Bits & Bops installation>/BepInEx/config/RuntimeUnityEditor.cfg`. 

I would suggest locating the setting `Open/close runtime editor` and setting it to something besides `F12`, as otherwise you'll take a screenshot every time you try to open its GUI. 

## Locating GameObjects
With the plugin installed, navigate to *Bits & Bops*'s mixtape editor and open a mixtape featuring a minigame you'd like to modify. Then, play the mixtape and pause immediately. This will load the minigame, while also giving you some peace and quiet while you work.

Press the `Open/close runtime editor` key to open Runtime Unity Editor's GUI. You should now see something similar to the following:

<img width="1603" alt="mixtape editor with the runtime unity editor UI opened in it" src="https://github.com/user-attachments/assets/f7e479d0-5804-4397-af35-f8dc2f279a58" />

There's a lot going on here, but the one thing we care about is the "Object Browser" window. If you don't see an "Object Browser" window, look at the menu displayed at the very bottom and click the "Object Browser" button to bring it up.

Within this window, look for "Game" and click the circular button next to it. This will show all the child objects of "Game" which is where all the rhythm minigame scenes are as a mixtape is playing.

<img width="346" height="395" alt="runtime unity editor's object browser window navigated to the object Game/FlowWormsMixtape" src="https://github.com/user-attachments/assets/cb0e458c-1bb3-41f3-bdb8-f18303004572" />

From the child objects listed, locate the one with the same name as the game you which to modify an click it's circular button. You should now see every GameObject from the game's scene.

<img width="351" height="404" alt="the object FlowWormsMixtape with its children listed" src="https://github.com/user-attachments/assets/9b95ca86-fcf4-4015-97c1-28dc34662848" />

From here, locate the GameObject you want to modify. Let's say I wanted to modify the player worm in *Flow Worms*. He happens to be the object `Guys/Guy (6)`.

<img width="338" height="431" alt="the object Guys/Guys (6) located in FlowWormsMixtape" src="https://github.com/user-attachments/assets/47f93919-8e54-45b4-995f-cd1d5ced91de" />

But how do we know this is the right guy though? a simple way is to untick the "Active" button slightly lower down in the Object Browser, which will hide whatever game object it is. Notice how unticking it has made our worm disappear.

<img width="1067" height="476" alt="the object Guys/Guys (6) set to inactive. the change can be seen in the mixtape preview, where the worm is now missing" src="https://github.com/user-attachments/assets/856df2ff-014f-4048-a092-555ef7d39be2" />

We now know the GameObject path to the player worm! Commit your findings to a scene mod definition like so:

```js
{ // file : resources/scene/FlowWorms.json
  "Guys/Guy (6)": {
    /* component definitions for player worm go here */
  }
}
```

## Locating Components
We can also use Runtime Unity Editor to test out some modifications before we commit them to the JSON file. Even lower down in the Object Browser you can find all the components of a GameObject. What's here exactly will vary depending on the GameObject, but every GameObject will at least have the Transform component.

<img width="354" height="741" alt="the object browser selecting Guys/Guy (6) with its transform component highlighted below" src="https://github.com/user-attachments/assets/508a0652-bb25-4b7d-9bf6-551e88edfd18" />

Click on this component name. You should see a separate window pop up, the "Inspector" window, detailing the fields of the component.

<img width="854" height="628" alt="runtime unity editor's inspector window with Guys/Guy (6)'s transform opened" src="https://github.com/user-attachments/assets/78b6a109-d2e1-410a-b7fa-6fcf06adead0" />

As of writing, the only fields we can modify with scene mods here are `LocalPosition`, `LocalRotation`, `LocalScale`, and `LocalEulerAngles`. Let's say we wanted to move him upwards 1 unit. This corresponds to taking his `LocalPosition`'s y-value and changing it from `-1.0` to `0.0`.

<img width="1086" height="404" alt="Guys/Guy (6)'s LocalPosition y-value is set to 0.0, which can be seen has caused the worm to move up slightly" src="https://github.com/user-attachments/assets/e9ffba7e-34fe-4150-8383-5f7c814f7848" />

Hooray! We've located a GameObject and identified what component we need to change to achieve what we want! Commit these changes to the JSON file like so:

```js
{ // file : resources/scene/FlowWorms.json
  "Guys/Guy (6)": {
    "!Transform": {
      "LocalPosition": {
        "x": 0.0
      }
    }
  }
}
```

Whenever this scene mod file is added to a mixtape and loaded in-game, we should see the same changes being made to the worm anytime we play the mixtape.

