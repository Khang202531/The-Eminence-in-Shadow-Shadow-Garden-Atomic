# 🌑 The Eminence in Shadow: Shadow Garden & Atomic — Official English Wiki

<div align="center">
<img src="../docs/images/icon.png" alt="Shadow Garden Icon" width="140" />

**Welcome to the Official English Strategy & Technical Specification Wiki for _The Eminence in Shadow: Shadow Garden & Atomic_ (`v1.1.1` — Forge 1.20.1)!**

🌐 **Language / 言語切替**: **🇺🇸 English Wiki (Current)** ｜ **[🇯🇵 日本語 Wiki (Switch to Japanese)](Home-JA.md)**
</div>

---

## What's new in 1.1.1

- **Vanilla-Aligned Progression & Balance Rebalance**: Preserves canon hierarchy (Lord Shadow `400 HP` > Ragnarok `380 HP` > Aurora `345 HP` > Elisabeth `320 HP` > Alpha `310 HP`) and the 3-tier mana conductivity system (`10% → 50% → 85%/99%`), while scaling weapons (`6.0–12.0` ATK), skill damages, armor defense (`11/15/20`), Slime Suit MP absorption (Tier-2 `55%` default cap), and Origin starter claims (`attire` only by default; earn boss weapons through progression) to harmonize with vanilla Minecraft survival tension.
- **In-Game Guide Book (`shadow_chronicle` — *Shadow Garden Chronicle*)**: Automatically granted on first world entry (configurable via `starterGuideBook`, and always craftable with **Book + Coal**). Presents minimal essentials across 5 Shadow Garden-styled tabs (Quick Start, live-keybind Controls, Mana & Arts, Key Gear, and Bosses/Allies + active server rules) for players who don't read Wikis.
- **Expanded Server Config Suite (`46` Total Options in `eminence_shadow-common.toml`)**: Includes dedicated server controls for skill/PvP/companion multipliers, MP cost & cooldown multipliers, Atomic PvP / allowed dimensions / spawn-protection radius, Slime Suit max absorption, MP regen multiplier, Dash/Parry/Rank toggles, starter weapon/attire/chronicle delivery, Shadow Mastery orb gating, boss HP multipliers/passive regen/active caps, companion recruitment/per-player caps, and village church Possessed spawns — complete with 4 server presets.
- **1.1.0 Core Additions Included**: 16-Character Origin Selection (`origin_selector`), `black_slime_orb`, `slime_multitool`, `slime_dart`, `super_slime_block`, `skill_tuning_table`, Race Villages & Abandoned Ruins, Possessed curing & Member→Shadow Suit progression, and `/shadowbuild` (12 structures).

[Installation](01-Getting-Started-and-Controls-EN.md) | [Zenith Atomic](04-I-Am-Atomic-EN.md) | [Weapon stats](05-Weapons-and-Artifacts-EN.md) | [Boss guide](06-Bosses-and-Companions-EN.md)

---

## 🧭 English Wiki Chapters Navigation

> 🇯🇵 日本語のWikiページ一覧は **[日本語 Wiki ホーム (`Home-JA.md`)](Home-JA.md)** をご覧ください。

| Chap. | English Page Link | Japanese Page Link | Contents Overview |
| :-: | :--- | :--- | :--- |
| **01** | **[Getting Started, Controls & Progression Guide](01-Getting-Started-and-Controls-EN.md)** | **[JA Chap. 01](01-Getting-Started-and-Controls.md)** | Installation requirements, complete keybindings reference, and the **8-Step Survival Progression Route from 7th Seat Eta to Lord Shadow** |
| **02** | **[Mana (MP), 99% Conductivity & Slime Bodysuit](02-Mana-and-Slime-Bodysuit-EN.md)** | **[JA Chap. 02](02-Mana-and-Slime-Bodysuit.md)** | Mana Conductivity formulas (`10% → 50%/85% → 99%`), `3,800` Max MP resonance scaling, Mana Shield Defense (`1 DMG = 15 MP`, default `55%` Tier-2 cap), **3D Sculpted Shadow Coat (3-joint 9-panel skirt & emissive glow)** & Civilian Disguise (`V`) |
| **03** | **[Action Combat, Just-Guard Parry & 7 Status Marks](03-Combat-Parry-and-Status-Marks-EN.md)** | **[JA Chap. 03](03-Combat-Parry-and-Status-Marks.md)** | Slime Guard, Just-Guard Parry (`7 ticks` window & 6 parry rewards), **Posture Break** damage multipliers, High-Speed Dash, and the **7 Combat Marks (Twin Fang, Bleed, Steel Thread, Hellfire, Calamity Break, Depravity, Magic Inhibition)** |
| **04** | **[Ultimate Art: "I am Atomic." Engine & All Modes](04-I-Am-Atomic-EN.md)** | **[JA Chap. 04](04-I-Am-Atomic.md)** | Chant timeline & Nakanishi Pre-Blast Silence, **3 Posture-Controlled Modes (Standard Sphere / Ep.5 Directional Beam / Ep.20 Zenith Dome and Magic Circle)**, and all 5 Atomic variants |
| **05** | **[Weapons, Artifacts & Gadgets Catalog](05-Weapons-and-Artifacts-EN.md)** | **[JA Chap. 05](05-Weapons-and-Artifacts.md)** | Complete stats, MP costs, cooldowns, and damage formulas for Shadow/Cid weapons (incl. Jet-Black Slime Orb), **7 Seven Shadows weapons**, 12 Hero/Witch/Cult/Lambda weapons, and Mitsugoshi/Slime gear |
| **06** | **[All 26 Bosses, World Mobs & Covenant](06-Bosses-and-Companions-EN.md)** | **[JA Chap. 06](06-Bosses-and-Companions.md)** | **Apex Lord Shadow (`400 HP`)**, Seven Shadows, John Smith, **17 Kagemasu/Cult Bosses**, Bandits/Cultists/Possessed/Villages, and the **22-Character Companion System** |
| **07** | **[Complete 64 Crafting Recipes Reference](07-Crafting-Recipes-EN.md)** | **[JA Chap. 07](07-Crafting-Recipes.md)** | Full crafting grids for Member & Slime Suits, weapons, Black Slime Orb, Chronicle, tools/gear, 8 canon boss resonators, and 18 Kagemasu/Cult boss resonators |
| **08** | **[Advancements, Commands, Config & Architecture](08-Commands-Config-and-Advancements-EN.md)** | **[JA Chap. 08](08-Commands-Config-and-Advancements.md)** | All 19 gameplay advancements (+ 6 recipe unlocks), `/mana` & `/shadowbuild` commands, all 46 `eminence_shadow-common.toml` options & server presets, and LUT/Zero-Alloc optimizations |
| **📄** | **[Single-File Master Specification (`WIKI_SPECIFICATION.md`)](../WIKI_SPECIFICATION.md)** | — | Combined bilingual master technical specification in a single document |

---

## 🗺️ System Architecture Overview

```mermaid
flowchart TD
    subgraph PlayerCore["1. Mana & Slime Bodysuit Core (Chap. 02)"]
        Suit["Slime Bodysuit (4 Pieces)<br/>Mana Conductivity 10% → 50% → 85% / 99%"]
        Shield["Mana Conversion Shield<br/>1 DMG = 15 MP / Default 55% Tier-2 Cap"]
        Morph["3D Sculpted Shadow Coat & Disguise (V)<br/>3-Joint 9-Panel Skirt, Glow Layer & Blade Materialization"]
    end

    subgraph CombatCore["2. Action Combat & 7 Status Marks (Chap. 03)"]
        Parry["Just-Guard Parry (Shift 7t)<br/>+20 MP, Projectile Deflect & Weapon Counter"]
        Break["Posture Break<br/>Cancels Mist/Stealth/Armor & 1.45x-2.0x Damage"]
        Marks["7 Combat Marks & Status Engine<br/>Twin Fang / Bleed / Steel Thread / Hellfire / Calamity / Depravity / Inhibition"]
    end

    subgraph ArsenalCore["3. 3D Weapons, Black Slime Orb & I am Atomic (Chap. 04 & 05)"]
        Weapons["3D Weapons, Black Slime Orb & Slime Gear<br/>Cycle Multi-Skill Arts with Z / Shift+Z"]
        Atomic["Ultimate Art: 'I am Atomic.'<br/>3 Posture Modes (Sphere / Ep.5 Beam / Ep.20 Pre-Dome & Zenith Pillar) × 5 Variants"]
    end

    subgraph BossCore["4. All 26 Bosses (400 HP Apex) & Covenant (Chap. 06)"]
        Rank["Canon 8 Bosses & Shadow Garden Rank (0→8)<br/>+24% Attack / +800 MP / +16 MP/s / +12% Mitigation"]
        Allies["22 Companions & World Villages/Mobs<br/>Follow Guard / Aggressive Hunt / Hold Position / Sparring / Unison"]
    end

    Suit --> Shield
    Suit --> Morph
    Suit --> Weapons
    Parry --> Break
    Break --> Rank
    Marks --> Rank
    Weapons --> Atomic
    Atomic --> Rank
    Rank --> Allies
```

---

## 📊 Content Summary at a Glance

| Category | Count | Breakdown & Highlights |
| :--- | :---: | :--- |
| **Custom 3D Weapons, Artifacts & Gear** | **39** | 10 Shadow/Cid items (incl. Jet-Black Slime Orb) + 7 Seven Shadows weapons + 12 Hero/Witch/Cult/Lambda weapons + 10 Grimoire/Chronicle/Signal/Slime tools, blocks & treats |
| **Armor Sets (3 Tiers)** | **12 pcs** | 16-Character Attire (4 pcs, `50%` cond / `15%` cap), Operative Slime Suit (4 pcs, `85%` cond / `30%` cap), Full Slime Bodysuit (4 pcs, `99%` cond / `55%` default cap & 3D Shadow Coat morph) |
| **Multi-Phase Boss Entities** | **26** | Apex Lord Shadow (`400 HP`) + 7 Seven Shadows + John Smith + 17 Kagemasu Heroes/Numbers & Cult Executives |
| **Field Mobs, Possessed & Villagers** | **8 + Villages** | Bandits, Bandit Archers, Cult Acolytes, Possessed, Shadow Garden Members & Beastkin/Elf/Human Villages |
| **Recruitable Companions (Covenant)** | **22** | Every boss except the 3 Cult Executives (Fenrir, Ragnarok, Nelson) and Lord Shadow himself can be recruited as an AI companion |
| **Boss Summoning Resonators & Spawn Eggs** | **26 + Eggs** | 26 craftable 3D Resonators + 34 creative Spawn Eggs (26 Bosses + 8 Field Mobs/NPCs) |
| **Survival Crafting Recipes** | **64** | Automatically unlocked in the vanilla Recipe Book (6 unlock advancements) and viewable in JEI |
| **Custom Advancements** | **19** | Full progression tree from Origin awakening, Member/Slime Suits & curing Possessed to conquering the Seven Shadows, Lord Shadow & `I am Atomic.` |
