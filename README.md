# Joining the Confluence test server

You need a paid Minecraft: Java Edition account, Prism Launcher (free), and a whitelist entry from Bibidi. Ten
minutes the first time; after that the launcher keeps your mods up to date by itself.

**Server address:** `confluence.toolsbybibidi.com`, with no port. You only need it if you would rather join from Minecraft's
own list of servers.

**Played here before?** The server moved off Tailscale. Delete your old server entry (the one with a `100.` address)
from the Multiplayer list and add `confluence.toolsbybibidi.com` instead. You no longer need Tailscale; you may
uninstall it.

**Website:** https://confluence.toolsbybibidi.com/ (is the server up, who is online, the live boards, and every link
below).

**Player Guide:** https://github.com/bibidi-thegent/confluence-join-kit/blob/main/PLAYER-GUIDE.md (every class, profession and system; its top line says when it last changed).

**Wiki:** https://confluence.toolsbybibidi.com/wiki/ (the Player Guide a page at a time, every command, the
leaderboards and every update; easy to read on a phone).

| What | Value |
| --- | --- |
| Minecraft | 26.2 (exactly; not 26.3) |
| Mod loader | Fabric Loader 0.19.5 |
| Mods | Fabric API and the Confluence mod (the launcher fetches both) |
| Java | 25 (Prism Launcher downloads it for you) |
| Server address | `confluence.toolsbybibidi.com` |

The Confluence mod must match the server byte for byte. The Prism instance checks for a new one every time you start
it, so you never copy jars by hand; an old jar is refused at the handshake and you see vanilla Minecraft with none of
the abilities.

## 1. Get on the whitelist

Do this first: the staff add you by hand, so you may have to wait a little. You can install the game meanwhile.

1. Join the Discord server: the **Join the Discord** button at the top of https://confluence.toolsbybibidi.com/join/.
2. Type your exact Minecraft name, and nothing else, in **#whitelist-requests**: the bot opens a private ticket for
   you, and you get a DM once the staff have whitelisted you.

## 2. Install the game (Prism Launcher)

1. Install Prism Launcher from prismlauncher.org and open it. A short setup asks for your language and the look: just
   click Next. Then click **Add Microsoft account** and sign in with your own account. (Skipped it? Click **Accounts**,
   **Manage Accounts**, **Add Microsoft**.)
2. Click **Add Instance**, then **Import** on the left. Paste this link into the field and click OK:
   https://confluence.toolsbybibidi.com/join/Confluence.zip
   (or download the file and pick it with **Browse**). An instance named **Confluence** appears. You only do this once.
3. Select it and click **Launch**. The first start takes a few minutes: Prism downloads Java, the game and the mods by
   itself. Every later start checks for a new Confluence mod and updates it in a few seconds before the game opens.

The first launch should show in the log: `Loading Minecraft 26.2 with Fabric Loader 0.19.5`
and a line `Confluence client ready`.

## 3. Or install by hand (the manual kit)

Use this only if Prism Launcher does not work for you. You then replace the jar yourself after each update.

1. Install Fabric once: run the installer from fabricmc.net, pick game version **26.2** and
   loader **0.19.5**, Client, Install. It adds a profile named `fabric-loader-0.19.5-26.2` to
   the official launcher.
2. Download the kit: https://github.com/bibidi-thegent/confluence-join-kit/releases/latest (the
   `confluence-<version>-mc26.2-mods.zip` file). Unzip it. Open `%APPDATA%\.minecraft\mods` (paste that into the
   Explorer address bar; make the folder if it is missing) and copy both jars from the zip's `mods` folder into it.
   On an update, replace the old `confluence-mod-*.jar` with the new one; Fabric API only
   changes when the game version does.
3. In the official launcher, select the `fabric-loader-0.19.5-26.2` profile and play.

Each server update is a new kit there, announced in Discord; when the server tells you your mod is out of date,
download the newest zip and replace the jars.

## 4. Join

1. Start the game and press **Enter Confluence** on the title screen. The line on the button says whether the server is
   open. There is no address to type. (The video still adds it by hand; the button does that for you now.)
2. You should land in the hub with the Confluence HUD: your health bar over the hotbar and, on your
   first join, a welcome page. If the server says your mod or its data does not match, restart the
   Prism instance (it updates itself), or get the latest kit.

## Controls you need on day one

| Key | What |
| --- | --- |
| Mouse wheel | In battle mode: along your weapon bar, left of the hotbar. Rest on a weapon for a moment and you are that class, in that class's gear: rod Mage, sword Rogue (with a shield Guardian), bow or crossbow Ranger, axe Warrior, shovel Summoner, spear Tamer, hand wraps Brawler, trident Djin, mace Paladin, hoe Druid. Your hotbar stays where it is. Out of battle mode the wheel and everything in your hand are plain Minecraft |
| R | Battle mode on and off (held on in the Breaches and an incursion's ring; your own choice everywhere else, the hub too) |
| 1 2 3 4 5 | In battle mode: your class's five abilities on the bar (vanilla's hotbar keys otherwise) |
| 6 7 8 | In battle mode: eat, drink or throw that hotbar slot's item, the weapon staying in hand |
| 9 | In battle mode: the weapon before this one (a key of its own in Options > Controls, if you like) |
| Left / right click | In battle mode: hold left-click and the weapon attacks on its own rhythm (a bolt, a slash, a shot...); right-click is its heavy strike, on a cooldown shown in the sixth cell right of the bar (the Guardian blocks on right-click; holding the sneak key + left-click is its heavy). Right-click still opens doors and chests, talks to NPCs and mounts, and fires a firework while gliding; left-click at a cow, a sheep or another farm animal is still a plain swing |
| J | The Class screen, your eleven classes down the left. Gear: what each one wears and all you own, with Equip the best, Upgrade and Salvage (right-click locks a piece). Bar: every ability explained, your bar and loadouts. Stats and Upgrades: your points |
| K | Professions book: each profession's Knack, ranks and Prime with their numbers |
| B | Build editor (with build tools) |
| M | Map (party members are marked; a skull marks where your last survival death dropped your bag; right-click it to remove it, which asks first, or to set a waypoint on its spot). Right-click a spot to set a waypoint there (the server asks for its name); right-click its pennant (or its name) to guide to it, rename it, share it with your party or remove it. The guided one, else your death skull, gets an arrow with its distance right of the hotbar and a column of light at the spot |
| I | Inventory: the Packs and Gear buttons on its top edge (Gear opens the Gear tab), the Sort button under it (click sorts the bag, never the hotbar; right-click changes the mode: Category, Block type, A-Z). A chest, barrel, shulker box or pack window has Sort too (it sorts that container) and **Deposit** beside it: every bag stack whose item is already in the chest goes into it (never hotbar slot 1, your armour or the off-hand). A pack's window has the **Overflow** button, the hopper at the right end of the row under the pack's cells: switched on, what you pick up with a full bag flows into that pack. On a chest, barrel, shulker box or pack window the **mouse wheel** over a stack moves one item at a time: wheel up into the container, wheel down into your bag (hover your own stack and wheel down to pull a matching one out; never hotbar slot 1; a bundle keeps its wheel) |
| V | Town edit mode (mayors only) |
| H | Your mounts. Tap it to call your favourite and again to get off, hold it to see them all |
| L | The quest log: the story, your contracts, the way to the next step, and switches for the quest list, the minimap and the target frame |
| (unbound) | Toggle meter: the damage meter shows by itself in a party during a Breach or Manor run; bind a key in Options > Controls to show it solo or hide it |

**Your gear** is in your armory, never in your bag: press J. Everybody starts with a plain weapon for each class, a shield
for the Guardian and one plain set of armour. Fighting needs the newest mod; with an older one you can walk, build and
trade, but not fight or enter a Breach.

**Survival HUD.** In the survival worlds, hold a pickaxe, shovel, axe, hoe, rod or weapon (a sword,
a bow, a crossbow, a trident, a mace: Hunting), look at a Smithing Table, Grindstone, furnace (Smithing) or brewing stand
(Alchemy) within reach, or punch something with an empty hand (Unarmed, for 10 s), and the bar under your health shows that
profession alone: its name and level on the left, its XP on the right, filling in its colour; right of the bars its skill
beside a ring that refills as the cooldown runs: its name, and under it the seconds left, "Ready: right-click" ("Ready:
sneak + right-click" for the rod and the newer professions), "Primed" or "Active". From Hunting 20 a line under Hunting's bar
counts the hostiles near you ("4 hostiles, north-east"). Hold anything else (a block, nothing) and that bar stays empty.

**Professions.** Ten professions level from 1 to 50 in the survival world, the frontier and their Nethers and Ends, and
the Quarry (never in the hub or a Breach): Mining, Excavating, Lumberjack, Farming and Fishing by gathering, Smithing
(repairs at a Smithing Table, salvage at a Grindstone, your furnaces), Alchemy (brewing in your own stands), Hunting (kills
with a weapon), Acrobatics (falls that hurt; none in the Quarry) and Unarmed (your fists). Each has a Knack that grows with
every level, ranks that open at their levels ("Rank 1 unlocked: Crop Sense") and, Acrobatics aside, its Prime (right-click
the tool; a sneaking right-click for the newer five). Press K for every number;
`/cf professions` lists the levels; the Player Guide has a post for each.
Blocks a player placed, generator stone and an over-fished spot pay nothing, so gather from the world. In a party, the
profession XP is shared with the members within 50 blocks (each gets 1.5 x the XP / the sharers); the leader turns it off
with `/cf party share off` (and on again with `/cf party share on`). Every tenth level is announced in your world's chat.
Mining, Excavating and Lumberjack have their full ranks: Ore Sense (from Mining 10: craft a Prospector's Fork from two
iron ingots side by side over a stick, hold an ore's metal in your off hand and left-click stone; three sonar waves
flash that ore through the stone, then the fork rings again after a few minutes), Breaker Charges (sneak + right-click
TNT with a pickaxe, from 20; only where TNT may go off, which is the Quarry), Unearthing (digging turns up finds the
Chronicler buys, from Excavating 5), Clear Cut, Seedfall and Lumber Yard (Burrow and Hollow Sense were removed on
2026-10-22). The Senses have an unbound show / hide key in Controls ('Deep, Beast Sense: show / hide'; the fork's ping
is never hidden). Farming and Fishing have theirs too: Replant (a ripe crop broken with a hoe replants from your seeds,
from Farming 10), the Tables (farm foods and fish fill you more), Hedge Finds and Greenhouse; Treasure Lines (catches
come up as tools, armour, books and finds the Chronicler buys, from Fishing 5), Hooked (reel in a mob to shake a drop
off it), Ice Fishing, Enchanted Lines and Deep Sense (treasure hotspots shimmer on the water while you hold a rod, from
Fishing 35; the same Senses key).

Chat commands worth knowing: `/cf class` shows your class and every class's weapon and level, and opens the
Class screen, `/cf loadout` swaps loadouts, `/cf party invite <name>` and `/cf party accept` form a party, `/cf hub` returns
to the hub, and `/cf` alone lists every command by group (`/cf help town` shows one group).
The **Wilds Pass** opens the hub's End gate and teleports into the End: kill the Ender Dragon (everyone at the kill
gets a Dragon Egg, party members in the End too) and trade the egg to the Town Warden; `/cf wilds` shows your pass.
`/cf lock` then a right-click locks a chest, door or trapdoor to you (`/cf lock add <name>` shares
it; `/cf lock persist` keeps locking whatever you right-click until you type it again). A locked
wooden or copper door shuts itself 3 s after you open it, and a locked double door swings as one.
A Name Tag titles a chest or barrel: one named at an anvil at once, a plain one opens a window
to type it (a new title uses up the tag); sneak + right-click with one shows the title on its front.
A sign with `[lift]` on its second line is a lift: put one on each floor straight above each
other, left-click a lift sign to ride up and right-click to ride down (sneak to break the sign).
Dying in the survival world drops your bag where you died (your hotbar slot 1, worn armour,
off-hand and shulker boxes stay) and resets your XP levels; the map's skull shows the spot until you walk
back to it or remove it on the map. Heals float as green numbers over the player they land on and your log names both sides
("You healed Bob 570"); a heal past full leaves a small shield. When a run ends a breakdown of everyone's damage and
healing opens (Esc closes it) and goes to chat; `/cf meter` shows it again.

**The raid.** Threshold Manor is entered at the **Raid Gate**: go east from the
plaza down into the Breachward, then down the stair on its south side to the broken house front, and step through; its menu lists the two manor
tiers (the Breach Vendor lists every tier). The Rehearsal takes anyone with a class at level 10, alone or in a party,
to learn the fights; the Soiree is the raid proper (a party of two or more, a class at level 15 and a Warden's Breach
clear). Soiree loot is locked out per boss room each week: once you have been there for a boss room's clear,
you can still help friends through it (kill XP and tokens as usual) but its chest, Shards, relic and clear bonus
wait for Monday's reset. `/cf raid lockouts` shows yours. If your connection drops during a run you have 5
minutes to log back in: you come back in the same room with your loot and stats, not in the hub.

**The Quarry.** A Peaceful world for digging in bulk through the sandstone Quarry Gate, east of the
Wardens' Court at the top of the Seam Stair (north of the plaza): one Quarry Ticket (Breach and Manor chests, Excavating, or ¥400 at the Town Warden) buys an hour, nothing hurts
you there, TNT works, and it is wiped every Sunday at 04:00 back to the same map (`/cf quarry` shows your tickets and
time). You arrive on the Quarry hub, a sky platform with fourteen portals: pick the biome you came to dig (Desert,
Badlands, Forest, Taiga, Jungle, Swamp, Mountains, Ocean, Savanna, Snowy, Cherry, Dark Forest, Mushroom, Lush Caves) and
the frame on its pad brings you back.

**The hub gates.** At the Wardens' Court, north of the plaza: the Nether Gate (one Ghast Tear to the Town Warden) and the End Gate
(Wilds Pass holders and their party), `/cf gates`.

**Echoes.** Once a day step onto the Calendar's amethyst sill in the arcade on the plaza's north edge for an Echo; the
Chronicler beside it trades them for prizes, and Sunday at 20:00 a raffle draws from the week's Echoes (`/cf echoes`).

**Deeds.** Achievements, behind the Deeds button at the top of the quest log (L), with toasts, Deed Points on the plaza's
ring of champions and three titles to earn (`/cf deeds`).

**Packs.** A shulker box equipped as a pack takes the overflow of a full bag once you switch it on: the Overflow button (the
hopper at the right end of the row under the pack's cells) or `/cf pack overflow <1|2|3> on|off`; `/cf pack` lists your packs and their switch. A
stack of the same item in a pack fills first, then that pack's empty cells, then the other packs in order; shulker boxes
never flow, and packs are put away in the Breaches.

**The hub city.** You arrive at the Seam's Mouth, facing the Seam Plaza. South-west is the Exchange (the Bank, the Market
Hall, the Post Office); west the Wayfarers' Rise (the World Gate, the town portals, the Town Warden); east the Breachward
(the Breaches, the Outfitter, the Quartermaster, the Curator, the Drill Yard, the Raid Gate); north the Wardens' Roads (the
End, Nether and Quarry Gates). Statues of each board's #1 ring the plaza. Floating names and the map (M) mark every place.

## If it does not work

- **"Data mismatch" or vanilla hotbar after joining**: your Confluence jar is older or newer
  than the server's. Close the game and start the Prism instance again so it updates; with the manual kit, replace
  the jar with the one from the latest kit and restart the game.
- **You do not get in**: the game says why. "Closed for a moment" means that we are back soon, "Not reachable" that your
  internet is off. Anything else: try once more, then show us the grey line in the Discord. From Minecraft's own list of
  servers, check that you typed `confluence.toolsbybibidi.com` exactly, with no port (an old Tailscale entry no longer works:
  delete it).
- **"You are not on the whitelist yet"**: your request is still waiting. The DM tells you when it's done.
- **Wrong Minecraft version** in the launcher: the server is pinned to 26.2; the launcher's
  "latest release" is newer and will not connect. The Prism instance is already set to 26.2.
