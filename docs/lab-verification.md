# Lab Verification Log (Hobgoblin Prototype `v0.3.0-proto`)

Detailed verification log moved from the main README (`runs 18–22c` on EEex `v1.2.0` and `runs 23a–23e` on EEex `v1.3.1`), each run in disposable copies of an EET over BG2:EE `2.7.3.0` install (with Artisan's Kitpack opening all classes to all races).

## Runs `18–22c` (2026-10-19 / 2026-10-20, EEex `v1.2.0`)

- At game start the console reported the race hook active for `HOBGOBLIN (111)`.
- Character creation listed the hobgoblin with its description, and offered it the half-orc's 21 classes and the same thief kits. 3,000 ability rolls of a thief stayed within Constitution `12–19`, Strength `6–18`, and Wisdom and Charisma `3–17` with the stronger rules (`101`), and within Constitution `5–18`, Strength `6–18`, Wisdom `3–18`, and Charisma `3–17` with the book's (`100`).
- A hobgoblin thief started the game as a hobgoblin, with infravision, `+1` to hit against elves, and the race's thief skills (`21/21/16/26/16/15/5` for `6/6/6/6/6/5/5` spent points). The record screen named the race **Hobgoblin**.
- At thief level 2 it could dual-class; as a Fighter/Thief it stayed a hobgoblin, in race and looks.
- Saving and reloading kept the race, the looks, the marker limiting weapon and armour looks to hobgoblins, and the hook.
- Saves made with a staff, an axe, or a bow in hand loaded with the hobgoblin holding that weapon without changing weapons. Companions and an enemy hobgoblin given an axe kept their looks.
- Saves of `v0.1` and `v0.2` with a hobgoblin protagonist: after loading, the protagonist received the race's rules and hatred of elves, and `v0.2`'s own skill effects were removed so nothing counted twice.
- The inventory figure showed the weapon the hobgoblin held for each of 19 test weapons, and no weapon with fists. After saving with an axe and loading, it showed the axe again, then none with fists and the axe once more.
- Uninstall restored every file under `override` and `EEex_scripts` byte for byte.
- Earlier runs (`v0.1`, `v0.2`): all 19 test weapons gave the sprite their group's look; armour colours, the inventory figure, and the voice worked; only hobgoblins changed while companions kept their sprites.

## Runs `23a–23e` (2026-10-23, EEex `v1.3.1`)

- The installer found each piece of engine code it needs (`GetRaceString`, `GetAnimationResRef`, `EquipWeapon`) exactly once, and every step above produced the same results:
  - All three hooks active at game start and after every reload.
  - Race list, classes, kits, 3,000-roll bounds, and thief skills for both components (`100` and `101`).
  - Dual-classing, saving/reloading, and weapon in hand after loading (an enemy hobgoblin kept its looks).
  - Inventory figures matched `v1.2.0` pixel for pixel across all 19 test weapons + fists.
  - Uninstall of both versions restored every file under `override` and `EEex_scripts` byte for byte. (`v0.1`/`v0.2` saves were not re-tested under `v1.3.1`.)

## Not Covered Yet

- Not tested on standalone BG:EE or SoD outside EET, or on game versions other than `2.7.3.0`.
- The voice uses the ten game hobgoblin clips, so it repeats more often than a full companion voicepack.

See also [docs/hobgoblin.md](hobgoblin.md) and [docs/new-race-with-eeex.md](new-race-with-eeex.md).
