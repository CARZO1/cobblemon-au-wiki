---
description: Battle with rental Pokémon in the Battle Factory, swap with the trainers you beat, and build a win streak for money and Battle Points.
---

<!-- Source: network/docs/BATTLE-FACTORY.md and the battlefactory mod's config/battlefactory/config.json defaults (updated 24 Nov 2026): entry (6 badges of one region, $500, Supporters free, not during an un-rested Tower run), front-desk buttons (Singles, Doubles, Continue/Abandon, Information, Leaderboard; a blocked button says why in chat), 12 arenas in survival's End picked at random (all in use = try again, no fee taken), rent 6 / use 3 or 4 at the start only (28 Nov: team kept at round ends, newRentalsEachRound false), level 50, no items, Tera only, rounds of 10, swaps (not the Head's Legendary), trainers avoid species met in the last 10 battles, custom Eeveelutions (extra_pool.json; Aereonee from tier 9, Evereon from tier 10), trainer classes by tier, how a run ends, money and BP per win (top out at a 120 streak), Factory Head at 50 / 100 / every 50, prints, leaderboard, commands; Lost Lore trainers from battle 51 (lore_pool.json, loreFromTier/loreChance/loreTwoFromTier). Region names deliberately not listed (owner, 24 Nov). -->

# Battle Factory

{% hint style="info" %}
<p align="center">In the Battle Factory you never use your own Pokémon. You <strong>rent</strong> a team, battle trainer after trainer, and swap in the Pokémon you beat. Build the longest win streak you can for <strong>money</strong> and <strong>Battle Points (BP)</strong>.</p>
{% endhint %}

***

## 🚪 Getting in

| | |
| --- | --- |
| 📍 **Where** | In **the End** on **Survival**. Talk to the receptionist in the Factory lobby. |
| 🔑 **Requirement** | **6 gym badges of any one region** (they don't stack across regions) |
| 💵 **Entry fee** | **$500** to start a new run. Continuing a run you rested out of is free. |
| ⭐ **Supporters** | **Free entry**, every run. See [Ranks / Supporter](../getting-started/supporting.md). |

Talk to the **receptionist** (or type `/battlefactory`) and choose:

* **Singles**: rent 6, battle with **3**
* **Doubles**: rent 6, battle with **4**
* **Continue** or **Abandon**: shown when you have a rested run waiting
* **Information**: every rule, straight from the server
* **Leaderboard**: the best streaks

If you can't start yet, for example without the badges, the button tells you why and so does chat.

{% hint style="warning" %}
<p align="center">You can't start or continue a Factory run in the middle of a <a href="battle-tower.md">Battle Tower</a> run. <strong>Rest your Tower run first</strong>, or the trip to the Factory would end your Tower streak.</p>
{% endhint %}

### 🏟️ The arenas

The Factory has **12 battle arenas**. Each run is given one of the free arenas at random, and you battle every trainer of that visit there.

If all 12 are in use, you'll be told to **try again in a moment**. You aren't charged the entry fee. An arena frees up as soon as its player rests, loses or logs off.

***

## 🧪 Renting your team

* You're offered **6 rental Pokémon**. Each one shows its ability, held item, nature, Tera type and moves.
* Pick **3** for singles or **4** for doubles. The first one you pick leads.
* The battle starts as soon as you confirm your team. You only see the trainer's Pokémon once the battle begins.
* At most **one** Sub-Legendary, Paradox or Ultra Beast per team.
* Your own Pokémon are **never used or touched**. Your party and PC stay exactly as they are, and nothing you do in the Factory gives them EXP.

### The rules in battle

* Every Pokémon, yours and the trainers', is **level 50** with **perfect IVs**.
* **No items** in battle.
* **Terastallization only**, and only if you have a **Tera Orb**. Trainers can only Terastallize if you can.
* The trainers' held items are hidden.
* Every trainer's team is random, and trainers avoid the Pokémon you've met in your last 10 battles, so you'll see plenty of different ones.

***

## 🔁 Rounds and swapping

The Factory runs in **rounds of 10 battles**.

* After each win you may **swap** one of your Pokémon for one of the Pokémon the trainer just used. You see the whole set before you choose, and the new one arrives at full health.
* Or keep your team.
* You **keep your team** from one round to the next. After the 10th battle of a round the trainers get tougher and the pay goes up, but your team carries on, so swapping is how you keep up.
* The Factory Head's Legendary can't be swapped onto your team.

The trainers change as you climb, too. Early on you'll meet Youngsters, Lasses and Bug Catchers. Further up come Black Belts, Psychics, Hex Maniacs and Rangers, and from battle **91** only the best: Ace Trainers, Cool Trainers, Veterans, Experts, Elite and Master Trainers.

{% hint style="success" %}
<p align="center">Swapping pays off. The trainers keep getting stronger, and their Pokémon are the only way to strengthen your team.</p>
{% endhint %}

### Custom Eeveelutions

The custom Eeveelutions are in the Factory too, as rentals and on trainers' teams: Acideon, Dungeon, Champeon, Spectreonee, Minereon, Hiveon, Wyveon, Automeon and Eeveeon. The two strongest, **Aereonee** and **Evereon**, only turn up from battle **81** and **91**.

### Lost Lore trainers

From battle **51**, some trainers bring **Lost Lore** Pokémon: Snowman Snorlax, Crystal Steelix, Kecleon Reddy and, from battle 61, Black Fog, MT, MT2 and the Team Star Starmobiles. Black Tyranitar joins from battle 91, where these trainers can bring two.

You can tell them by their title: **Lorekeeper**, **Occultist**, **Relic Hunter**, **Crystal Seeker**, **Shadow Researcher** or **Mystic**. Beat one and you can swap its Lost Lore Pokémon onto your team like any other. It counts as your one Sub-Legendary where it is one.

***

## 🏁 How a run ends

| | Streak kept? |
| --- | --- |
| Pressing **Rest** between battles | ✅ Kept |
| A server restart | ✅ Kept (a battle it cuts off is fought again) |
| Leaving a battle that froze (after 5 minutes) | ✅ Kept |
| Losing a battle | ❌ Lost |
| Disconnecting or switching server in the middle of a battle | ❌ Lost |
| Logging off, switching server or walking out without resting | ❌ Lost |

{% hint style="danger" %}
<p align="center"><strong>Always press Rest before you leave.</strong> The Rest button is on every screen between battles.</p>
{% endhint %}

While a run is going you can't use teleport commands such as `/home`, `/spawn`, `/warp`, `/rtp` or teleport requests. Rest first.

***

## 💰 Rewards

Every win pays **money and BP**. Every 10 battles the trainers get tougher and the pay goes up. Both stop rising at a **120 win streak**.

| Your streak | Money per win | BP per win |
| --- | --- | --- |
| 0 to 9 | $100 | 1 |
| 10 to 19 | $175 | 1 |
| 20 to 29 | $250 | 1 |
| 30 to 59 | $325 to $475 | 2 |
| 60 to 89 | $550 to $700 | 3 |
| 90 to 119 | $775 to $925 | 4 |
| **120 and up** | **$1,000** | **5** |

Your BP is the same balance as the [Battle Tower](battle-tower.md), so you can spend it in the BP shop there.

***

## 👑 The Factory Head

The Factory Head waits at battle **50** and battle **100**, then at every 50th battle after that.

| Battle | Prize |
| --- | --- |
| 50 | The **Silver Print**, plus a bonus of 5 BP and $5,000 |
| 100 | The **Gold Print**, plus a bonus of 10 BP and $10,000 |
| 150, 200 and on | A bonus of 10 BP and $10,000 |

The Head's team is stronger than anything else in the Factory, and from battle 100 it's led by a Legendary or Mythical Pokémon, sometimes a Lost Lore one like Shadow Mewtwo. Every win against the Factory Head is announced to the server, and your prints show on the leaderboard.

***

## 🏆 Leaderboard and commands

| Command | What it does |
| --- | --- |
| `/battlefactory` | Open the Factory menu, or carry on from where your run is |
| `/bf_top` | The ten best streaks (add `singles` or `doubles`) |
| `/bf_info` | Every rule and reward, straight from the server |

Best streaks are kept separately for singles and doubles, and your best is never lost when a streak ends.
