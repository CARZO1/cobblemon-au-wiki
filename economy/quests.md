---
description: Daily and weekly quests for money and crate keys, plus milestone rewards.
---

<!-- Sources: network/_upload/hub/config/cobbleau-quests/categories.json (Fishing, Catching, Battling & Raid, Fossils, Gathering; event categories like Halloween), cobbleau-quests/quests/*.json (daily + weekly quests per category), milestones.json (lifetime rewards),
test-server/config/cobbleau-quests/config.json board_defaults (4 offered / 1 active / 1 completion per type per category, per player, free abandon) and reset (4am Australia/Sydney, weekly MONDAY), dev/quests Commands.java (/quest, /quest <category>). -->

# Quests

{% hint style="info" %}
<p align="center">Quests are the easiest way to earn steady money. Every day and every week you get fresh quests in five categories, and the more you finish, the bigger your milestone rewards. Type <code>/quest</code> to open your quest board.</p>
{% endhint %}

<figure><img src="../.gitbook/assets/screenshots/quest-hub.jpg" alt="The Quest Hub"><figcaption><p>The Quest Hub. Type <code>/quest_hub</code> to go there.</p></figcaption></figure>

***

## 🗂️ Categories

| Category | What you'll be doing |
| --- | --- |
| 🎣 **Fishing** | Reeling in Pokémon and items |
| 🔴 **Catching** | Catching certain Pokémon, types or numbers of Pokémon |
| ⚔️ **Battling & Raid** | Winning battles, raids and Ranked matches |
| 🦴 **Fossils** | Finding and reviving fossils |
| ⛏️ **Gathering** | Collecting blocks and materials. The [Resource World](../network/resource-world.md) is perfect for these. |

During events, extra seasonal categories can appear too.

***

## 📋 How the board works

{% stepper %}
{% step %}
### Pick a quest

Each category offers **4 daily** and **4 weekly** quests. Everyone gets their own board, so yours might be different to your friends'.
{% endstep %}

{% step %}
### Accept one of each

In each category you can take on **1 daily** and **1 weekly** quest at a time. Changed your mind? You can abandon a quest for free and pick another.
{% endstep %}

{% step %}
### Finish it and claim

Complete the goal, then claim your reward from the board.
{% endstep %}
{% endstepper %}

| | Resets |
| --- | --- |
| 🌅 **Daily quests** | Every day at **4am** (Sydney time) |
| 📅 **Weekly quests** | Every **Monday at 4am** (Sydney time) |

* Daily quests pay money. Weekly quests pay more, and a few also give **crate keys**: up to **2 keys a week**.
* Make sure you have room in your inventory before claiming a key.

***

## 🏅 Milestones

Every quest you claim counts towards your lifetime total. Hit these and the reward is paid automatically.

| Quests claimed | Reward |
| --- | --- |
| 10 | $1,700 |
| 25 | $3,300 |
| 50 | $6,700 + Plushie Crate key |
| 75 | $8,300 |
| 100 | $11,700 + Mega Stone Crate key |
| 150 | $15,000 |
| 200 | $18,300 + Hat Crate key |
| 250 | $21,700 |
| 300 | $25,000 + Shiny Crate key |
| 350 | $28,300 |
| 400 | $33,300 + Shiny Crate key |
| 500 | $40,000 |
| 600 | $46,700 |
| 700 | $53,300 + Hat Crate key |
| 800 | $60,000 |
| 900 | $66,700 |
| 1,000 | $83,300 + Radiant Crate key |

***

## ⌨️ Commands

| Command | What it does |
| --- | --- |
| `/quest` | Open your quest board |
| `/quest <category>` | Jump straight to one category, for example `/quest fishing` |
| `/quest_hub` | Go to the Quest Hub |
