---
title: "Author map content"
description: "Copy an installed destination as a new one, place content in it, change maps and missions, and ship the changes as a mod."
weight: 195
group: "Guides"
---
Studio can copy an installed destination as a new one that keeps some of its bubbles. You can then
place a World Import Bundle, entities and doors in it, and add it to the Director. A new destination
is always a copy: its bubbles, sky and global lighting come from the installed one. You can also
change an existing map and its mission, then ship the changes as a mod.

## Create a destination from an installed one

1. Create or open a project.
2. In the Asset browser, open **All other assets** and choose **New** > **Destination**.
3. In **Template**, search for an installed activity, such as `edz_freeroam`.
4. Tick the bubbles to keep. A gray bubble has no bubble record on its map, so it cannot be kept.
5. Enter a **Name**: lowercase letters, digits and `_`, at most 39. It names the new activity and
   its destination, and it cannot be the name of an installed one.
6. Check the **Activity template**. Studio picks the free-roam activity of the copied scenario. The
   launcher starts a destination only through an activity, so the copy gets one.
7. Enter a **Title**, and a **Description** if you want one. An empty title uses the name.
8. Check the **Package ID**. See [Package IDs](/docs/sunrise-studio/project-storage/#package-ids).
9. Optionally, pick a **World Import Bundle**. See
   [Place a World Import Bundle](/docs/sunrise-studio/world-import-bundle/).
10. Optionally, tick **Remove host content**. See [Remove host content](#remove-host-content).
11. Press **Create**. Studio writes the copy under `content/world/<name>/` in the project, then adds
    an activity row and a destination row for it.
12. Choose **Build > Build and install**, then start the game.
13. In Sunrise's Activity Launcher, open **Custom Launch**, choose the name, then its activity
    under **Activity variant**.

## Remove host content

**Remove host content** takes the installed content out of the kept bubbles, so only what you place
shows. Tick it in **New** > **Destination**, or choose **Edit > Remove host content** and a
destination of the project later.

| removed | kept |
|---|---|
| statics, terrain, collision, props, decals, lights, sounds, nav | spawn points, sky, atmosphere, time of day, cubemaps, environment volumes, AO maps |
| host objects with squads, triggers, volumes or devices | the players object, navigation and music sensor objects |

A placement list that mixes removed and kept rows stays whole. Lists and objects that a bundle or
an edit made always stay. Every host spawn point moves onto the first spawn point of its bubble,
where a bundle anchors. **Undo** does not restore removed content, so Studio asks first.

## Add an activity to a destination

**New** > **Destination** adds an activity. If that step failed, the status bar says so. Add the
activity on its own:

1. In **All other assets**, choose **New** > **Activity**.
2. In **Destination**, choose a destination this project made. One that already has an activity is
   refused.
3. Check the **Template**. Studio picks the free-roam activity the destination was copied from.
4. Enter a **Title**, and a **Description** if you want one.
5. Check the **Package ID**, then press **Create**.

## Add the destination to the Director

This puts a planet for the destination on the Director's Destinations page. Selecting it opens the
destination's map, with landing zones that launch its free-roam activity.

1. In **All other assets**, choose **New** > **Director entry**.
2. In **Destination**, choose a destination this project made. It needs its activity first.
3. Check **World Import Bundle**. Studio fills it in when the destination has a placed bundle. With
   a bundle, each landing of the bundle is a zone, and the bundle's `map` and `planet` fill the
   fields below. Clear it to pick zones from the bubbles instead.
4. Enter a **Title**, and a **Description** if you want one. They show on the planet's card.
5. Under **Landing zones**, keep the zones you want. Name each one. Without a bundle, pick one
   spawn set per bubble; the player arrives at a point of that set.
6. Optionally set the **Map area**: two opposite corners, x1, y1, x2, y2, in destination metres.
   Empty fits the map to the zones with a margin.
7. Set the **Planet position**: x, y of the planet's centre from the top-left corner, where 1 is
   the screen height. The default sits between Io and Titan.
8. Set the **Planet size**, the planet's diameter in screen heights. EDZ's is 0.3.
9. Optionally choose a **Planet texture** (an equirectangular PNG, 648 x 324) and a **Map image**
   (a PNG, north up, over the map area). Without them Studio makes placeholders.
10. Check the **Package ID**, then press **Create**. Build and install the project.

The planet tile and the map page copy the European Dead Zone's layout, without its place names,
overlay art or clouds. A zone picked from orbit launches the destination there. A zone picked in
the destination moves the player there.

## Place a World Import Bundle

A World Import Bundle places bubbles made in Blender: statics, collision, lights, a sky, entities,
trigger volumes, doors, squads, creatures and sounds. Pick it in **New** > **Destination**.
[Place a World Import Bundle](/docs/sunrise-studio/world-import-bundle/) has the format and what
Studio makes from it.

## Place an animated entity

The **Entities** category has two actions that place an entity in a destination your project made.

| action | what it adds |
|---|---|
| **New** | a new entity from a skinned glb: its own skeleton, rig, model, clips and clip names |
| **Clone** | a copy of the selected installed entity and its component configs; the copy shares the installed model, clips and materials |

1. In the Asset browser, open **Entities**. Press **New**, or select an entity and press **Clone**.
2. Choose the **Destination** and one of its **Bubbles**.
3. Enter a **Position** in map space, a **Facing** in degrees and a **Scale**. The position starts
   at the bubble's first spawn point.
4. For **New**, pick the **Model file**, enter a **Name**, the action it **Plays**, and a **Package
   ID**. The glb follows the rules for a bundle's
   [animated entities](/docs/sunrise-studio/world-import-bundle/#animated-entities).
5. Press **Create**.

The entity is placed, not spawned: the game builds it when the bubble loads, and the server does
not know it. It loops one action and does not collide.

**Clone** has one more field, **Opens vendor**. Use it when the entity you copy is a vendor NPC:
the copy then opens the vendor you pick, which can be one your project made. The installed NPC keeps
its own vendor. Works in game: the copy shows the talk prompt and opens the picked vendor's screen.
Buying from a copy is unverified.

## Add a door from a model

**All other assets** > **New** > **Door from model** places a skinned glb as a device that a mission
script moves. It asks for the same fields as **Entities** > **New**, but in place of the action to
loop it asks for:

| field | meaning |
|---|---|
| **Opens with** | the action the slot scrubs: closed at its first frame, open at its last |
| **Slot** | a device slot of the source activity, by name, such as `d_lure` |

The door works like a bundle entity's
[device](/docs/sunrise-studio/world-import-bundle/#devices). It does not collide.

## Change the enemy a squad spawns

**Enemies and NPCs** > **Clone** makes one squad of your destination spawn a copy of an installed
enemy. See [Copy an enemy into a squad](/docs/sunrise-studio/enemies/#copy-an-enemy-into-a-squad).

## Open your destination

The copy opens like an installed map: type its name in **Find map** on the Asset browser's
**Maps** tab, or in **Find mission** on its **Missions** tab. See
[Open a map or mission](/docs/sunrise-studio/open-maps/).

A static placed from a bundle moves with **Apply transform** in the Inspector. Studio writes the new
transform into the copy's files and grows the table's bounds to hold it. **Undo** restores the
files. **Copy to this transform** and **Remove object** are not offered for these statics.

The game finds the copy by its name: the scenario is `<name>:scenario_client`, and its map root is
`map:<name>:root`. The kept bubbles keep their installed content, and the others load nothing.
Each bubble gets a name of its own, `<name>_bubble_<row>`, where row is its place in the scenario,
so the copy shares no bubble name with its template.

The activity copies the template's free-roam row: its type, its rules and its link to the
destination. Its destination row copies the template's destination row, with the new title and the
template's bubble list and artwork. Sunrise numbers each mod's new rows after the installed ones and
the rows of mods loaded before it.

## What you can change

| change | guide |
|---|---|
| move, rotate and scale placed objects and groups | [Move, rotate and scale objects](/docs/sunrise-studio/move-objects/) |
| copy or remove a static object | [Copy or remove a static object](/docs/sunrise-studio/move-objects/#copy-or-remove-a-static-object) |
| resize or move trigger volumes | [Edit trigger bounds](/docs/sunrise-studio/trigger-bounds/) |
| move collision, edit its shapes and parts, add shapes and copies | [Edit collision](/docs/sunrise-studio/collision/) |
| change the materials of placed models | [Edit materials](/docs/sunrise-studio/materials/) |
| change the textures of placed models | [Import and edit textures](/docs/sunrise-studio/textures/) |
| change the geometry of a model, keeping its topology | [Edit an asset in Blender](/docs/sunrise-studio/blender-round-trip/) |
| change what the mission does | [Script a mission](/docs/sunrise-studio/mission-graph/) |

## Build a changed map

1. Create a project. See [Getting started](/docs/sunrise-studio/getting-started/#create-a-project).
2. Open the map, or the mission that uses it. See
   [Open a map or mission](/docs/sunrise-studio/open-maps/).
3. In a mission, open **Report > Authored map layers** to see which map layers it loads. Edit the
   copy the mission draws.
4. Move, rotate or scale an object. See
   [Move, rotate and scale objects](/docs/sunrise-studio/move-objects/).
5. Repeat for each object. Each object gets one row in the Changes tab.
6. To add walls or floors that players collide with, add collision shapes. See
   [Edit collision](/docs/sunrise-studio/collision/).
7. To change what the mission does, add a mod script in **View > Mission Graph**. See
   [Script a mission](/docs/sunrise-studio/mission-graph/).
8. Choose **Build > Mod details...**.
9. Fill in the mod's **Id**, **Version** and **Name**.
10. Choose **Build > Build and install**.
11. Start the game.
12. Load the activity.

[Build and install a mod](/docs/sunrise-studio/build-and-install/) covers the last steps.

## New native assets and wide hashes

A new native asset that the game looks up by a 64-bit key needs an alias. See
[Wide-hash aliases](/docs/sunrise-studio/wide-hash-aliases/).

## Limits

Studio does not support:

- A new map or bubble built from nothing. A new destination is a copy of an installed one.
- An activity other than free roam.
- Lights and skies of their own. Lights and skies are copies of stock ones, placed from a bundle.
- Placing a new entity or model in an installed map. New entities, doors and bundle content go only
  into a destination your project made. In other maps, a static can only be copied; see
  [Copy or remove a static object](/docs/sunrise-studio/move-objects/#copy-or-remove-a-static-object).
  A static prop from **New** > **Static prop** is a standalone model with no placement.
- Removing collision from a map. A removed static keeps its collision. **Remove host content** is
  the one exception: it removes all of the host collision of a project destination.
- A new combatant type with its own AI or loot. A copied enemy or a bundle creature keeps an
  installed enemy's behaviour.
- Two installed mods that each add a Director planet. The second replaces the first one's planet.
- Landing zones that unlock later. Zones are always shown.
