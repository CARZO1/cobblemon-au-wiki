---
description: Two legendary fights you take on yourself. Climb Mt. Coronet for Dialga and Palkia, or break Team Rocket for the Legendary Birds.
---

<!-- Sources: network/docs/WORLD-BOSS.md (owner's hand-off: trial order, tickets, lobby, the fight, downed/revive, barriers, rewards, win lock),
worldboss 0.4.4 jar data/worldboss/worldboss/dialga_palkia.json (time limits 1320/1200/1080 s for 2/3/4 fighters, a lone fighter gets the 2-fighter clock, rangedScale 0.4, reward extras and chances, eligibility 1.5% damage or 40% on your feet) and loot_table/rewards/dialga_{participant,mvp}.json,
worldboss 0.7.0 data/worldboss/worldboss/kanto_birds.json (time limits 1500/1380/1260 s, Articuno, Zapdos and Moltres one at a time, the same rewards without the Adamant Crystal and Lustrous Globe, plus a 20% Fusion Engine: worldboss 0.7.3, anyone can use it, never used up; what it makes is the surprise, so the page leaves it to the tooltip) and loot_table/rewards/kanto_birds_{participant,mvp}.json,
config/worldboss/config.json (tickets $50,000, one kind per arena since worldboss 0.9.1: Spear Pillar Ticket / Silph Co. Rooftop Ticket; old tickets = World Boss Ticket, any arena; 1 to 4 fighters at both arenas with minFighters 1, scaleAtLeast 2 = a solo fight is the 2-player boss, 60 s lobby, 10 s when full, 3 day wait after a loss, a win locks that boss for good),
config/worldboss/trial.json as uploaded to the hub 18 Nov 2026 (9 tablets, 3 shrines, 5 machines, Mars singles / Jupiter doubles / Saturn triples at level 100 with no bag items, Cyrus doubles with the player's team at 50 and his at 70, hints after 3 and 6 wrong tries, no Sealed Door),
config/worldboss/rocket.json on the test-server 9 Dec 2026 (the Team Rocket trial: hideouts in any order; grunts six Pokemon each (0.7.3); battles keep their damage on the team (0.7.3); Celadon = grunts, Rocket Voltorb Flip, Rocket Slots, the elevator, Proton's door lock, Proton singles; Mahogany = statues, password grunts and doors, the Electrode generator, Ariana doubles; Silph Co. = grunts, ten machines, Archer triples; Giovanni needs every grunt, all three admins and his door's riddle, doubles at 50 vs 70).
Owner 23 Nov: solo allowed, "the same difficulty as it is for 2 players". The bosses' later phases are left out on purpose: they're a surprise. Never print the riddle's answer. -->

# Boss Battles

{% hint style="info" %}
<p align="center">World Bosses are legendary Pokémon you fight <strong>yourself</strong>, with a sword, a bow and quick feet. There are two: <strong>Dialga and Palkia</strong> at Spear Pillar, and <strong>the Legendary Birds</strong> on the roof of Silph Co. Take them on alone or with up to 3 friends.</p>
{% endhint %}

| | 🕰️ Dialga & Palkia | 🐦 The Legendary Birds |
| --- | --- | --- |
| 🗺️ **Trial** | The Mt. Coronet trial (Sinnoh) | The Team Rocket trial (Kanto and Johto) |
| 👑 **Gatekeeper** | Cyrus | Giovanni |
| 🏟️ **Arena** | Spear Pillar, at the summit of Mt. Coronet | The roof of Silph Co., Saffron City |

***

## 🗝️ How it works

{% stepper %}
{% step %}
### Finish a trial

Type `/bossbattle` to see every boss, what you still need to do, and a button for your next step.

Each boss has its own trial: the Mt. Coronet trial for Dialga and Palkia, the Team Rocket trial for the Legendary Birds. You only do each one once.
{% endstep %}

{% step %}
### Beat the gatekeeper

Cyrus waits at Spear Pillar, Giovanni in the president's office of Silph Co. Beat either one and you can buy tickets for good.
{% endstep %}

{% step %}
### Buy a ticket

Each boss has its own ticket, **$50,000** each: a **Spear Pillar Ticket** for Dialga and Palkia, a **Silph Co. Rooftop Ticket** for the Legendary Birds. Type `/bossbattle ticket buy spear_pillar` or `/bossbattle ticket buy team_rocket`, or just `/bossbattle ticket buy` while you stand at that boss's entrance.
{% endstep %}

{% step %}
### Ready up with your team

With a ticket, stand at the boss's entrance (the summit of Mt. Coronet, or the roof access on Silph Co.'s top floor) and type `/bossbattle ready`. Fights take **1 to 4 players**, so you can go in alone if you're brave enough. You can only ready up at an entrance whose gatekeeper you've beaten.
{% endstep %}

{% step %}
### Bring them down

Beat the boss before the timer runs out.
{% endstep %}
{% endstepper %}

***

## 🏔️ The Mt. Coronet trial

Mt. Coronet is the great mountain in the middle of Sinnoh, with Oreburgh, Eterna and Hearthome at its foot. Type `/gyms`, flip to Sinnoh and warp to a gym there, then head for the mountain.

| Step | What to do |
| --- | --- |
| 📜 **Ancient tablets** | Nine old inscriptions are hidden on and inside the mountain. Right-click one to copy it into your journal. Tablets you haven't read yet sparkle. |
| ✨ **The lake guardians** | Uxie, Mesprit and Azelf each have a shrine. Read all three of a guardian's tablets and its shrine starts listening. Each guardian wants something different from you and your team, and the tablets are your clues. |
| ⚙️ **Team Galactic's machines** | Five machines are hidden around the mountain. Solve each one's puzzle to shut it down. Do them in any order, whenever you like. |
| ⚔️ **The commanders** | Commander Mars, Jupiter and Saturn guard the way up, in that order. They won't battle you until all three guardians are awake and every machine is shut down. |
| 👑 **Cyrus** | Cyrus only battles players who have beaten all three commanders. |

Right-click a commander or Cyrus to battle them. You need to be standing right next to them.

{% hint style="success" %}
📖 Type `/bossbattle journal spear_pillar` to open your journal: every inscription you've read, the hints you've earned, the machines, the commanders and what to do next.
{% endhint %}

{% hint style="info" %}
💡 Stuck at a shrine? After **3 wrong tries** the guardian gives you a hint. After **6**, it tells you exactly what it wants.
{% endhint %}

### Battle rules

| | Commanders | Cyrus |
| --- | --- | --- |
| 🎯 **Format** | Mars: singles. Jupiter: doubles. Saturn: a **triple battle** | Doubles |
| 📈 **Levels** | Everyone at level 100 | Your team at level 50, his at level 70 |
| 🎒 **Bag items** | Not allowed | Not allowed |
| 📏 **Gym rules** | Yes | No |
| 🩹 **Afterwards** | Your team keeps its damage | Your team keeps its damage |

The [gym rules](../battling/gyms.md#gym-rules) apply to the commanders, so you can bring at most 2 Legendary or Mythical Pokémon against them. Expect tough teams: every commander has legendaries of their own. Cyrus has no gym rules: bring your strongest team. Trial battles don't heal your team, so heal up between them.

***

## 🚀 The Team Rocket trial

Team Rocket has caged Articuno, Zapdos and Moltres and is forcing them into a machine on the roof of Silph Co. Break into Team Rocket's three hideouts, then face Giovanni.

All three hideouts are on the Kanto and Johto map: **under the Celadon Game Corner** (Celadon City), **under Mahogany Town** (Johto) and **inside Silph Co.** (Saffron City). The quickest way there is the gym warps in `/gyms`: Celadon is Erika's town, Saffron is Sabrina's and Mahogany is Pryce's. If you haven't unlocked those gyms yet, warp to one you have and travel from there.

You can do the hideouts **in any order**. Walk into one and you'll get a message with a link to your dossier.

{% hint style="success" %}
📖 Type `/bossbattle journal team_rocket` to open your **Team Rocket dossier**: a checklist for every hideout that shows what you've done, what to do next and how. It also remembers any password a grunt gives up.
{% endhint %}

### 🎰 Celadon Game Corner Hideout

| Step | What to do |
| --- | --- |
| 🌀 **The maze floor** | Find your way through Team Rocket's spinning tiles. |
| ⚔️ **A Rocket Grunt** | Beat the grunt on the maze floor. |
| 🎰 **Team Rocket's machines** | Beat **Rocket Voltorb Flip** (flip every 2 and 3, and never a Voltorb) and **Rocket Slots** (stop each reel to line up 7, 7, 7). |
| 🛗 **The elevator** | It only takes you down once you've beaten the grunt and both machines. |
| ⚔️ **Another grunt** | Beat the grunt on the lower floor. |
| 🔒 **Admin Proton's door** | Press the light beside the door: its lock is a harder Voltorb Flip. Win it once and the door opens for you from then on. |
| 👤 **Admin Proton** | Beat Proton to clear the hideout. |

### ❄️ Mahogany Hideout

| Step | What to do |
| --- | --- |
| 🐱 **Persian statues** | The statues watch the halls, and red lines on the floor show where each one is looking. Step into a statue's gaze and a Rocket Grunt attacks: win and that statue leaves you alone, lose and you're marched back to the entrance. |
| ⚔️ **Two Rocket Grunts** | Grunts talk when they lose. Each one gives up a password. |
| 🔑 **Two password doors** | Right-click a door and type its password. Your dossier keeps every password you've learned. |
| ⚡ **The Electrode generator** | Click the Electrodes in the generator room to knock them out before they discharge. |
| 👤 **Admin Ariana** | Beat Ariana to clear the hideout. |

### 🏢 Silph Co.

| Step | What to do |
| --- | --- |
| ⚔️ **Two Rocket Grunts** | Beat both grunts in the building. |
| 🔧 **Ten sabotaged machines** | Team Rocket has broken Silph Co.'s security panel, teleporters, power relays and lab vents. Fix them all, each with its own puzzle. |
| 👤 **Admin Archer** | Beat Archer to clear the hideout. |

### 👑 Giovanni

Giovanni only sees players who have beaten **every Rocket Grunt** and **all three admins**. His office is behind a door with a riddle on it: right-click the door to read it. Your party is the answer.

Beat Giovanni and you can buy tickets, and ready up at the roof access on his floor.

### Battle rules

| | Grunts | Admins | Giovanni |
| --- | --- | --- | --- |
| 🎯 **Format** | Singles | Proton: singles. Ariana: doubles. Archer: a **triple battle** | Doubles |
| 📈 **Levels** | Everyone at level 100 | Everyone at level 100 | Your team at level 50, his at level 70 |
| 🎒 **Bag items** | Not allowed | Not allowed | Not allowed |
| 📏 **Gym rules** | Yes | Yes | No |
| 🩹 **Afterwards** | Your team keeps its damage | Your team keeps its damage | Your team keeps its damage |

Right-click a grunt, an admin or Giovanni to battle them. You need to be standing right next to them. Giovanni, like Cyrus, has no gym rules: bring your strongest team.

{% hint style="warning" %}
🩹 Trial battles don't heal your team. Lost HP, fainted Pokémon, burns, poison and used PP all carry over, so heal up between battles.
{% endhint %}

***

## 🎟️ Tickets

* Type `/bossbattle ticket buy spear_pillar [amount]` (Dialga and Palkia) or `/bossbattle ticket buy team_rocket [amount]` (the Legendary Birds) to buy tickets for **$50,000** each. You can buy a boss's tickets once you've beaten its gatekeeper: Cyrus for Spear Pillar, Giovanni for Silph Co.
* A ticket only works for its own boss. Tickets bought before they were split up are now called **World Boss Tickets** and still work for either.
* Your tickets are bound to you, so nobody else can use them.
* A ticket is only used up when a fight actually starts. If the fight is called off, or the server restarts in the middle of it, you get your ticket back.

***

## 🌀 Starting a fight

* Stand at the boss's entrance with a ticket and type `/bossbattle ready`: the **summit of Mt. Coronet** for Dialga and Palkia, the **roof access** on Silph Co.'s top floor for the Legendary Birds.
* The first player to ready up opens a **60 second** lobby. If nobody else readies up, you fight on your own. Anyone else at the same entrance can ready up to join, and the countdown drops to 10 seconds once all 4 spots are full.
* Changed your mind? `/bossbattle unready` before the fight starts.
* Missed the start? For the first 90 seconds of a fight, players with a ticket can still ready up into a free spot.
* **One group at a time** at each arena. While a group is fighting, nobody else can get in. You'll get a message in chat when it's free again.

***

## ⚔️ The fight

**Dialga and Palkia** come down through portals at Spear Pillar **together**. Each has its own health bar, and a third bar counts down your time.

**The Legendary Birds** come one at a time on the roof of Silph Co., in a storm: **Articuno**, then **Zapdos**, then **Moltres**. Team Rocket's machine in the middle of the roof is still running, so don't celebrate too early.

| Players | Dialga & Palkia | The Legendary Birds |
| --- | --- | --- |
| 1 or 2 | 22 minutes | 25 minutes |
| 3 | 20 minutes | 23 minutes |
| 4 | 18 minutes | 21 minutes |

If the timer runs out, the legends escape.

### Bigger group, tougher fight

The fight scales with how many of you there are. Every extra player makes the legends:

* ❤️ tougher, with **more health**
* ⚡ attack **more often** and hit a little **harder**
* 💥 throw **more hazards** into each attack
* 💎 put up **more crystals** when a barrier goes up

Smaller groups get more time to make up for it. Once a player is out of the fight, the legends ease off a little to match, but never below what a team of two would face. Their health is set when the fight starts, and a third or fourth player who joins late adds to it.

{% hint style="warning" %}
⚔️ **Going solo?** The legends don't get any easier: you face exactly what a team of two would, with the same time limit, and there's nobody to revive you. It's meant for players who know the fight well.
{% endhint %}

### Hurting them

* ⚔️ **Swords and axes** do the real damage. **Charge your swings**: spam-clicking barely scratches them, while full-charge hits (and falling crits) hit hard.
* 🏹 **Bows** work, but arrows only do 40% damage.
* 🧪 **Balms** from the four dispensers on the platform hit very hard. Each dispenser needs 30 seconds to refill.
* 🚫 **No Pokémon.** You can't send out Pokémon during a World Boss fight.

### Staying alive

* 👀 **Every attack is telegraphed.** Watch for marks on the floor in the boss's colour, listen for the warning sounds, and read the big titles. A skilled player can dodge any single attack.
* 🛡️ **Armour matters a lot.** The attacks are balanced around enchanted netherite. With no armour on, you take nearly 3 times the damage.
* 🎯 **They hunt separately.** Dialga and Palkia go after different players, so nobody gets to hide behind a teammate.
* 🧱 **No hiding.** An invisible wall at the platform's edge keeps everyone on the floor. If you fall off, you're put back on the platform, minus 2 hearts.

### Downed, not out

Nobody dies in a World Boss fight. A hit that would kill you **knocks you down** instead, and you can only crawl.

* A teammate can **crouch next to you for 3 seconds** to revive you.
* If nobody revives you within **30 seconds**, you're out for the rest of the fight and watch in spectator mode. You still count for rewards.
* If **everyone** is down at the same time, the fight is lost. On your own, that means the first hit that knocks you down ends the fight, as there's nobody to revive you.

### Barriers

At certain points, each legend shields itself and starts to heal, such as Dialga's **Adamant Barrier**, Palkia's **Lustrous Barrier**, Articuno's **Glacial Shell** and Zapdos' **Storm Grid**. Glowing crystals rise around the arena. Smash them all with swords or balms to shatter the barrier. The boss is then stunned for a few seconds and takes **1.5 times damage**, so hit it hard.

The legends keep attacking the whole time, so split your team between dodging and smashing.

### One down, one to go

At Spear Pillar, when one legend falls it stays down, and the other one is **enraged** and gets faster. Bring down the second one to win. On the roof of Silph Co., each bird that falls makes way for the next.

***

## 🎁 Rewards

To get rewards you need to be online when the fight ends, and either deal at least **1.5% of the damage** or spend **40% of the fight on your feet**. Damage to barrier crystals counts.

Both bosses pay almost the same rewards. Everyone who qualifies on a winning team gets:

| Reward | Chance |
| --- | --- |
| 💵 $150,000 | Always |
| 🍬 8 to 12 Rare Candies | Always |
| 🍬 4 to 8 Exp. Candy XL | Always |
| 🏆 20 Battle Points or 35 Glory | Always (one or the other) |
| 🔑 2 Mega Stone Crate keys | Always |
| 🔑 A Hat, Shiny or Legendary Crate key | Always (Hat 75%, Shiny 20%, Legendary 5%) |
| 🟣 Master Ball | 60% |
| 💎 Adamant Crystal (Dialga & Palkia only) | 35% |
| 🔮 Lustrous Globe (Dialga & Palkia only) | 35% |
| ⚙️ Fusion Engine (Legendary Birds only) | 20% |
| 🧸 Plushie Crate key | 20% |
| 🪙 2 Relic Coin Sacks | 20% |
| 🔑 Paradox Crate key | 15% |
| 🔑 Ultra Beast Crate key | 15% |
| 🔑 Radiant Crate key | 5% |
| 🃏 Shiny Card | 1% |
| 🃏 Alpha Card | 1% |

The **top 3 players by damage** also get **$25,000**, a [Catch Booster](../pokemon/catch-boosters.md) and a 50% chance at an Ability Capsule. On top of that:

| Place | Bonus |
| --- | --- |
| 🥇 1st | Ultra Shiny Incense |
| 🥈 2nd | Great Shiny Incense |
| 🥉 3rd | Shiny Incense |

{% hint style="info" %}
⚙️ The **Fusion Engine** is Team Rocket's machine from the roof of Silph Co. Its tooltip tells you what it does. It works on the hub and on survival. It's never used up, and you can trade or sell it. If your inventory is full when you win one, it waits for you: type `/bossbattle claim` on either server.
{% endhint %}

***

## 🔒 Win once, or wait and try again

* **Win** and you've beaten that boss for good. You can't fight it again for rewards, but the other boss is still yours to beat.
* **Lose** (the timer runs out or everyone goes down) and everyone in that fight waits **3 days** before they can try again. Leaving a fight early counts as a loss for you, even if your team goes on to win.
* `/bossbattle` shows how long you have left to wait.

***

## ⌨️ Commands

| Command | What it does |
| --- | --- |
| `/bossbattle` | Every boss, what you still need to do to fight it, and a button for your next step |
| `/bossbattle journal` | List your journals (this and the two below also work on survival) |
| `/bossbattle journal spear_pillar` | Open your Mt. Coronet journal |
| `/bossbattle journal team_rocket` | Open your Team Rocket dossier |
| `/bossbattle ticket` | How many tickets you're carrying, and whether you can buy more |
| `/bossbattle ticket buy <spear_pillar\|team_rocket> [amount]` | Buy a boss's tickets ($50,000 each, up to 8 at a time) |
| `/bossbattle ready` | Ready up for the next fight (at the summit or Silph Co.'s roof access) |
| `/bossbattle unready` | Leave the lobby before the fight starts |
| `/bossbattle join` | Go to the arena's lobby from its entrance, when it's open |
| `/bossbattle leave` | Leave a fight you're in |
| `/bossbattle claim` | Pick up a boss item that didn't fit in your inventory (any server) |

The commanders, Cyrus, Team Rocket's grunts and admins and Giovanni don't have a command: right-click them to battle.

{% hint style="info" %}
💡 Before you ready up: put on your best enchanted armour, bring a sharp sword and some food, and agree with your team on who goes for the crystals when a barrier goes up.
{% endhint %}
