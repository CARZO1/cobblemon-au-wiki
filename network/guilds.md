---
description: Team up with your friends. Guilds get their own chat across Hub and Survival, and guild-mates can build in each other's land claims.
---

<!-- Sources: dev/cauguilds (CAU Guilds 1.2.0: tag colours in TagColor; public chat tag = config/styled-chat.json, same-server chat only; built 22 Dec 2026 for the 1 Jan 2027 reset): GuildsConfig defaults (maxMembers 15, inviteMinutes 10, tag 2-5 letters/digits, name 3-24 letters/digits/spaces/' - _, reservedWords, blockedAnywhere/blockedWords (1.4.0), homeServers survival only / homeWorlds Overworld, Nether, End / homeWorldPermissions End = 4 badges / homeBlockedFrom (1.5.0, loads 3 Jan 2027 2am), claimSharing on, notSharedPermissions = claim editing, PvP, flight and no-hunger perks; a claim group the owner sets wins; showMotdOnJoin), GuildService (one guild per player, leader must transfer before leaving, last member leaving disbands, disband confirm 30 s), GuildCommands (player commands are level 0; staff /guild admin left out), harness dev/cauguilds/test/gtest-results-20261222.txt. Staged in network/_upload/guilds-release: don't publish this page before the mod is live. -->

# Guilds

{% hint style="info" %}
<p align="center">A guild is a team of up to <strong>15 players</strong>. Guild-mates get their own chat on both servers and can build in each other's land claims.</p>
{% endhint %}

***

## 🛡️ Starting a guild

{% stepper %}
{% step %}
### Pick a tag and a name

Your **tag** is 2 to 5 letters or numbers, like **AUS**. It shows in square brackets next to your guild's name, **\[AUS] Aussie Battlers**, and in front of your name when you chat.

Your **name** can be 3 to 24 characters and use letters, numbers and spaces. Tags and names have to be unique, and anything that sounds like staff (Admin, Mod, Staff and so on) isn't allowed. Offensive tags and names are blocked too.
{% endstep %}

{% step %}
### Create your guild

Type `/guild create <tag> <name>`, for example `/guild create AUS Aussie Battlers`. You're now the guild's **Leader**.
{% endstep %}

{% step %}
### Invite your friends

Type `/guild invite <player>`. They get a message in chat with **Accept** and **Deny** buttons to click, and have **10 minutes** to answer. Typing `/guild accept` works too. They can be on either server.
{% endstep %}
{% endstepper %}

You can only be in one guild at a time. Got an invite you don't want? Type `/guild deny`. If you've been invited by more than one guild, add the tag of the one you want: `/guild accept AUS`.

***

## 💬 Guild chat

Type `/gc <message>` to talk to your guild. It's one chat across **Hub and Survival**, so guild-mates on the other server see it too.

Type `/gc` on its own to switch to guild chat mode. Everything you type then goes to your guild until you type `/gc` again. It stays on when you change servers.

{% hint style="warning" %}
⚠️ The [server rules](../getting-started/rules.md) still apply in guild chat, and staff can see it.
{% endhint %}

***

## 🏡 Shared claims

Guild-mates can use each other's [land claims](land-claims.md) on Survival straight away. You don't need to add them to your claim.

| | |
| --- | --- |
| ✅ **They can** | Build, break, open chests, use doors and buttons, send out Pokémon and pretty much anything else you can do in your claim |
| ❌ **They can't** | Edit your claim or change its settings |

PvP, flying and hunger in your claim work the same for guild-mates as for anyone else.

Want to keep your claims to yourself? Type `/guild claims off`. This only changes **your** claims, and your guild-mates can still share theirs with you. Type `/guild claims on` to share again.

{% hint style="info" %}
If you give a guild-mate a role in your claim with `/flan menu` (Visitor or Co-Owner), that role decides what they can do in that claim instead.
{% endhint %}

***

## 🏠 Guild home

Type `/guild home` to teleport to your guild's home. It works from the Hub too, and takes you over to Survival. It's handy for towns and shared bases.

The **Leader** sets it by standing where they want it on Survival and typing `/guild home set`. Typing it somewhere else moves the home, and `/guild home remove` clears it. Each guild has one home.

You can't use it during a battle or a Battle Tower run. If the home is in the End, you need 4 gym badges to go there.

***

## 👑 Ranks

| Rank | What they can do |
| --- | --- |
| ★ **Leader** | Everything below, plus promote and demote players, rename the guild, change the tag and its colour, set the guild home, hand the guild over and disband it |
| ☆ **Officer** | Invite players, remove Members and set the message of the day |
| **Member** | Use guild chat, the guild home and guild-mates' claims |

Use `/guild promote <player>` to make a Member an Officer, and `/guild demote <player>` to change them back. Officers can remove Members but not other Officers, and nobody can remove the Leader.

***

## ⚙️ Running your guild

<details>

<summary>See who's in a guild</summary>

`/guild info` shows your guild's members, who's online right now and which server they're on. `/guild info <tag>` shows any other guild, and `/guild list` lists every guild.

</details>

<details>

<summary>Set a message of the day</summary>

Leaders and Officers can type `/guild motd <message>`. Members see it every time they log in. Type `/guild motd` on its own to clear it.

</details>

<details>

<summary>Rename the guild or change its tag</summary>

The Leader can type `/guild rename <name>` or `/guild tag <tag>`. The same rules apply as when you made the guild.

</details>

<details>

<summary>Change the colour of your tag</summary>

The Leader can type `/guild color <colour>`, for example `/guild color gold`. It changes the tag's colour everywhere, including in front of your members' names in chat. Type `/guild color` on its own to see all 15 colours. New guilds start with a green tag.

</details>

<details>

<summary>Remove a player</summary>

Type `/guild kick <player>`. They get a message telling them they've been removed.

</details>

<details>

<summary>Hand the guild over</summary>

The Leader can type `/guild transfer <player>` to make another member the Leader. You stay in the guild as an Officer.

</details>

<details>

<summary>Leave a guild</summary>

Type `/guild leave`. The Leader has to hand the guild over first, or disband it. If the Leader is the only one left, leaving disbands the guild.

</details>

<details>

<summary>Disband the guild</summary>

The Leader types `/guild disband`, then `/guild disband confirm` within 30 seconds. This removes everyone from the guild and can't be undone.

</details>

***

## ⌨️ Guild commands

| Command | What it does | Who |
| --- | --- | --- |
| `/guild` | Show the guild commands | Everyone |
| `/guild create <tag> <name>` | Start a guild | Everyone |
| `/guild accept [tag]` | Join a guild that invited you | Everyone |
| `/guild deny [tag]` | Turn down an invite | Everyone |
| `/gc <message>` | Talk in guild chat | Members |
| `/gc` | Switch guild chat mode on or off | Members |
| `/guild home` | Teleport to your guild's home | Members |
| `/guild claims on` / `off` | Share your claims with your guild, or stop sharing | Members |
| `/guild info [tag]` | Show a guild's members and who's online | Everyone |
| `/guild list` | List every guild | Everyone |
| `/guild leave` | Leave your guild | Members |
| `/guild invite <player>` | Invite a player | Leader, Officers |
| `/guild kick <player>` | Remove a player | Leader, Officers |
| `/guild motd [message]` | Set or clear the message of the day | Leader, Officers |
| `/guild promote <player>` / `demote <player>` | Make a Member an Officer, or back again | Leader |
| `/guild transfer <player>` | Make someone else the Leader | Leader |
| `/guild rename <name>` | Rename the guild | Leader |
| `/guild tag <tag>` | Change the guild's tag | Leader |
| `/guild color <colour>` | Change the colour of the guild's tag | Leader |
| `/guild home set` / `remove` | Set the guild home where you stand, or clear it | Leader |
| `/guild disband` | Delete the guild | Leader |
