# Modern Chickens Wiki (English)

[Home](https://github.com/Modern-Mods/ModernChickens/wiki) | **English** | [Español](https://github.com/Modern-Mods/ModernChickens/wiki/%23-Wiki-de-Modern-Chickens-(Español))

Modern Chickens is a **NeoForge 1.21.1** port of the classic **Chickens** and **Roost** mods. It brings back the breeding-driven resource automation loop: a large roster of chickens, configurable breeding trees, automated Roosts, fluid and chemical eggs, power generation from chickens and optional Mekanism radiation.

## Downloads

+ [CurseForge](https://www.curseforge.com/minecraft/mc-mods/modern-chickens)
+ [Modrinth](https://modrinth.com/mod/modern-chickens)
+ [GitHub releases](https://github.com/Modern-Mods/ModernChickens/releases)

## Table of contents

1. [Getting Started](#getting-started)
2. [Chickens and Breeding](#chickens-and-breeding)
3. [Wood variants and the Breeze Chicken](#wood-variants-and-the-breeze-chicken)
4. [Roosts, Henhouses and Nests](#roosts-henhouses-and-nests)
5. [Avian Machines](#avian-machines)
6. [Mega Chickens](#mega-chickens)
7. [Radioactive Chickens](#radioactive-chickens)
8. [Void Miner Chickens](#void-miner-chickens)
9. [Integrated Mods](#integrated-mods)
10. [Custom Chickens](#custom-chickens)
11. [Configuration](#configuration)
12. [KubeJS Support](#kubejs-support)
13. [Variant Ingredient](#variant-ingredient)

***

## Getting Started

Modern Chickens is built around one loop: **collect, analyse, breed, automate, scale**. This section explains each step and lists what you need to run the mod.

### Requirements

| Requirement | Status |
| --- | --- |
| Minecraft 1.21.1 | Required |
| NeoForge 21.1.x | Required |
| Patchouli | Required. The mod ships an in-game guidebook (see below). |
| Mekanism | Optional. Needed for Mekanism chemical and gas chickens, the Avian Chemical Converter and the radiation bridge. |
| JEI | Optional. Adds breeding, chicken-stat, converter and dousing recipe categories. |
| Jade or WTHIT | Optional. Adds overlays for chickens, machines, tanks, energy and progress. |
| KubeJS | Optional. See [KubeJS Support](#kubejs-support). |

Mod-specific chickens are registered only when the parent mod (or the resource they produce) exists, so the core breeding and Roost gameplay never needs every integration. See [Integrated Mods](#integrated-mods).

The in-game **guidebook** is a Patchouli book available from the Modern Chickens creative tab. It covers every block, machine and item.

### The gameplay loop

#### 1. Collect

Find your first chickens through natural spawns, spawn eggs and the Tier 1 roster. Throw coloured eggs to get dyed variants. A Chicken Catcher turns a live adult chicken into a **Chicken Item**, which is the form every machine accepts.

#### 2. Analyse

Right-click a chicken with the **Analyzer** to reveal its hidden **Growth**, **Gain** and **Strength** stats. See [Chickens and Breeding](#chickens-and-breeding).

#### 3. Breed

Put two chickens and seeds in the **Chicken Breeder**. Crossing the right parents unlocks higher tiers, and breeding two birds of the same breed pushes their stats towards 10.

#### 4. Automate

Put chickens in a **Roost** and let a **Collector**, hoppers or item pipes move their drops into storage. A **Henhouse** collects the drops of chickens that wander around it. See [Roosts and Henhouses](#roosts-henhouses-and-nests).

#### 5. Scale

Add **Nests** and **Roosters** for production bonuses, the **Incubator** to turn spawn eggs into Chicken Items, and the Avian machines to crack fluid, chemical and flux eggs and to create new chickens by dousing. See [Avian Machines](#avian-machines).

Then tune the pack: `config/chickens.toml` holds the global options (see [Configuration](#configuration)) and `config/custom_chickens.toml` holds every chicken table, lay rate, drop, parent and spawn rule (see [Custom Chickens](#custom-chickens)).

![Chickens available in ATM10](https://i.imgur.com/YxIPuRC.gif)

### Good to know

+ The roster, drops, parents, spawn types, textures and lay coefficients are data-driven. The exact roster depends on the mods in your instance.
+ Higher-tier chickens normally do not spawn naturally, so breeding is the intended progression.
+ JEI and the Analyzer are the authoritative in-game references for what exists in your instance.
+ Config files are not hot-reloaded. Stop the game, edit the file, then restart.

### Where to go next

+ [Chickens and Breeding](#chickens-and-breeding) - stats, tiers, spawning and commands
+ [Roosts and Henhouses](#roosts-henhouses-and-nests) - production blocks
+ [Avian Machines](#avian-machines) - converters, dousing and power
+ [Integrated Mods](#integrated-mods) - which mods unlock which chickens

***

## Chickens and Breeding

This section covers chicken stats, the Analyzer and Breeder, tiers, coloured eggs, natural spawning (including the spawn rule of each basic chicken), spawn-plan datapacks and the commands.

### Chicken Items and the Catcher

Every breed can exist as a mob and as an item. A **Chicken Item** remembers the breed, the Growth, Gain and Strength stats and whether the bird is a rooster. Machines only accept chickens in item form.

+ The **Chicken Catcher** turns a live adult chicken into a Chicken Item with one right-click and keeps its stats exactly. Baby chickens cannot be caught. The normal Catcher has limited durability and breaks when spent.
+ The **Creative Catcher** never wears out and is only available in creative mode.
+ Right-click a vanilla chicken with a Book to turn it into a **Smart Chicken**, the blank template used by the [Avian Dousing Machine](#avian-machines).
+ Chicken Items can be placed back into the world, or inserted into a Roost or a Breeder. The [Incubator](#incubator) turns spawn eggs into Chicken Items.

### Stats: Growth, Gain and Strength

Each stat goes from 1 to 10. A freshly spawned or incubated chicken is 1/1/1.

| Stat | What it does |
| --- | --- |
| **Growth** | Speeds up production. In a Roost it shortens the time between drops. A chicken in the world also grows up and lays faster with high Growth. |
| **Gain** | Increases how many items a chicken produces per drop (see the table below) when `general.scalingDrops` is on. |
| **Strength** | Decides how much each parent counts when stats are passed on to offspring. A parent with higher Strength influences the child more. |

With `scalingDrops` enabled (the default), Gain controls the stack size of each drop:

| Gain | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Items per drop | 1 | 3 | 6 | 10 | 16 | 23 | 31 | 41 | 52 | 64 |

Some chickens ignore Gain and always lay a fixed amount (for example the [Void Miner Chickens](#void-miner-chickens)). Flux Eggs also depend on all three stats, see [Avian Machines](#flux-converter-and-redstone-flux-generation).

### The Analyzer

Right-click a chicken with the **Chicken Analyzer** to reveal its stats. Until a chicken is analysed its stats stay hidden in tooltips. Analysing is permanent and has no side effects, so analyse every bird you plan to breed.

### Breeding

#### The Chicken Breeder

The **Chicken Breeder** has two chicken slots, a seed slot and two upgrade slots.

1. Put two non-rooster Chicken Items in the two chicken slots.
2. Add seeds. Each breeding cycle consumes 2 seeds.
3. Wait. Faster cycles happen for higher-tier parents (about 3 seconds at tier 1, 2 seconds at tier 2 and 1 second from tier 3), then scaled by `general.breederSpeed` and any Speed Upgrades.
4. The child is delivered as a Chicken Item. If the output is full the cycle is skipped, nothing drops on the floor.

What you get:

+ Crossing two **different** breeds can produce either parent or, with luck, the higher-tier child that the pair unlocks. The higher the tier of the child, the lower the chance.
+ Crossing two chickens of the **same** breed gives you that breed again with improved stats. The child takes the Strength-weighted average of the parents plus a random bonus of 1 or 2 per stat, capped at 10. This is how you push a line towards 10/10/10.

You can also breed chickens in the world by feeding them seeds. A charged **Rooster** can trigger breeding for you, see [Roosts and Henhouses](#rooster). With a rooster the hen decides the offspring type and genetics.

#### Tiers

Every breed has a tier. By default it is the highest parent tier plus one, and tier 1 when there are no parents (a pack can pin it, see [Custom Chickens](#custom-chickens)).

+ Tier 1 breeds spawn in the world. Higher tiers are made by breeding two specific parents.
+ The higher the tier, the lower the chance that a breeding attempt succeeds.
+ The minimum time between drops grows with the tier: `6000 x tier x layCoefficient` ticks.
+ Many breeds only exist when the mod that provides their drop is installed. If the output item cannot be found at load time the breed is disabled and its children are deferred. This is why the breed list grows as you add mods.

JEI shows the breeding recipes for every chicken, and `/chickens export breeding` writes the whole breeding graph to a file (see [Commands](#commands)).

### Coloured eggs

Coloured Eggs are throwable eggs. Throw one to hatch a dyed chicken variant, and sometimes more than one baby.

### Natural spawning

Modern Chickens does not use a separate population system. It adds its birds to the normal `CREATURE` spawn pool and respects the shared mob cap.

+ Modern birds are added to biomes that already have a vanilla chicken spawn. Vanilla chicken entries are left untouched for compatibility with biome mods.
+ Default broods are 1 to 2 birds. Roosters spawn alone at low weight.
+ Only tier 1 breeds with a spawn type other than `NONE` spawn naturally, unless a chicken has `allowNaturalSpawn` enabled. Breeds with parents stay breeding-only by default.
+ The weight of Modern Chickens in a biome follows `general.spawnProbability` (default 10, the same as the vanilla chicken). Inside the pool, lower tiers are more common than higher ones, and a per-chicken spawn weight can override that (`spawnWeight` in KubeJS, see [KubeJS Support](#kubejs-support)).
+ Snowy biomes use 75% of the base weight and the End uses 50%. The Nether weight is scaled by `general.netherSpawnChanceMultiplier`.
+ Mega Chickens have their own rare rule, see [Mega Chickens](#mega-chickens).

#### Spawn types

| Spawn type | Where |
| --- | --- |
| `NORMAL` | Overworld biomes that are not snowy |
| `SNOW` | Biomes tagged `#c:is_snowy` |
| `HELL` | The Nether (also makes the chicken fire-immune) |
| `END` | The End |
| `NONE` | Never spawns naturally |

#### Per-chicken spawn rules

Some basic chickens appear only where it makes sense, even in biomes without vanilla chickens:

| Chicken | Where it spawns |
| --- | --- |
| Sand Chicken | Beaches and deserts |
| Snowball Chicken | Frozen biomes with ice or snow |
| White, Log and Flint chickens | Any Overworld land biome except deserts, beaches, oceans and mushroom islands |
| Quartz Chicken | Every Nether biome, fortresses included |
| Soul Sand Chicken | Soul Sand Valleys and Nether fortresses |
| Ender Chicken | The End, End cities included |

The Ice Chicken does not spawn naturally: you get it by breeding. Every other chicken follows its own spawn type from the table above.

### Spawn-plan datapacks

You can tune each spawn type without touching the config. Place JSON files in:

```text
data/<namespace>/chickens/spawn_plans/
```

Each file overrides one spawn type. Reloading datapacks (or restarting the server) reapplies them, and removing the file restores the defaults. If two files target the same spawn type, a warning is logged and the later one wins.

| Field | Type | Behaviour |
| --- | --- | --- |
| `spawn_type` | String, required | `normal`, `snow`, `end` or `hell`. Chooses which biome bucket the file applies to. |
| `spawn_weight` | Integer | Absolute weight for that bucket. When omitted the weight derived from `chickens.toml` is used. |
| `weight_multiplier` | Number | Multiplies the configured weight instead of replacing it. Cannot be combined with `spawn_weight`. |
| `min_brood_size` | Integer | Minimum group size. |
| `max_brood_size` | Integer | Maximum group size. It is raised to the minimum if smaller. |
| `spawn_charge` | Number | Mob charge used by the biome spawn settings (vanilla uses it to limit density). |
| `energy_budget` | Number | Spawn energy budget used together with the mob charge. |

All numbers must be greater than zero, otherwise the file is ignored with a warning. Brood sizes are always capped at 2.

Example: more overworld chickens, in groups of at most two:

```json
{
  "spawn_type": "normal",
  "weight_multiplier": 1.5,
  "min_brood_size": 1,
  "max_brood_size": 2
}
```

The old `overworldSpawnChance`, `netherSpawnChance` and `endSpawnChance` keys still load so old configs keep working, but they no longer force spawns next to players.

### Commands

All `/chickens` commands need permission level 4 (operator).

```text
/chickens spawn multiplier <value>
/chickens spawn debug <true|false>
/chickens spawn summon <chickenNameOrId>
/chickens spawn summon_random [normal|snow|end|hell]
/chickens givechickenitem <chicken> <growth> <gain> <strength> <amount>
/chickens custom list
/chickens export breeding
/chickens kill
```

| Command | What it does |
| --- | --- |
| `spawn multiplier <value>` | Multiplies every biome spawn weight (0 to 1000). Set it back to `1` to restore the defaults. |
| `spawn debug <true\|false>` | Reports each natural chicken spawn in chat with its breed and coordinates. |
| `spawn summon <chickenNameOrId>` | Spawns that breed next to you. Accepts the numeric id, the entity name or the display name. |
| `spawn summon_random [type]` | Spawns a random chicken from the given spawn type bucket (`normal` by default). |
| `givechickenitem` | Gives Chicken Items with the stats you choose (1 to 10 each, amount 1 to 16). |
| `custom list` | Lists the custom chickens that are loaded. |
| `export breeding` | Writes the breeding graph to `logs/chickens.gml` in the game folder. |
| `kill` | Removes every Modern Chickens chicken in the current dimension, without drops. |

***

## Wood variants and the Breeze Chicken

Some chickens come in one variant per wood. Every variant lays its own item, does not spawn naturally (you get it by breeding) and has its own entity texture and inventory icon, with the same design as the base chicken.

### Log chickens

All of them are bred from the **Log Chicken** and a dye chicken that matches the wood.

| Chicken | Lays | Second parent |
| --- | --- | --- |
| Spruce Log Chicken | Spruce Log | Brown Chicken |
| Birch Log Chicken | Birch Log | White Chicken |
| Jungle Log Chicken | Jungle Log | Brown Chicken |
| Acacia Log Chicken | Acacia Log | Red Chicken |
| Dark Oak Log Chicken | Dark Oak Log | Black Chicken |
| Mangrove Log Chicken | Mangrove Log | Red Chicken |
| Cherry Log Chicken | Cherry Log | Pink Chicken |
| Bamboo Block Chicken | Block of Bamboo | Green Chicken |
| Crimson Stem Chicken | Crimson Stem | Purple Chicken |
| Warped Stem Chicken | Warped Stem | Green Chicken |
| Pale Oak Log Chicken (Minecraft 26.1.2 only) | Pale Oak Log | Gray Chicken |

### Door chickens

The **Door Chicken** lays an Oak Door. There is one more for every other wood, and each lays the door of its own wood. In Minecraft 1.21.1 and 26.1.2 they are bred from the Door Chicken and the log chicken of the same wood:

| Chicken | Lays | Second parent |
| --- | --- | --- |
| Spruce Door Chicken | Spruce Door | Spruce Log Chicken |
| Birch Door Chicken | Birch Door | Birch Log Chicken |
| Jungle Door Chicken | Jungle Door | Jungle Log Chicken |
| Acacia Door Chicken | Acacia Door | Acacia Log Chicken |
| Dark Oak Door Chicken | Dark Oak Door | Dark Oak Log Chicken |
| Mangrove Door Chicken | Mangrove Door | Mangrove Log Chicken |
| Cherry Door Chicken | Cherry Door | Cherry Log Chicken |
| Bamboo Door Chicken | Bamboo Door | Bamboo Block Chicken |
| Crimson Door Chicken | Crimson Door | Crimson Stem Chicken |
| Warped Door Chicken | Warped Door | Warped Stem Chicken |
| Pale Oak Door Chicken (Minecraft 26.1.2 only) | Pale Oak Door | Pale Oak Log Chicken |

In Minecraft 1.20.1 there are no wood log chickens besides the Cherry one, so the second parent is a chicken of a matching colour: Log Chicken (Spruce), White Chicken (Birch), Green Chicken (Jungle), Orange Chicken (Acacia), Brown Chicken (Dark Oak), Red Chicken (Mangrove), Cherry Log Chicken (Cherry), Lime Chicken (Bamboo), Netherwart Chicken (Crimson) and Cyan Chicken (Warped).

### Other new breeds

| Chicken | Lays | Parents | Versions |
| --- | --- | --- | --- |
| Breeze Chicken | Breeze Rod | Snowball Chicken + Ender Chicken (White Chicken + Ender Chicken in 26.1.2) | 1.21.1 and 26.1.2 |
| Resin Brick Chicken | Resin Brick | Clay Chicken + Orange Chicken | 26.1.2 only |

***

## Roosts, Henhouses and Nests

The production side of the mod: blocks that hold chickens and collect what they lay, and the Roosters, Nests and Incubator that speed everything up.

### Roost

The **Roost** is the backbone of any chicken farm. Put Chicken Items inside and it periodically produces their configured drops into its internal output slots. No food, no mob AI, no lag.

+ **Chickens:** one slot that holds a stack of up to 16 Chicken Items of the same breed and stats.
+ **Output:** four output slots that fill over time. Output rate scales with the Growth, Gain and Strength of the birds and with how many share the Roost.
+ **Upgrades:** two upgrade slots, for Speed Upgrades (each adds 20% speed, up to 5) and Stack Upgrades (up to 4).
+ **Boosts:** a Nest or Mechanical Nest aura nearby, and upgrades. All of them stack.

Global production speed is controlled by `general.roostSpeed`.

### Roost Collector

The **Roost Collector** pulls finished output from nearby Roosts and Mechanical Roosts into its own storage, so you stop emptying Roosts by hand. Hoppers or item pipes can then take items from it.

+ Its search range is `general.collectorScanRange` (default 4).
+ A Range Upgrade widens the area it services (up to 4 upgrades).

### Henhouse

The **Henhouse** collects the drops of live chickens that wander nearby into its own inventory. It is useful for Dragon Eggs, Nether Stars and other drops you want without placing the chickens in a Roost.

+ It runs on **hay bales** or on FE/RF from any standard energy provider. One unit of charge collects one item. A hay bale provides 100 units, and spent hay becomes dirt.
+ Drops land in a 3x3 output inventory that hoppers or item pipes can empty from below.
+ It comes in every wood type: Oak, Spruce, Birch, Jungle, Acacia, Dark Oak, Mangrove, Cherry, Bamboo, Crimson and Warped, plus Pale Oak in Minecraft 26.1.2. The recipe is the same for all, using the matching planks.

### Rooster

![Rooster](https://i.imgur.com/d49iLC3.png)

Roosters are utility birds inspired by the Hatchery mod. They never lay eggs; their job is to support breeding and Roost production.

+ **Normal chicken AI:** they wander, follow chicken food, panic and look for nearby adult hens.
+ **Seed charge:** right-click a rooster with an empty hand or chicken food to open its small inventory. Items in `#minecraft:chicken_food` are accepted. Every pair of seeds becomes two points of seed charge.
+ **Fertilisation:** a charged adult rooster looks for a nearby adult non-rooster chicken, spends two seed-charge points and triggers breeding. The hen decides the offspring type and genetics, so custom hens keep their lineage and stats.
+ **Item form:** the Chicken Catcher turns a mature rooster into a Chicken Item marked as a rooster. It can be placed back in the world or inserted into a Nest.
+ **Roost synergy:** Roosts look for active Nests within the rooster-aura range. Roosters in an active Nest add a production bonus on top of the base Roost speed.

| Key | Default | Description |
| --- | ---: | --- |
| `general.roosterAuraMultiplier` | `1.25` | Roost production multiplier for one active rooster. Each extra rooster adds the same bonus on top, so `1.25` with three roosters is `1 + 3 x 0.25 = 1.75` times the base rate. A value of `1.0` or less disables the bonus. |
| `general.roosterAuraRange` | `4` | Horizontal radius, in blocks, where Roosts look for active Nests. `0` disables the aura. |
| `general.roostSpeed` | `1.0` | Global Roost speed multiplier, applied before the aura. |

### Nest

![Nest](https://i.imgur.com/0Pqh6ng.png)

The **Nest** turns captured roosters and seeds into an aura that boosts nearby Roosts. It does not produce items by itself.

+ **Two slots:** a seed slot on the left and a rooster slot on the right.
+ **Seeds:** the seed slot accepts the `chickens:nest_seeds` item tag, which holds wheat, beetroot, melon and pumpkin seeds by default. Packs can extend it, see [KubeJS Support](#kubejs-support).
+ **Rooster slot:** accepts only rooster-marked Chicken Items. Regular Chicken Items belong in Roosts or Breeders.
+ **Automation:** the Nest exposes sided inventory access for hoppers and item pipes.
+ **Aura fuel:** when at least one rooster is present, the Nest consumes one seed at a time and turns it into aura time. It pauses when no rooster is present. When the seeds run out the aura lapses.
+ **Rooster cap:** only up to the configured number of roosters counts towards the aura. Extra roosters do not make it stronger.

| Key | Default | Description |
| --- | ---: | --- |
| `general.nestMaxRoosters` | `1` | Maximum roosters counted by one Nest (clamped to 1-16). |
| `general.nestSeedDurationTicks` | `1200` | Aura time of one seed in ticks; 1200 is 60 seconds. `0` disables aura production. |

### Incubator

![Incubator](https://i.imgur.com/5pxcUQB.png)

![Incubator GUI](https://i.imgur.com/a7w4Cdl.png)

The **Incubator** is an RF-powered machine that turns Modern Chickens spawn eggs into portable Chicken Items with default 1/1/1 stats. The items can go into Roosts or Breeders, or back into the world as entities. It is the usual bridge between the Avian Dousing Machine and your production line.

+ **Input:** the left slot accepts Modern Chickens spawn eggs.
+ **Output:** the right slot produces the matching Chicken Item.
+ **Energy:** it pulls RF from adjacent blocks through the NeoForge energy capability and shows the stored energy in its GUI.
+ **Processing:** each operation uses a 200-tick progress bar by default and reserves the configured RF cost as it advances.
+ **Automation:** eggs go in from the top or sides, and Chicken Items come out from the bottom.

| Key | Default | Description |
| --- | ---: | --- |
| `general.incubatorEnergyCost` | `10000` | RF cost per Chicken Item (minimum 1). |
| `general.incubatorCapacity` | `100000` | Internal RF capacity. |
| `general.incubatorMaxReceive` | `4000` | Maximum RF received per tick from adjacent blocks. |

### Mechanical Roost, Mechanical Nest and upgrades

These are the powered, late-game versions of the blocks above. Their numbers are in [Configuration](#configuration).

+ **Mechanical Roost:** an RF-powered Roost with four independent chicken rows, each with its own output storage, so four different breeds can run in one block without mixing their drops.
+ **Mechanical Nest:** powered by RF and a **Robot Rooster** instead of seeds. It keeps an aura that boosts nearby Roosts and Mechanical Roosts for as long as it has power. Its range is fixed (`general.mechanicalNestRange`, default 5) and Range Upgrades do not apply to it.
+ **Robot Chickens and Robot Roosters:** feed eligible machine upgrades to a Smart Chicken to convert it into a Robot Chicken (it needs a random amount between 8 and 48 upgrades). Pair a Robot Chicken with a Rooster in the Overworld to begin a two-minute conversion into a Robot Rooster.
+ **Upgrade modules:** Speed shortens the production cycle, Stack gives more output per cycle, Storage Capacity enlarges the internal buffer, Range widens what a Collector or Nest services, and RF raises energy capacity and throughput.
+ **Machine Configurator:** right-click a machine face to cycle its item, fluid, chemical and energy mode between Disabled, Input, Output and Input/Output. Sneak right-click steps backwards through the modes.

***

## Avian Machines

The Avian machines turn eggs into fluids, chemicals and power, and turn reagents into new chickens. The full chain is:

**Resource chicken -> liquid, chemical or gas egg -> converter buffer -> pipes, tanks or machines**

### Dynamic eggs

At startup Modern Chickens creates a liquid egg for registered fluids that have a bucket, and a chemical egg or gas egg for every Mekanism chemical or gas. Generated eggs take the name and colour of their resource. The chickens that lay these eggs exist when the mod, `custom_chickens.toml` or a KubeJS script defines them, so a new fluid always gets an egg, but a chicken for it is only there if someone defines one.

Liquid, chemical and gas eggs can be switched off with `general.enableFluidChickens`, `general.enableChemicalChickens` and `general.enableGasChickens`.

![Dynamic fluid eggs](https://i.imgur.com/37OGGEr.png)

![Dynamic chemical eggs](https://i.imgur.com/jG71Xpp.png)

### Fluid Converter and Chemical Converter

![Avian Fluid and Chemical Converters](https://i.imgur.com/kokLuyI.jpeg)

Liquid and chemical eggs no longer need to be placed by hand. Put a liquid egg in the **Avian Fluid Converter**, or a chemical or gas egg in the **Avian Chemical Converter** (needs Mekanism). The converter cracks the shell, stores the contents in an internal buffer and feeds adjacent tanks, pipes, tubes or machines every tick. Which fluid or chemical you get depends on the breed that laid the egg.

+ **JEI:** lists every supported egg and the volume it produces. The converter block is a JEI catalyst.
+ **Monitoring:** Jade and WTHIT show the resource name, stored amount and capacity without opening the GUI.
+ **Automation:** pair it with normal fluid or chemical transport to move experience, biofuel, radioactive waste and other resources straight from the coop.

| Key | Default | Description |
| --- | ---: | --- |
| `general.avianFluidConverterCapacity` | `8000` | Fluid buffer in mB. |
| `general.avianFluidConverterTransferRate` | `2000` | Fluid transfer in mB per tick. |
| `general.avianChemicalConverterCapacity` | `8000` | Chemical buffer. |
| `general.avianChemicalConverterTransferRate` | `2000` | Chemical transfer per tick. |
| `general.liquidEggHazardsEnabled` | `true` | Hazard tooltips and placement effects of hazardous eggs. |

### Dousing Machine

![Converting chemicals](https://i.imgur.com/fwZnEtI.jpeg)

![Converting liquids](https://i.imgur.com/Ge7zx4b.jpeg)

The **Avian Dousing Machine** creates new chickens. It consumes a chicken, a stored reagent and RF, and produces the matching chicken spawn egg, so you can unlock breeds in survival without commands or manual registry edits.

+ **Input:** place a Smart Chicken spawn egg or captured Smart Chicken in the input slot. Only Smart Chickens are accepted as blank templates by the automatic path.
+ **Fluid reagent:** pipe a fluid into the built-in tank, often from an Avian Fluid Converter.
+ **Chemical reagent:** feed a Mekanism chemical or gas into the internal buffer, directly or through an Avian Chemical Converter. When both reagent types are available the machine prefers the chemical buffer.
+ **Output:** one Smart Chicken and the required reagent are consumed to create the spawn egg of the matching chicken. That chicken lays the matching liquid or chemical egg.
+ **Adjacent transport:** the machine can pull compatible fluids and chemicals from adjacent tanks, pipes, tubes or converters.
+ **Item reagents:** right-click the machine while holding the item reagent. They do not go into the two visible slots.
+ **JEI and Jade/WTHIT:** the dousing category lists reagents, costs, RF and output spawn eggs, and the overlays show stored reagent, energy and progress.

Which chickens the automatic path can create is decided by `allowDousing` in each chicken table. With `general.allowAllLiquidChemicalDousing` on (the default) every chicken whose lay item is a liquid or chemical egg can be created this way too. The fluid cost per cycle is `liquidDousingCost` (default 10000 mB).

Dousing is also data-driven. Datapacks and KubeJS can add or replace recipes of the type `chickens:avian_dousing`, which also work with items as input or result. See [KubeJS Support](#kubejs-support).

**Liquid or Mekanism chemical -> egg -> buffered converter -> Avian Dousing Machine -> dedicated chicken**

![Avian Dousing Machine process](https://i.imgur.com/kSI861D.gif)

#### Boss Chickens via dousing

Dragon and Wither Chickens cannot be bred. They must be infused in the Dousing Machine.

1. **Base chicken.** For a Dragon Chicken place an **Obsidian Chicken** in the input slot. For a Wither Chicken place a **Soul Sand Chicken**.
2. **Special buffer.** Dragon: insert Dragon's Breath bottles. Wither: insert Nether Stars. Right-click the machine while holding the item. Each item adds 100 mB and the buffer needs 1000 mB, so 10 items.
3. **Power.** The machine consumes the configured RF during infusion (10,000 RF by default).
4. **Infusion.** When the buffer is full and there is enough RF, the base chicken is consumed and replaced by the boss chicken spawn egg. A Dragon Chicken lays Dragon Eggs and a Wither Chicken lays Nether Stars.
5. **Automate.** Put the result in a Roost or Henhouse to farm them hands-free.

These two use the recipes `chickens:avian_dousing_dragon` and `chickens:avian_dousing_wither`, which you can remove or replace.

### Flux Converter and Redstone Flux generation

![Redstone Flux Eggs](https://i.imgur.com/WklUeVL.png)

The **Redstone Flux Chicken** is a Tier 3 breed made from Redstone and Glowstone chickens. It lays **Flux Eggs** that contain RF.

+ A base Flux Egg stores 1000 RF.
+ Each Growth, Gain or Strength point above 1 adds 100 RF to the egg, so a 10/10/10 chicken produces up to 3700 RF per egg.
+ Gain also scales the drop stack, so a 10/10/10 chicken can produce three Flux Eggs per cycle.
+ The **Avian Flux Converter** processes one Flux Egg at a time, stores the energy in an internal battery and exports RF to adjacent machines or batteries. Conversion is one-to-one. Empty shells are discarded and stored RF is kept when the block is broken.

Typical setup: a Roost full of Redstone Flux Chickens, a Collector and an Avian Flux Converter make a fully passive generator.

| Key | Default | Description |
| --- | ---: | --- |
| `general.fluxEggCapacityMultiplier` | `1.0` | Scales the RF stored in Flux Eggs. |
| `general.avianFluxCapacity` | `50000` | Converter capacity in RF. |
| `general.avianFluxMaxReceive` | `4000` | Maximum RF received per tick. |
| `general.avianFluxMaxExtract` | `4000` | Maximum RF exported per tick. |
| `general.avianFluxEffectsEnabled` | `true` | Light and particle effects. Turning it off does not stop energy transfer. |

Average output per Roost with default settings, assuming continuous feeding and no extra boosts (the average lay time of the Redstone Flux Chicken is about 27,000 ticks):

| Installation | RF/t per Roost | RF/s per Roost |
| --- | ---: | ---: |
| 1 base chicken (1/1/1) | about 0.04 | about 0.8 |
| 1 max-stat chicken (10/10/10) | about 4.11 | about 82.2 |
| 16 max-stat chickens (full Roost) | about 65.78 | about 1,315.6 |

These are estimates from the project documentation. Real output varies with the random lay timer and `roostSpeed`.

#### Roost Generator

The **Roost Generator** burns nothing and runs on chickens. Load it with Redstone Flux Chickens (up to 16 in its slot) and it generates FE/t that scales with the number of birds and their stats, exporting the energy to adjacent machines. It has its own family of upgrades (Capacity, Efficiency, Output, Exciter, Stabilizer, Surge and Governor), and its balance keys start with `general.roostGenerator` in `chickens.toml`, see [Configuration](#configuration).

| Upgrade | Effect |
| --- | --- |
| Capacity | Doubles the buffer per upgrade, up to four. |
| Efficiency | Plus 10 percent generation per upgrade, up to four. |
| Output | Plus 12.5 points of output ratio per upgrade, up to four. |
| Exciter | Plus 25 percent generation but adds 20 points of swing per upgrade. Eight of them unlock overdrive. |
| Stabilizer | Cancels 10 points of Exciter swing per upgrade, up to 40 percent. |
| Surge | Above 75 percent buffer, multiplies the output ratio by 1.15 per upgrade, up to 1.6x. |
| Governor | Trims 10 points of positive Exciter swing per upgrade and converts half of it into guaranteed generation. |

***

## Mega Chickens

![Mega Chicken](https://i.imgur.com/2lmsG6r.png)

![Mega Chicken with equipment](https://i.imgur.com/iq5UhW9.png)

The **Mega Chicken** is a rare, oversized, rideable utility chicken with taming, saddles, two-chest cargo, breed-based appearances and recoverable portable storage.

### Finding and taming one

+ **Rare natural spawn:** Mega Chickens are added to biomes that already spawn vanilla chickens. A normal animal spawn must pass first, followed by a 1-in-128 Mega Chicken roll.
+ **Spawn Egg:** the Mega Chicken Spawn Egg is available for controlled spawning and testing.
+ **No breeding:** Mega Chickens cannot breed and are not part of the resource-chicken breeding tree.
+ **Food-based taming:** feed a wild Mega Chicken items from the `#minecraft:chicken_food` tag. The amount needed is random between 16 and 64 items and is influenced by the individual chicken's health, movement speed and jump strength. The remaining amount is shown while you tame it.

### Riding and cargo

+ A tamed Mega Chicken can be ridden with a normal saddle.
+ It accepts up to two vanilla chests, with 27 slots each, for 54 cargo slots in total.
+ The inventory screen is a horse-style equipment and cargo screen, and the owner manages the saddle, chests and cargo there.
+ A chest cannot be removed while its cargo is still occupied. Empty that section first.

### Appearance

#### Breed appearance

Mega Chickens can wear the look of a captured breed:

1. Capture a non-rooster chicken as a Chicken Item. It must have exactly 10/10/10 Growth, Gain and Strength.
2. The owner right-clicks the tamed Mega Chicken with that item.
3. The item is consumed and the Mega Chicken stores that breed as its appearance.
4. If `textures/entity/megachicken/<breed>.png` exists it is used. Otherwise the normal tamed Mega Chicken texture is used.

![Mega Chicken with a saddle and chests](https://i.imgur.com/T5yOSsl.png)

![Mega Chicken appearance examples](https://i.imgur.com/6imh12c.png)

#### Skin crates, robot skins and size

+ **Skin crates:** there are 13 themed crates (Aviator, Big Brain, Creeper, Deep Dark, Dodo, Duck, Fox, Pink, Rambo, Reptar, Toxic, Valentine's and Zombie). The owner right-clicks the Mega Chicken with a crate to apply the skin. Crates are rare drops (1% chance) from the Ender Dragon, the Wither, the Warden and the Elder Guardian.
+ **Robot skins:** the owner can use a Robot Chicken or Robot Rooster item on the Mega Chicken to give it a robotic look.
+ **Size:** a Nether Star makes the Mega Chicken bigger and a Dragon's Breath bottle makes it smaller, in steps of 0.4 and within a limit of 2.0 either way. Each use consumes the item, and only the owner can resize a tamed one.

### Capture, storage and revival

+ The Chicken Catcher can capture only a tamed, owned Mega Chicken that is not being ridden.
+ A captured Mega Chicken becomes a **Mega Chicken** item (stack size one) that stores its owner, appearance, health and attributes, saddle, chests, cargo and other saved data.
+ A live captured item can be placed directly on a block, or used while looking at a block.
+ If a Mega Chicken dies it creates a protected **revival item** instead of ordinary death loot. The item keeps the Mega Chicken's data and restores it at full health.
+ To activate a revival item, hold a Nether Star in your offhand and right-click the item. The Nether Star is consumed. Then right-click a block with the item to restore the Mega Chicken.
+ Revival item entities are fire-resistant, invulnerable, have no gravity and never despawn, so the item cannot be lost to fire or despawning.
+ Live captured items do not need a Nether Star. Only the death/revival form does.

***

## Radioactive Chickens

![Radioactive eggs](https://i.imgur.com/Fj9whGz.png)

Radioactive content is an optional integration with **Mekanism's radiation system**. Modern Chickens does not add a separate radiation mechanic and does not need Mekanism for the core breeding.

### Radioactive breeds

The built-in radioactive resource breeds are:

+ **Radioactive Waste Chicken**: produces Mekanism radioactive waste eggs.
+ **Uranium Chicken**
+ **Yellorium Chicken**
+ **Blutonium Chicken**
+ **Uraninite Chicken**
+ **Plutonium Pellet Chicken**
+ **Polonium Pellet Chicken**
+ **Antimatter Pellet Chicken**

Mekanism chemicals and gases are inspected at runtime. If Mekanism reports a chemical as radioactive, its generated Chemical Egg or Gas Egg is treated as radioactive automatically, with no hardcoded list and no config edit. This also covers radioactive chemicals added by other mods.

### What counts as radioactive

The radiation bridge recognises:

+ Liquid, chemical and gas eggs with radioactive content.
+ Spawn eggs and captured Chicken Items of radioactive breeds, and live radioactive chickens.
+ Radioactive fluids or chemicals stored in the Avian Fluid Converter, Avian Chemical Converter or Avian Dousing Machine.

Ordinary resource items that a radioactive chicken lays or drops, such as a uranium ingot, do not irradiate you by themselves.

### Safety behaviour

+ **Live radioactive chickens** show Mekanism radiation particles, emit radiation around them with the same intensity as a radioactive egg, and are immune to Mekanism radiation damage themselves.
+ **Dropped radioactive items** (eggs, Chicken Items, spawn eggs) create a low-level Mekanism radiation source and show warning particles. These sources are removed a couple of seconds after the emitter is gone.
+ **Carried items** in the inventory, armor slots or offhand add a small, capped amount of Mekanism radiation. The dose is cleared once you carry nothing radioactive and stand outside every radiation zone.
+ **Stored contents** in supported machines and loaded inventories emit a small source and warning particles while the content stays inside.
+ **Breaking a loaded Dousing Machine matters.** Its radioactive chemical contents are spilled through Mekanism's radiation API when the machine is removed, so dismantle an active radioactive setup carefully.
+ The radiation scan skips chests that have not been opened yet, so it does not fill structure chests with loot.

Radioactive liquid eggs show a hazard tooltip and can briefly apply Wither when a non-creative player places them, while `general.liquidEggHazardsEnabled` is on. Chemical and gas eggs show their radioactive hazard in the tooltip. Turning that setting off removes the liquid-egg tooltip and placement effects, but it does not stop the Mekanism radiation emitted by radioactive items or stored contents.

***

## Void Miner Chickens

These chickens need the mod **Void Miners Remastered**. It adds one Miner Chicken per tier: Amethystine, Aurantium, Azurine, Caerium, Citrinetine, Rosarium and Rubetine.

+ **They cannot be bred.**
+ **How to get one:** right-click a normal chicken with the **Frame** of the tier you want (`voidminersremastered:<tier>_frame`, for example the Amethystine Frame) and it becomes that Miner Chicken. The Frame is consumed.
+ **Output:** a Miner Chicken always lays 24 crystals of its tier, whatever its stats are, even at 10/10/10.
+ **Speed:** they are very slow, so keep a few in Roosts and be patient.

***

## Integrated Mods

Prebuilt integrations register only when their parent mod is loaded, so every chicken below appears only if the matching mod (or the resource it produces) exists in your instance. The exact roster depends on your mods. JEI and the Analyzer are the authoritative in-game references.

Metal chickens for common ingots (copper, tin, zinc, lead, nickel, silver and similar) also appear when the matching ingot exists. The mod does not invent chickens for unknown mods: only chickens written in the mod, in `custom_chickens.toml` or in KubeJS exist. If you want one for a mod that is not listed, see [Custom Chickens](#custom-chickens).

| Mod | Chickens |
| --- | --- |
| Applied Energistics 2 | Certus Quartz, Charged Certus, Silicon, Fluix, Sky Stone |
| Applied Energistics 2 circuits | Printed Silicon, the Logic, Calculation and Engineering Processors and their Printed Circuits, plus the processors of Advanced AE, ExtendedAE and MEGA Cells |
| Extended AE / Advanced AE | Entro Alloy, Quantum Alloy, Entro Crystal |
| Applied Fluix / Applied Generators | Applied Fluix Crystal, Ember Crystal |
| Mekanism | Fluorite, HDPE Pellet, Plutonium Pellet, Polonium Pellet, Antimatter Pellet |
| Mekanism Extras | Naquadah ingots, fluids and chemicals |
| EvilCraft | Blood |
| Just Dire Things | Celestigem, Eclipse Alloy, Time Crystal |
| Industrial Foregoing | Plastic, Rubber |
| Avaritia | Neutron Pile, Infinity Ingot |
| RFTools Base | Dimensional Shard |
| Beyond Dimensions | Shattered Space-Time Crystal |
| Applied Flux | Redstone Crystal |
| SpectreThings / Irregular Implements | Ectoplasm (one consolidated chicken when either mod is present) |
| Draconic Evolution | Small Chaos Fragment |
| Mystical Agriculture | Inferium, Prudentium, Tertium, Imperium, Supremium and Insanium essences |
| Mystical Agriculture addons | One chicken for every tier essence of the addons you have (Soulium, Awakened Supremium, Awakened Draconium, Lightium, Ornium, Ouranium, Tornium) plus a Soulstone Cobble chicken |
| Powah | Uraninite |
| Flux Networks | Flux Dust |
| Actually Additions | Black Quartz, Restonia, Diamatine, Emeradic, Enori, Palis and Void Crystals |
| Extreme Reactors | Yellorium, Graphite, Cyanite and Blutonium |
| Ender IO | Electrical Steel, Energetic Alloy, Vibrant Alloy, Redstone Alloy, Conductive Iron, Pulsating Iron, Dark Steel, Soularium |
| Ender IO Evolution | Construction Alloy, Crude Steel, Crystalline Alloy, Crystalline Pink Slime, Energetic Silver, Melodic Alloy, Stellar Alloy, Vivid Alloy |
| Immersive Engineering | Registered ingot and fluid resources, including uranium-related content when present |
| Thaumaturge | Thaumium, Void Metal, Alchemical Brass, Quicksilver, Amber, Alumentum, Salis Mundus, Cinnabar, the seven mine crystals and the native clusters (Iron, Copper, Gold, Tin, Lead, Silver, Cinnabar and Quartz) |
| Astral Sorcery | Stardust, Starmetal, Rock Crystal, Celestial Crystal, Aquamarine, Resonating Gem, Lumen Crystal |
| Ultimate Armoury: Tools And Weapons | JoanFoite, Mushashite, Nadienite, Steel |
| Allthemodium | Allthemodium, Vibranium, Unobtainium and the three alloys that mix them |
| Void Miners Remastered | One Miner Chicken per tier, see [Void Miner Chickens](#void-miner-chickens) |
| Energized Power, Ad Astra, Oritech, Twilight Forest, Mystical Extended Tier, Extended Crafting, Create Encased, Masterful Botany, Extra Botany | More metals in the Bronze Chicken style |
| Vanilla | Amethyst Shards, Nether Stars, Dragon Eggs, Breeze Rods, Resin Bricks (Minecraft 26.1.2 only), and the Door Chicken with one variant for every wood type (see [Wood variants](#wood-variants-and-the-breeze-chicken)) |

Dragon and Wither Chickens are special: they are made with the Avian Dousing Machine, see [Avian Machines](#avian-machines).

![Look at all these chickens](https://media1.tenor.com/m/hRVtp7V06GQAAAAd/look-at.gif)

***

## Custom Chickens

![Custom Chickens](https://i.imgur.com/3jxZfxf.gif)

You can edit existing chickens and add new ones without recompiling the mod. After the first run Modern Chickens generates `config/custom_chickens.toml`, which contains every stock `[chickens.<name>]` table and is also where your own chickens go. Global options live in `config/chickens.toml` (see [Configuration](#configuration)).

### Workflow

1. Start the client or dedicated server once so the files are created.
2. **Stop Minecraft completely** before editing. The files are not hot-reloaded.
3. Keep TOML types right: booleans are `true`/`false`, numbers are unquoted, text is quoted.
4. Save and restart. On a dedicated server, edit the server's files, because its `custom_chickens.toml` decides the roster players see.
5. Check the log for the first warning if something does not show up. Invalid entries are rejected with a warning and do not stop the rest of the roster from loading.

The table name is the registry name. Quote it when it has spaces, for example `[chickens."Steel Chicken"]`. A stock name edits that existing chicken instead of creating a duplicate. A new name creates a new chicken.

### Editing a stock chicken

Only the fields you write are changed. Missing fields keep the mod default.

```toml
# Disable a chicken
[chickens.DiamondChicken]
enabled = false

# Let Gold Chicken spawn naturally in the Overworld
[chickens.GoldChicken]
enabled = true
spawnType = "NORMAL"
allowNaturalSpawn = true

# Make the White Chicken lay three bones
[chickens.WhiteChicken]
layItemAmount = 3
dropItemAmount = 1
```

For stock chickens the editable values are the fields in the first table below. Textures and colours are creation fields: the look of a built-in chicken stays defined by the mod.

| Field | Type | Default | Behaviour |
| --- | --- | --- | --- |
| `enabled` | Boolean | `true` | Enables the chicken in registries, breeding and production. A disabled parent also disables the breeds that depend on it. |
| `layCoefficient` | Decimal | `1.0` | Multiplies the lay time. Below 1 is faster, above 1 is slower. |
| `spawnType` | String | From the definition | `NORMAL`, `SNOW`, `END`, `HELL` or `NONE`. See [Chickens and Breeding](#chickens-and-breeding). |
| `allowNaturalSpawn` | Boolean | From the definition | Lets a chicken with parents enter the natural spawn candidates. It is separate from `spawnType`. |
| `allowDousing` | Boolean | `false` | Lets the Avian Dousing Machine create this chicken from its fluid or chemical. Keep it for intentional progression starters. |
| `parent1`, `parent2` | String | From the definition, or empty | Breeding parents, case-insensitive. Empty means no parent. Both must resolve to keep the lineage. |
| `layItemName` | String | From the definition | Item id the chicken lays, such as `minecraft:bone`. It must exist in the item registry. |
| `layItemAmount` | Integer | `1` or from the definition | Items per lay, capped at the stack limit. |
| `layItemMeta` | Integer | `0` or from the definition | Liquid-egg variant. Ordinary items ignore it. |
| `dropItemName` | String | From the definition, or the lay item | Item id dropped when the chicken dies. |
| `dropItemAmount` | Integer | `1` or from the definition | Death-drop count, capped at the stack limit. |
| `dropItemMeta` | Integer | `0` or from the definition | Variant of the death-drop item when supported. |
| `liquidDousingCost` | Integer | `10000` | Fluid used by the Dousing Machine, normally mB. At least 1. |

### Creating a new chicken

A new table uses the same fields plus the presentation fields below.

| Field | Required | Type | Behaviour |
| --- | --- | --- | --- |
| Table name | Yes | String | Unique registry name. |
| `id` | No | Integer | Positive registry id. Leave it out to get the next free id. Duplicate ids are rejected. |
| `texture` | Unless generated | Resource location | In-world texture. Paths are normalised to lowercase. |
| `itemTexture` | No | Resource location | Sprite for the Chicken Item and JEI. Using it keeps the sprite exactly as drawn, with no tint. |
| `layItemName` | Yes | Resource location | Item the chicken lays. It must already exist. |
| `layItemAmount`, `layItemMeta` | No | Integer | Amount (default 1) and liquid-egg variant (default 0). |
| `dropItemName`, `dropItemAmount`, `dropItemMeta` | No | | Death drop. If omitted the lay item is used. |
| `backgroundColor` | No | Hex or decimal | Colour as `#RRGGBB`, `RRGGBB` or a decimal. Defaults to white. |
| `foregroundColor` | No | Hex or decimal | Accent colour. Defaults to yellow. |
| `parent1`, `parent2` | No | String | Existing chicken names. Both must resolve for breeding to stay configured. |
| `spawnType` | No | String | `NORMAL`, `SNOW`, `END`, `HELL` or `NONE`. Defaults to `NORMAL`. |
| `layCoefficient` | No | Decimal | Defaults to 1.0. Negative values become 0. |
| `displayName` | No | String | Literal in-game name. |
| `generatedTexture` | No | Boolean | When true, the white chicken texture is allowed as a fallback and the chicken is tinted with the two colours. |
| `enabled` | No | Boolean | Defaults to true. |
| `allowNaturalSpawn` | No | Boolean | Lets a chicken with parents join natural spawning. |
| `allowDousing` | No | Boolean | Lets the Dousing Machine create it. |

```toml
[chickens."Copper Chicken"]
texture = "chickens:textures/entity/copperchicken.png"
itemTexture = "chickens:textures/item/chicken/copperchicken.png"
layItemName = "minecraft:copper_ingot"
layItemAmount = 4
dropItemName = "minecraft:copper_ingot"
dropItemAmount = 2
backgroundColor = "#b87333"
foregroundColor = "#f8cfa9"
parent1 = "IronChicken"
parent2 = "WaterChicken"
spawnType = "NONE"
layCoefficient = 1.0
displayName = "Copper Chicken"
generatedTexture = false
enabled = true
```

Notes:

+ Resource locations are normalised to lowercase. Ship your textures in lowercase to avoid problems on Linux servers.
+ Leaving out `texture` falls back to the bone chicken sprite when `generatedTexture = true`.
+ If an `itemTexture` cannot be loaded, a warning is logged and Minecraft's missing-texture placeholder is shown.
+ The parser also accepts the older nested keys `lay_item`, `drop_item`, `background_color`, `foreground_color`, `spawn_type`, `lay_coefficient`, `display_name`, `generated_texture` and `item_texture` when written as TOML keys. The camelCase names above are the recommended ones.
+ Common reasons for a rejected entry: missing item id, malformed resource location, duplicate name or id, a parent pair that is incomplete, and an invalid spawn type.

### Datapack and script overrides

+ **Spawn plans:** natural spawn weights, brood sizes and spawn charge are tuned per spawn type with datapack files in `data/<namespace>/chickens/spawn_plans/`, see [Chickens and Breeding](#chickens-and-breeding).
+ **Dousing recipes:** `chickens:avian_dousing` recipes are normal recipe JSON, so a datapack can add, replace or remove them, see [KubeJS Support](#kubejs-support).
+ **KubeJS:** a startup script can create chickens, modify existing breeds and change egg metadata without touching the TOML files, see [KubeJS Support](#kubejs-support). A script chicken can still be tweaked from `custom_chickens.toml` with a partial table.
+ **Recipes that need one exact egg or chicken:** use the [Variant Ingredient](#variant-ingredient).

### Older files

+ `config/chickens_custom.json` is still read for migration, but new definitions must use TOML. Its field names are the older snake_case ones listed above.
+ If an old `chickens.toml` contains `[chickens.<name>]` tables, they are moved to `custom_chickens.toml` on the first start and the old file keeps only `[general]`.
+ An older `chickens.cfg` is imported into `chickens.toml` once and kept as a backup. Older `chickens.properties` values are read as a fallback and never rewritten.
+ After migration edit only the TOML files. If files disagree, `chickens.toml` wins for global values and `custom_chickens.toml` wins for chicken values.
+ Keep a backup before big edits. If something breaks, restore the previous file, restart and read the server log.

***

## Configuration

Modern Chickens uses these files in the `config` folder:

| File | Contents |
| --- | --- |
| `chickens.toml` | Global gameplay, spawning, machine and integration options under `[general]`. |
| `custom_chickens.toml` | Every stock chicken table and your own chickens, see [Custom Chickens](#custom-chickens). |
| `fluid_chicken_aliases.toml` | Optional alias rules (see the note below the table). |

The installed file is the source of truth for your version, including its comments. Stop the game before editing and restart afterwards. The in-game config screen edits both TOML files and validates numbers and booleans, but a restart is still required. Do not use the old `B:`, `I:`, `D:` or `S:` prefixes.

Every key below goes under `[general]` in `chickens.toml`, and the defaults are the ones shipped with the mod. Values the game clamps are noted.

```toml
[general]
roostSpeed = 2.0
avianFluxEffectsEnabled = false
```

### Spawning

| Key | Default | Behaviour |
| --- | ---: | --- |
| `spawnProbability` | `10` | Base weight of Modern Chickens in compatible vanilla creature pools. Higher values give the mod a bigger share. |
| `minBroodSize` | `1` | Minimum natural brood. At least 1 and at most 2. |
| `maxBroodSize` | `2` | Maximum natural brood. Not below the minimum and not above 2. |
| `netherSpawnChanceMultiplier` | `1.0` | Multiplies the weight of `HELL` spawns. |
| `overworldSpawnChance` | `0.02` | Legacy value kept for old packs. It no longer forces spawns next to players. |
| `netherSpawnChance` | `0.05` | Legacy value, same as above. |
| `endSpawnChance` | `0.015` | Legacy value, same as above. |

For finer tuning use the spawn-plan datapacks, see [Chickens and Breeding](#chickens-and-breeding).

### Production

| Key | Default | Behaviour |
| --- | ---: | --- |
| `alwaysShowStats` | `false` | Always shows chicken stats in Jade/WTHIT overlays. |
| `roostSpeed` | `1.0` | Global Roost speed. Above 1 is faster. |
| `breederSpeed` | `1.0` | Global Breeder speed. Above 1 is faster. |
| `scalingDrops` | `true` | Gain scales production. Gains 1 to 10 give 1, 3, 6, 10, 16, 23, 31, 41, 52 or 64 items. |
| `disableEggLaying` | `false` | Stops vanilla chickens from laying vanilla eggs. Does not affect Modern Chickens production. |
| `collectorScanRange` | `4` | Search range of Collectors. |
| `roostDropCount` | `64` | Legacy fixed Roost output setting kept for compatibility. Current production uses lay stacks and Gain scaling. |

### Roosters and Nests

| Key | Default | Behaviour |
| --- | ---: | --- |
| `roosterAuraMultiplier` | `1.25` | Production multiplier of an active rooster aura. Set to 1 to remove the bonus. |
| `roosterAuraRange` | `4` | Maximum distance for a Roost to find a rooster aura. Negative values become 0. |
| `nestMaxRoosters` | `1` | Roosters in one Nest that count towards the aura (1 to 16). |
| `nestSeedDurationTicks` | `1200` | Aura time of one seed in ticks. 0 disables seed-powered aura. |

### Mechanical Roost and Mechanical Nest

| Key | Default | Behaviour |
| --- | ---: | --- |
| `mechanicalNestBaseEnergyPerTick` | `500` | Base FE/t a Mechanical Nest uses while boosting at least one Roost. Negative values become 0. |
| `mechanicalNestEnergyPerRoostPerTick` | `1000` | Extra FE/t for each Roost it is boosting. Negative values become 0. |
| `mechanicalNestEnergyCostSpeedIncrease` | `0.35` | Added energy cost per Speed Upgrade. Five upgrades multiply the usage by 2.75. |
| `mechanicalNestRange` | `5` | Fixed horizontal aura range. Range Upgrades do not apply. |
| `mechanicalRoostTier1EnergyCost` | `12500` | Operation cost of a full slot of 16 tier-1 chickens. At least 1. |
| `mechanicalRoostTier10EnergyCost` | `650000` | Operation cost of a full slot of 16 tier-10 chickens. Tiers 1 to 10 interpolate linearly. |
| `mechanicalRoostEnergyCostSpeedIncrease` | `0.15` | Compounded energy cost increase per Speed Upgrade. |

### Roost Generator settings

| Key | Default | Behaviour |
| --- | ---: | --- |
| `roostGeneratorBaseGeneration` | `50` | Generation is this value x chicken count x average of the three stats. |
| `roostGeneratorCapacity` | `1000000` | Internal buffer. |
| `roostGeneratorBaseOutputRatio` | `0.5` | Fraction of the current generation that can leave per tick. |
| `roostGeneratorExciterGenerationBonus` | `0.25` | Generation bonus per Exciter Upgrade. |
| `roostGeneratorExciterFluctuation` | `0.2` | Swing added per Exciter Upgrade. |
| `roostGeneratorFluctuationIntervalTicks` | `100` | Ticks between swing changes (100 is five seconds). |
| `roostGeneratorEfficiencyBonus` | `0.1` | Generation bonus per Efficiency Upgrade. |
| `roostGeneratorOutputBonus` | `0.125` | Output ratio added per Output Upgrade. |
| `roostGeneratorStabilizerReduction` | `0.1` | Exciter swing cancelled per Stabilizer Upgrade. |
| `roostGeneratorGovernorReduction` | `0.1` | Positive swing removed per Governor Upgrade, up to 40% in total. |
| `roostGeneratorSurgeBonus` | `0.15` | Output ratio bonus per Surge Upgrade. |
| `roostGeneratorGovernorConversion` | `0.5` | Fraction of the removed positive swing that becomes guaranteed generation. |

### Avian machines and eggs

| Key | Default | Behaviour |
| --- | ---: | --- |
| `avianFluxEffectsEnabled` | `true` | Flux Converter light and particles. Energy transfer stays on. |
| `fluxEggCapacityMultiplier` | `1.0` | Scales the RF in Flux Eggs. Negative values become 0. |
| `avianFluxCapacity` | `50000` | Flux Converter capacity. At least 1. |
| `avianFluxMaxReceive` | `4000` | RF accepted per tick. Negative values become 0. |
| `avianFluxMaxExtract` | `4000` | RF exported per tick. Negative values become 0. |
| `avianFluidConverterCapacity` | `8000` | Fluid buffer, normally mB. At least 1. |
| `avianFluidConverterTransferRate` | `2000` | Fluid transfer per tick. Negative values become 0. |
| `avianFluidConverterEffectsEnabled` | `true` | Fluid Converter visual effects. Processing stays on. |
| `avianChemicalConverterCapacity` | `8000` | Chemical buffer. At least 1. |
| `avianChemicalConverterTransferRate` | `2000` | Chemical transfer per tick. Negative values become 0. |
| `avianChemicalConverterEffectsEnabled` | `true` | Chemical Converter visual effects. Processing stays on. |
| `liquidEggHazardsEnabled` | `true` | Hazard effects and tooltips for hazardous liquid, chemical and gas eggs. |
| `incubatorEnergyCost` | `10000` | Energy per Incubator operation. At least 1. |
| `incubatorCapacity` | `100000` | Incubator energy capacity. At least 1. |
| `incubatorMaxReceive` | `4000` | Incubator energy received per tick. At least 1. |

### Dynamic eggs and dousing

| Key | Default | Behaviour |
| --- | ---: | --- |
| `enableFluidChickens` | `true` | Registers liquid eggs for fluids. |
| `enableChemicalChickens` | `true` | Registers Mekanism chemical eggs when Mekanism is present. |
| `enableGasChickens` | `true` | Registers Mekanism gas eggs when Mekanism is present. |
| `allowAllLiquidChemicalDousing` | `true` | Lets the Dousing Machine create every chicken whose lay item is a liquid or chemical egg, even without `allowDousing`. |
| `autoRegisterFluidChickens` | `false` | Kept from older versions. In the current code it is read but not used, because automatic fluid chickens were removed in 2.7.8. |

The optional file `fluid_chicken_aliases.toml` has an `[aliases]` table that maps one fluid registry id to a canonical one, with a trailing `*` as a wildcard (for example `"evolvedmekanism:molten_*" = "alltheores:molten_*"`). It was meant for automatic fluid-chicken discovery, so with that feature gone it has no visible effect in the current code.

### Per-chicken options

The `[chickens.<name>]` tables of `custom_chickens.toml` are documented in [Custom Chickens](#custom-chickens).

### Startup order

1. `chickens.toml` is created or loaded, and old global values are imported if needed.
2. `custom_chickens.toml` is created or loaded.
3. The built-in roster is built.
4. New TOML tables are read. Existing names override stock chickens and new names are created.
5. KubeJS chickens join the roster, then the per-chicken options apply and parents are resolved.
6. The roster is registered and the natural spawn plans are refreshed.

***

## KubeJS Support

Everything Modern Chickens exposes to KubeJS, with runnable examples. It was tested against `kubejs-neoforge-2101.7.2-build.368` and `rhino-2101.2.8-build.91` (Minecraft 1.21.1, NeoForge). There is nothing extra to install: the KubeJS plugin ships inside the Modern Chickens jar and only loads when KubeJS is present.

| What | Entry point | Script folder |
| --- | --- | --- |
| [Registering chickens](#registering-chickens) | `ChickensEvents.registry` | `kubejs/startup_scripts/` |
| [Pack overrides](#pack-overrides) | `ChickensEvents.registry` | `kubejs/startup_scripts/` |
| [Nest seeds](#nest-seeds) | `ServerEvents.tags('item', ...)` | `kubejs/server_scripts/` |
| [Avian Dousing recipes](#avian-dousing-recipes) | `event.recipes.chickens.avian_dousing` | `kubejs/server_scripts/` |
| [Exact egg or chicken ingredients](#variant-ingredient) | `variant.kind(...).chickenid(...)` | `kubejs/server_scripts/` |

### Registering chickens

```js
ChickensEvents.registry(event => {
    event.create('dirt_chicken')
        .displayName('Dirt Chicken')
        .layItem('minecraft:dirt')
        .dropItem('minecraft:dirt', 2)
        .spawnType('NORMAL')
        .primaryColor(0x8B4513)
        .secondaryColor(0x654321)
        .layCoefficient(1.0)
})
```

#### When the event runs

The event is posted once during mod setup (`FMLCommonSetupEvent`), after every item in the game exists and after `custom_chickens.toml` has been read. That is much later than the startup scripts themselves, which is why item ids from other mods resolve correctly.

+ **`/kubejs reload_startup_scripts` does not run it again.** Restart the game after editing the file.
+ The order of declarations inside the event does not matter. Parents are resolved after every chicken has been created.

#### Load order

1. Built-in chickens
2. `config/custom_chickens.toml`
3. **This event** (including egg metadata)
4. The per-chicken config pass
5. KubeJS overrides are finalised, so scripted changes win over the legacy config

So scripts can use built-in and TOML chickens as parents, and the config pass still applies to script chickens. A partial table in `custom_chickens.toml` acts as an override:

```toml
[chickens.dirt_chicken]
layCoefficient = 2.0
allowDousing = true
```

A complete table (one that includes the lay item) with the same name as a script chicken wins outright and the script definition is skipped with a warning. Keep TOML tables for script chickens to overrides only.

#### event.create(id)

Creates a builder. The `id` is the entity name used by the breeding system and by `parent1`/`parent2`. A namespace is accepted and stripped, so `'dirt_chicken'` and `'chickens:dirt_chicken'` are the same chicken. Names are compared case-insensitively. A name that already exists (built-in, TOML or another script) is logged and skipped rather than replacing the original.

`event.exists(name)` and `event.getNames()` are available if a pack needs to branch on what is already registered.

#### Builder reference

##### .layItem(item) / .layItem(item, count) (required)

What the chicken produces when it lays. Accepts any KubeJS item notation:

```js
.layItem('minecraft:diamond')
.layItem('minecraft:iron_ingot', 3)
.layItem('4x minecraft:gold_nugget')
```

A chicken without a lay item is rejected with a warning in the log.

##### .dropItem(item) / .dropItem(item, count)

Dropped when the chicken dies. Defaults to the lay item.

##### .displayName(name)

Name shown in game. When omitted it is derived from the id (`dirt_chicken` becomes `Dirt Chicken`, `DirtChicken` becomes `Dirt Chicken`). Formatting codes with the section sign work.

##### .parent1(name) / .parent2(name) / .parents(a, b)

Breeding parents, by chicken name. Both are needed for the chicken to be breedable. Setting only one clears the breeding data with a warning. Using the same parent twice is fine. Parents may be defined later in the same event, in another script, in `custom_chickens.toml` or by the mod itself.

##### .tier(level)

Optional. By default the tier is derived the vanilla way, `max(parent1.tier, parent2.tier) + 1`, or `1` with no parents, and that is usually what you want. Set it only to make a chicken rarer or more common than its lineage implies.

Tier drives three things: breeding probability (higher tier means rarer offspring), lay time (`6000 x tier x layCoefficient` ticks minimum) and natural spawning (only tier 1 spawns, unless `.allowNaturalSpawn(true)`).

##### .spawnType(type)

Defaults to `'NONE'` (breeding and creative only). Unknown values fall back to `'NONE'` with a warning.

| Type | Where |
| --- | --- |
| `NORMAL` | Overworld biomes that are not snowy |
| `SNOW` | Biomes tagged `#c:is_snowy` |
| `HELL` | The Nether (also makes the chicken fire-immune) |
| `END` | The End |
| `NONE` | Never spawns naturally |

##### .allowNaturalSpawn(boolean)

Lets a chicken above tier 1 spawn naturally. Without it only tier 1 chickens with a spawn type other than `NONE` appear in the world.

##### .spawnWeight(number)

Overrides this breed's share of its natural-spawn pool. Higher values are more common relative to other breeds of the same spawn type. `0` removes the breed from natural spawning while leaving it registered.

##### .primaryColor(color) / .secondaryColor(color)

Body and accent colours of the generated texture. Accepts `0xRRGGBB`, `'#RRGGBB'` or `'0xRRGGBB'`. Defaults are white (`0xFFFFFF`) and yellow (`0xFFFF00`). Out-of-range values fall back to the default with a warning.

##### .layCoefficient(value)

Multiplier applied to the **wait between eggs**, not to the rate: `minLayTime = 6000 x tier x layCoefficient` ticks. So **lower is faster**.

```js
.layCoefficient(0.5)   // lays twice as often
.layCoefficient(3.0)   // lays a third as often
```

##### .generatedTexture(boolean) / .texturePath(path)

By default the chicken recolours the base sprite with the two colours. To ship your own texture, put the PNG in `kubejs/assets/<namespace>/textures/entity/` and point at it:

```js
.generatedTexture(false)
.texturePath('kubejs:textures/entity/my_chicken.png')
```

Textures are 64x32 and follow the vanilla chicken UV layout. Setting `.texturePath(...)` without `.generatedTexture(...)` disables generation automatically.

##### .itemTexture(path)

Custom inventory sprite for the Chicken Item. Setting it also disables the legacy colour tint, so the sprite renders exactly as authored.

##### .allowDousing(boolean) / .liquidDousingCost(mB)

Opts the chicken into the automatic Avian Dousing path, where the machine derives the result from the stored fluid or chemical, and sets how much fluid a cycle consumes (default 10 buckets). Recipes written by hand do not need this, see [Avian Dousing recipes](#avian-dousing-recipes).

##### .enabled(boolean)

Registers the chicken but keeps it disabled, useful for pack-level toggles. A chicken is also implicitly disabled when any of its parents are.

##### .id(number)

Optional numeric registry id. **Leave it alone unless you are migrating an old world.** Ids are otherwise derived from the chicken name (in the 6,000,000+ range, away from the built-in roster and the dynamic fluid, chemical and gas spans), which keeps them stable across script edits, load order changes and mod updates. A requested id that is already taken falls back to the derived one.

#### Pack overrides

The same startup event can change existing breeds and the lineage of fluid and chemical chickens. These calls are applied after the legacy per-chicken config pass.

```js
ChickensEvents.registry(event => {
    // Add or replace a vanilla teaching item mapping.
    event.teach('minecraft:paper', 'IronChicken')

    // Change any registered breed. A zero spawn weight removes it from natural
    // spawn selection while keeping the breed available for breeding/items.
    event.modify('IronChicken')
        .parents('CoalChicken', 'SmartChicken')
        .layItem('minecraft:iron_nugget')
        .spawnWeight(4)

    // Override the breeding path for a fluid breed.
    event.fluid('minecraft:lava')
        .parents('BlazeChicken', 'WaterChicken')
        .allowDousing(false)

    // Chemical ids use the same fluent surface.
    event.chemical('mekanism:polonium')
        .parents('UraniumChicken', 'LavaChicken')

    // Fluid, chemical and gas eggs all use this metadata entry point.
    event.modifyEgg('minecraft:lava')
        .volume(500)
        .eggColor(0xFF3300)
        .hazards('hot', 'toxic')
})
```

`event.modify(id)` supports `displayName`, `parents` (and `parent1`/`parent2`), `layItem`, `dropItem`, `tier`, `spawnType`, `primaryColor`, `secondaryColor`, `layCoefficient`, `generatedTexture`, `itemTexture`, `enabled`, `allowNaturalSpawn`, `allowDousing`, `liquidDousingCost` and `spawnWeight`. `spawnWeight(0)` is the explicit natural-spawn disable. `clearParents()` and `clearSpawnWeight()` undo a parent pair or a weight override. `event.fluid(id)` and `event.chemical(id)` support `parents` (and `parent1`/`parent2`), `clearParents`, `allowDousing` and `spawnWeight`.

`event.modifyEgg(id)` accepts a fluid, chemical or gas resource id. `.volume(mB)` and `.eggColor(color)` change the egg. `.hazards(...)` replaces the complete hazard set and `.clearHazards()` removes every flag. Valid flags are `hot`, `toxic`, `corrosive`, `radioactive` and `magical`.

`event.teach(trigger, chickenName)` makes right-clicking a vanilla or Smart chicken with that item turn it into the named breed.

#### Nest seeds

The Nest seed slot accepts the `chickens:nest_seeds` item tag. It holds the four vanilla seed items by default, and KubeJS can extend it during server tag loading:

```js
ServerEvents.tags('item', event => {
    event.add('chickens:nest_seeds', 'minecraft:torchflower_seeds')
    event.add('chickens:nest_seeds', 'example:breeding_seed')
})
```

This updates the menu, the automation slot validation and the Nest's server-side seed check together.

#### Full example

```js
ChickensEvents.registry(event => {

    event.create('dirt_chicken')
        .displayName('Dirt Chicken')
        .layItem('minecraft:dirt')
        .dropItem('minecraft:dirt', 2)
        .spawnType('NORMAL')
        .primaryColor(0x8B4513)
        .secondaryColor(0x654321)

    event.create('grass_block_chicken')
        .displayName('Grass Block Chicken')
        .layItem('minecraft:grass_block')
        .parents('dirt_chicken', 'dirt_chicken')
        .primaryColor('#7CFC00')
        .secondaryColor('#228B22')
        .layCoefficient(0.8)

    event.create('crafting_table_chicken')
        .displayName('Crafting Table Chicken')
        .layItem('minecraft:crafting_table')
        .dropItem('4x minecraft:oak_planks')
        .parent1('grass_block_chicken')
        .parent2('dirt_chicken')
        .tier(4)
        .primaryColor('#C4A574')
        .secondaryColor('#8B4513')
        .layCoefficient(3.0)

    event.create('terracotta_chicken')
        .displayName('Terracotta Chicken')
        .layItem('minecraft:terracotta')
        .parents('dirt_chicken', 'dirt_chicken')
        .primaryColor('#985E43')
        .secondaryColor('#6D4534')
        .allowDousing(true)
        .liquidDousingCost(4000)
})
```

### Avian Dousing recipes

`chickens:avian_dousing` is a normal server recipe type. The mod's KubeJS plugin registers a matching recipe schema, so the builder syntax works with no setup on the pack side. Recipes reload with `/reload`.

```js
ServerEvents.recipes(event => {
  event.recipes.chickens.avian_dousing(
    'GoldChicken',                                            // result
    'IronChicken',                                            // input
    { type: 'item', id: 'minecraft:gold_ingot', amount: 4 }   // reagent
  ).energy(10000).id('mypack:iron_to_gold_chicken')
})
```

Arguments, in order:

| Argument | Type | Notes |
| --- | --- | --- |
| `result` | chicken name or item id | Required |
| `input` | chicken name or item id | Required |
| `reagent` | object | Required. `{ type, id, amount }` |
| `energy` | int | Optional fourth argument, defaults to `10000` RF. Aliases: `.energy(n)`, `.energyCost(n)` |

`reagent.type` is `item`, `fluid` or `chemical` (case-insensitive). `reagent.id` is a namespaced registry id. `reagent.amount` is an item count or a volume in mB and defaults to `1`. Leaving out `.id(...)` is fine, the schema derives one from the result.

#### Chicken names versus item ids

`input` and `result` are resolved as a chicken name first and as an item id second, so both work in either position:

```js
event.recipes.chickens.avian_dousing(
  'GoldChicken', 'IronChicken',                                 // chicken -> chicken
  { type: 'item', id: 'minecraft:gold_ingot', amount: 4 }
)

event.recipes.chickens.avian_dousing(
  'minecraft:diamond', 'DiamondChicken',                        // chicken -> item
  { type: 'fluid', id: 'minecraft:lava', amount: 1000 }
).energy(20000)

event.recipes.chickens.avian_dousing(
  'minecraft:grass_block', 'minecraft:dirt',                    // item -> item
  { type: 'item', id: 'minecraft:bone_meal' }
).energy(2000)
```

Chicken names are registry names (`IronChicken`, `obsidianChicken`, and so on), matched case-insensitively. There is no ambiguity in practice: chicken names are not valid resource locations, and no chicken is named like an item id.

The result is always a single item, the `result` field has no count. Chicken results come out as spawn eggs.

#### Reagent types

```js
{ type: 'item',     id: 'minecraft:gold_ingot',      amount: 4 }     // items consumed
{ type: 'fluid',    id: 'minecraft:lava',            amount: 1000 }  // mB from the tank
{ type: 'chemical', id: 'mekanism:sulfuric_acid',    amount: 500 }   // mB from the buffer
```

Chemical reagents need Mekanism at runtime. The recipe itself loads safely without it, it just never resolves. Guard it if your pack ships both ways:

```js
if (Platform.isLoaded('mekanism')) {
  event.recipes.chickens.avian_dousing(
    'FlintChicken', 'CoalChicken',
    { type: 'chemical', id: 'mekanism:sulfuric_acid', amount: 500 }
  ).energy(15000)
}
```

#### Raw JSON

Identical output, and it needs no schema at all, which is useful in datapacks:

```js
event.custom({
  type: 'chickens:avian_dousing',
  input: 'IronChicken',
  result: 'GoldChicken',
  reagent: { type: 'item', id: 'minecraft:gold_ingot', amount: 4 },
  energy: 10000
}).id('mypack:iron_to_gold_chicken')
```

#### Removing recipes

The mod ships two: `chickens:avian_dousing_dragon` (Obsidian Chicken plus 10 Dragon's Breath) and `chickens:avian_dousing_wither` (Soul Sand Chicken plus 10 Nether Stars).

```js
event.remove({ id: 'chickens:avian_dousing_dragon' })
event.remove({ type: 'chickens:avian_dousing' })
```

#### Generating a chain

```js
ServerEvents.recipes(event => {
  const chain = [
    ['SandChicken',   'ClayChicken',    'minecraft:clay_ball', 4, 8000],
    ['ClayChicken',   'QuartzChicken',  'minecraft:quartz',    4, 12000],
    ['QuartzChicken', 'DiamondChicken', 'minecraft:diamond',   2, 40000]
  ]

  chain.forEach(([input, result, item, amount, energy]) => {
    event.recipes.chickens.avian_dousing(
      result, input, { type: 'item', id: item, amount: amount }
    ).energy(energy).id(`mypack:dousing/${input.toLowerCase()}_to_${result.toLowerCase()}`)
  })
})
```

### KubeJS troubleshooting

+ **Nothing was registered.** Check the log for `ChickensKubeJS`. Every rejected chicken is logged with the reason (duplicate name, missing lay item, unknown parent).
+ **`ChickensEvents is not defined`.** The script is not in `startup_scripts/`, or Modern Chickens failed to load.
+ **`event.recipes.chickens` is undefined.** The schema is registered by the mod's KubeJS plugin during datapack load. Check `logs/kubejs/server.log` for plugin errors. `strhercules.chickens.integration.kubejs.ChickensKubeJSPlugin` should appear under `Loaded plugins`.
+ **Changes to a startup script do nothing.** The registry event only runs at game start. `/kubejs reload_startup_scripts` will not post it again.
+ **A dousing recipe never fires.** One of the two names does not exist. Chicken names are registry names, not item ids. Item ids must be registered items.
+ **A chicken changed type in an existing world.** This happens if you renamed it or pinned `.id(...)` to a different value. Ids are tied to the name.

Ready-to-run copies of these scripts are in the `Examples/KubeJS/` folder of the [mod repository](https://github.com/Modern-Mods/ModernChickens).

***

## Variant Ingredient

The `chickens:variant` ingredient makes a recipe ask for **one exact egg or chicken**. It works in datapack recipes and in KubeJS recipes.

### Why it exists

Every liquid egg, chemical egg and gas egg is the same item, and so is every chicken and every chicken spawn egg. What tells two eggs apart is data stored on the stack (item components), not the item id. A plain item string such as `'chickens:liquid_egg'` therefore matches every liquid egg, and in KubeJS recipes there is no way to write the components inside a string. The `chickens:variant` ingredient fixes this: you name the variant by a readable `kind` and `chickenid`, and the mod finds the matching stack for you.

JEI also tells the variants apart: pressing R or U on an egg shows only the recipes of that egg, not the recipes of every egg.

### Fields

`kind` and `chickenid` are both required. A recipe that leaves either out fails to load, and the error message names the missing field.

| Field | Required | Type | Meaning |
| --- | --- | --- | --- |
| `type` | Yes | String | Always `chickens:variant`. |
| `kind` | Yes | String | One of `liquid_egg`, `chemical_egg`, `gas_egg`, `chicken` or `spawn_egg`. |
| `chickenid` | Yes | String | For the three egg kinds, the fluid or chemical id (for example `minecraft:water`). For `chicken` and `spawn_egg`, the chicken name (for example `DiamondChicken`). |
| `min_growth` | No | Integer | Minimum Growth. Only used when `kind` is `chicken`. Default 0. |
| `min_gain` | No | Integer | Minimum Gain. Only used when `kind` is `chicken`. Default 0. |
| `min_strength` | No | Integer | Minimum Strength. Only used when `kind` is `chicken`. Default 0. |

| `kind` | What it matches |
| --- | --- |
| `liquid_egg` | The Liquid Egg that holds that fluid. |
| `chemical_egg` | The Chemical Egg that holds that Mekanism chemical. |
| `gas_egg` | The Gas Egg that holds that Mekanism gas. |
| `chicken` | A Chicken Item of that breed, optionally with minimum stats. |
| `spawn_egg` | The spawn egg of that breed. Stats are not checked. |

Notes:

+ Chicken names are the registry names (`DiamondChicken`), the same ones used elsewhere in the mod. Item stacks are matched by item and breed, so every Chicken Item of that breed qualifies as long as it meets the minimum stats.
+ If the fluid, chemical or chicken does not exist in your instance (for example the mod that adds it is missing), the ingredient matches nothing and the recipe never works. It does not crash.
+ The minimum stats are checked with greater-than-or-equal, so `"min_growth": 5` accepts Growth 5 to 10.
+ The identifier field used to be called `id`. That name is still accepted as a legacy alias, so datapacks written before the rename keep working. If both `chickenid` and `id` are present, `chickenid` wins. Use `chickenid` in anything new.

### JSON examples

An exact liquid egg:

```json
{"type": "chickens:variant", "kind": "liquid_egg", "chickenid": "minecraft:water"}
```

A chicken with minimum stats:

```json
{"type": "chickens:variant", "kind": "chicken", "chickenid": "DiamondChicken", "min_growth": 5, "min_gain": 3}
```

All three minimums written out:

```json
{"type": "chickens:variant", "kind": "chicken", "chickenid": "DiamondChicken", "min_growth": 5, "min_gain": 3, "min_strength": 0}
```

In a datapack recipe the object goes wherever the recipe expects an ingredient. For example, a shapeless recipe that needs a water egg:

```json
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {"type": "chickens:variant", "kind": "liquid_egg", "chickenid": "minecraft:water"},
    {"item": "minecraft:coal"}
  ],
  "result": {"id": "minecraft:diamond", "count": 1}
}
```

### Using it in KubeJS

KubeJS has a chained builder for this ingredient, available in `kubejs/server_scripts/` as the global `variant`. The result can be used anywhere KubeJS expects an ingredient: shaped recipe keys, shapeless arrays, and the recipes of other mods.

```js
ServerEvents.recipes(event => {
  event.shapeless('minecraft:diamond', [
    variant.kind('liquid_egg').chickenid('minecraft:water'),
    variant.kind('chicken').chickenid('IronChicken').minGrowth(5).minGain(3).minStrength(1),
    'minecraft:coal'
  ])

  event.shaped('minecraft:sponge', [
    'EEE',
    'ECE',
    'EEE'
  ], {
    E: variant.kind('liquid_egg').chickenid('minecraft:water'),
    C: variant.kind('chicken').chickenid('IronChicken').minStrength(2)
  })
})
```

| Call | Required | Meaning |
| --- | --- | --- |
| `.kind('...')` | Yes | One of `liquid_egg`, `chemical_egg`, `gas_egg`, `chicken` or `spawn_egg`. |
| `.chickenid('...')` | Yes | The fluid or chemical id, or the chicken name, exactly as in the `chickenid` JSON field. |
| `.minGrowth(n)` | No | Minimum Growth. Only for `kind` `chicken`. |
| `.minGain(n)` | No | Minimum Gain. Only for `kind` `chicken`. |
| `.minStrength(n)` | No | Minimum Strength. Only for `kind` `chicken`. |

The order of the calls is free: `variant.chickenid('minecraft:water').kind('liquid_egg')` works the same as the example above.

`ChickenVariant` is an identical alias of `variant`. Use it if your script already has a local variable called `variant`.

If `.kind(...)` or `.chickenid(...)` is missing, the builder throws an error naming the missing call as soon as it is used in a recipe. An unknown kind, or a minimum stat on a kind other than `chicken`, is also rejected with a clear error.

The JSON object form still works in KubeJS too, written as a JavaScript object wherever an ingredient is expected:

```js
ServerEvents.recipes(event => {
  event.shapeless('minecraft:emerald', [
    {type: 'chickens:variant', kind: 'chicken', chickenid: 'DiamondChicken', min_growth: 5, min_gain: 3}
  ])
})
```

If a given recipe type in your KubeJS version does not accept an ingredient written as an object, write the whole recipe as raw JSON with `event.custom`, which always accepts the exact datapack format:

```js
ServerEvents.recipes(event => {
  event.custom({
    type: 'minecraft:crafting_shapeless',
    ingredients: [
      {type: 'chickens:variant', kind: 'liquid_egg', chickenid: 'minecraft:water'},
      {item: 'minecraft:coal'}
    ],
    result: {id: 'minecraft:diamond', count: 1}
  }).id('mypack:water_egg_to_diamond')
})
```

See [KubeJS Support](#kubejs-support) for the rest of the KubeJS features.

***