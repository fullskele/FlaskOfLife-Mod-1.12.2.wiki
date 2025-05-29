
# Custom Flask via Command

To obtain a Flask of Life similar to the one shown in the second screenshot on CurseForge, run the following command:


```
/give @p flaskoflife:flask_healing 1 0 {sprite:1, durability:0, healing:2, healingPercent:15, mana:20, feathers:5, potion:"minecraft:regeneration", amp:1, duration:200, cooldown:400}
```

---

# Custom Flask Recipes in CraftTweaker

These NBT tags can also be applied to recipe outputs when using CraftTweaker. Example script below:

```zenscript
recipes.addShaped(<flaskoflife:flask_healing>.withTag({healing: 8, healingPercent: 10, durability: 9, feathers: 6, potion:"minecraft:fire_resistance", amp:2, duration:300}),
[[netherRime,netherRime,netherRime],
[netherRime,<minecraft:glass_bottle>,netherRime],
[netherRime,netherRime,netherRime]]);
