---
description: Every command you can use as a player, grouped by what it's for.
---

<!-- Sources: network/_upload/{hub,survival}/config/commandaliases/*.json and the 1.7.3 mirror alias sets (_archive/network-*-1.7.3-mirror/config/commandaliases), staff permission gates (gated commands left out),
_archive/live-server/mods/luckperms/luckperms-2026-08-21-21-07.json.gz (default group: EC homes/tpa, poketrade, pokeshout, kits.claim.starter),
dev/{wager,champion,playergym,rankedrewards,nuzlocke,gogyms,shops,quests,combocmd,dexgenrewards,pokehunt,banlist,pokemorph-standalone,worldboss} command classes (syntax + level-0 nodes),
cobblemonchallenge-fabric-2.5.0.jar, cobblemon-economy-0.0.19.jar, pvptoggle-1.4.0 (default true).
Live mod lists: Downloads/{hub,survival} logs/logs/latest.log (14-15 Oct 2026).
Owner 15 Oct: /pwiki, /hat, /casual free for everyone; /pc Rival and up; /boosters and /back are staff only (left out).
14 Dec 2026: /battle_factory + /playergyms CommandAliases (live from the 15 Dec 2am restart), battlefactory /battlefactory /bf_top /bf_info (survival only), cross-server /tpa and /home (live 13 Dec), /worldboss journal + claim on both servers from 15 Dec (World Boss rows follow events/world-bosses.md). -->

# Player commands

{% hint style="info" %}
<p align="center">Everything here works for every player unless it says otherwise. The <strong>Server</strong> column tells you where a command works. Most Hub-only commands will send you to the Hub if you use them on Survival.</p>
{% endhint %}

***

## 🧭 Getting around

| Command | What it does | Server |
| --- | --- | --- |
| `/hub` or `/lobby` | Go to the Hub lobby | Both |
| `/survival` or `/smp` | Go to Survival spawn | Both |
| `/warps` | Open the warp menu with every location | Both |
| `/spawn` | Go to the spawn point of the server you're on | Both |
| `/pokecenter` | Pokémon Center | Both |
| `/pokemart` | PokéMart | Both |
| `/crates` | The crates, where you open your keys | Both |
| `/gacha` | Gacha Machines | Both |
| `/quest_hub` | The [Quest Hub](economy/quests.md) | Both |
| `/ev_tower` | EV Training Tower | Both |
| `/hall_of_fame` | Hall of Fame, showing each region's Champion | Both |
| `/safari` | Safari Zone | Both |
| `/market` | Player Market | Both |
| `/gyms` | Gym menu for all four regions | Both |
| `/end` | The End. You need 4 gym badges from one region. | Both |
| `/battle_tower` | Battle Tower (in the End) | Both |
| `/battle_factory` | Battle Factory (in the End) | Both |
| `/resource` | Resource World | Both |
| `/rtp` | Random teleport into the wild | Both |

***

## 🏡 Homes, teleports & claims

| Command | What it does | Server |
| --- | --- | --- |
| `/home set <name>` | Set a home where you're standing | Survival |
| `/home tp <name>` | Teleport to a home (from the Hub this takes you to Survival) | Both |
| `/home delete <name>` | Delete a home | Both |
| `/home list` | List your homes | Both |
| `/tpa <player>` | Ask to teleport to a player, even one on the other server | Both |
| `/tpahere <player>` | Ask a player to teleport to you | Both |
| `/tpaccept` / `/tpdeny` | Accept or deny a teleport request | Both |
| `/flan menu` | Manage the claim you're standing in | Survival |
| `/flan list` | List your claims and their coordinates | Survival |
| `/flan delete` | Delete the claim you're standing in | Survival |
| `/redeem` | Cash in every raid Cash and BP Voucher in your inventory. On Survival it also turns claim block vouchers into claim blocks. | Both |
| `/redeem combo` | Use a [Catch Combo voucher](network/raid-dens.md#vouchers) on the combo you're chaining | Both |

{% hint style="info" %}
Your claim tool is the **golden hoe** from the Starter kit. See the [FAQ](getting-started/faq.md) for how to claim land.
{% endhint %}

***

## 🐾 Pokémon

| Command | What it does | Server |
| --- | --- | --- |
| `/poketrade <player>` | Start a trade with a player | Both |
| `/pokeshout <slot>` | Show off a party Pokémon in chat | Both |
| `/wt <slot>` | Wonder Trade a party Pokémon for a random one. Click the message in chat to confirm. | Survival |
| `/combo` | Check your current catch chain | Both |
| `/dexrewards` | Claim Pokédex rewards | Both |
| `/pokehunt` | See this round's Wanted Pokémon | Both |
| `/alphadex` | See which [Alphas](pokemon/alphas.md) you still need, and claim rewards | Both |
| `/legendperfume` | Check your active [Legendary or Mythical Perfume](pokemon/legendary-perfumes.md) | Both |
| `/pwiki <pokemon>` | Open the Pokémon wiki: stats, types, spawns, evolutions and moves | Both |

***

## ⚔️ Battles

| Command | What it does | Server |
| --- | --- | --- |
| `/challenge <player>` | Challenge a nearby player to a friendly battle | Both |
| `/wager <player> <singles\|doubles\|triples> <amount>` | Challenge a player to a battle for money | Both |
| `/wager accept` / `deny` / `cancel` | Answer or cancel a wager | Both |
| `/ranked` | Open the [Ranked Battles](battling/ranked.md) menu | Both |
| `/casual` | Queue for casual (unranked) battles | Both |
| `/glory` | Check your Glory balance | Both |
| `/glory history` / `/glory top` | Your Glory history, and the Glory leaderboard | Both |
| `/gloryshop` | Spend Glory in the Glory Shop | Both |
| `/champion` | See who holds each [Champion](battling/champions.md) title | Both |
| `/champion info` | The current title match rules | Both |
| `/champion challenge <region> [singles\|doubles]` | Challenge a region's Champion | Both |
| `/champion accept` / `decline` / `ready` | Answer a title challenge, or skip the wait between games | Both |
| `/champion lead` | Reopen the lead-pick menu during a title match | Both |
| `/playergyms` | Open the [Player Gyms](battling/player-gyms.md) page of the gym menu | Both |
| `/playergym` | Every [Player Gym](battling/player-gyms.md): leader, type, format, who's online, and your badges | Both |
| `/playergym info [gym]` | The Player Gym rules and your badges, or one gym's details | Both |
| `/playergym warp <gym>` | Warp to a Player Gym (from the Hub this takes you to Survival) | Both |
| `/playergym challenge <gym>` | Challenge a Player Gym leader (by name, type or gym number) | Both |
| `/playergym lead` | Reopen the lead-pick menu during a Player Gym battle | Both |
| `/playergym accept` / `decline` | Answer a challenge (Gym Leaders only) | Both |
| `/playergym setwarp` | Set your gym's warp, inside your own claim (Gym Leaders only) | Survival |
| `/playergym format singles` / `doubles` | Choose your gym's battle format (Gym Leaders only) | Both |
| `/playergym music` | List, preview and pick your gym's battle music (picking is for Gym Leaders only) | Both |
| `/playergym resign` | Step down as a Gym Leader | Both |
| `/teams` | Join a [GO Gym](battling/go-gyms.md) team | Both |
| `/teams leaderboard` | See how the teams are going | Both |
| `/bp` | Check your Battle Points | Survival |
| `/bp_shop` | Spend Battle Points | Survival |
| `/bt_info` | How the Battle Tower works | Survival |
| `/bt_top [singles\|doubles]` | Battle Tower leaderboard | Survival |
| `/battlefactory` | Open the [Battle Factory](battling/battle-factory.md) menu, or carry on from where your run is | Survival |
| `/bf_info` | How the Battle Factory works | Survival |
| `/bf_top [singles\|doubles]` | Battle Factory leaderboard | Survival |
| `/nuzlocke` | The weekly [Nuzlocke Challenge](battling/nuzlocke.md) | Hub |
| `/bossbattle` | Every [World Boss](events/world-bosses.md), what you still need to do to fight it, and a button for your next step | Hub |
| `/bossbattle journal` | List your trial journals | Both |
| `/bossbattle journal spear_pillar` / `team_rocket` | Open your Mt. Coronet journal or your Team Rocket dossier | Both |
| `/bossbattle ticket` | How many World Boss tickets you're carrying | Hub |
| `/bossbattle ticket buy [amount]` | Buy World Boss tickets (up to 8 at a time) | Hub |
| `/bossbattle ready` / `unready` | Join or leave the lobby for the next World Boss fight (at the summit of Mt. Coronet or the roof access of Silph Co.) | Hub |
| `/bossbattle join` | Go to the arena's lobby from its entrance, when it's open | Hub |
| `/bossbattle leave` | Leave a World Boss fight you're in | Hub |
| `/bossbattle claim` | Pick up a World Boss item that didn't fit in your inventory | Both |
| `/bans` | See what's banned in gyms, player gyms, the Nuzlocke and the Battle Tower | Both |
| `/pvp` | Turn player-vs-player combat on or off (off by default) | Both |

***

## 💰 Money & trading

| Command | What it does | Server |
| --- | --- | --- |
| `/bal` | Check your balance | Both |
| `/pay <player> <amount>` | Send money to another player | Both |
| `/gts` | Open the Global Trade Station | Both |
| `/plot rent <weeks>` | Rent the Market plot you're standing in | Hub |
| `/plot extend <owner> <weeks>` | Pay more weeks on a plot | Hub |
| `/plot info` / `/plot list` | Details about a plot, or a list of plots | Hub |
| `/plot trust <player>` / `untrust <player>` | Let a player build on your plot | Hub |
| `/plot abandon <plot>` | Give up your plot | Hub |
| `/shop create <price> <amount>` | Turn the container you're looking at into a shop | Hub |
| `/market warp <player>` | Visit a player's Market shop | Both |

***

## 🎁 Rewards & progress

| Command | What it does | Server |
| --- | --- | --- |
| `/quest` | Open the quest board | Both |
| `/vote` | Voting links | Both |
| `/votemilestones` | Vote milestone rewards | Both |
| `/kits` | Claim your kits | Hub |
| `/rankbonus` | Claim your one-time rank bonus | Hub |

***

## 🛡️ Guilds

See [Guilds](network/guilds.md) for the full list.

| Command | What it does | Server |
| --- | --- | --- |
| `/guild create <tag> <name>` | Start a guild | Both |
| `/guild invite <player>` | Invite a player to your guild | Both |
| `/guild accept [tag]` | Join a guild that invited you | Both |
| `/gc <message>` | Talk in guild chat (on its own, switches guild chat mode on or off) | Both |
| `/guild info [tag]` | Show a guild's members and who's online | Both |
| `/guild home` | Teleport to your guild's home | Both |
| `/guild claims on` / `off` | Share your claims with your guild, or stop sharing | Both |
| `/guild leave` | Leave your guild | Both |

***

## 💬 Chat & other

| Command | What it does | Server |
| --- | --- | --- |
| `/rules` | Show the server rules | Both |
| `/msg <player> <message>` | Send a private message | Both |
| `/store` | Link to the store | Both |
| `/afk` | Mark yourself as away | Both |
| `/hat` | Wear the item in your hand as a hat | Both |

***

## ⭐ Supporter and rank commands

These need the right rank. See [Ranks / Supporter](getting-started/supporting.md).

| Command | What it does | Who |
| --- | --- | --- |
| `/pokemorph <1-6>` | Turn into a Pokémon from your party | Supporter |
| `/pokemorph clear` | Turn back | Supporter |
| `/supporter` | Go to the Supporter Lounge | Supporter |
| `/pc` | Open your PC from anywhere | Rival and up |
| `/pokeheal` | Heal your whole party anywhere | Some ranks |
