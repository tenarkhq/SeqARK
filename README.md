<p align="center"><img src="assets/seqark-logo.png" width="160" alt="SeqARK logo"></p>

# SeqARK

**One-button sequences for World of Warcraft Retail (Midnight): every press of a key casts the next step.**

SeqARK puts a rotation on one key. A sequence is a list of steps, and every step is a whole macro line of its own, with conditions like `[nomod]` or `[combat]`. Each press runs the next step; after the last step it starts over, and after combat every sequence starts from step 1 again.

It comes with built-in sequences for the damage specializations of 12 classes, and you can write, import and export your own in a short text format.

## Download

Download the zip from the [Releases](https://github.com/tenarkhq/seqark/releases) page and extract it into `World of Warcraft/_retail_/Interface/AddOns`. The zip holds one folder, `SeqARK`.

## Quick start

1. Log in and type `/seqark`. The window shows the sequences of your current specialization.
2. Click the key field of a sequence and press the key you want it on. Right-click the field to clear it.
3. Click **Icon** and drop the macro on the action bar slot of the same key, so the bar shows the sequence's spell.
4. Press the key again and again: every press casts the next step.

## Highlights

- **One key, the next step:** bind a sequence to any key in the SeqARK window. While SeqARK holds the key it wins over the action bar button of that key; clear it and the key belongs to the action bar again
- **Cast on key down:** with the game's "cast on key down" setting on, the step goes out when you press the key; with it off, when you release it
- **Built-in sequences** for 25 damage specializations of 12 classes: Death Knight, Demon Hunter, Druid, Hunter, Mage, Monk, Paladin, Priest, Rogue, Shaman, Warlock and Warrior
- **Editor:** make a sequence with the mouse from your own spells, or edit a copy of a built-in one
- **Recommended talents:** the window shows the talents the built-in sequences were measured with, and one click on Apply puts them on, as a loadout of their own
- **Follows your talents:** a step whose spell you do not have is left out, so it does not waste a key press
- **Your own sequences:** import them as text, export any sequence to share it, delete the ones you no longer need. An imported sequence with the name of a built-in one is used in its place, and the built-in one gets its key back when you delete the import
- **Icon button:** makes a macro that shows the sequence's spell, to put on the action bar slot of the same key
- **Safe on a mount:** on a mount, in a vehicle with an override bar (skyriding, quest vehicles) or in a pet battle SeqARK lets go of its keys, so their own buttons work; the keys come back afterwards, also in combat
- **Any client language:** spells are written by ID, and SeqARK puts the spell's name in your game's language into the macro

## The window

`/seqark`, the game's addon menu or the minimap button opens it (the minimap button shows when another addon has loaded LibDBIcon).

![The SeqARK window](assets/window.png)

- Class and specialization on the left: the classes and specs that have sequences, and your current spec always
- **Recommended talents** at the top: the talents the built-in sequences were measured with. **Apply** saves them in the game's talent list as "SeqARK Mythic+" and puts them on; your own loadouts stay as they are. When they cannot be changed (in combat, below level 90, on another spec) the line says why
- The chosen spec's sequences on the right in two groups, **YOURS** and **BUILT IN**, with the number of steps, the source and the key
- Click a key field and press a key to bind it; right-click it to clear it. Keys are saved per character and specialization, and you can set them for the other specs of your class too
- Icon, Edit and Export buttons on every sequence, Delete on your own ones, a New sequence button, and an Import window that tells you why a text could not be imported

## Built-in sequences

- **Paladin, Retribution:** ST (single target) and AE (2+ targets) with Avenging Wrath and trinkets on the steps; STNOCD and AENOCD leave Avenging Wrath and the trinkets to you. Hold CTRL for Word of Glory on the ally under your mouse (Intercession on a dead one), or on yourself
- **Death Knight, Unholy (San'layn):** ST for 1-2 targets, AE for 3+ targets with Epidemic
- **Death Knight, Frost (Deathbringer):** ST for 1-2 targets with Obliterate, AE for 3+ targets with Frostscythe and Glacial Advance
- **Demon Hunter, Havoc (Aldrachi Reaver):** one order for single target and AoE; Reaver's Glaive goes out first whenever it is up
- **Demon Hunter, Devourer (Annihilator):** one order for single target and AoE; it waits while Void Ray channels, so a key press does not cut the channel short
- **Shaman, Enhancement (Stormbringer):** ST for 1-2 targets, AE for 3+ targets
- **Shaman, Elemental (Farseer):** ST for one target, AE for 2+ targets with Earthquake at the mouse cursor
- **Warrior, Arms and Fury (Slayer)**
- **Hunter, Beast Mastery (Pack Leader), Marksmanship (Sentinel) and Survival (Sentinel):** Marksmanship's Volley goes to the mouse cursor
- **Rogue, Assassination (Fatebound), Outlaw (Trickster) and Subtlety (Trickster)**
- **Priest, Shadow (Archon)**
- **Mage, Arcane (Sunfury), Fire (Sunfury) and Frost (Frostfire):** Fire's Flamestrike and Meteor go to the mouse cursor
- **Warlock, Affliction (Soul Harvester), Demonology (Diabolist) and Destruction (Diabolist):** Destruction's Cataclysm and Summon Infernal go to the mouse cursor
- **Monk, Windwalker (Conduit of the Celestials)**
- **Druid, Balance (Elune's Chosen) and Feral (Druid of the Claw)**

From Warrior to Druid every specialization has ST for 1-2 targets and AE for 3+ targets. The orders are measured in SimC on Mythic+ talent builds, the ones the Apply button puts on. With other talents the steps you do not have a spell for are left out.

## Writing your own

Click **New sequence**, or **Edit** on a sequence, and click your spells into a list; drag the steps into order and save. A sequence can also be written as plain text and imported:

```
SeqARK 1
name ST
title Retribution single target
spec 70
icon {85256}
before /startattack
step /cast [nomod] {85256}
step /cast [nomod] {255937}
step /cast [nomod] {184575}
```

- `SeqARK 1` is the first line, the format version
- `name`: letters, digits and `_`; one sequence of a name per specialization
- `title`: the text shown in the window
- `spec`: the specialization ID the sequence is for (70 is Retribution)
- `icon`: optional, the spell the icon macro shows; without it the first step's spell
- `before`: a macro line put in front of every step (any number of them)
- `step`: one step, one macro line (any number of steps)
- `{12345}` becomes the name of that spell in your game's language; lines starting with `#` are notes

A step with its `before` lines and the spell names filled in can be at most 255 characters, the length the game reads; SeqARK tells you when one is longer.

## Commands

- `/seqark` opens the window
- `/seqark list` lists the sequences of your current spec
- `/seqark bind NAME KEY` and `/seqark unbind NAME`
- `/seqark icon NAME` puts the icon macro on your cursor
- `/seqark import`, `/seqark export NAME`, `/seqark delete NAME`
- `/seqark rebuild` builds the sequences again

## Good to know

- Every press moves on one step, whether that step's spell went out or not
- In combat keys cannot be set, and sequences cannot be imported or deleted
- SeqARK keeps its keys itself and sets them at every login; the game's own key bindings are not changed

## Bugs and ideas

Post them in the CurseForge comments or open an issue on [GitHub](https://github.com/tenarkhq/seqark/issues). Please include the error text if there is one (BugGrabber and BugSack catch errors the game hides), your class and specialization, and the sequence text if it is one of your own.

## License

The code is under the [MIT License](LICENSE). The SeqARK logo and icon (`assets/` and `SeqARK/Icon.tga`) are not covered by it.
