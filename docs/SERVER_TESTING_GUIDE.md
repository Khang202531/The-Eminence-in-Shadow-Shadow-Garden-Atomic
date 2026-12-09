# v1.1.5 Dedicated Server & Co-op Testing Guide

This guide covers the multiplayer verification checklist, server configuration controls, and ready-to-use `eminence_shadow-common.toml` presets for running `v1.1.5` on a dedicated **Forge 1.20.1** or **NeoForge 1.21.1** server.

## 1. Configuration Presets (`docs/server-presets/`)

1. **`eminence_shadow-common.default.toml`**: Balanced `v1.1.5` vanilla-aligned defaults (`blastRadius = 48`, `blastDamage = 200.0`, `slimeSuitMaxAbsorption = 0.55`, `originGrantsStarterWeapons = false`, `requireShadowMasteryForOrbAtomic = true`, `maxCompanionsPerPlayer = 3`, `companionDamageMultiplier = 0.75`, `maxConcurrentAtomics = 1`, `maxShadowStoredNpcs = 12`, `maxSimultaneousSummonedNpcs = 5`, `shadowSummonReviveCooldownTicks = 2400`, `sparringDefaultNonLethal = true`).
2. **`eminence_shadow-common.multiplayer-safe.toml`**: Grief-free SMP preset (`destroyBlocks = false`, `allowAtomicPvp = false`, `atomicSpawnProtectionRadius = 256`, `bossSummonSpawnProtectionRadius = 128`, `maxActiveBossesPerWorld = 2`, `maxCompanionsPerPlayer = 2`, `pvpSkillDamageMultiplier = 0.35`, longer skill/Atomic cooldowns).
3. **`eminence_shadow-common.multiplayer-simple.toml`**: Beginner-friendly co-op preset (`simpleWeaponSkillsOnly = true`, `bossHealthMultiplier = 0.85`, `bossPowerMultiplier = 0.85`, `bossPassiveRegenEnabled = false`, `disabledSkills = ["all_range"]`, safe terrain & spawn protection).
4. **`eminence_shadow-common.lore-overpowered.toml`**: Classic lore-overpowered power fantasy (`blastRadius = 96`, `blastDamage = 1000.0`, `slimeSuitMaxAbsorption = 1.0`, `playerSkillDamageMultiplier = 2.2`, `manaRegenMultiplier = 2.5`, `bossHealthMultiplier = 2.5`, `bossPowerMultiplier = 2.0`, `originGrantsStarterWeapons = true`, `requireShadowMasteryForOrbAtomic = false`, unlimited bosses/companions/Atomics).

## 2. Key v1.1.5 Server Rules & Synced Options

- **Synced to Clients on Login (`SyncServerRulesPayload` — 7 fields)**:
  - `simpleWeaponSkillsOnly` & `disabledSkills` (filters HUD/cycling options to match server policy)
  - `originGrantsStarterWeapons` & `originGrantsStarterAttire` (updates the Origin Selection Grimoire screen labels cleanly)
  - `enableShadowDash` (blocks client double-jump dash predictions and shows a server warning when disabled)
  - `skillManaCostMultiplier` (keeps HUD/tooltip skill cost displays synchronized with actual server MP cost)
  - `enableManaCompression` (controls active Mana Compression / Overdrive, Charged Melee Mana Siphon, Staged Meditation, and Mana Burnout synchronization)
- **Server-Side Governance**:
  - **Combat & PvP**: `playerSkillDamageMultiplier`, `pvpSkillDamageMultiplier`, `skillCooldownMultiplier`, `allowAtomicPvp`, `atomicAllowedDimensions` (whitelist, e.g. `["minecraft:the_end"]`), `atomicSpawnProtectionRadius`.
  - **Defense & Progression**: `slimeSuitMaxAbsorption`, `manaRegenMultiplier`, `enableJustGuardParry`, `enableShadowRankBonuses`, `requireShadowMasteryForOrbAtomic`.
  - **Bosses & World Spawns**: `bossHealthMultiplier`, `bossPowerMultiplier`, `bossPassiveRegenEnabled`, `maxActiveBossesPerWorld`, `bossSummonSpawnProtectionRadius`, `allowCompanionRecruitment`, `maxCompanionsPerPlayer`, `companionDamageMultiplier`, `allowPossessedChurchSpawns`, `possessedNaturalSpawn`, `commonEnemiesNaturalSpawn`.
  - **Shadow Storage & Sparring (`v1.1.2+`)**: `maxShadowStoredNpcs` (`12` default, `1–32`), `maxSimultaneousSummonedNpcs` (`5` default, `1–16`), `shadowSummonReviveCooldownTicks` (`2400` default = 2 min, `0–24000`), `sparringDefaultNonLethal` (`true` default).
  - **Packet Validation & Anti-Grief (`v1.1.5`)**: Server validates `isSpectator()`, `isAlive()`, held item/ownership, empty offhand for materialization, server look vector & air-dash limit (`2` max), `mobGriefing` + `BlockEvent.BreakEvent` + container `Clearable` cleanup in destructors, and full player/NPC non-lethal protection during active sparring.

## 3. Co-op & Dedicated Server Verification Checklist

### A. Early-Game Loop (Origin Attire -> Possessed Rescue -> Member Suit -> Eta)
1. Claim an Origin from the Origin Selection Grimoire on a fresh world with default config (`originGrantsStarterWeapons = false`, `originGrantsStarterAttire = true`): confirm the player receives the 4-piece Character Attire (11 armor total, 50% conductivity, 15% MP absorption) without skipping vanilla tool/weapon progression.
2. Locate or summon a `Demon Possessed` (`60 HP`) via natural spawns, village churches (`allowPossessedChurchSpawns = true`), or `possessed_signal`.
3. Hold Right-Click on a calm `Demon Possessed` or use `Mana Cure Vial` / `I am Recovery Atomic` to purify her into a persistent `Shadow Garden Member` (`36 HP` base) and earn `Mana-Infused Slime`.
4. Craft `Member Slime Suit` (15 armor total, 85% conductivity, 30% max MP absorption) and later `Shadow's Slime Suit` (20 armor total, 99% conductivity, configurable 55% default MP absorption).

### B. Multi-Player & Spawn Protection Checks
1. Enable `multiplayer-safe.toml` on a test server (`atomicSpawnProtectionRadius = 256`, `bossSummonSpawnProtectionRadius = 128`, `allowAtomicPvp = false`, `maxActiveBossesPerWorld = 2`, `maxCompanionsPerPlayer = 2`).
2. Test casting `I am Atomic` within 256 blocks of Overworld world spawn and verify terrain remains intact and PvP damage against non-allied players is blocked.
3. Verify resonator boss summoning respects `bossSummonSpawnProtectionRadius` and `maxActiveBossesPerWorld`, while companion recruitment enforces `allowCompanionRecruitment` and `maxCompanionsPerPlayer`.
