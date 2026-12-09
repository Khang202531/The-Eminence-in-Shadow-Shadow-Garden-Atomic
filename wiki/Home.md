# 🌑 The Eminence in Shadow: Shadow Garden & Atomic — Official English Wiki

<div align="center">
<img src="../docs/images/icon.png" alt="Shadow Garden Icon" width="130" />

**Welcome to the Official English Wiki for _The Eminence in Shadow: Shadow Garden & Atomic_ (`v1.1.5` — Forge 1.20.1 / NeoForge 1.21.1)!**

🌐 **Language / 言語切替**: **🇺🇸 English Wiki (Current)** ｜ **[🇯🇵 日本語 Wiki (Switch to Japanese)](Home-JA.md)**
</div>

---

## 📸 Visual Highlights

| 3D Shadow Coat & Mana HUD | "I am the All-Range Atomic." Chant & Magic Circle |
| :---: | :---: |
| ![99% Slime Suit & Shadow Morph](../docs/images/screenshot_2_slime_suit.png) | ![Atomic Chant & Magic Circle](../docs/images/screenshot_3_atomic_chant.png) |

---

## ✨ What's New in v1.1.5

> **Platform Compatibility**: `v1.1.5` shares one unified, regression-verified specification across **Minecraft Forge 1.20.1** and **Minecraft NeoForge 1.21.1**. Detailed numbers, formulas, and config defaults live in each dedicated chapter and the Master Specification.

- **Dedicated Guard Key (`X`) & Uncluttered Controls**: Separated Slime Guard / Just-Guard Parry onto the dedicated **`X`** key (`guardUseShiftFallback = false` by default) to eliminate `Shift` key conflicts, fixed Full Mode in `SkillLoadoutScreen` to toggle and persist up to **9 skills**, required both hands empty to materialize the Jet-Black Sword, and capped survival air dashes cleanly at 2 charges.
- **Responsive Dark-Obsidian UI/HUD (`EminenceUiTheme` & `ManaHudLayout`)**: Rebuilt all 5 screens and both HUD overlays to clamp cleanly down to narrow GUI Scale 4 viewports, added a **2-step Release confirmation** in Shadow Storage (`N`), and prevented combat hotbar / Atomic charge bar overlap.
- **Kagemasu 17-Archetype Combat AI & Telegraphs**: Differentiated all 17 Kagemasu/Cult/Hero bosses into `RANGED_CASTER`, `COUNTER_GUARDIAN`, and `MELEE_RUSHER` engagement styles with telegraphed signature ultimates (`>= 14t` windup), rebalanced boss HP ladders, fixed Gamma's Elf kinship & `"Cicada Shell"` translations, and eliminated unique-member cloning.
- **VFX, Audio, Shader & Multiplayer Hardening**: Added distance-scoped Atomic silence (keeping UI/ambient/mod sounds intact), width-clamped chant subtitles, Iris/Oculus-safe glow rendering, full C2S packet validation, non-lethal sparring safety, and modularized zero-allocation helpers.

<details>
<summary>Previous Highlights (Included in v1.1.5)</summary>

- **Shadow Storage & Squad Summoning (`N` / *Shadow Summon Seal*)**: Store rescued operatives & companions in shadow NBT, deploy squads in formation with ranged `ManaBoltEntity` support, and let fallen allies safely recover in shadow.
- **Improved Friendly Sparring & Chargeable *"I am Atomic."***: *Sparring Setup Screen* (3m / 5m / Unlimited, Phase 1 / Awakened, non-lethal safety, *Sparring Baton* cancel) + hold `Right-Click` Atomic charging (`20t–60t`, or `15t–40t` Recovery).
- **Combat Hotbar (`R` Key), Chronicle `06 Settings` & Server Presets**: Direct `1–9` skill bar mode, 5-position HUD preview, non-duplicating Origin switcher, 50 common options + 4 server presets (`default`, `lore-overpowered`, `multiplayer-safe`, `multiplayer-simple`), and 12 `/shadowbuild` structures.

</details>

---

## 🎯 Quick Route by Player Goal

- **New Players**: Check the in-game *Shadow Garden Chronicle* book + **[01. Getting Started, Controls & Progression](01-Getting-Started-and-Controls-EN.md)**
- **Combat & Build Crafters**: Dive into **[02. Mana & Suit](02-Mana-and-Slime-Bodysuit-EN.md)**, **[03. Combat & Parry](03-Combat-Parry-and-Status-Marks-EN.md)**, **[04. I am Atomic](04-I-Am-Atomic-EN.md)** & **[05. Weapons](05-Weapons-and-Artifacts-EN.md)**
- **Server Admins & Modpack Creators**: See **[08. Commands, Presets & Config](08-Commands-Config-and-Advancements-EN.md)** + **[Master Spec (`WIKI_SPECIFICATION.md`)](../WIKI_SPECIFICATION.md)** *(Full single-file lookup reference for Modpacks, KubeJS, FTB Quests & Datapacks — Ctrl+F & AI-ready)*

[Installation](01-Getting-Started-and-Controls-EN.md) | [Zenith Atomic](04-I-Am-Atomic-EN.md) | [Weapon Catalog](05-Weapons-and-Artifacts-EN.md) | [Boss & Ally Guide](06-Bosses-and-Companions-EN.md)

---

## 🧭 English Wiki Chapters

> 🇯🇵 日本語のWikiページ一覧は **[日本語 Wiki ホーム (`Home-JA.md`)](Home-JA.md)** をご覧ください。

| Chap. | English Page Link | Japanese Page Link | Experience & Topic Overview |
| :-: | :--- | :--- | :--- |
| **01** | **[Getting Started, Controls & Progression Guide](01-Getting-Started-and-Controls-EN.md)** | **[JA Chap. 01](01-Getting-Started-and-Controls.md)** | Installation, keybindings (Classic & Combat Hotbar modes), and a step-by-step survival progression route |
| **02** | **[Mana, Conductivity & Slime Bodysuit](02-Mana-and-Slime-Bodysuit-EN.md)** | **[JA Chap. 02](02-Mana-and-Slime-Bodysuit.md)** | Tiered Mana Conductivity, Mana Shield absorption, Overdrive compression, 3D Shadow Coat morph & Civilian Disguise (`V`) |
| **03** | **[Action Combat, Just-Guard Parry & 7 Marks](03-Combat-Parry-and-Status-Marks-EN.md)** | **[JA Chap. 03](03-Combat-Parry-and-Status-Marks.md)** | Slime Guard, Just-Guard Parry counters & projectile reflection, Posture Break windows, high-speed dashes & 7 Combat Marks |
| **04** | **[Ultimate Art: "I am Atomic." & All Modes](04-I-Am-Atomic-EN.md)** | **[JA Chap. 04](04-I-Am-Atomic.md)** | Hold Right-Click charging, 3 posture-branched forms (Sphere / Directional Beam / Sky Zenith Dome), and all 5 Atomic variants |
| **05** | **[Weapons, Artifacts & Gadgets Catalog](05-Weapons-and-Artifacts-EN.md)** | **[JA Chap. 05](05-Weapons-and-Artifacts.md)** | Complete stats, skills & cooldown reference for all Shadow, Seven Shadows, Hero/Cult weapons & Slime gear |
| **06** | **[Bosses, World Mobs & Covenant (Spoilers)](06-Bosses-and-Companions-EN.md)** | **[JA Chap. 06](06-Bosses-and-Companions.md)** | Full boss rosters, phase tactics, Shadow Rank progression, Possessed rescuing, Race Villages, Shadow Storage & Sparring |
| **07** | **[All Crafting Recipes Reference](07-Crafting-Recipes-EN.md)** | **[JA Chap. 07](07-Crafting-Recipes.md)** | Full crafting grids for Member/Slime Suits, weapons, tools, Chronicle, Shadow Seal, Sparring Baton & Boss Resonators |
| **08** | **[Advancements, Commands, Presets & Config](08-Commands-Config-and-Advancements-EN.md)** | **[JA Chap. 08](08-Commands-Config-and-Advancements.md)** | Advancement tree, `/mana` & `/shadowbuild`, 4 Server Presets comparison table, anti-grief rules & full config/architecture notes |
| **📄** | **[Single-File Master Spec (`WIKI_SPECIFICATION.md`)](../WIKI_SPECIFICATION.md)** | — | Combined bilingual master data reference for Modpack / KubeJS / FTB Quests / Datapack authors |

---

## 🔄 Core Gameplay Loop

```mermaid
flowchart LR
    Origin["1. Choose Origin<br/>& Craft Slime Gear"] --> Mana["2. Raise Conductivity<br/>& Suit Mastery"]
    Mana --> Combat["3. Guard, Just-Parry<br/>& Combat Marks"]
    Combat --> Bosses["4. Conquer Bosses,<br/>Recruit & Store Squad"]
    Bosses --> Atomic["5. Unleash Charged<br/>'I am Atomic.' Forms"]
    Atomic --> Bosses
```

---

## 📊 Mod Scope at a Glance

| Feature Area | Highlights | Where to Read More |
| :--- | :--- | :--- |
| **Playable Origins & Morph** | 16 Character Origins with custom traits, 3D Character Attire & glowing Slime Bodysuit (`V` disguise toggle) | [Chap. 01](01-Getting-Started-and-Controls-EN.md) · [Chap. 02](02-Mana-and-Slime-Bodysuit-EN.md) |
| **Arsenal & Gadgets** | Shadow/Cid gear, Seven Shadows signatures, Hero/Cult relics, *Shadow Summon Seal* & *Sparring Baton* | [Chap. 05](05-Weapons-and-Artifacts-EN.md) · [Chap. 07](07-Crafting-Recipes-EN.md) |
| **Action Combat & Atomics** | Timed Just-Guard Parries, Posture Breaks, Combat Hotbar mode (`R`), and 3-form chargeable *I am Atomic.* | [Chap. 03](03-Combat-Parry-and-Status-Marks-EN.md) · [Chap. 04](04-I-Am-Atomic-EN.md) |
| **World, Bosses & Allies** | Multi-phase 3D bosses, Demon Possessed curing, Race Villages, Covenant allies, Shadow Squads & configured Sparring | [Chap. 06](06-Bosses-and-Companions-EN.md) |
| **Multiplayer & Admin** | No required dependencies, 4 ready-to-use Server Presets, spawn/dimension protections & `/shadowbuild` | [Chap. 08](08-Commands-Config-and-Advancements-EN.md) · [Master Spec](../WIKI_SPECIFICATION.md) |
