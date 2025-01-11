# Prop

As we discussed in the Model import page, a breakable model has to be a [Prop](https://sbox.game/dev/api/Sandbox.Prop). A broken piece from a Prop is a [Gib](https://sbox.game/dev/api/Sandbox.Gib) which essentially is still a Prop except it disappear after an amount of time. If you remember is the Fade Time we saw in the Model import page.

Let's have a look a the Prefab

![wall model prefab](https://github.com/user-attachments/assets/545d9ee2-cbc4-4118-a2a2-1c675248cba8)

## CastleCustomPropComponent

As the name suggests, this Component is a game-derivation of Prop. I used it to change some Prop or Gib data.

### Custom-Break

The main difference is the re-definition of the Kill method, which is the one that break the model. This is done so I can create the Gibs in my local code and edit their data, in this case the most important one is the Material, to switch from the standard material that looks bad on the pieces to the standard simple color material. I also change the Gib Mass, but that's just a test to make them move more when hit by a projectile, this is because every Model and so also every Gib has a calculated Mass based on the side and the collider, that's usually too big.

# Projectile

