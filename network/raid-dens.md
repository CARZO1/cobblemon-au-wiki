---
description: Team up to take on 1 to 6 star raid bosses at Raid Dens around the world.
---

<!-- Sources: test-server/config/cobblemonraiddens/common.json5 (spawning, tier weights 12.26/20.43/34.06/27.25/5/1/0, reset_time 7200 s, cycle_mode ALL, retry_failed_raids false, sync_rewards, reward_distribution random) and tier_{one..six}.json5 (players, cheers, party size, lives, boss/reward level, IVs, catch_rate, ha_rate 0.2, raid_ai, default scripts + HP set by dev/tools/set_raid_balance.py 8 Dec 2026, mark_titan), identical to network/_upload/{hub,survival}/config/cobblemonraiddens apart from formatting;
test-server/config/openloader/packs/cobblemonau_raids.zip (30 Mega tier 6 bosses at weight 20, Eternal Floette weight 5, pseudo-legendary t6 bosses weight 0; tier 1-6 loot tables built by dev/tools/build_raid_loot.py, see network/docs/RAID-REWARDS.md for every chance), config/commandaliases/redeem.json (/redeem and /redeem combo for raid vouchers), blacklist.json5 (banned moves/abilities), raid rules config (Mega stripped from rewards), owner FAQ (claim bypass). Screenshot: Media/screenshots/raid.png (staff name tag blurred in the wiki copy). 
14 Dec 2026: Raid Dens 0.14.5 (live 11 Dec): boss self-cleanse removed from tiers 3-6 on 11 Dec (dev/tools/set_raid_balance.py; player boost wipes, shields and the 5 star +1 Def/SpD kept). Raid Adventures (Datapacks build: dev/tools/build_raid_adventures.py -> cobblemonau_raid_adventures.zip): Raid Dens' own 15 tier-5 adventure bosses + an adventure copy of every active tier-6 boss (4 star stage, 5 star stage, then the boss, ~11% of 6 star dens); key = Raidite (stock ore, deep deepslate, new chunks only; Vote Crate also has Raidite since 11 Dec); path picked with Raid Dens' Show Mouse key (Left Alt; patch notes 1.4.4). During a raid /pc (browse only) and /pokeheal work outside a real battle; party/PC moves refused (live from the 15 Dec 2am restart). -->

# Raid Dens

{% hint style="info" %}
<p align="center">Raid Dens are glowing crystals scattered around the world. Each one holds a powerful <strong>raid boss</strong>. Team up with up to 3 friends, beat it together, and everyone gets loot and a chance to catch it.</p>
{% endhint %}

<figure><img src="../.gitbook/assets/screenshots/raid.jpg" alt="Players battling a Typhlosion raid boss"><figcaption><p>Taking on a Typhlosion raid boss</p></figcaption></figure>

***

## 📍 Finding a den

* Raid Dens appear across the **Survival** overworld and the End, and in the **Resource World** on the Hub.
* Each den shows how many **stars** its boss has. More stars means a tougher boss and better rewards.
* Every **2 hours**, dens reset and roll a brand new boss.

How often each tier appears:

| ⭐ Tier | Chance |
| --- | --- |
| ⭐ 1 star | 12% |
| ⭐⭐ 2 star | 20% |
| ⭐⭐⭐ 3 star | 34% |
| ⭐⭐⭐⭐ 4 star | 27% |
| ⭐⭐⭐⭐⭐ 5 star | 5% |
| ⭐⭐⭐⭐⭐⭐ 6 star | 1% |

7 star bosses never appear in the wild. They're event raids: see [Seven Star Raids](../events/seven-star-raids.md).

***

## ⚔️ How a raid works

{% stepper %}
{% step %}
### Start the raid

Right-click the raid crystal to start. Up to **4 players** can join the same raid.
{% endstep %}

{% step %}
### Pick your Pokémon

Each player brings **1 Pokémon** and has **1 life**. If your Pokémon faints, you're out, but your team can keep going.
{% endstep %}

{% step %}
### Beat the boss

Raid bosses have a huge HP bar. Work together, and use your **3 cheers** to help your team.
{% endstep %}

{% step %}
### Collect your rewards

When the boss goes down, everyone gets a **Raid Pouch** and a chance to **catch the boss**.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
⚠️ Each den can only be cleared **once** before it resets, and a failed raid can't be retried. Bring your best!
{% endhint %}

{% hint style="info" %}
💡 During a raid, whenever you're not in the middle of a battle (for example between the stages of a [Raid Adventure](#raid-adventures)), you can still use `/pc` to look through your boxes and `/pokeheal` to heal your party, if your rank has them. Moving Pokémon between your PC and your party is blocked until the raid is over.
{% endhint %}

***

## 📊 The tiers

| Tier | Boss level | Boss HP | Catch chance | Pokémon you catch |
| --- | --- | --- | --- | --- |
| ⭐ 1 | 12 | 5x | 100% | Level 12 |
| ⭐⭐ 2 | 25 | 7x | 100% | Level 25, 1 perfect IV |
| ⭐⭐⭐ 3 | 40 | 10x | 80% | Level 40, 2 perfect IVs |
| ⭐⭐⭐⭐ 4 | 55 | 15x | 70% | Level 55, 3 perfect IVs |
| ⭐⭐⭐⭐⭐ 5 | 90 | 35x | 50% | Level 70, 4 perfect IVs |
| ⭐⭐⭐⭐⭐⭐ 6 | 100 | 42x | 25% | Level 80, 5 perfect IVs, Titan mark |

* Every raid boss has a **20%** chance to have its hidden ability, and uses the normal shiny odds.
* From **3 stars** up, bosses fight back as their HP drops:
  * they **wipe your team's stat boosts** (and any cheer still active): 3 and 4 star at half HP, 5 and 6 star at 75% and half HP, 6 star again at 25%;
  * **4, 5 and 6 star** bosses put up a **shield** at half HP: it raises their Defence and Sp. Def and stops new status conditions. 4 and 5 star shields break at 25% HP; a 6 star shield stays up to the end;
  * **5 and 6 star** bosses also toughen up at half HP (+1 Defence and Sp. Def);
  * **3, 4 and 5 star** bosses, and **6 star bosses that aren't Mega**, **Terastallize** at half HP: they turn into the den's Tera type, so bring Pokémon that hit that type hard.
* **Tera types are random from 3 stars up.** A 3, 4 or 5 star boss is its own type about half the time. Otherwise it's a surprise, like a Water Tera Absol. Check the crystal's colour or Tera icon before you go in: that's the type the boss turns into, and a Pokémon you catch keeps that Tera type.
* Pokémon you catch from a raid come in their **normal form**. A Mega boss won't stay Mega Evolved.

***

## 👑 6 star bosses

6 star raids are **Mega Evolved** bosses:

Aerodactyl, Aggron, Alakazam, Ampharos, Blastoise, Blaziken, Charizard X, Chesnaught, Delphox, Dragalge, Eelektross, Excadrill, Froslass, Gardevoir, Gengar, Glimmora, Golurk, Greninja, Houndoom, Kangaskhan, Lucario, Manectric, Mawile, Sceptile, Scizor, Scolipede, Scovillain, Staraptor, Swampert and Venusaur.

There's also a rare 6 star **Eternal Floette**, the only way to get one.

***

## 🗺️ Raid Adventures

Some 5 and 6 star dens hold a **Raid Adventure**: a raid in several stages, where you choose your path on the way to the final boss.

* 🔑 **You need Raidite to start one.** Raidite Ore is found deep underground in deepslate, but only in newly generated land, so the [Resource World](resource-world.md) is a great place to look. Vote Crates can give Raidite too.
* 🧭 **Pick your path.** Between stages you choose which boss to take on next. Hold **Left Alt** to free your mouse, then click the path you want.
* ⭐⭐⭐⭐⭐ **5 star adventures** lead to one of these bosses: Aerodactyl, Arctovish, Arctozolt, Dracovish, Dracozolt, Dragapult, Dragonite, Garchomp, Goodra, Hisuian Goodra, Hydreigon, Kommo-o, Metagross, Salamence or Tyranitar.
* ⭐⭐⭐⭐⭐⭐ **6 star adventures** can turn up for any 6 star boss. You fight through a 4 star stage and a 5 star stage before you reach the 6 star boss.

{% hint style="warning" %}
⚠️ If Left Alt doesn't free your mouse, another key may be sharing it. Riding Freelook used to sit on Left Alt, so move it to another key (like Left Ctrl) in **Options → Controls → Key Binds**.
{% endhint %}

***

## 🎁 Rewards

Every player on a winning team gets a **Raid Pouch**. Right-click it to open. The higher the tier, the better the loot.

| Tier | What's inside |
| --- | --- |
| ⭐ 1 and 2 | Apricorns, Poké Balls, Great Balls, Quick Balls, EV-lowering berries, Cobblecard Dust, Relic Coins, iron nuggets, mob drops like Blaze Rods and Ender Pearls, and Nether Quartz. Tier 2 adds gold nuggets, Apricorn seeds and EXP Candies |
| ⭐⭐⭐ 3 | Poké, Great and Quick Balls, EV-lowering berries, Cobblecard Dust, Relic Coins, mob drops and Nether Quartz, plus ingots, EXP Candies, Feathers, stat Mochi, Mint Leaves and cheers |
| ⭐⭐⭐⭐ 4 | Ingots, Diamonds, EXP Candies, Feathers, stat Mochi, Mint Leaves, stat candies, cheers, Great, Quick and Ultra Balls, Cobblecard Dust, Relic Coins and mob drops, plus 3 to 7 Tera Shards in every pouch |
| ⭐⭐⭐⭐⭐ 5 | More items per pouch: Diamonds, ingots, big EXP Candies, Rare Candies, stat Mochi, Mint Leaves, stat candies, cheers, Ability Capsules, Raid Shards, booster packs, Honeycomb, Cobblecard Dust, Relic Coins, and Quick, Ultra, Repeat and Timer Balls |
| ⭐⭐⭐⭐⭐⭐ 6 | The most items per pouch: everything from tier 5 in bigger amounts, plus Ability Patches and 10 to 20 Tera Shards in every pouch |

On top of that, every pouch rolls for these:

| | ⭐ 1 | ⭐⭐ 2 | ⭐⭐⭐ 3 | ⭐⭐⭐⭐ 4 | ⭐⭐⭐⭐⭐ 5 | ⭐⭐⭐⭐⭐⭐ 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 💰 Cash Voucher | $1,000 (50%) | $1,000 (60%) | $2,500 (60%) | $2,500 (36%) or $5,000 (9%) | $5,000 (34%) | $10,000 (35%) |
| 🏆 BP Voucher | | | | | 5 BP (5%) | 10 BP (10%) |
| 🃏 Trading card | Common (20%) | Common (25%) | Common or Uncommon (30%) | Common or Uncommon (35%) | Common to Epic (45%) | Uncommon to Legendary (55%) |
| 💊 Ability Capsule | | | 3% | 4% | about 20% | about 33% |
| 🧢 Silver Bottle Cap | | | | | 1.5% each | 2% each |
| ✨ Shining Silver Bottle Cap | | | | | | 3% |
| 🍎 Enchanted Golden Apple | | | | | 3% | 5% |
| 💎 Blank Mega Stone | | | | | 3% | 5% |
| 🔑 Keystone | | | | | 2% | 3% |
| 🌟 Shiny Incense | | | | | 1% | 3% |
| 🟣 Master Ball | | | | | 1% | 2% |
| 🔗 Catch Combo voucher | | | | | +2 (1.4%), +5 (0.5%) | +5 (1.4%) |
| 🛡️ Armoury Crate key | | | | | | 1% |
| 🗝️ Mega Stone Crate key | | | | | | 3% |
| 💠 Stellar Tera Shards | | | | | | 2% |
| 🎯 [Catch Booster](../pokemon/catch-boosters.md) | | | | | | 3% |
| 🔮 [Legendary Stone Shard](../pokemon/legendary-stone-shards.md) | | | | | | 0.01% |
| 🪨 Evolution stones (one random type) | 1 to 2 | 1 to 2 | 1 to 2 | 3 to 4 | 3 to 4 | 5 to 6 |
| 🧪 Bottles o' Enchanting | | | | 4 to 8 | 8 to 12 | 12 to 16 |

On 4 to 6 star raids, Cash, BP and Catch Combo vouchers share one roll, so you get at most one of them per pouch. Every pouch also has some evolution stones, all of one random type, handy for filling a [Legendary Stone Shard](../pokemon/legendary-stone-shards.md). From 4 stars up, every pouch also has Bottles o' Enchanting.

Tera raids also drop extra Tera Shards.

**Didn't catch the boss?** Your pouch gets a bonus roll: extra EXP Candies and a chance at a **Catching Charm**. Hold a charm in your **off hand** when a boss goes down to raise your catch chance; it's used up. On 5 and 6 star raids the bonus roll can also give Rare Candies, Ability Capsules and Ability Patches. (1 and 2 star bosses are always caught, so they never get it.)

### 🎟️ Vouchers

* **Cash and BP Vouchers:** type **/redeem** to cash in every Cash and BP Voucher in your inventory at once.
* **Catch Combo vouchers:** add +2 or +5 to your current catch combo, the Pokémon you're chaining. Type **/redeem combo** while you're chaining. Your biggest voucher goes first, and it's only used up if the boost works. They can't boost a combo on a Legendary, Mythical, Ultra Beast or Paradox Pokémon.

***

## 📣 Cheers

| Cheer | Effect |
| --- | --- |
| ⚔️ **Attack Cheer** | +50% Attack and Sp. Atk for your whole team |
| 🛡️ **Defense Cheer** | +50% Defence and Sp. Def for your whole team |
| ❤️ **Heal Cheer** | Heals your team by 50% |

You can use up to 3 cheers per raid.

***

## 🚫 Banned in raids

* **Abilities:** Wonder Guard, Perish Body
* **Moves:** Assist, Bestow, Circle Throw, Destiny Bond, Disable, Encore, Endeavor, Entrainment, Fissure, Guard Split, Guillotine, Horn Drill, Imprison, Instruct, Nature's Madness, Pain Split, Perish Song, Power Split, Roar, Ruination, Sheer Cold, Simple Beam, Skill Swap, Sky Drop, Sleep Talk, Super Fang, Taunt, Torment, Trick, Whirlwind, Worry Seed

{% hint style="info" %}
💡 Is a Raid Den inside your claim? Other players can't use it unless you allow it. See [Land claims](../network/land-claims.md) for how.
{% endhint %}
