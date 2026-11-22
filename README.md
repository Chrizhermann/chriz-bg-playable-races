# Chriz BG Playable Races

Play as a **Hobgoblin** protagonist in **Baldur's Gate** — complete with custom weapon
animations, armor recoloring, inventory paperdoll weapons, race biography, and a curated
Hobgoblin voice set, all built at install time from your own copy of the game.

Prototype (`v0.3.0-proto`, unreleased) for **[Chriz Easy BG](https://bg.chrizfader.org/collection)**
(tested in disposable EET / BG2:EE `2.7.3.0` labs with EEex `v1.2.0` and `v1.3.1`).

---

## Part 1: For Players & Testers

![Hobgoblin protagonist in the world with custom weapon art](docs/images/hobgoblin-world.png)

![Hobgoblin inventory paperdoll holding its equipped weapon](docs/images/hobgoblin-inventory.png)

### Components & Stats (Install One)

| Component | Label | Ability Adjustments | Ability Limits |
|---:|---|---|---|
| `100` | `cbpr_hobgoblin_book` | `-1` Charisma | STR/DEX `>= 6`, CON `>= 5`, CHA `<= 17` |
| `101` | `cbpr_hobgoblin_strong` | `+1` CON, `-1` WIS, `-1` CHA | CON `12–19`, STR/DEX `>= 6`, WIS/CHA `<= 17` |

Both versions share the same Hobgoblin racial features (adapted from AD&D 2e *The Complete
Book of Humanoids* without level limits or the `14` CHA cap, so Paladins, Bards, and Druids
stay playable):

| Trait | Hobgoblin |
|---|---|
| Infravision | Yes |
| Hatred of elves | `+1` to hit against elves |
| Thief skills | Human base with `+5%` Open Locks, `+5%` Find Traps, `+10%` Move Silently, `+5%` Hide in Shadows |
| Classes & kits | Half-Orc's classes and kits in your installed game (including all-class mods) |
| Dual-classing | Yes |

### What Changes In Game

- **Weapon-driven sprites & armor recoloring:** Switches your Hobgoblin's animation to match
  the active weapon group (sword, axe, dagger, mace, morning star, flail, hammer, club, staff,
  spear, halberd, sling, bow, crossbow) and recolors armor (leather brown, chain grey, plate
  steel, robes purple/blue) — leaving companions and other creatures untouched.
- **Inventory paperdoll weapon & curated voice:** Draws the matching equipped weapon in the
  inventory paperdoll and registers the curated **Hobgoblin** soundset built from the game's
  ten hobgoblin clips (`Record > Customize > Voice`).

### Tester Installation

1. Install [EEex](https://github.com/Bubb13/EEex) first (`v1.2.0` and `v1.3.1` tested).
2. Copy `setup-chriz-bg-playable-races.tp2` and `chriz-bg-playable-races/` into your game
   folder, **after** mods that add weapons/armor or change Half-Orc classes and kits.
3. Place Windows x64 `weidu.exe` from [WeiDU](https://github.com/WeiDUorg/weidu/releases)
   next to them as `setup-chriz-bg-playable-races.exe`.
4. Run it and choose `100` (Book) or `101` (Stronger).

- **Safety & uninstall:** The installer aborts cleanly before modifying anything if EEex, the
  expected `2.7.3.0` hook sites, or the game's hobgoblin animation (`8100.ini` / `MHOB*.BAM`)
  are missing, or if another mod already uses `HOBGOBLIN`. Back up saves before testing: after
  uninstalling, saves with race `111` keep the race number without engine rules or name.
- **Updating from `v0.1` / `v0.2`:** Uninstall the old version while its files are in place,
  unpack `v0.3`, install, and re-select **Hobgoblin** under `Record > Customize > Voice`.

---

## Part 2: How It Works, Game Assets Policy, Tests & License

### Architecture & EEex Race Hook

- **EEex `GetRaceString` hook (`race/M_CBPRRC.lua`, `CBPRRACE.db`):** Gives race `111` the
  label `HOBGOBLIN` so `CLSRCREQ`, `KITTABLE`, `ABRACEAD`, `ABRACERQ`, `SKILLRAC`,
  `RACEFEAT`, `RACETHAC`, and `RACECOLR` use native Hobgoblin entries, and adds race `111` to
  EET's `bioRaceData`. See [docs/new-race-with-eeex.md](docs/new-race-with-eeex.md).
- **Sprites, inventory & load persistence:** `tools/hob_weapon_art.py` draws clean-room weapon
  layers frame-by-frame along the hobgoblin sword anchor (recolored at install time from the
  game's own sword palette); `hobgoblin/M_CBPRHI.lua` supplies the weapon-holding inventory
  paperdoll BAM; `hobgoblin/M_CBPRHG.lua` restores the marker state before items equip on
  save load. See [docs/hobgoblin.md](docs/hobgoblin.md) and [CHANGELOG.md](CHANGELOG.md).

### Game Assets Policy & Verification

- **Ships no game art or audio:** Everything game-derived is built locally on the player's
  machine from their own copy of the game. Weapon art in `hobgoblin/weapons` contains no game
  pixels or palettes, and no voice cloning / TTS audio is used.
- **Lab & offline verification:** Detailed `v1.2.0` (`runs 18–22c`) and `v1.3.1` (`runs
  23a–23e`) EET lab logs live in [docs/lab-verification.md](docs/lab-verification.md). Run
  offline synthetic WeiDU tests without game files:

```powershell
python tests/run_tests.py --weidu path\to\weidu.exe
```

### Credits

- Voice registration uses `lib/cd_add_soundset.tph` from CamDawg and Graion Dilach's
  [EE Soundset Tool](https://github.com/Gibberlings3/EE_soundset_tool), shipped unchanged and
  excluded from this repository's MIT License.

## License

Mod code and original weapon art are licensed under the [MIT License](LICENSE). Baldur's Gate
assets remain the property of their respective owners (not affiliated with Beamdog, BioWare, or
Wizards of the Coast).
