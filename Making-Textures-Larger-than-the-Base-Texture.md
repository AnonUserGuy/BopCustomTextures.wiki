Often you'll want to add something to a texture, but not be able to fit it within the original texture's bounds. Fortunately, the mod has a simple workaround for this: simply **expand the original texture on all sides such that your additions fit in the image**.

For example, say I have this lovely worm here. 

<img width="228" height="350" alt="first worm from flow worms sprite" src="https://github.com/user-attachments/assets/b0e9fda9-57e2-45ec-b331-0aacbd1e5040" />

If I wanted to give him a comically large party hat, it would certainly not fit within the canvas. It'd be way too big!

<img height="500" alt="worm is wearing a party hat, but it doesn't fit on the canvas" src="https://github.com/user-attachments/assets/ae0271a1-7b65-4e93-9f89-e86b1d1d4bc8" />

To fit it, we just need to increase the canvas height. If I go into my art program's settings, there's an option "Change Canvas Size..." which I can select to increase the canvas height. From here, I need to bump it up from 233 to, say, 700. The important part is to keep the **original image centered** by having the anchor set to the center.

<img width="455" height="414" alt="dialogue box from PaintTool Sai demonstrating increasing the canvas size" src="https://github.com/user-attachments/assets/6aeb7baf-8af3-46fe-8e4b-fe9012db057b" />

Now there's plenty of space for the party hat!

<img height="500" alt="the party hat now fits within the canvas" src="https://github.com/user-attachments/assets/c54ef983-87b4-41ac-856a-e445fd263d9d" />

This doesn't apply to purely the vertical axis, it also works horizontally. 

<img height="500" alt="the worm now also has a party blower, that also fits on the canvas" src="https://github.com/user-attachments/assets/70d80ea2-25ed-46c6-9cf5-f7b0086df074" />

It would be advisable to not add more space than you need. To crop the image after I've expanded it, I typically use this [python script](https://gist.github.com/AnonUserGuy/5c890846fab75bd58bdd63f01ec0aee5), but if you're not savvy with python you can just do it manually. 

<img height="500" alt="the image has been slightly better cropped" src="https://github.com/user-attachments/assets/2de72e75-5e05-41e9-8281-ef2e8eb1767c" />

Here, we can see it in game! Must be his birthday or something.

<img height="500" alt="birthday" src="https://github.com/user-attachments/assets/db250149-9958-4180-b955-32a69781ef89" />

## Larger Textures for Atlas Textures
Larger image textures than the base texture aren't handled in this manner for atlas textures. Those simply will be scaled to fit the dimensions of the old texture. 

