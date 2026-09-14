Most of *Bits & Bops*'s sprites are illustrated for 1080p viewing, and *Bits & Bops* has a lot of sprites. As such, you will probably soon notice the file size of your .bop file ballooning due to all these custom textures. Here I have a couple of suggestions for reducing file size:
 - For atlas textures, you can simply downscale them. Unfortunately this isn't an option for separate textures because they handle altered texture dimensions [[in a different way|Making Textures Larger than the Base Texture]].
 - If a texture contains little to no transparency (like textures for backgrounds or very rectangular sprites) you can convert the image to a highly compressed JPEG.
 - Optimize the PNG texture. While there are many utilities for this, I often go to https://compresspng.com/.
 - Reduce the amount of colors in the PNG texture.
 - If you can, realize your alterations using a [[scene mod|Adding Scene Mods]] instead. 

To automate this process, I wrote a [simple python script](https://gist.github.com/AnonUserGuy/69227e0d587adca84e6d3349f039042d) that will compress all images in the supplied folder as best as possible. I would check the output before shipping it though, it can be very ugly sometimes.
