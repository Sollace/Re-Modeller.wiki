# Getting Started

If you haven't already, go check out the [Getting Started](https://github.com/Sollace/Re-Modeller/wiki/Getting-Started) for how to install the mod.

This section is all about getting started on creating custom model conversion scripts. This first thing you're going to want to do after installing the mod is to go set the debug flag to true (rememeber to change it back when you're done!)

```
{
  "debug": true
}
```

Start the game normally, join a world, and view yourself in third/second person whilst wearing the armour you want to convert. There may be a moment of lag, and you'll notice two new files appear in the `liteconfig/<mc-ver>` folder. For this guide I'll be using the Thaumcraft Fortress Armour as an example.

The files are `<classname of armour>.json` and `<classname of armour>.model`.

```
thaumcraft.client.renderers.models.gear.ModelFortressArmor.json
thaumcraft.client.renderers.models.gear.ModelFortressArmor.model
```

# .MODEL

The `.model` file isn't of much importance. That is simply a full memory dump of the internal structures of the armour. Very useful for debugging purposes, or for seeing how the model is built without having to or being able to read the code that created it.

It's format is simply a json file with all of the component of the model printed out displaying their attributes sucjh as `textureSize`, `textureOffset`, `rotationpoint` and `center`, as well as any child models and boxes.

```
"SidepanelR1": {
      "textureSize": [
        128.0,
        64.0
      ],
      "textureOffset": [
        0,
        22
      ],
      "offset": [
        0.0,
        0.0,
        0.0
      ],
      "rotationPoint": [
        0.0,
        0.0,
        0.0
      ],
      "rotation": [
        0.0,
        0.0,
        0.4363322854042053
      ],
      "boxes": [
        {
          "pos1": [
            -2.5,
            0.5,
            -2.5
          ],
          "pos2": [
            -1.5,
            4.5,
            2.5
          ]
        }
      ],
      "children": [],
      "uniqueName": "SidepanelR1"
    }
```

# .JSON

The second file is a little more important. This is the skeleton of your conversion script. It should be generated with mostly (or completely) zeros. It consists of all the elements supported by this model initialised to their default values.

```
{
  "elements": {
    "GauntletL": {
      "offset": [ 0, 0, 0 ],
      "rotate": [ 0, 0, 0 ],
      "scale": [ 0, 0, 0 ]
    },
    ...
    "GauntletR": {
      "offset": [ 0, 0, 0 ],
      "rotate": [ 0, 0, 0 ],
      "scale": [ 0, 0, 0 ]
    }
}
```

Using this as it is won't be very interesting because it doesn't change anything. To make it more interesting, you have to change some of those zeros to more meaningful values! As you change them, you can check back in the Minecraft window to see your changes being applied to the model immediately, in real time as you change them.

Every component supports their own transformations, represented as an array of three numbers, one for each coordinate component.

`offset` allows you to shift the position of the component in space, `rotate` turns it, and `scale` changes its size!

All of these values are relative to the model's initial position as defined in the model's code and viewable in the `.model` file, so typically if you want to, say, move the left gauntlet 1 block higher than its default position, you would specify an offset as such:


```
      "offset": [ 0, -1, 0 ]
```


You can also turn it slighty to face the side by specify a rotation of 90 degress around the y-axes:


```
     "rotate": [ 0, 90, 0 ]
```

Finally, scaling is the most tricky one. Remember when I said these values are all relative? The same applies to here! Meaning `[0, 0, 0]` is interpreted as no change.

To double the size of a model in all directions, you have to _add 1_ to all of its components. So the result looks like this:


```
     "scale": [ 1, 1, 1 ]
```


Likewise you can half its size by specifying a `-0.5` on all components.


```
     "scale": [ -0.5, -0.5, -0.5 ]
```


# More complicated transforms

## Poses

> Solly-dev, Solly-dev! That's all great, but what if I want to change the positions of models when the player sneaks? 
> Everything just shifts around and looks awkward and I can't get the right values to match both poses!

Good question, figment of my imagination! That's where _Poses_ come into effect.

Every component has support for an optional _poses_ object. The poses object contains additional elements to be applied whenever the model is rendered for an entity in a specific posture. They themselves are full components, meaning all of the usual values are supported, except Poses, because that would be silly.

A component with a pose looks something like this:

```
"ShoulderplateL1": {
    "offset": [ 0.1, 0.3, 0 ],
        "stances": {
            "SNEAKING": {
                "offset": [ 0, 0.1, 0 ],
                "rotate": [ 0, 0, -20 ]
            }
        }
    }
}
```

You can include as many poses as you want (though no more than one of each type), in any combination you want, and each one will only apply when the model matches those poses. The base component is implicitly used for the STANDING pose. Also remember that these pose components are used _in addition_ to the base component! So you don't have to repeat values that apply to everything.

Re:Modeller supports a number of poses, one for each of the possible postures a [Mine Little Pony](https://github.com/MineLittlePony/MineLittlePony) model can be in:

1. NONE ( used on armour stands and humans. You can't customise this)
2. STANDING
3. SLEEPING
4. RIDING
5. FLYING
6. SWIMMING

## Clones

> Solly-dev! Solly-dev! How do you add the pony ears!?

Oh god, not the pony ears!

Never fear because I thought of that too!

Every component (including poses) supports an optional `clone` component. The clone component allows you to re-render the model for a component in a completely different position with that component's rendering values.

Here is how I add the pony ears for the Thaumcraft Fortresss Armour:

```
"Helmet": {
        "offset": [ 0, 0, -0.16 ],
                "scale": [ 0.1, 0.1, 0.1 ],
                "stances": {
                        "SNEAKING": {
                                "offset": [ 0, 0.2, 0 ]
                        }
                },
                "clone": {
                        "offset": [ 0.19, -0.08, -0.04 ],
                        "scale": [ -0.63, 0.1, -0.65 ],
                        "stances": {
                                "SNEAKING": {
                                        "offset": [ 0, 0.2, 0 ]
                                }
                        },
                        "clone": {
                                "offset": [ -0.19, -0.08, -0.04 ],
                                "scale": [ -0.63, 0.1, -0.65 ],
                                "stances": {
                                        "SNEAKING": {
                                                "offset": [ 0, 0.2, 0 ]
                                        }
                                }
                        }
                }
        }
}
```

As you can see, a clone itself is a full component, meaning it supports the full set of every previously mentioned option. Yes, that includes clones. You can easily render a model any number of times you need simply by nesting clones within clones.

Even better yet, clones are _exempt_ from the transformations of their parent! Meaning you can truly go wild! No fighting with your own adjustments to get models to appear correctly.

## Look matrices

> Solly-dev! Solly-dev! Everything's working now, but how do I get the head to look in the right place?
> My model's head keeps rotating further than the pony head making it look all janky when I turn my head up and down! D:>

That can be fixed! Kind of. You can't get an exact perfect mimicing of the pony's head, but you can get pretty close using the `lookmatrix` option!


```
"lookmatrix": [
    [0, 0, 0, 0],
    [0, 0, 0, 0],
    [0, 0, 0, 0]
]
```


The look matrix seems really complicated to say the least, but it's actually really simple once you've gotten the hang of it. The matrix is a grid of 4x3 numbers, one row for each coordinate component.

The columns represent 4 parameters:

- baselineFactor
- overheadFactor
- minimum
- maximum

Using these together you can apply rotations to your component proportional to the head rotations given to its owning model. The formula used to calculate the final rotation looks like this:


```
rotation = (headRotation * baselineFactor) + clamp(headRotation * overheadFactor, minimum, maximum)
```


To make sure your component properly rotates to match the head's angle, and sits between the correct ranges, you first have to _subtract_ the angle of the head that's already being used! Then you would use the remaining three parameters to reapply the rotation as desired.


```
"lookmatrix": [
    [-1, 1, -45, 13],
    [0, 0, 0, 0],
    [0, 0, 0, 0]
]
```


This matrix will clamp the heads x rotation to angles between -45 degrees and 13 degrees but leave the other components unchanged. This seems to be a reasonable approximation to the pony's head, though not exactly perfect.

The rotations on this matrix are then applied _in addition_ to any previously defined rotations you set through this component.

# Wrapping it Up

Once you're finished creating your model, you probably want to package it to share, and for other people to use, right?

> Yes, Solly-senpai!

Well, first you can change the debug flag back to false (I hope you remembered!) and take the file you created and simply slot it into a resourcepack.

The path to place it at is `assets/<some domain>/modelrewrites`

The domain can be anything, just as long as you have the same folder. Typically, you'd want to use the name of the mod you're supporting, or the domain they suggest you use for resourcepack.

You will also want to create a `modelrewriters.txt` file in the same location. The format here is pretty simillar to the adding languages in vanilla minecraft. Simply place the classname from your json file on each line for the game to know which ones to load.

The exact format, as an example, can be found [here on the repo](https://github.com/Sollace/Re-Modeller/tree/master/resources/assets/thaumcraft/modelrewrites).

For convenience, here is the entirety (as of writing) of the modelrewriters.txt included in this mode:

```
thaumcraft.client.renderers.models.gear.ModelFortressArmor
```

Yes, it's that simple.

Happy remodelling! And don't forget to add your creations to [this index page](https://github.com/Sollace/Re-Modeller/wiki/Supported-Mods---Resourcepacks) to help others find your work!