---
title: "Edit trigger bounds"
description: "Resize a mission trigger volume by changing its minimum and maximum corners, or move it."
weight: 130
group: "Guides"
---
A trigger volume is a shape in a mission that detects when a player enters it. Its authored hull is
a flat outline raised to a height. Its bounds are a box around that hull. Studio can resize the box
and move the whole volume. The hull's outline stays as authored.

## Before you start

- Open a project.
- Open the mission. See [Open a map or mission](/docs/sunrise-studio/open-maps/#open-a-mission).

## Show the trigger volumes

1. In the Scene tab, open **Layers**.
2. Tick **Box** and **Content** in the Volumes row.

## Change the bounds

1. Click the trigger volume in the view, or its row in the **Mission** tab.
2. In the Inspector, find the **World placement** group.
3. Type the new lower corner in **Minimum**, in world meters.
4. Type the new upper corner in **Maximum**.
5. Press **Apply bounds**.

The volume updates in place. The Changes tab gets one Object row for it.

## Move the volume

1. Select the trigger volume.
2. In the **World placement** group, type the new middle of its box in **Position**.
3. Press **Apply transform**.

The whole volume moves: the hull, the box and the shape the game tests the player against. Studio
stores the move as the volume row's placement position. The game adds that position to the shape.
Works in game for volumes a World Import Bundle moves, which write the same row: the trigger
reports the player at the new place and not at the old one. A move from the Inspector is
unverified in game.

## Undo or revert

- **Edit > Undo** or `Ctrl+Z` undoes the last Apply.
- **Revert object** in the Inspector removes the edit from the object.

## Limits

- The box must hold the whole hull, up to its top. Apply refuses a smaller box.
- Each value of **Minimum** must be at most the same value of **Maximum**.
- The volume cannot be turned or scaled. Apply transform refuses a changed rotation.
- A volume whose row already holds a turned placement shows **Placement read only**.
- A trigger whose layout Studio cannot write shows **Placement read only**. Hover it for the reason.
