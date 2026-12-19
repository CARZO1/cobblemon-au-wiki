---
description: Where every Legendary and Mythical Pokémon spawns on Cobblemon AU.
---

<!-- Sources: owner spreadsheet "Cobblemon AU Legendary / Mythical Spawn Locations" (Google Sheets), checked row by row on 15 Oct 2026 against the spawn data the servers load:
network/_upload/{hub,survival}/openloader-1.8/ATM x MSD [4.0].zip (data/special_spawns/spawn_pool_world/{legendary,mythical}/*.json),
network/_upload/{hub,survival}/openloader-1.8/ultrarare_biome_filler.zip (Terapagos, Silvally, Type: Null deep dark, Lost Lore weights),
lost_lore-fabric-3.1.0.jar. Corrections vs the sheet: Entei/Moltres Nether spawns need data/cobblemon/tags/worldgen/biome/is_nether.json from ultrarare_biome_filler.zip (added 15 Oct; ATM uses a #cobblemon:is_nether tag nothing else defined),
Kyogre/Regice/Manaphy/Phione are fishing-only with a Lure requirement, Lugia = ocean monuments, Meltan = ancient cities/strongholds, Hoopa = end cities,
Zygarde 50% Lv 50-80, Koraidon/Miraidon also on the surface, extra no-rain conditions, Ting-Lu + Silvally + deep dark Type: Null added.
Arceus: ATM arceus.json "enabled": false; sold in the Glory Shop (network/_upload/*/config/rankedrewards/shop.json).
19 Dec 2026 (owner, live from the 20 Dec 2am restart): Type: Null + Silvally have NO wild spawn (deepdark_typenull/deepdark_silvally removed, 4.0 typenull.json no longer restored;
build_custom_spawns.py NO_WILD_SPECIES); Type: Null = crafted Type: Null Fossil (fossils.md).
Re-checked 14 Dec 2026 against Datapacks/cobblemonau_custom_spawns.zip (md5 c59fba60, live from the 15 Dec 2am restart), which overrides every legendary/mythical file of ATM x MSD [v5.0].jar
(data/special_spawns/spawn_pool_world/{legendary,mythical}/*.json) plus data/cobblemon/spawn_pool_world/{underground_terapagos,deepdark_silvally,deepdark_typenull,mt,mt2,herds/blackfog_herd}.json.
Giratina = End only; Koraidon/Miraidon = End + underground below Y 0; Volcanion = arid (sky, near water/lava) + overworld underground (near water/lava/obsidian) + Crimson Forest; MT/MT2 have no time/weather multipliers in the pack. -->

# Legendary & Mythical spawns

{% hint style="info" %}
<p align="center">Almost every Legendary and Mythical Pokémon can be found in the wild on Cobblemon AU. They're all <strong>ultra-rare</strong>, so finding one takes patience, the right place and a bit of luck.</p>
{% endhint %}

{% hint style="success" %}
<p align="center">When a Legendary or Mythical spawns, the whole server gets an announcement in chat. Be quick!</p>
{% endhint %}

💡 Want better odds? See [How to boost your chances](legendary-perfumes.md) to learn about Legendary and Mythical Perfumes.

***

## 📖 Reading the tables

| Note | Meaning |
| --- | --- |
| ☁️ **Open sky** | Has to be able to see the sky directly. It won't spawn under trees, overhangs or in caves. |
| 🌤️ **Outdoors** | Has to be somewhere sky light can reach. This is about the spot, not the time of day. |
| ☀️ **Day only** / 🌙 **Night only** | Only spawns at that time of day |
| 🌑 **Dark only** | Only spawns underground or in the dark |
| 🌧️ **Rain** / 🚫🌧️ **No rain** | Needs rain, or won't spawn while it's raining |
| **Below / above Y** | Height limits. Press **F3** to see your Y level. |

Legendaries spawn on **Survival** (overworld, Nether and End) and in the **Resource World** on the Hub (overworld biomes only).

***

## 🐉 Legendary

| Pokémon | Biomes | Level | Notes |
| --- | --- | --- | --- |
| Articuno | Any overworld | 60 | ☁️ |
| Articuno (Galarian) | Freezing biomes | 60 | ☁️ |
| Azelf | River, Coast, Island, Sky | 60 | ☁️ |
| Calyrex | Snowy Taiga, Warped Forest | 65 | ☁️ in Snowy Taiga |
| Chi-Yu | Basalt Deltas, Nether Wastes | 60 | Spawns on lava, below Y 127 |
| Chien-Pao | Freezing biomes | 60 | 🌙 |
| Cobalion | Forest | 60 | 🌤️ |
| Cosmog | Deep Dark | 10 to 36 | 🌑 |
| Cresselia | Floral biomes | 70 | 🌙 Much more common on a full moon |
| Dialga | The End, Jagged Peaks, Peaks | 70 | ☁️ on the peaks, and more common on Jagged Peaks. The End: anywhere. |
| Enamorus | Swamp | 50 to 70 | ☁️ |
| Entei | Any overworld, any Nether biome | 60 | Overworld: ☁️, more common during the day. Nether: more common near lava, and extra likely in Basalt Deltas. |
| Eternatus | The End | 80 | |
| Fezandipiti | Mountains | 60 | 🌤️ |
| Giratina | The End | 70 | |
| Glastrier | Freezing biomes | 60 | ☁️ |
| Groudon | Badlands, Desert, Volcanic, Nether Wastes | 70 | ☁️ in the overworld. Below Y 127 in Nether Wastes. |
| Heatran | Badlands, Volcanic, Basalt Deltas, Nether Wastes | 70 | 🌑 in Badlands. In Nether Wastes it spawns on lava below Y 127. |
| Ho-Oh | Floral biomes, Plains | 70 | ☁️ 🌤️ |
| Koraidon | The End, any overworld | 60 to 80 | Anywhere in the End, or 🌑 underground below Y 0 anywhere in the overworld (not the Deep Dark). More common the deeper you go. |
| Kubfu | Bamboo Jungle and beaches | 10 to 30 | 🌤️ |
| Kyurem | Glacial biomes | 70 | ☁️ |
| Landorus | Savanna | 50 to 70 | ☁️ 🚫🌧️ |
| Latias | Any overworld | 65 | ☁️ Above Y 100 |
| Latios | Any overworld | 65 | ☁️ Above Y 100 |
| Lugia | Ocean Monuments | 70 | Underwater, inside the monument |
| Mesprit | River, Coast, Island, Sky | 60 | ☁️ |
| Mewtwo | Jungle | 70 | 🌤️ |
| Miraidon | The End, any overworld | 60 to 80 | Anywhere in the End, or 🌑 underground below Y 0 anywhere in the overworld (not the Deep Dark). More common the deeper you go. |
| Moltres | Any overworld, any Nether biome | 60 | Overworld: ☁️, more common during the day |
| Moltres (Galarian) | Beach | 60 | ☁️ |
| Munkidori | Beach, River | 60 | 🌤️ |
| Necrozma | The End | 70 | |
| Ogerpon | Lush Caves | 60 | 🌑 |
| Okidogi | Savanna | 60 | 🌤️ |
| Palkia | The End, Jagged Peaks, Peaks | 70 | ☁️ on the peaks, and more common on Jagged Peaks. The End: anywhere. |
| Raikou | Any overworld | 60 | ☁️ |
| Rayquaza | Any overworld, The End | 70 | Overworld: ☁️ ☀️ 🚫🌧️ above Y 150. The End: anywhere. |
| Regidrago | Deep Dark | 70 | |
| Regieleki | Plains | 70 | |
| Regigigas | Sandy biomes | 70 | Inside villages |
| Regirock | Desert | 70 | ☁️ |
| Registeel | Mountains | 70 | ☁️ |
| Reshiram | Basalt Deltas | 70 | Below Y 127 |
| Silvally | Doesn't spawn | | Evolve it from Type: Null. |
| Spectrier | Spooky biomes | 60 | ☁️ |
| Suicune | Any overworld | 60 | ☁️ |
| Tapu Bulu | Forest, Island, Beach | 60 | 🌤️ Not in floral or freezing biomes |
| Tapu Fini | Ocean, Island, Beach | 60 | 🌤️ Not in freezing biomes |
| Tapu Koko | Jungle, Island, Beach | 60 | 🌤️ Not in freezing biomes |
| Tapu Lele | Floral biomes, Island, Beach | 60 | 🌤️ Not in freezing biomes |
| Terapagos | Any overworld | 30 to 70 | 🌑 Below Y 30. More common near amethyst geodes. Not in the Deep Dark or Lush Caves. |
| Terrakion | Forest | 60 | 🌤️ |
| Thundurus | Plains | 50 to 70 | ☁️ |
| Ting-Lu | Badlands | 60 | 🌤️ Not in freezing biomes |
| Tornadus | Plains | 50 to 70 | ☁️ |
| Type: Null | Doesn't spawn | | Revive it from a **Type: Null Fossil** in a Fossil Machine. See [Fossils & reviving](fossils.md). |
| Uxie | River, Coast, Island, Sky | 60 | ☁️ |
| Virizion | Forest | 60 | 🌤️ |
| Wo-Chien | Spooky biomes, Swamp | 60 | 🌤️ |
| Xerneas | Floral biomes | 70 | ☁️ ☀️ |
| Yveltal | Forest, Sandy biomes, Soul Sand Valley | 70 | Forest and Sandy biomes: ☁️ 🌙. Soul Sand Valley: below Y 127. |
| Zacian | Spooky biomes | 70 | 🌤️ 🌧️ |
| Zamazenta | Spooky biomes | 70 | 🌤️ 🌧️ |
| Zapdos | Any overworld | 60 | ☁️ |
| Zapdos (Galarian) | Mountains | 60 | ☁️ |
| Zekrom | Mountains | 70 | ☁️ |
| Zygarde (Core) | Any overworld | 1 | 🌑 Below Y 0. Can't be shiny. |
| Zygarde (10% Forme) | Any overworld | 10 to 50 | 🌑 Below Y -16 |
| Zygarde (50% Forme) | Any overworld | 50 to 80 | 🌑 Below Y -32 |

***

## ✨ Mythical

| Pokémon | Biomes | Level | Notes |
| --- | --- | --- | --- |
| Arceus | Doesn't spawn | | Get it from the **Glory Shop** with Glory earned in Ranked Battles. |
| Celebi | Forest | 60 | 🌙 |
| Darkrai | Deep Dark | 70 | More common at night |
| Deoxys | The End | 70 | |
| Diancie | Any overworld | 60 | 🌑 Below Y 30. More common near amethyst geodes. Not in the Deep Dark or Lush Caves. |
| Genesect | Desert, Crimson Forest | 70 | 🌤️ in the Desert. Below Y 127 in the Crimson Forest. |
| Hoopa | End Cities | 60 | |
| Jirachi | Mountains, The End | 60 | ☁️ in the Mountains, and more common in the morning. The End: anywhere. |
| Keldeo | Swamp | 60 | ☁️ |
| Magearna | Floral biomes | 60 to 80 | ☀️ |
| Magearna (Original Color) | Floral biomes | 60 to 80 | 🌙 |
| Marshadow | Deep Dark, Warped Forest | 70 | 🌑 in the Deep Dark |
| Meloetta | Floral biomes | 50 | ☁️ |
| Meltan | Ancient Cities, Strongholds | 11 to 41 | 🌑 Below Y 0 in Ancient Cities, below Y 16 in Strongholds |
| Mew | Floral biomes, Jungle | 60 | ☁️ More common around midday |
| Pecharunt | Swamp | 50 to 75 | 🌤️ More common at night, and much more common near a Composter |
| Shaymin | Floral biomes | 60 | ☁️ ☀️ 🚫🌧️ |
| Victini | Savanna, Volcanic, Island | 50 | 🌤️ More common in the morning |
| Volcanion | Arid biomes, any overworld, Crimson Forest | 70 | Arid biomes: ☁️, near water or lava, more common during the day. Overworld: 🌑 underground near water, lava or obsidian, more common the deeper you go. Crimson Forest: anywhere. |
| Zarude | Jungle | 60 | 🌤️ |
| Zeraora | Desert | 60 | ☁️ |

***

## 🎣 Fishing only

These four don't spawn on land. You have to fish them up, and your rod needs the **Lure** enchantment.

| Pokémon | Where to fish | Level | Rod needs | Notes |
| --- | --- | --- | --- | --- |
| Kyogre | Ocean | 70 | Lure III | ☁️ More likely in rain, and even more in a thunderstorm |
| Regice | Frozen Ocean | 70 | Lure III | ☁️ |
| Manaphy | Ocean | 60 | Lure II or higher | |
| Phione | Ocean | 10 | Lure II or higher | |

{% hint style="info" %}
💡 Poké Snacks can't attract Legendaries or Mythicals. Fishing and normal spawns are the only ways to find them.
{% endhint %}

***

## 🌀 Server exclusives

A few of Cobblemon AU's exclusive Pokémon count as Legendaries too, and get the same announcement when they spawn.

| Pokémon | Where | Level | Notes |
| --- | --- | --- | --- |
| MT | Any overworld | 63 | Can also spawn as an Alpha. |
| MT2 | Any overworld | 73 | Can also spawn as an Alpha. |
| Black Fog | Ancient Cities | | Appears with a group of Gastly. Can also spawn as an Alpha. |
| Crystal Onix | Dark places in the overworld | 14 to 50 | Rare rather than ultra-rare |
| Black Tyranitar | Villages | 100 | Only spawns as an Alpha |

See [Lost Lore exclusives](lost-lore.md) for every server-exclusive Pokémon and form.

***

{% hint style="warning" %}
⚠️ Some Legendaries are banned or limited in gym battles, the Battle Tower and Ranked. Type `/bans` in game to check before you build a team around one.
{% endhint %}
