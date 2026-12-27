# Changelog

## 1.1.0

- Recommended talents: above the sequences the window shows the talents the built-in ones were measured with, for all 25 damage specializations, and the Apply button puts them on with one click. They are saved in the game's talent list as "SeqARK Mythic+", your own loadouts stay as they are. When the talents cannot be changed, the line says why
- The Assassination sequences are labelled Fatebound: they were measured with that build, 1.0.0 called it Deathstalker by mistake. The steps are the same

## 1.0.0

- Built-in sequences for 18 more damage specializations, ST for 1-2 targets and AE for more, each order measured in SimC (12.1.7) on the talent builds the top Mythic+ players use:
  - Warrior: Arms and Fury (Slayer)
  - Hunter: Beast Mastery (Pack Leader), Marksmanship and Survival (Sentinel)
  - Rogue: Assassination (Deathstalker), Outlaw and Subtlety (Trickster)
  - Priest: Shadow (Archon)
  - Mage: Arcane and Fire (Sunfury), Frost (Frostfire)
  - Warlock: Affliction (Soul Harvester), Demonology and Destruction (Diabolist)
  - Monk: Windwalker (Conduit of the Celestials)
  - Druid: Balance (Elune's Chosen) and Feral (Druid of the Claw)
- Volley, Flamestrike, Meteor, Cataclysm and Summon Infernal go to your mouse cursor. Sequences with channelled spells wait while you channel, so a key press does not cut the channel short
- Editor: the Edit button on a sequence and the New sequence button open a window where you put a sequence together with the mouse. Click your spells and trinkets to add steps, drag the steps into order, and choose for each one whether it goes on your target, on yourself or at the mouse, or in combat only. A built-in sequence is edited as a copy, the original stays
- A step whose spell you do not have with your talents is left out, so it no longer wastes a key press. The window shows how many steps run, for example 13 / 15, and a change of talents is followed at once (after the fight in combat)
- Your own sequences are listed under YOURS, whether you made or imported them

## 0.8.1

- Pet battles: SeqARK lets go of its keys while a pet battle runs, so the keys use your battle pet's abilities. They come back when the battle ends
- Your specialization is read with the game's current functions. The old ones are only there for old addons and Blizzard will remove them; without them no sequence would have got its key

## 0.8.0

- The built-in sequences of Death Knight, Demon Hunter and Shaman are measured again on the talent builds the top Mythic+ players use, and replaced:
  - Death Knight: Unholy (San'layn) ST for 1-2 targets and AE for 3+ targets; Frost (Deathbringer) ST for 1-2 targets with Obliterate, and a new AE for 3+ targets with Frostscythe and Glacial Advance
  - Demon Hunter: Havoc (Aldrachi Reaver) one order for single target and AoE, Reaver's Glaive goes out first whenever it is up; Devourer (Annihilator) one order for single target and AoE, and it waits while Void Ray channels, so a key press cannot cut the channel short
  - Shaman: Enhancement (Stormbringer) ST for 1-2 targets and AE for 3+ targets; Elemental (Farseer) ST for one target and AE for 2+ targets, Earthquake at the mouse cursor
- Devourer has no separate AE any more: one order was the best on one target and on many. A key bound to the old Devourer AE does nothing until you bind ST or another sequence to it
- Shaman sequences use Voltaic Blaze, Ascendance and Ancestral Swiftness, the buttons of those builds; with other talents some steps do nothing

## 0.7.0

- Built-in sequences for six more specializations, each order measured in SimC:
  - Death Knight: Unholy ST (1-3 targets) and AE (4+ targets, with Epidemic); Frost one order for single target and AoE
  - Demon Hunter: Havoc one order for single target and AoE; Devourer ST and AE (Collapsing Star goes out first whenever it is up)
  - Shaman: Enhancement ST and AE; Elemental ST and AE
- Havoc and Frost have one order only: the same order was the best on one target and on many, so there is no separate AE for them
- The orders use trinket 14 only where the measured profile's trinket has a use effect; Surging Totem is placed at your feet, Earthquake at the mouse cursor

## 0.6.1

- The window shows your sequences in two groups: IMPORTED and BUILT IN. A built-in sequence that an imported one of the same name replaces stays in the list, dimmed, marked "Not used"; its key is on the imported one. Delete the imported one and the built-in gets the key back
- Wider window and columns: long titles wrap to a second line instead of being cut off, and the source text no longer runs into the key field
- STHP, AEHP, STHPNOCD and AEHPNOCD from 0.6.0 are removed. The game tries only the first matching cast line of a press, so with too little Holy Power the spender line failed and the builder behind it never went out. A key bound to them does nothing until you bind it again

## 0.6.0

- Four new built-in Retribution sequences beside the old ones: STHP, AEHP, STHPNOCD and AEHPNOCD. Every press tries the spender first (Final Verdict in single target, Divine Storm in AoE): with 3 or more Holy Power it goes out, with less the step's builder or cooldown goes out instead. So Holy Power is spent before a builder would waste it at 5. The steps hold builders, cooldowns and trinkets only
- The old ST, AE, STNOCD and AENOCD stay as they were

## 0.5.2

- On a mount, in a vehicle and with an override bar (skyriding, quest vehicles) SeqARK lets go of its keys, so the mount's and vehicle's buttons work; the keys come back when you get off, also in combat

## 0.5.1

- A sequence key does nothing while you are on a mount: no target change, no cast that takes you off the mount, and the step stays

## 0.5.0

- The window is sorted by class and specialization: class and spec on the left, the chosen spec's sequences on the right
- Every specialization can have its own sequence of the same name (one ST for Retribution, one for Fury); earlier saves are moved over at login
- Keys can be set for the other specs of your class too
- Minimap button (through LibDBIcon, when another addon has loaded it) and an entry in the game's addon menu
- Addon icon

## 0.4.1

- An empty Bindings.xml: the game looks for it in every addon folder and warned without it

## 0.4.0

- Icon button: makes a macro that only shows the sequence's spell (#showtooltip), to put on the action bar slot of the same key
- Optional `icon {spellid}` line in the sequence text

## 0.3.0

- `/seqark` opens a window: the sequences of your specialization, where each comes from (built in or imported) and its key
- Click a key field and press a key to bind it, right-click to clear it
- Import window with the reason when a text cannot be imported; Export and Delete per sequence

## 0.2.0

- Each key press runs the next step: the key presses a small button on key down, which clicks the sequence button; keys are override bindings set by SeqARK at every login
- Every sequence starts from step 1 again after combat

## 0.1.0

- First test build: built-in Retribution sequences (ST, AE, STNOCD, AENOCD), the SeqARK text format for import and export, `/seqark` commands
