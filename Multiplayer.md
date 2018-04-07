# Multiplayer
### What do we need in life?
We need a mod that adds the Face of Nicolas Cage on all the other players in HB. That's a fact.

Let's get started!

### The base
We are going to load a picture of Mister Cage as described [right here](../wiki/Loading-Images).

```lua
HBU.LoadTexture2D(Application.persistentDataPath.."/face.png")
```
returns a [``Texture2D``](https://docs.unity3d.com/ScriptReference/Texture2D.html) btw.

### Finding other Players
All other players can be found using
```lua
GameObject.FindObjectsOfType("OtherPlayer")
```
which returns an ``Array<OtherPlayer>``, which we can easily convert to a lua table using HB's ``iter`` (or ``iter_to_table`` in V14, works the same):
```lua
playerTable = iter(GameObject.FindObjectsOfType("OtherPlayer"))
```

Now we want to exectute something for _all_ players, which is done in Lua like
```lua
for k,v in pairs(iter(GameObject.FindObjectsOfType("OtherPlayer"))) do
  print(v)
end
```
``k`` is the key, which in this case is the index.
``v`` is the value, so the ``OtherPlayer`` object (this is what we need).

In Unity, you can often use ``.transform`` to access stuff like position, rotation, scale and more.

Let's give that a shot:
```lua
for k,v in pairs(iter(GameObject.FindObjectsOfType("OtherPlayer"))) do
  print(v.transform.position)
end
```
Great! Now we have all the other player's positions 😄.

# Cage-i-fying
### Adding a Plane
We can add a default Plane like this
```lua
GameObject.CreatePrimitive(PrimitiveType.Plane)
```
Now let's position this plane:
```lua

```

### Adding a Plane _with a texture_
HBU.LoadTexture2D Application.persistentDataPath

All we need now is positioning and parenting it, and we're good 👍.

### Everything put together
```lua

```

_Author: Ryz_