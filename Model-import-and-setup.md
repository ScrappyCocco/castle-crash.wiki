# Model import

## Breaking the model

All the broken models were fractured from the base model using the [cell fracture extension](https://extensions.blender.org/add-ons/cell-fracture/) in blender. I am not a 3D modeler so I used the easiest way.

Some models have 100+ pieces, of course that's performance heavy and usually not reccomended! But because this was only for a tech-demo minigame I really liked the results.

![broken model in blender](https://github.com/user-attachments/assets/5b37f6b1-ca9e-4a23-8202-70e598befd95)

## Normal and broken model

As you can easily see navigating the project, basically every model is divided in the "standard" base model and the "-broken" model.

We can take the wall model as example

![asset browser showing the models](https://github.com/user-attachments/assets/0835ff04-efbb-4ace-97d9-fee658d409ab)

They are separated because the base model is the one used in the scene and the broken model is the one used for importing the BreakPiece. You could theoretically use the broken model in the scene, but you have to be sure that it's equal to the base model in every detail, in this case for example is not, can your recognize which one is which?

![comparing normal and broken wall model](https://github.com/user-attachments/assets/c648d4a4-0c0d-4bf5-8f8b-155c971c6d4e)

With this model is pretty easy because there are some broken mesh parts that appear outside the model, that's mostly my fault because I am not a 3D modeler and I don't know how to properly fracture a model and specially how to fix the piece material. Destruction will be discussed in another page.

That was easy because complex model with parts that stick out are more difficult, but in this case for example recognizing the correct one is more difficult

![comparing normal and broken bridge model](https://github.com/user-attachments/assets/6ec618cb-9cc8-48af-ba86-2c836c579d79)

Yes the broken model is the one on the left as you can see from the broken material at the top.

As we're going to see in a second, there was no need for the broken model to have its own .vmdl file, we just need the model file, in this case the .fbx file. The .vmdl (game model) file was created because at first I thought about using only the broken models, so in the end I left them but they should not be necessary.

# Model setup

Let's see how every model is set up

![model view](https://github.com/user-attachments/assets/07b40eb0-144b-4ecd-8f56-df5a33e26f27)

## Collisions

I suggest you to look at [Collisions wiki page](https://wiki.facepunch.com/sbox/PhysicsHullFromRender).

For simplicity, because the models are simple and low-poly, I used the PhysicsHullFromRender to create the collision of most of the Castle models

![image](https://github.com/user-attachments/assets/c930c24b-46d2-485d-b34a-0da163fdc5da)

## Importing the BreakPiece

As you can read [from the game wiki](https://wiki.facepunch.com/sbox/Breakpieces) you can import a BreakPiece directly from another model file, and that's how I did it here, I did "Add Break Pieces From Mesh" using the broken model file to have all the pieces.

![break piece settings](https://github.com/user-attachments/assets/c9b53765-cd77-4630-ab66-2a1838535634)

Every BreakPiece has some settings, not all of them work right now, for example Random Spawn Chance for now looks unused, because if you set every piece Chance to 0 nothing happens; but I guess it would look nice at 0.8-0.9 so when a model break not all pieces are guarantee to spawn.

In this case I edited only the Fade Time to make the piece disappear and be destroyed after 5s, this is to optimize the game to not have too many active pieces at once, affecting the framerate.

## Prop and BreakPiece damage

![prop data comparison](https://github.com/user-attachments/assets/1a52d895-881f-4a96-a49a-b195a674a177)

The model to be breakable has to be a Prop. The wiki suggest us to use the prop_data to set up the Prop Data to use, but mine looked a lot different than the one in the wiki, with less properties. For example the health and the damage is not present on my end. Maybe it was just moved and it's my fault for not finding it, but in the end I just did my own damage logic in the projectile.

# Materials

As you have seen from the screenshot above the broken pieces have the material broken. That might be an easy fix for someone that knows how to model and texture an object but not for me, I apologize for that.
For example this is what a broken model would like like that

![broken with wrong texture](https://github.com/user-attachments/assets/3c1db1a3-afd8-4b58-8b9f-0dceefbbfa8c)

To fix the problem in a programmer-way I did that my custom Prop logic, when the model breaks, it changes the material to a "simple" uniform one. It looks like this

![broken with simple material](https://github.com/user-attachments/assets/102ebfab-c560-4636-a2c6-7a4df5b2bfbe)

It's not perfect or beautiful for sure, but it does the job.







