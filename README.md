# Signalmon for Flipper Zero (v1.2)

**Signalmon** is an original offline creature-collection game for Flipper Zero (128×64 monochrome LCD). Scan compatible real-world NFC tags, 125 kHz RFID tags, Infrared remotes, and receive-only Sub-GHz transmissions to discover **240 original pixel-art creatures (60 per category)**, convert duplicates to Signal Bits, buy upgrade items, level up to Lv 30, unlock cosmetic forms, complete 15 one-time Collection Goals, and finish your Signalpedia.

No battles, friendship scores, hunger, mood, or neglect penalties—just calm, cozy offline collecting.

![Signalmon v1.2 128x64 screen previews](screens_preview_v3_240_opt.png)

## Firmware & SDK Compatibility

- **Locally installed SDK:** Official Flipper Zero SDK **`1.5.1`** (`API 88.2`, hardware target **`f7`**) located in `~/.ufbt/current`.
- **Toolchain:** `arm-none-eabi-gcc 12.3.1` with `scons` (uFBT).
- **Momentum firmware note:** No Momentum-specific SDK or connected physical Flipper Zero was found on this machine. Signalmon uses **standard public Flipper APIs only** (`gui`, `storage`, `notification`, `nfc`, `lfrfid_worker`, `infrared_worker`, `subghz_receiver`, `furi_hal_subghz` RX-only) so it builds cleanly with `API 88.2`. If your Momentum firmware release exports a different API minor version, rebuild `signalmon.fap` against your Momentum SDK or check Momentum's FAP compatibility.

## Download and installation

Choose the build matching your Flipper firmware's supported app API:

- [Signalmon v1.2 for API 88](v1.2_api88_signalmon.fap)
- [Signalmon v1.2 for API 87](v1.2_api87_signalmon.fap)

The filenames identify the intended API versions; compatibility with your particular Momentum release and physical device should be checked before use. Back up your existing Signalmon save before upgrading.

1. Download the appropriate `.fap` file.
2. Copy it to `/ext/apps/Games/` on the Flipper Zero microSD card.
3. Open **Apps → Games → Signalmon**.

Game progress is stored in `/ext/apps_data/signalmon/`. The [complete source ZIP](v1.2_signalmon_source.zip) contains the source files, tests, sprite generator, screen previews, and compiled apps. The project layout below describes the contents of that archive.

### File checksums (SHA-256)

- API 87: `327ea5a5d07c662016852be9ec167df6612386692d9412baa1c13a5762f15d97`
- API 88: `dcebced5bac141df4de41c0a5f834275e444fad2a0fac532eae3b9eb8cc0aa4c`

## What's New in v1.2 — 240 Species

- **240 unique species** (60 per category: NFC `#001`–`#060`, RFID `#061`–`#120`, IR `#121`–`#180`, Sub-GHz `#181`–`#240`), each with a unique name, rarity, stats, description, icon, silhouette and **3 cosmetic forms (720 sprites total, all pixel-distinct)**. The original 24 keep their names/art as the first six of each pool.
- **Per-category rarity split:** 32 Common / 15 Uncommon / 8 Rare / 3 Epic / 2 Legendary, still rolled at **55/25/14/5/1%**.
- **Goals rescaled** to the bigger roster (per-category goals now target 10 and all 60; `Find all 240` rewards +1000 Bits + Collector badge).
- **RAM optimization:** Only the 24 original hand-drawn base sprites (1.7 KB) are stored in `.rodata`; all 240 species variants, 3 cosmetic forms (720 total), 12×12 mini icons, and 24×24 filled silhouettes are generated on demand into tiny static buffers (168 bytes). Total loaded binary RAM dropped from **~117 KB** (`.fap` 183 KB) to **~44 KB** (`.fap` 79 KB).
- **Save v3:** v1 and v2 saves migrate safely (see below); species IDs widened to `uint16_t` and discovery tracking to 256 bits.

## Collection Progression (from v1.1)

- **Upgrade Loop:** Scan → collect → convert duplicates to Bits → buy upgrade items → level up → unlock forms → complete Signalpedia.
- **Upgrade Items (Bits Shop on Main Menu):**
  - `Signal Berry`: **10 Bits** → **+10 XP**
  - `Energy Snack`: **25 Bits** → **+30 XP**
  - `Star Treat`: **60 Bits** → **+80 XP**
  - Always confirms before purchase or use, shows owned quantities and balance, explains how to earn Bits when short, and links straight to the Shop when your bag is empty.
- **Leveling (Max Lv 30):**
  - XP needed for next level: `10 + (5 × level)`.
  - Excess XP carries across multiple level-ups.
  - Stat growth per level: **HP +2**, **ATK +1**, **DEF +1**, **SPD +1** (existing stats and variance preserved on v1/v2→v3 migration).
  - Blocks item use at `MAX LEVEL` so items are never wasted.
- **Cosmetic Forms (240 Species × 3 Forms = 720 Original Sprites):**
  - **Base** (Lv 1), **Upgraded** (Lv 10), **Advanced** (Lv 20).
  - Switchable per creature in the new `FORMS` tab and tracked separately in Signalpedia (`B` / `U` / `A` pills).
  - Existing creatures ≥Lv 10/20 automatically unlock qualifying forms during v1/v2→v3 migration.
- **15 One-Time Collection Goals:**
  - Total discoveries (`3`, `6`, `12`, `240`), separate per-category goals (`10/60` and `60/60` for NFC, RFID, IR, Sub-GHz), `1st upgrade` (+1 Signal Berry), `Reach Lv 10` (+40B), `Reach Lv 20` (+75B), and `Find all 240` (+1000B + **Collector badge**).
  - States: **In Progress**, **CLAIM!** (Ready to Claim), and **Done** (Claimed). Main Menu shows `(N!)` on `Goals` when rewards are ready.
- **4-Tab Creature Profile:** `INFO`, `STATS` (Lv, XP bar, HP/ATK/DEF/SPD), `FORMS`, and `ACTIONS` (Upgrade, Team, Favorite, Rename, Convert Bits, Release).
- **Full-Height Layout:** All bottom control-hint bars removed so every screen uses the full 128×64 LCD height (`y=12..63`).

![Starter cosmetic forms: Base, Upgraded, and Advanced](forms_preview.png)

## Controls

| Button | Action |
| --- | --- |
| **Up / Down** | Move through menus, scrollable Main Menu (7 items), Goals, Shop, Forms, and Actions |
| **Left / Right** | Switch tabs (`INFO` / `STATS` / `FORMS` / `ACTIONS`), browse starters, change filters, or pick Sub-GHz frequency |
| **Hold Left / Right** (Collection) | Cycle sort order (`New`, `Name`, `Rare`, `Lv`) |
| **OK** | Select, confirm, claim goal, equip form, or trigger simulated scan when Demo Mode is ON |
| **Back** | Return to previous screen or cancel an active scan |

## Original Signalmon Roster (240 Species)

Each discovery category contains **60 original species** (32 Common / 15 Uncommon / 8 Rare / 3 Epic / 2 Legendary), rolled at **Common 55%**, **Uncommon 25%**, **Rare 14%**, **Epic 5%**, **Legendary 1%**. All 4 starters share an identical total stat budget (**180**). The original 24 are the first six of each pool; the table below lists those anchors plus each pool's full `#` range.

| Category | Theme | Species (`#`) |
| --- | --- | --- |
| **NFC** (`#001`–`#060`) | Magical & digital | Taglet `#001` (Starter, C), Pixbit `#002` (C), Tapling `#003` (U), Phasely `#004` (R), Runehex `#005` (E), Nexcrown `#006` (L), + 54 more |
| **RFID** (`#061`–`#120`) | Mechanical & armored | Boltle `#061` (Starter, C), Coglet `#062` (C), Clankit `#063` (U), Guardix `#064` (R), Relicron `#065` (E), Aegitron `#066` (L), + 54 more |
| **Infrared** (`#121`–`#180`) | Light, flame & energy | Flickit `#121` (Starter, C), Beamie `#122` (C), Emberip `#123` (U), Glowtail `#124` (R), Prismor `#125` (E), Luxdrake `#126` (L), + 54 more |
| **Sub-GHz** (`#181`–`#240`) | Radio, wind & space | Wavlet `#181` (Starter, C), Breezo `#182` (C), Antennibird `#183` (U), Echokite `#184` (R), Orbiton `#185` (E), Novawave `#186` (L), + 54 more |

![All 240 original Signalmon pixel sprites](sprites_sheet.png)

## Hardware Scanning & Privacy

- **Deterministic Ephemeral Hashing:** Each detected signal is hashed in memory (32-bit FNV-1a fingerprint) to pick a repeatable species & rarity, then the raw signal buffer is immediately discarded.
- **NFC:** Uses the NFC poller (`nfc_poller`) to read tag UIDs for ephemeral hashing; never stores or logs raw UIDs or tag contents.
- **RFID:** Uses `lfrfid_worker` read-only (`LFRFIDWorkerReadTypeAuto`) to hash decoded LF-RFID data in memory; discards protocol payloads immediately.
- **Infrared:** Uses `infrared_worker` RX-only with decoding enabled; hashes decoded protocol/address/command and discards raw timings and payloads.
- **Sub-GHz:** **Receive-only** using `SubGhzReceiver` on a user-selected valid frequency (`315.00`, `433.92`, `868.35`, or `915.00 MHz`). Never uses RSSI or frequency alone; unrecognized bursts display `"Signal detected, but not identified."`.
- **Item Reuse & Cooldown:** A **4-second cooldown** prevents double-triggers after any scan, then the same physical item can be reused to produce the same Signalmon species.
- **No cloning or replay:** Raw card contents, credentials, IR commands, and Sub-GHz payloads are **never** saved, logged, or transmitted.
- **Demo Mode (Simulated):** Toggle **Settings → Demo Mode** to test encounters without hardware. Demo encounters are always labeled `[DEMO]` and never presented as real scans.

## Save System & v1/v2 → v3 Migration

- Versioned (`magic = "SMON"`, `version = 3`) with 32-bit FNV-1a checksum.
- Atomic writes via `save.tmp` → rotate `save.bak` → rename to `save.dat`.
- Existing **v1** saves are validated against the exact v1 struct layout, backed up to `/ext/apps_data/signalmon/save_v1.bak`, migrated in memory to v3 (preserving creatures, stats, variance, nicknames, favorites, team, Bits, and Signalpedia), automatically granted qualifying forms and recognizable goal progress, and saved as v3. Existing **v2** saves likewise migrate to v3 with a `save_v2.bak` backup.
- Gracefully handles missing SD card (plays in memory with notice), full SD card, and corrupted primary saves (recovers from `save.bak`).

## Verification & Testing Status

### Compiled & Verified on Host
- **Flipper `.fap` build:** `scons` build against Official Flipper Zero SDK `1.5.1` (`API 88.2`, target `f7`) succeeded with zero warnings/errors and passed `APPCHK` (`v1.2_api88_signalmon.fap`, approximately 79 KiB, `.text` 29.2 KB / `.rodata` 15.6 KB / `.data+.bss` 172 B = **~44 KB total RAM**).
- **Host unit tests (`tests/host_test.c`):** 8/8 suites passed covering 240 species pools (60/category, balanced starters), exact `55/25/14/5/1` rarity distribution + 100k Monte Carlo check, duplicate Bits (`5/10/25/60/150`), cooldowns, release/conversion protections, team rules, `200/200` storage safety, Signalpedia persistence, filters/sorts, deterministic ephemeral-hash encounters, Bits Shop, upgrades & excess XP carry-over, Lv 30 cap guard, form unlocks/switching, 15 one-time goals & Collector badge (240/240), and v1→v3 + v2→v3 save migration. Sprite generation verified **720/720 form sprites pairwise pixel-distinct**.
- **UI rendering (`tests/render_screens.c`):** Rendered all 24 screens through the real `src/signalmon_ui.c` against a 128×64 Canvas shim to `artifacts/screens_preview_v3_240.png` with **0 horizontal overflows** and visually inspected every screen for clean spacing and zero overlaps.

### Simulated
- Demo Mode (`[DEMO]` encounters) simulates scans on-device when physical tags/remotes are unavailable.
- Host-side rendering and unit tests run against host shims rather than Flipper hardware.

### Not Yet Tested on Physical Hardware
No physical Flipper Zero was connected to this computer, so real-world hardware behavior must be verified on your device:
- Real NFC tag, 125 kHz LF-RFID, Infrared remote, and Sub-GHz RX repeatability and timing.
- Sub-GHz `"Signal detected, but not identified."` behavior on noisy/unsupported transmissions.
- Physical microSD save, `save.bak` recovery, `save_v1.bak`/`save_v2.bak` migration backups, and missing-SD flow.
- Native `TextInput` keyboard flow for renaming Trainer and nicknames.
- Momentum firmware API compatibility on your target release.

## Project Structure

- `application.fam` — Flipper app manifest
- `signalmon_app.c` — App lifecycle, input/tick loop, `TextInput`, notifications, scanner & progression wiring
- `src/signalmon_types.h` — v1/v2/v3 save structs, item/form/goal enums, UI state
- `src/signalmon_species.[ch]` — 240 original species, starters, upgrade items, form names/unlock levels
- `src/signalmon_sprites.[ch]` — 720 24×24 form sprites, 240 12×12 mini icons, and filled silhouettes
- `src/signalmon_game.[ch]` — Deterministic hashing, leveling/XP/forms, 15 goals, Collector badge, v1/v2→v3 migration
- `src/signalmon_save.[ch]` — Atomic microSD save/load, backup recovery, `save_v1.bak`/`save_v2.bak` backups & migration
- `src/signalmon_scanner.[ch]` — Real hardware NFC poller, LF-RFID, IR decoded, and receive-only Sub-GHz scanner
- `src/signalmon_ui.[ch]` — All 24 Flipper 128×64 screen renderers (full height, no footer bars)
- `tools/gen_sprites.py` — Pixel-art generator for all 240×3 form sprites, app icon, and sheets
- `tests/host_test.c` — 8-suite host unit test suite (`#ifdef SIGNALMON_HOST_TEST`)
- `tests/render_screens.c` — 24-screen host Canvas renderer with overflow checking (`#ifdef SIGNALMON_HOST_TEST`)
- `v1.2_api87_signalmon.fap` and `v1.2_api88_signalmon.fap` — Compiled Flipper Zero app builds
- `dist/signalmon_source.zip` — Complete source & release archive
- `artifacts/screens_preview_v3_240.png` — Final 24-screen 128×64 contact sheet (v1.2)
- `forms_preview.png` — Starter cosmetic form comparison (`Base`, `Upgraded`, `Advanced`)
- `sprites_sheet.png` — Sheet of all 240 species sprites
