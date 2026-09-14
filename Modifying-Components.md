GameObject behavior is determined by the components attached to them. In order to start making changes to the scene, you'll have to select the components of GameObjects and modify them.

## Selecting Components
Once a GameObject is selected, you can then select a component applied to it by creating a key prefixed with a `!`.
```js
{ // file : resources/scene/FlowWorms.json
  "Background": {
    "!Transform": {
      "LocalPosition": {
        "x": 0.0 // sets the background's x-coordinate position to 0.0
        // other coordinate positions unmodified
      }
    }
  }
}
```
Each component has a set of fields that can be edited. In the example above, the `Transform` component on the `Background` object is selected, and its x-coordinate `LocalPosition` is set to 0.0.

> [!WARNING]
> In scripting, fields all begin with lowercase characters. In scene mod definitions however, they all start with uppercase characters.

<!-- If you're reading this and wondering why component fields start with uppercase characters rather than lowercase characters, it is because, well... 

Before BopCustomTextures was ever in development, I attempted to make a mixtape with custom textures (what would eventually become https://youtu.be/pZQ74qy7PbY) by editing the game's asset files directly using the program UABEAvalonia. UABEAvalonia exposes the component fields in their raw serialized form, which are always named m_[field name with first character capitalized]. After getting so far making a mixtape editing the game's asset files directly, an update would come out that changed the order of the games asset files, making my work up to that point useless... WHICH I DOWNLOADED RIGHT BEFORE I WAS SHOWING MY S/O WHAT ALL I HAD MADE FOR THE FIRST TIME. 

Needless to say, I was majorly peeved. I vowed to make sure nobody else experienced the pain I went through, thus I made BopCustomTextures. BopCustomTextures was my first exposure to BepInEx modding, so when deciding on what to name the component fields, I just went with the only name I was familiar with for them. ...Minus the m_. 

That is why component fields start with uppercase characters (plus the origin story of BopCustomTextures as a whole, haha). Honestly really wish I hadn't chosen this format, but fixing it would be a huge backwards-compatibility-related hassle. Thanks for reading. -->

## Modifiable Components
The following components can currently be modified, with the following fields available to modify.

<!-- I'm still discontent with whoever didn't include rowspan in markdown -->
<table>
  <tr><th>Component</th> <th>Field</th> <th>Field Type</th> <th>Details</th></tr>
  <tr><td rowspan="1"><code>!Active</code></td> 
      <td>N/A</td> <td> bool </td> <td>See <a href="#the-active-component">The <code>!Active</code> Component</a>.</td></tr>

  <tr><td rowspan="4"><code>!Transform</code></td> 
      <td><code>LocalPosition</code></td>    <td> Vector3 </td> <td></td></tr>
  <tr><td><code>LocalRotation</code></td>    <td> Quaternion </td> <td></td></tr>
  <tr><td><code>LocalEulerAngles</code></td> <td> Vector3 or float </td> <td>If a float, will be treated as the z-coord of a Vector3.</td></tr>
  <tr><td><code>LocalScale</code></td>       <td> Vector3 </td> <td></td></tr>

  <tr><td rowspan="4"><code>!Camera</code></td> 
      <td><code>Orthographic</code></td>     <td> bool </td> <td></td></tr>
  <tr><td><code>OrthographicSize</code></td> <td> float </td> <td></td></tr>
  <tr><td><code>Aspect</code></td>           <td> float </td> <td></td></tr>
  <tr><td><code>BackgroundColor</code></td>  <td> Color </td> <td></td></tr>
  
  <tr><td rowspan="6"><code>!SpriteRenderer</code></td> 
      <td><code>Material</code></td> <td> Material </td> <td>See <a href="#the-material-type">The Material Type</a>.</td></tr>
  <tr><td><code>Shader</code></td>   <td> Shader </td> <td>See <a href="#the-shader-type">The Shader Type</a>.</td></tr>
  <tr><td><code>Color</code></td>    <td> Color </td> <td></td></tr>
  <tr><td><code>Size</code></td>     <td> Vector2 </td> <td></td></tr>
  <tr><td><code>FlipX</code></td>    <td> bool </td> <td></td></tr>
  <tr><td><code>FlipY</code></td>    <td> bool </td> <td></td></tr>
  
  <tr><td rowspan="2"><code>!Image</code></td> 
      <td><code>Material</code></td> <td> Material </td> <td>See <a href="#the-material-type">The Material Type</a>.</td></tr>
  <tr><td><code>Shader</code></td>   <td> Shader </td> <td>See <a href="#the-shader-type">The Shader Type</a>.</td></tr>

  <tr><td rowspan="2"><code>!ParallaxObjectScript</code></td> 
      <td><code>ParallaxScale</code></td> <td> float </td> <td></td></tr>
  <tr><td><code>LoopDistance</code></td>  <td> float </td> <td></td></tr>

  <tr><td rowspan="1"><code>!CustomSpriteSwapper</code></td> 
      <td><code>Variants</code></td> <td> string or list of strings </td> <td>See [[Applying Texture Variants with Scene Mods]].</td></tr>
</table>

### Structs
For fields with struct types like Vector3, Quaternion, and Color, you make the field's value a JSON object with fields for each member of the struct. 
 - Vectors have members ``x``, ``y``, and ``z`` for Vector3.
 - Quaternions have members ``x``, ``y``, ``z``, ``w``.
 - Colors have members ``r``, ``g``, ``b``, ``a``. 
   - Float members are treated as color channel values ranging from 0.0 ~ 1.0. 
   - Int members are treated as color channel values ranging from 0 ~ 255.
   - The color can also be specified as color code `"#RRGGBB"` or `"#RRGGBBAA"`.

### Primatives
For fields with primitive types like Boolean and Float, you make the field's value a JSON primitive.
 - Bools are `true`/`false`.
 - Floats are numbers with a decimal component, like `0.0`. Can also use ints (numbers without a decimal component, like `0`).

## The `!Active` Component
`!Active` isn't actually a component of a GameObject, it just specifies whether the GameObject itself should be active or inactive. `true` will make the GameObject active, and `false` will make the GameObject inactive.
``` js
{ // file : resources/scene/PantryParade.json
  "Background": {
    "Ant*": {
      // makes all the ants visible, even the front 2
      "!Active": true 
    }
  }
}
```


## The Shader Type
The shader type is special. You can specify the name of any shader in *Bits & Bops*, and it will be applied to whatever renderable component. Useful values include:
 - `"Sprites/Default"` — The default shader used by sprites.
 - `"GUI/Text Shader"` — Renders without color, only alpha. Useful for quick silhouettes.

``` js
{ // file : resources/scenes/RockPaperShowdownJungle.json
  "Scene/Mask/*": {
    "Pivot/Hand": {
      "!SpriteRenderer": { 
        // make the hand no longer a silhouette
        "Shader": "Sprites/Default",
        "Color": "#FFFFFF"
      }
    },
    "Smear*": {
      "!SpriteRenderer": { 
        // ditto the hand's smear effect
        "Shader": "Sprites/Default",
        "Color": "#FFFFFF"
      }
    }
  }
}
```

## The Material Type
The material type is *very* special.  You can specify the name of any material in *Bits & Bops* to apply to the component, like a shader. Or, you can make the field an object in order to modify the individual fields of the current material applied to the object.

Fields modifiable in a material include:
| Field      | Field Type | Details |
| ---------- | ---------- | ------- |
| `Name`     | string     | Make the material the material named `Name`, then apply fields. |
| `Material` | string     | Same as above. |
| `Shader`   | Shader     |         |
| `Color`    | Color      |         |

Any extra fields not specified here will be treated as named values passed to the shader.
