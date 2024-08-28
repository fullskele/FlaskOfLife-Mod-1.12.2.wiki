These are the unique NBT-tags of a Flask of Life. These tags are case-sensitive.

| **Tag** | **What does it change?** | **Default Value** | **Notes** |
|-------------|-------------|-------------|-------------|
sprite | Sprite of the item. | | Check flask_healing.json for an example. 
animation | Use animation of the item | 0 | 0 = Drink, 1 = Eat, 2 = Bow, 3 = Block, Anything else = None |
useTime | Use time of the item in ticks. | 32 | 1 is instant
durability | Number of uses before the flask is empty. |5 | Lower than 1 = infinite uses
healing | Amount of healing for the player | 8 | Can be negative
healingPercent | Percent max health healed for the player | | Can be negative
mana | Amount of mana restored to EBWizardry equipment | | Requires Electroblob's Wizardry. Works like right-clicking a Mana Flask. Can be negative
feathers | Amount of feathers/stamina restored to the Elenai Dodge 2 stamina bar. | | Required Elenai Dodge 2. Can be negative
potion | Potion effect to apply | | Value must be surrounded by quotes
amp | Potion amp level | 0
duration | Potion duration in ticks | 100 |
cooldown | Cooldown after use/refill in ticks |8 | Refill cooldown can be tweaked in config. Set either value to 0 to disable
refillable | Toggles the flask refill feature |true |
breakable | Toggles the ability to use flask at 0 durability remaining |false |
healSound | Sound played after flask use | | Pitch and volume can be tweaked in config. Value must be surrounded by quotes
fillSound | Sound played after flask refill | "item.firecharge.use"| Pitch and volume can be tweaked in config. Value must be surrounded by quotes
durabilityDamage | Durability reduction per flask use | 1 | 