---
description: Challenge the gyms run by real players and earn their type badges.
---

<!-- Sources: network/docs/PLAYER-GYMS.md (playergym 1.0.0) + the LIVE hub/survival config/playergym/config.json read over SSH 22 Nov 2026 (8 gyms, one battle, leader picks singles/doubles, challengeExpirySeconds 120, leadSelectSeconds 60, lockTeams, cloneParties, levelCap 0, challengers follow gymrules.json / leaders unrestricted, allowRematches false, $75,000 + BadgeBox type badge once per type, lossCooldownMinutes 60, defence $5,000 x 10/day (was $2,500 until 22 Nov), setwarpRequireOwnClaim, survival overworld) and dev/playergym messages. Moved out of gyms.md 22 Nov (owner: own page, like Player Champions). 28 Nov: battle music (playergym 1.2.0, /playergym music; tracks = the server resource pack's World Boss songs + the CobbleRanked + Pokemon Music Discs OpenLoader packs, config/playergym/music.json). Staff /playergym admin commands left out.
14 Dec 2026: levelCap 100 on live hub + survival since 12 Dec (both sides' battle clones set to 100), playergym 1.3.0 allowBagItems false (no bag items for either side, held items untouched; live from 13 Dec), /playergyms CommandAliases (opens the gyms_player SkiesGUIs page; hub blocks it inside the E4; live from the 15 Dec 2am restart), gym rules maxParadox 2 on live. -->
# Player Gyms

{% hint style="info" %}
<p align="center">As well as the NPC gyms, there are <strong>8 Player Gyms</strong>, each run by a <strong>real player</strong> chosen by staff. Every Player Gym has a type. Beat its leader in a battle to earn that type's badge.</p>
{% endhint %}

***

## 🗺️ Finding the gyms

* Type `/gyms` and use the arrows to go past Sinnoh to the **Player Gyms** page. Each gym shows its leader, type, singles or doubles, the leader's record, whether they're online, and whether you have the badge. **Left-click** a gym to warp there, **right-click** to see its details in chat.
* Type `/playergyms` to jump straight to that Player Gyms page.
* Or type `/playergym` for the same list in chat, with clickable **\[Warp]**, **\[Challenge]** and **\[Info]** buttons.
* Player Gyms are built on **Survival**. Warping from the Hub takes you over to Survival automatically.
* You can take them on in **any order**. You don't need to have beaten the [NPC gyms](gyms.md) first.

***

## ⚔️ Challenging a leader

{% stepper %}
{% step %}
### Find an online leader

The leader has to be **online on the same server as you**. If they're on the other server, you'll be told where to find them.
{% endstep %}

{% step %}
### Send the challenge

Type `/playergym challenge <leader>`. You can also use the gym's type or number, like `/playergym challenge fire` or `/playergym challenge 3`.
{% endstep %}

{% step %}
### The leader accepts

The leader has **2 minutes** to accept or decline. Each gym takes one challenge at a time, so if someone else is already waiting, try again in a minute.
{% endstep %}

{% step %}
### Pick your lead, then battle

A team preview opens for **60 seconds** so you can pick your lead. If you don't pick, your party order decides. Closed it by accident? Type `/playergym lead`. Then it's one battle: whoever wins takes it.
{% endstep %}
{% endstepper %}

***

## 📏 Battle rules

| | |
| --- | --- |
| 🎮 **Format** | **One battle**, singles or doubles. The leader chooses. |
| 📊 **Level** | Both teams are set to **level 100** for the battle. Your Pokémon's real levels don't change. |
| 🎒 **Bag items** | **Not allowed** for either side: no Potions, Revives or Full Restores. Held items are fine. |
| ❤️ **Healing** | Both teams start at full health, and nothing is used up. You don't lose HP, PP or held berries, and you don't gain EXP. |
| 📏 **Team rules** | **Your** team must follow the same rules as the [NPC gyms](gyms.md): at most 2 Legendary or Mythical and 2 Paradox Pokémon, and nothing from the gym ban list (`/bans`). **Leaders** can bring anything. |
| 🔒 **Team lock** | Once the leader accepts, your team is locked. Swapping a Pokémon, a move or a held item before the battle starts **forfeits**. |
| 🚪 **Forfeits** | Logging out, or being in another battle when the gym battle starts, counts as a loss. |
| 🛠️ **Server errors** | If the **server** disconnects you or the leader mid-battle (an error kick, or the server freezing), the battle is called off instead: no badge, no loss, no cooldown. Just battle again. |

***

## 🏆 Rewards

| | |
| --- | --- |
| 🥇 **Win** | That type's **badge**, **$75,000**, and a server-wide announcement |
| ❌ **Lose** | Wait **1 hour** before challenging that gym again. Other gyms you can challenge straight away. |
| 🤝 **Draw** | The challenge is called off: no badge, no wait, try again whenever you like |

{% hint style="warning" %}
Each type's badge can only be earned **once**. Once you have it, you can't challenge that gym again, even if it gets a new leader.
{% endhint %}

Type `/playergym info` to see the rules and which badges you have, or `/playergym info <gym>` for one gym's leader, format and record.

***

## 👑 Being a Gym Leader

Gym leaders are picked by staff and get their gym's **type icon** next to their name.

* Build your gym on **Survival**, inside **your own claim**, then set its warp with `/playergym setwarp` so challengers can find you.
* Every challenge you win pays **$5,000**, up to **10 paid defences a day**. Your wins and losses show in the gym menu.
* Your Pokémon have no team restrictions, and you choose whether your gym battles are singles or doubles.
* Pick your gym's **battle music**: type `/playergym music` for the list (45 battle themes, including the World Boss music, plus 61 other tracks from across the series). Click **\[Play]** to hear a track first and **\[Use]** to pick it. You and your challenger both hear it.
* Want to stop? `/playergym resign` steps you down, and staff choose the next leader.

***

## ⌨️ Commands

### Everyone

| Command | What it does |
| --- | --- |
| `/playergyms` | Open the Player Gyms page of the gym menu |
| `/playergym` | Every Player Gym: leader, type, format, who's online, and your badges |
| `/playergym info [gym]` | The rules and your badges, or one gym's details |
| `/playergym warp <gym>` | Warp to a gym (from the Hub this takes you to Survival) |
| `/playergym challenge <gym>` | Challenge a gym's leader. `<gym>` can be the leader's name, the type, or the gym number |
| `/playergym lead` | Reopen the lead-pick menu |

### Gym Leaders

| Command | What it does |
| --- | --- |
| `/playergym setwarp` | Sets your gym's warp where you're standing, facing the way you face. You must be **inside your own claim** on Survival (not an admin claim, and not someone else's). Run it again any time to move it. |
| `/playergym format singles`<br>`/playergym format doubles` | Chooses the battle format for your gym. You can't change it while a challenge is waiting or being fought. |
| `/playergym accept` | Accepts the challenge that's waiting (or click **\[Accept]** in chat). |
| `/playergym decline` | Turns it down (or click **\[Decline]**). |
| `/playergym lead` | Reopens the lead pick if you closed it. |
| `/playergym music` | Lists the battle music, with **\[Play]** and **\[Use]** buttons. `/playergym music list <page>` for the other pages. |
| `/playergym music set <track>` | Picks your gym's battle music. It starts with your next challenge. |
| `/playergym music off` | Back to the normal battle music. |
| `/playergym music preview <track>`<br>`/playergym music stop` | Plays a track to you only for 30 seconds, or stops it. |
| `/playergym info` | Shows the rules, plus your gym's format, music, warp and record. |
| `/playergym resign`<br>`/playergym resign confirm` | Steps down as leader. Your warp, format and music are cleared and staff choose the next leader. |
