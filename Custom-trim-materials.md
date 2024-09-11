> This is **not** a guide for adding custom trim materials to the game! Look [here](https://minecraft.wiki/w/Tutorials/Adding_custom_trims#Custom_trim_materials) for a guide on that.

With a config edit and resource pack combination, you can make tools trimmable with custom trim materials. In this example, we'll make tools trimmable with Biomes O Plenty's rose quartz material.

A template config file and resource pack for this guide are available [here](https://github.com/Apollounknowndev/trimmable-tools/blob/main/samples/custom_trim_material/).

## 1: Config edits

The client needs to know what trim materials exist in order to provide model files for them. Open `trimmable_tools.json` and add the custom trim material(s) to the `materials` list.
```diff
{
  ...
  "materials": [
    "minecraft:amethyst",
    "minecraft:copper",
    "minecraft:diamond",
    "minecraft:emerald",
    "minecraft:gold",
    "minecraft:iron",
    "minecraft:lapis",
    "minecraft:netherite",
    "minecraft:quartz",
-   "minecraft:redstone"
+   "minecraft:redstone",
+   "biomesoplenty:rose_quartz"
  ]
}
```

## 2: Atlas Additions

The game now creates the model files for the rose quartz trimmed tools. Now, we have to add the textures. In a resource pack, create a file at `assets/minecraft/atlases/blocks.json` and import the contents of [this file](https://github.com/Apollounknowndev/trimmable-tools/blob/main/samples/custom_trim_material/assets/minecraft/atlases/blocks.json).

Scroll down to the bottom of the file and you'll see this:
```json
"permutations": {
    "rose_quartz": "biomesoplenty:trims/color_palettes/rose_quartz"
}
```

This is where the trim material's texture id is defined and mapped to texture for the trim material's color palette. Multiple entries are allowed here. It should follow the format below:

Given a trim material with id `foo:bar`:
```json
"bar": "foo:trims/color_palettes/bar"
```

---

And now if you've done everything right, you should be done! Reboot your game if it was already open to load the config changes, make sure the resource pack is loaded and trim a tool with the custom trim material.

![image](https://github.com/user-attachments/assets/cc16d748-4b6a-4642-9f01-92c3aca641c2)
