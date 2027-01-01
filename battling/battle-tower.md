---
description: Fight trainer after trainer in the Battle Tower, build a win streak, and spend Battle Points.
---

<!-- Source: network/docs/BATTLE-TOWER.md (audited 25 Oct 2026 against test-server/live survival: entry, $500 fee + exemptions, 20 floors, run rules, Continue/Rest, how a streak ends, tiers and BP, trainers, signature teams, rules and bans, blocked commands, BP, the 71-item shop, the move tutor, leaderboard, commands). Operator notes and known gaps left out. Screenshot: Media/screenshots/battle tower.png.
14 Dec 2026 update: BP shop = the five live SkiesGUIs pages network/_upload/survival/config/skiesguis/guis/bt_shop{,2,3b,3,4}.json (28 Nov; Mini Card in Rare Goods, God Pack Ticket on Rare Goods II); 3,884 trainers (24 Nov); Tower rules mod 2.20.0 (100 streak = Ability / Double Ability Ribbon for the team, Tower Master Ribbon with both; live 29 Nov); Tower rules mod 2.22.0 countAsLegendary [dracovish] + Dracovish out of bannedPokemon (live from the 15 Dec 2am restart); hub /battle_tower hands off to survival (CommandAliases battle_tower.json, 15 Dec). -->

# Battle Tower

{% hint style="info" %}
<p align="center">The Battle Tower is an endless run of trainer battles. Bring a small team, build the longest win streak you can, and earn <strong>Battle Points (BP)</strong> to spend on held items, rare goods and tutor moves.</p>
{% endhint %}

<figure><img src="../.gitbook/assets/screenshots/battle-tower.jpg" alt="The Battle Tower"><figcaption><p>The Battle Tower</p></figcaption></figure>

***

## 🚪 Getting in

| | |
| --- | --- |
| 📍 **Where** | In **the End** on **Survival**. Type `/battle_tower` from either server to go there. |
| 🔑 **Requirement** | The first **4 gym badges of any one region** (they don't stack across regions) |
| 💵 **Entry fee** | **$500** to start a new run. Continuing a run you rested out of is free. |
| ⭐ **Supporters** | **Free entry**, every run. See [Ranks / Supporter](../getting-started/supporting.md). |

Talk to the **receptionist** and choose:

* **Singles**: bring exactly **3** Pokémon
* **Doubles**: bring exactly **4** Pokémon
* **Leaderboard**: the best streaks
* **Information**: every rule, straight from the server

There are 20 floors, so up to **20 players** can be in the Tower at once. If every floor is busy, you'll be told and keep your money.

***

## ⚔️ The run

* Every Pokémon is set to **level 50**. Your real levels and EXP aren't touched.
* **No items** in battle: no Potions, Revives or Full Restores.
* You're **fully healed** between every battle.
* Your **team is locked** when the run starts. Changing it ends your run.
* The trainers' held items are hidden, just like the real Battle Tower.
* While you're in a run you can't use commands that would swap your team or escape, such as `/pc`, `/gts`, `/home`, `/spawn`, `/warp`, `/rtp`, `/hub` and teleport requests.

### After every win

Two buttons appear in chat:

* **\[ Continue ]**: face the next trainer
* **\[ Rest ]**: leave the Tower and **keep your streak** for next time. Coming back is free.

A saved streak belongs to the **team and format** you made it with. Bring the same Pokémon back and pick the same format (Singles or Doubles) to continue it. If you'd rather start fresh, try to enter with your new team and press **\[ Give up this streak ]**. Your best streak and your BP stay.

You can't rest in the middle of a battle. If a battle ever freezes, a **\[ Leave the battle ]** button appears after 5 minutes so you can get out with your streak safe.

### How a streak ends

| | Streak kept? |
| --- | --- |
| Pressing **Rest** between battles | ✅ Kept |
| Leaving a battle that froze (after 5 minutes) | ✅ Kept |
| Losing a battle | ❌ Lost |
| Walking out of the Tower or leaving the End | ❌ Lost |
| Disconnecting or switching to the Hub mid-run | ❌ Lost |
| Changing your team mid-run | ❌ Lost |

{% hint style="danger" %}
<p align="center"><strong>Always press Rest before you log off.</strong> Logging off without resting is the most common way to lose a streak.</p>
{% endhint %}

Reach a **100 win streak** and it's announced to the whole server, and every Pokémon on your team earns a ribbon: the **Ability Ribbon** for singles or the **Double Ability Ribbon** for doubles. A Pokémon that ends up with both also gets the **Tower Master Ribbon**.

***

## 📈 Difficulty and BP

Every 10 wins, the trainers get tougher and you earn more BP per win. Both stop rising at a **90 win streak**.

| Your streak | BP per win | What you'll face |
| --- | --- | --- |
| 0 to 9 | 1 | Ordinary Pokémon |
| 10 to 19 | 2 | Ordinary Pokémon |
| 20 to 49 | 3 to 5 | Some teams bring a sub-legendary, Paradox Pokémon or Ultra Beast |
| 50 to 79 | 6 to 8 | Some teams bring a box-art Legendary |
| 80 to 89 | 9 | More Megas, and teams with two Legendaries |
| **90+** | **10** | The toughest teams in the Tower |

| Streak reached | Total BP earned |
| --- | --- |
| 10 | 11 |
| 25 | 47 |
| 50 | 155 |
| 100 | 559 |
| 250 | 2,059 |
| 500 | 4,559 |

One unbroken 100 win streak pays **559 BP**, while ten separate 10 win runs pay only 110. Long streaks are where the BP is.

### The trainers

There are over 6,500 Tower trainers with competitive teams, real EV spreads and smart AI that switches and times its Tera and Megas well. You'll never face the same trainer twice in one tier.

* **Themed teams** make up about 4 in 10 fights. Expect weather teams, Trick Room, fossils, starters, knights, haunted houses, whole teams of one type or colour, and plenty of Pokémon you rarely see in battle.
* **Tower Aces** are tribute teams scattered through the Tower, including tributes to gym leaders and Elite Four members.
* **Seven signature teams** only appear past a **90 streak**, and they're the hardest fights in the building, with Pokémon like Arceus, Ultra Necrozma and Mega Darkrai. Some use Pokémon that players aren't allowed to bring.

***

## 📏 Tower rules

Type `/bt_info` in game to see every rule. You can also type `/bans` and click the toggle at the top to switch to the **Battle Tower** ban list. Your team is checked before **every** battle.

* Exactly **3** Pokémon for singles, **4** for doubles
* At most **1 Legendary** and **1 Paradox** Pokémon per team. **Dracovish** counts as your Legendary, so you can't bring it alongside one.
* No items during battles

<details>

<summary>🚫 Banned Pokémon (33)</summary>

Arceus, Aereon, Evereon, Chi-Yu, Chien-Pao, Calyrex, Deoxys, Dialga, Palkia, Giratina, Eternatus, Ho-Oh, Koraidon, Miraidon, Zacian (Crowned), Black Fog, MT, MT2, Shadow Lugia, Shadow Mewtwo, Armored Mewtwo, Black Tyranitar, Crystal Onix, Crystal Steelix, Galarian Slowbro Mega Y, Snowman Snorlax, Bloodmoon Ursaluna, Flutter Mane, Urshifu, Xerneas, Virus Groudon, Primal Dialga, Illusion Rayquaza.

</details>

<details>

<summary>🚫 Banned abilities, moves, Tera Types and items</summary>

**Abilities:** Arena Trap, Moody, Power Construct, Shadow Tag, Sand Veil, Snow Cloak, Tangled Feet, Prism Armor (so Necrozma, Dusk Mane and Dawn Wings can't be used).

**Moves:** Sheer Cold, Fissure, Guillotine, Horn Drill, Dragon Ascent, Baton Pass, Last Respects, Geomancy, Shed Tail, Assist, Dark Void, Double Team, Minimize, Acupressure.

**Tera Types:** Shadow, Crystal.

**Held items:** every Z-Crystal, plus the Rusted Sword, Rusted Shield, Red Orb, Blue Orb, Gengarite, Kangaskhanite and both Shadow Mewtwonites.

</details>

***

## 💰 Battle Points and the BP Shop

Type `/bp` to check your Battle Points. Your balance is the same on the Hub and Survival. BP can't be traded or given away.

Spend it with `/bp_shop` or at the shop NPC:

{% tabs %}
{% tab title="Held Items" %}
| BP | Items |
| --- | --- |
| 12 | Focus Sash, Bright Powder, Quick Claw, Red Card, Room Service, Blunder Policy, Utility Umbrella |
| 15 | Rocky Helmet, Shell Bell, Wide Lens, Scope Lens, White Herb, Throat Spray, Eject Button, Protective Pads, Black Sludge |
| 18 | Expert Belt |
| 20 | Light Clay, Terrain Extender, Punching Glove, Safety Goggles, Heat Rock, Damp Rock |
| 25 | Loaded Dice, Mirror Herb, Air Balloon, Heavy-Duty Boots, Metronome |
{% endtab %}

{% tab title="Held Items II" %}
| BP | Items |
| --- | --- |
| 30 | Ability Shield, Weakness Policy, Clear Amulet |
| 32 | Eviolite |
| 35 | Covert Cloak |
| 40 | Choice Scarf, Choice Band, Choice Specs, Leftovers, Razor Claw, Razor Fang, Dragon Scale, Up-Grade, Prism Scale, Deep Sea Scale |
| 45 | Assault Vest |
| 50 | Protector, Reaper Cloth, Dubious Disc, Electirizer, Magmarizer, Sachet, Metal Alloy |
| 55 | Life Orb |
{% endtab %}

{% tab title="Held Items III" %}
| BP | Items |
| --- | --- |
| 12 | Black Belt, Black Glasses, Charcoal Stick, Dragon Fang, Fairy Feather, Hard Stone, Magnet, Metal Coat, Miracle Seed, Mystic Water, Never-Melt Ice, Poison Barb, Sharp Beak, Silk Scarf, Silver Powder, Soft Sand, Spell Tag, Twisted Spoon, Wise Glasses |
| 20 | Power Anklet, Power Band, Power Belt, Power Bracer, Power Lens, Power Weight, Icy Rock, Smooth Rock, Iron Ball |
{% endtab %}

{% tab title="Rare Goods" %}
| Item | BP | What it does |
| --- | --- | --- |
| Ability Capsule | 12 | Swaps between regular abilities |
| Ability Patch | 24 | Gives the hidden ability |
| Rare Candy | 32 | One level |
| Fertility Candy | 32 | +1 Fertility for breeding |
| Booster Pack | 40 | A pack of Pokémon cards |
| Fossilized Bird, Fish, Drake or Dino | 50 each | Half of a Galar fossil. See [Fossils & reviving](../pokemon/fossils.md). |
| Silver Cap (HP, Atk, Def, SpA, SpD, Spe) | 75 each | Maxes one IV through hyper training |
| Dizygotic Booster | 75 | An extra egg for your next 5 daycare eggs |
| Rider's Relic | 150 | Boosts all of a Pokémon's riding stats |
| Sparkling Booster | 150 | Better shiny odds for your next 5 daycare eggs |
| Grow Card | 150 | Makes a Pokémon one size bigger (XS → S → M → L → XL) |
| Shrink Card | 150 | Makes a Pokémon one size smaller |
| Devolution Relic | 200 | Reverts a Pokémon one stage |
| **Golden Bottle Cap** | **360** | Maxes every IV |
| Master Candy | 500 | Sets a Pokémon to level 100 |
| **Alpha Card** | **1,250** | Turns a Pokémon into an Alpha |
| **Mini Card** | **1,250** | Shrinks a Pokémon to half size |
| **Gameboy Bulbasaur, Charmander or Squirtle** | **2,500 each** | A level 5 starter wearing the Gameboy skin |
{% endtab %}

{% tab title="Rare Goods II" %}
| Item | BP | What it does |
| --- | --- | --- |
| Catch Combo +2 Voucher | 40 | Adds 2 to your current [catch combo](../pokemon/catch-combos.md) |
| Catch Combo +5 Voucher | 100 | Adds 5 to your current catch combo |
| 2,500 Claim Blocks | 100 | Bonus claim blocks on Survival |
| 5,000 Claim Blocks | 180 | Bonus claim blocks on Survival |
| Mega Stone Crate key | 240 | Opens a Mega Stone Crate |
| Plushie Crate key | 280 | Opens a Plushie Crate |
| 10,000 Claim Blocks | 320 | Bonus claim blocks on Survival |
| **God Pack Ticket** | **1,000** | Your next Booster Pack is a guaranteed God Pack |
| **Prismatic Card** | **3,000** | Right-click your Pokémon to give it a rainbow shimmer |
{% endtab %}
{% endtabs %}

Size Cards and the Mini Card can't be used on Alphas.

***

## 🎓 The move tutor

The Tower's move tutor sells moves you can't get any other way, paid in BP. Right-click the tutor, click a Pokémon in your party, then pick a move and confirm. A barrier block means that Pokémon has nothing to learn.

It sells:

* **Egg moves**, so you don't have to breed for them
* **Champions movepool moves** from the official tutor lists
* **Tera Blast**, which Cobblemon doesn't teach any other way

| BP | Moves |
| --- | --- |
| 16 | Tera Blast |
| 24 | Low-value utility moves |
| 32 | Ordinary moves |
| 48 | Good moves |
| 56 | Strong moves |
| 64 | The best moves, like Zap Cannon and Ice Hammer |

***

## 🏆 Leaderboard

Type `/bt_top` (or `/bt_top singles` or `/bt_top doubles`) to see the top 10 streaks. Your best streak is tracked separately for singles and doubles, and you never lose a personal best.

***

## ⌨️ Commands

| Command | What it does |
| --- | --- |
| `/battle_tower` | Go to the Battle Tower (needs 4 badges from one region) |
| `/bp` | Check your Battle Points |
| `/bp_shop` | Open the BP Shop |
| `/bt_top [singles\|doubles]` | The best streaks |
| `/bt_info` | Every Tower rule |
| `/bans` | Ban lists. Use the toggle at the top to switch to the Battle Tower bans. |
