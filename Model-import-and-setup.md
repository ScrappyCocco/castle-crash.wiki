# Model import
## Normal and broken model
As you can easily see navigating the project, basically every model is divided in the "standard" base model and the "-broken" model.
We can take the wall model as example

![image](https://github.com/user-attachments/assets/0835ff04-efbb-4ace-97d9-fee658d409ab)

They are separated because the base model is the one used in the scene, and the broken model is the one used for importing the BreakPiece. You could theoretically use the broken model in the scene, but you have to be sure that it's equal to the base model, in this case for example is not, can your recognize which one is which?

![image](https://github.com/user-attachments/assets/c648d4a4-0c0d-4bf5-8f8b-155c971c6d4e)

With this model is pretty easy because there are some broken mesh parts that appear outside the model, that's mostly my fault because I am not a 3D modeler and I don't know how to properly fracture a model and specially how to fix the piece material. Destruction will be discussed in another page.

That was easy because complex model with parts that stick out are more difficult, but in this case for example recognizing the correct one is more difficult

![image](https://github.com/user-attachments/assets/6ec618cb-9cc8-48af-ba86-2c836c579d79)

Yes is the one on the left as you can see from the broken material at the top.

As we're going to see in a second, there was no need for the broken model to have its own .vmdl file, we just need the model file, in this case the .fbx. The .vmdl (game model) file was created because at first I thought about using only the broken models, so in the end I left them but they should not be necessary.

## Model setup


