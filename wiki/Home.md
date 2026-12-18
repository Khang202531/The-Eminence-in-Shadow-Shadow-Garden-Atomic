# 🌑 The Eminence in Shadow: Shadow Garden & Atomic — Official English Wiki

<div align="center">
<img src="../docs/images/icon.png" alt="Shadow Garden Icon" width="130" />

**Welcome to the Official English Wiki for _The Eminence in Shadow: Shadow Garden & Atomic_ (`v1.1.6` — Forge 1.20.1 / NeoForge 1.21.1)!**

🌐 **Language / 言語切替**: **🇺🇸 English Wiki (Current)** ｜ **[🇯🇵 日本語 Wiki (Switch to Japanese)](Home-JA.md)**
</div>

---

## 📸 Visual Highlights

| 3D Shadow Coat & Mana HUD | "I am the All-Range Atomic." Chant & Magic Circle |
| :---: | :---: |
| ![99% Slime Suit & Shadow Morph](../docs/images/screenshot_2_slime_suit.png) | ![Atomic Chant & Magic Circle](../docs/images/screenshot_3_atomic_chant.png) |

---

## ✨ What's New in v1.1.6

> **Platform Compatibility**: `v1.1.6` shares one unified, regression-verified specification across **Minecraft Forge 1.20.1** and **Minecraft NeoForge 1.21.1**. Detailed numbers, formulas, and config defaults live in each dedicated chapter and the Master Specification.

- **PvP Balance & Competitive Preset (`pvp-competitive`)**: Added 15-tick PvP multi-hit damage/shield decay (`1.00 → 0.65 → 0.45 → 0.30`), PvP armor-pierce scaling (`pvpArmorPierceScale = 0.35`), strict Darkness/Slowness diminishing returns & immunity windows (`PvpDebuffPolicy`), Bleed (`1.35×` PvP cap) and Magic Inhibition (`0.55×` PvP heal floor) rebalancing, plus the 5th bundled **`pvp-competitive`** server preset.
- **Mana Economy Rebalance (1–3 Min PvP Pacing, `combatManaRegenMultiplier = 0.40`)**: Rebalanced base MP regeneration (`5.0 MP/s`), armor/weapon/rank pools (`1,000` base up to `2,400 MP` at Rank 8 + Full Suit + Atomic), conductivity amplification (`+25%` at 99%), Slime Shield (`20.0 MP/DMG`, `16.0` at Tier 2), Slime Guard (`10.0 MP/hit`), and a 6-second (`120t`) **in-combat regen multiplier (`0.40×`)** alongside `maxManaMultiplier`, removing `1 MP` light-skill spam across all weapons.
- **Per-Skill Individual Cooldowns, Unified 3-Charge Shadow Dash & Direct Cast Keys**: Replaced single-item cooldown locks with zero-allocation per-skill cooldowns (`SkillCooldownTracker`) + `8t` GCD and HUD cooldown timers, unified all players onto a shared ground/air **3-Charge Shadow Dash** (`3` diamond pips on HUD, `60t / 3.0s` recharge per charge, `22/C` capped `36 MP`, weapon/origin-exclusive dashes abolished), and added **6 unbound direct-cast & dedicated dash keybinds** (`shadow_dash`, `cast_skill_1..4`, `cast_ultimate`).
- **Anime Combat Choreography, 3D Combat VFX, Public API & Polish**: Added wrist-pivoted 1st-person & full-body 3rd-person animations across **14 weapon classes** (`enableCustomWeaponAnimations = true`), zero-allocation 3D spatial combat VFX (`CombatVfxRenderer`, `enableCombatVfxTrails = true`), automatic 2D resource-pack GUI bypass (`EminenceItemRenderer`), dependency-free integration API (`EminenceShadowApi`), dash camera-tilt fix (`enableCombatCameraTilt = false` default), auto-hidden `NoAI:1b` bossbars (`ShowBossBarWhenNoAI` NBT), Shadow Coat `4px` arm & Origin Z-fighting fixes, and one-time Origin starter weapon grants (`originStarterWeaponsClaimed` + `/mana origin grant_weapons`).

<details>
<summary>Previous Highlights (v1.1.5 & Earlier — All Included)</summary>

- **Dedicated Guard Key (`X`) & Uncluttered Controls**: Separated Slime Guard / Just-Guard Parry onto the dedicated **`X`** key (`guardUseShiftFallback = false` by default), fixed Full Mode in `SkillLoadoutScreen` (9 skills), required both hands empty to materialize the Jet-Black Sword, and rebuilt all 5 screens + 2 HUDs with `EminenceUiTheme` & `ManaHudLayout` down to GUI Scale 4.
- **Kagemasu 17-Archetype AI, Shadow Storage (`N`) & Configured Sparring**: Differentiated all 17 Kagemasu/Cult/Hero bosses into `RANGED_CASTER` / `COUNTER_GUARDIAN` / `MELEE_RUSHER`, plus persistent Shadow Storage squads (`N`), *Sparring Setup Screen* (`sparring_baton`), chargeable *I am Atomic.*, 16 Origins, 59 Common + 6 Client options, **5 server presets**, and 12 `/shadowbuild` structures.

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
| **08** | **[Advancements, Commands, Presets & Config](08-Commands-Config-and-Advancements-EN.md)** | **[JA Chap. 08](08-Commands-Config-and-Advancements.md)** | Advancement tree, `/mana` & `/shadowbuild`, 5 Server Presets comparison table, anti-grief rules & full config/architecture notes |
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
| **Multiplayer & Admin** | No required dependencies, 5 ready-to-use Server Presets, spawn/dimension protections & `/shadowbuild` | [Chap. 08](08-Commands-Config-and-Advancements-EN.md) · [Master Spec](../WIKI_SPECIFICATION.md) |
