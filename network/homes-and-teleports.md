---
description: Set homes and send teleport requests.
---

<!-- Sources: _archive/network-survival-1.7.3-mirror/config/EssentialCommands.properties (home_limit, teleport_request_duration=60, teleport_interrupt_on_damaged=true), _archive/live-server/mods/luckperms export (default: home.set/tp/delete, tpa/tpahere/tpaccept; tpa denied in raid/safari/E4 worlds), network/_upload/hub/config/commandaliases/home(s).json via the 1.7.3 hub mirror (hub redirects to survival), owner FAQ doc. Home counts per rank not printed: only the stale Aug export lists them.
14 Dec 2026: cross-server /tpa, /tpahere, /tpaccept, /tpdeny and /home now come from our cross-server teleport mod (EssentialCommands' own tpa is off): requests work across hub and survival (requestSeconds 60, no damage cancel, no teleport warm-up), refused while either player is in a battle or in the jail / World Boss / Elite Four / arcade worlds; /home and /homes on the hub carry the command to survival and run it there (homesServer survival); /home set on the hub only gives a hint. Live from 13 Dec. -->

# Homes & teleports

{% hint style="info" %}
<p align="center">Homes let you jump straight back to your base. Teleport requests let you visit friends, or bring them to you.</p>
{% endhint %}

***

## 🏡 Homes

Homes are on **Survival**, but you can use them from either server. Type `/home tp <name>` on the Hub and you'll be taken over to Survival and straight to that home. To set a home, go to Survival first.

| Command | What it does |
| --- | --- |
| `/home set <name>` | Set a home where you're standing |
| `/home tp <name>` | Go to a home. Just `/home tp` works if you only have one. |
| `/home list` | List your homes |
| `/home delete <name>` | Delete a home |

Ranks get more homes. See [Ranks / Supporter](../getting-started/supporting.md).

{% hint style="success" %}
💡 Set your first home inside your claim as soon as you've built your base. If you lose track of your base, `/flan list` shows the coordinates of all of your claims.
{% endhint %}

***

## 🤝 Teleport requests

| Command | What it does |
| --- | --- |
| `/tpa <player>` | Ask to teleport to a player |
| `/tpahere <player>` | Ask a player to teleport to you |
| `/tpaccept` | Accept a request |
| `/tpdeny` | Turn a request down |

* Requests work **across servers**. If your friend is on the other server, send the request as normal: when it's accepted, whoever is teleporting is moved over to the right server automatically.
* A request lasts **60 seconds**.
* Nobody can be teleported while they're in the middle of a battle.
* Teleport requests don't work in raids, the Safari Zone, CobbleSafari dungeons, the Elite Four or a World Boss fight.
