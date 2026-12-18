# 08. Advancements, Commands, Config & Technical Architecture

🌐 **Language / 言語切替**: **[🇯🇵 日本語版はこちら](08-Commands-Config-and-Advancements.md)** ｜ **🇺🇸 English (Current)**

[⬅ Prev: 07. All 66 Crafting Recipes](07-Crafting-Recipes-EN.md) ｜ [🏠 English Wiki Home](Home.md)

---

## 1. Advancements Reference (19 Gameplay + 6 Recipe Unlock Advancements)

### 1.1 Main Gameplay Advancement Tree (19 Advancements)

```mermaid
flowchart LR
    Root["The Eminence in Shadow<br/>(root)"] --> OriginAwakened["A Shadow's New Path<br/>(origin_awakened)"]
    Root --> Rescue["The First Member of Shadow Garden<br/>(possessed_rescue)"]
    Rescue --> Rare["A Legendary Number Joins the Ranks<br/>(rare_member_rescued)"]
    Rescue --> Sanctuary["Conqueror of the Sanctuary<br/>(sanctuary_conquered)"]
    Rescue --> Bounce["Super Slime Launchpad<br/>(super_slime_bounce)"]
    Rescue --> MemberSuit["Operative in Dark Slime<br/>(member_slime_suit)"]
    MemberSuit --> Suit["99% Mana Conductivity<br/>(slime_suit)"]
    Suit --> Parry["Read Like an Open Book<br/>(posture_break)"]
    MemberSuit --> Eta["Deconstruction Denied<br/>(eta_defeat)"]
    Eta --> Gamma["Mitsugoshi Implosion<br/>(gamma_defeat)"]
    Gamma --> Beta["Counter-Snipe Mastery<br/>(beta_defeat)"]
    Beta --> Epsilon["Silencing the Moonlight<br/>(epsilon_defeat)"]
    Epsilon --> Zeta["Catching the Phantom<br/>(zeta_defeat)"]
    Zeta --> Delta["Taming the Red Wolf<br/>(delta_defeat)"]
    Delta --> Alpha["Surpassing the First Seat<br/>(alpha_defeat)"]
    Alpha --> Complete["Conqueror of the Seven Shadows<br/>(seven_shadows_complete)"]
    Complete --> Shadow["The Pinnacle of Shadow<br/>(shadow_defeat)"]
    Shadow --> Atomic["I am Atomic.<br/>(i_am_atomic)"]
```

| Advancement ID | Title (EN / JA) | Unlock Condition | Frame Type |
| :--- | :--- | :--- | :---: |
| `root` | **The Eminence in Shadow** / *陰の実力者になりたくて！* | Equip slime-based attire to enter the world of Shadow Garden | Task |
| `origin_awakened` | **A Shadow's New Path** / *陰の始まりを継ぐ者* | Select your starting Character Origin and claim your Character Attire (plus signature weapon when `originGrantsStarterWeapons=true`) | Goal |
| `possessed_rescue` | **The First Member of Shadow Garden** / *シャドウガーデン最初の仲間* | Hold `Right-Click` on a Demon Possessed for 5 seconds (or use *Recovery Atomic*) to purify her | Goal |
| `rare_member_rescued` | **A Legendary Number Joins the Ranks** / *希少ナンバーズの救出* | Recruit Omega, Chi, or Pi by purifying a Demon Possessed | Challenge |
| `sanctuary_conquered` | **Conqueror of the Sanctuary** / *聖域の攻略者* | Defeat Archbishop Nelson or an Olivier Replica inside the Sanctuary Cathedral | Challenge |
| `super_slime_bounce` | **Super Slime Launchpad** / *スーパースライム跳躍台* | Bound skyward off a `Super Slime Block` without taking fall damage | Task |
| `member_slime_suit` | **Operative in Dark Slime** / *漆黒スライムの見習い隊員* | Equip the full 4-piece Operative Slime Suit (`85%` conductivity) | Task |
| `slime_suit` | **99% Mana Conductivity** / *魔力伝導率 99%* | Equip all 4 pieces of the Tier-2 Slime Bodysuit simultaneously | Goal |
| `posture_break` | **Read Like an Open Book** / *見切った……そこが隙だ* | Shatter a boss's posture using a Just-Guard Parry | Goal |
| `eta_defeat` | **Deconstruction Denied** / *第七席の解析突破* | Defeat 7th Seat Eta | Task |
| `gamma_defeat` | **Mitsugoshi Implosion** / *ミツゴシの暴走を鎮めて* | Defeat 3rd Seat Gamma | Task |
| `beta_defeat` | **Counter-Snipe Mastery** / *精密魔導狙撃の打破* | Defeat 2nd Seat Beta | Task |
| `epsilon_defeat` | **Silencing the Moonlight** / *蒼月の旋律を断ち切る* | Defeat 5th Seat Epsilon | Task |
| `zeta_defeat` | **Catching the Phantom** / *影猫の闇を見破る者* | Defeat 6th Seat Zeta | Task |
| `delta_defeat` | **Taming the Red Wolf** / *狂乱の紅狼を制す力* | Defeat 4th Seat Delta | Task |
| `alpha_defeat` | **Surpassing the First Seat** / *七陰第一席を超えし者* | Defeat 1st Seat Alpha | Challenge |
| `seven_shadows_complete` | **Conqueror of the Seven Shadows** / *七陰全席制覇* | Defeat all 7 members of the Seven Shadows | Challenge |
| `shadow_defeat` | **The Pinnacle of Shadow** / *陰の頂き――さらなる深淵へ* | Defeat Lord Shadow | Challenge |
| `i_am_atomic` | **I am Atomic.** / *I am Atomic.* | Cast and detonate any *"I am Atomic."* ultimate art yourself | Challenge |

### 1.2 Automatic Recipe Book Unlock Advancements (6 Advancements Covering All 66 Recipes)
Stored under `data/eminence_shadow/advancements/recipes/`, automatically unlocking recipes in the vanilla Recipe Book when you obtain their key materials:
- `possessed_rescue_recipes`: Obtaining `Mana-Infused Slime` unlocks the 4 Operative Suit pieces, 4 Slime Bodysuit upgrades, *Jet-Black Slime Orb*, *Origin Selection Grimoire*, and Slime gear (14 recipes)
- `slime_core_recipes`: Obtaining a `Slimeball` unlocks *Cult Distress Seal*, *Shadow Summon Seal*, *Shadow Sparring Baton*, and the 8 canon boss resonators (11 recipes)
- `starter_weapons`: Obtaining an `Iron Ingot` unlocks early-game weapons, tools, and the *Shadow Garden Chronicle* (8 recipes)
- `amethyst_and_kagemasu_resonators`: Obtaining an `Amethyst Shard` unlocks *Mithril Sword* and all 18 Kagemasu/Cult resonators (19 recipes)
- `netherite_relic_weapons`: Obtaining a `Netherite Ingot` unlocks *Archetype Shadow Blade* and the 11 Three Heroes, Witch, Blood Queen, Cult & Lambda weapons (12 recipes)
- `mitsugoshi_treats`: Obtaining `Cocoa Beans` unlocks *Mitsugoshi Special Chocolate* & *Mitsugoshi Roasted Blend Coffee* (2 recipes)

---

## 2. `/mana` & `/shadowbuild` Command Reference

| Command Syntax | Required OP Level | Function & Output |
| :--- | :---: | :--- |
| `/mana get` | Level `0` (All Players) | Displays your current MP / Max MP, Mana Conductivity (`%`), effective regen (`MP/s`), and Mana Compression (`%` & Tier). |
| `/mana fill` | Level `2` (OP) | Instantly refills the executing player's current MP to 100% of Max MP. |
| `/mana set <amount>` | Level `2` (OP) | Sets the executing player's current MP to the specified value (`0.0 – MaxMP`). |
| `/mana max <amount>` | Level `2` (OP) | Sets the executing player's base Max MP (`>= 10.0`, before Slime Suit, weapon resonance, and Rank bonuses). |
| `/mana regen <rate>` | Level `2` (OP) | Sets the executing player's base natural MP regeneration rate (`MP/s`, `>= 0.0`). |
| `/mana compression <percent>` | Level `2` (OP) | Sets the executing player's Mana Compression density (`0.0 – 100.0%`). |
| `/mana origin reset [<targets>]` / `set <origin> [<targets>]` / `grant_weapons [<targets>]` | Level `2` (OP) | Resets claimed Character Origin, switches active Origin & attire, or explicitly grants Origin starter weapons (`originStarterWeaponsClaimed`). |
| `/shadowbuild list` | Level `0` (All Players) | Lists all 12 built-in architectural structures (Alexandria, Mitsugoshi Flagship, Midgar Academy, Colosseum, Crimson/White/Black Towers, Sanctuary Cathedral, Oriana Palace, Diabolos Underground, Canal Townhouse, Baron Kagenou Manor). |
| `/shadowbuild info <building>` | Level `0` (All Players) | Displays dimensions, recommended placement, and feature summary for the specified structure. |
| `/shadowbuild <building> [<pos> [<rot> [<anchor>]]]` | Level `2` (OP) | Places a structure (defaults to current facing & position when optional args omitted; `rot`: `auto/none/cw_90/180/ccw_90`, `anchor`: `front/center/corner`). |
| `/shadowbuild undo` | Level `2` (OP) | Safely reverts the most recent `/shadowbuild` structure placement. |

---

## 3. Configuration Files (`59` Common Options + `6` Client Options)

All **59 common options** in `config/eminence_shadow-common.toml` and **6 client options** in `config/eminence_shadow-client.toml` can be customized freely. If you are building a modpack or integrating KubeJS / FTB Quests / datapacks, check the **[Master Specification (`WIKI_SPECIFICATION.md`)](../WIKI_SPECIFICATION.md)** *(Single-file full data lookup reference — Ctrl+F & AI-ready)*.
In multiplayer, **`SyncServerRulesPayload` automatically syncs 11 client-facing rules (`simpleWeaponSkillsOnly`, `disabledSkills`, `originGrantsStarterWeapons`, `originGrantsStarterAttire`, `enableShadowDash`, `skillManaCostMultiplier`, `enableManaCompression`, `maxManaMultiplier`, `universalShadowDash`, `combatTimingPreset`, `combatRecoveryScale`)** on login and config reload.

### 3.0 Bundled Server Presets Comparison & Anti-Grief Essentials

Five ready-to-use server presets are bundled under [`docs/server-presets/`](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/tree/main/docs/server-presets)—copy your preferred `.toml` directly to `<server>/config/eminence_shadow-common.toml` (see [SERVER_TESTING_GUIDE.md](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/blob/main/docs/SERVER_TESTING_GUIDE.md) for a multiplayer checklist).

| Preset (`docs/server-presets/`) | Best Suited For | Atomic Power / Radius | Block Destruction / Spawn Guard | Suit Cap / Starter Weapons | Skill & PvP Policy | Boss / Companion / Shadow Caps |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **`default`** | Singleplayer & vanilla-paced small co-op | `200.0` / `48m` | `true` / Spawn guard `0m` | `55%` / Weapons `false` | All skills / Atomic PvP `true` (`0.5×`, `TACTICAL`, decay `true`) | Unlimited bosses / `3` allies / `12` stored, `5` active |
| **`multiplayer-safe`** | **Public SMP & build-safe servers** (anti-grief) | `200.0` / `48m` | **`false`** / Atomic `256m`, Boss `128m` | `55%` / Weapons `false` | All skills / **Atomic PvP `false`** (`0.35×`, `TACTICAL`) | `2` active bosses / `2` allies / `8` stored, `3` active |
| **`multiplayer-simple`** | **Mixed-skill co-op & beginner servers** | `200.0` / `40m` | **`false`** / Atomic `192m`, Boss `96m` | `55%` / Weapons `false` | **3+1 Simple (`true`) & All-Range disabled** / Atomic PvP `false` | Boss `0.85×` / `2` bosses / `2` allies / `12` stored, `5` active |
| **`lore-overpowered`** | **Private anime-power fantasy** (classic `v1.1.0` scale) | **`1000.0` / `96m`** | `true` / Spawn guard `0m` | **`100%`** / **Weapons `true`** | All skills & free Orb Atomic / Atomic PvP `true` | Boss `2.5×` HP & `2.0×` ATK / Unlimited allies / `20` stored, `8` active |
| **`pvp-competitive`** | **Competitive PvP & dueling arenas** (`v1.1.6`) | `150.0` / `40m` | **`false`** / Atomic `256m`, Boss `128m` | `50%` / Weapons `true` *(1st claim)* | `0.45×` PvP / `0.75×` Max MP / `0.30×` Combat Regen / `1.25×` Skill Cost / `0.30×` Pierce | `2` active bosses / `2` allies / `8` stored, `3` active |

> [!IMPORTANT]
> **5 Essential Anti-Grief & World-Safety Controls**:
> 1. **Terrain Protection**: Set `destroyBlocks = false` to disable *I am Atomic.* craters globally, or set `atomicSpawnProtectionRadius = 256` to guard Overworld world spawn.
> 2. **Dimension Whitelist**: Restrict player Atomics strictly to specific dimensions (e.g., `["minecraft:the_end"]`) via `atomicAllowedDimensions`.
> 3. **Boss Summon & Server Load Limits**: Guard spawn from boss summons with `bossSummonSpawnProtectionRadius`, and cap active threats via `maxActiveBossesPerWorld` and `maxConcurrentAtomics = 1`.
> 4. **PvP Safeguards**: Disable Atomic blast PvP with `allowAtomicPvp = false` and tune PvP skill damage via `pvpSkillDamageMultiplier` (default `0.5`).
> 5. **Blacklist Individual Skills**: Add skill IDs or translation keys (e.g., `["all_range"]`) to `disabledSkills` — automatically synced and hidden on clients.

### 3.1 Core, Atomic, World & Boss Behavior (22 Options)

| Config Key | Type | Default (`v1.1.6`) | Valid Range | Detailed Description |
| :--- | :---: | :---: | :---: | :--- |
| `blastRadius` | Int | **`48`** | `8 – 100` | Explosion and crater radius (in blocks) of standard `I am Atomic.`. *All-Range Atomic* scales to 125% (default `60`, up to `125`, hard cap `127`). |
| `expandSpeed` | Double | `1.0` | `0.1 – 4.0` | Blocks the `I am Atomic.` singularity dome expands per tick (`1.0` = 1 radial shell per tick). |
| `blastDamage` | Double | **`200.0`** | `0.0 – 1000000.0` | Baseline Atomic damage reference (`config / 200.0` scales Normal=`200`, All-Range=`300`, Catastrophe=`250`, and Archetype=`150`; set `1000.0` for lore-overpowered damage). Zenith deals zero damage at any setting. |
| `destroyBlocks` | Boolean | `true` | `true / false` | Whether destructive `I am Atomic.` modes vaporize terrain blocks (`false` disables block destruction; also respects `mobGriefing = false`). |
| `blocksPerTick` | Int | `40000` | `100 – 500000` | **Maximum blocks removed per tick** during crater generation. |
| `cooldownTicks` | Int | **`1200`** | `0 – 72000` | Cooldown after casting `I am Atomic.` (default `1200 ticks = 60.0s`; `40-tick` floor enforced). |
| `casterImmune` | Boolean | `true` | `true / false` | Whether the caster is immune to their own `I am Atomic.` blast. |
| `crossModNonPlayerScale` | Double | **`1.5`** | `1.0 – 20.0` | Outgoing damage multiplier when bosses or Slime Drones attack **non-player entities**. |
| `bossPowerMultiplier` | Double | `1.0` | `0.25 – 10.0` | Global multiplier applied to hostile bosses' attack damage and skill power. |
| `bossSingleHitDamageCapRatio` | Double | `0.20` | `0.0 – 1.0` | Max fraction of a boss's Max HP per non-*Atomic* hit (`0.20 = 20%`, relaxed `1.4×` to `28%` during Posture Break; `0.0` disables). |
| `challengeModdedBosses` | Boolean | **`false`** | `true / false` | Whether hostile bosses proactively challenge nearby modded bosses and high-HP hostiles (default `false` for exploration safety). |
| `clientAuraDensity` | Double | `1.0` | `0.0 – 2.0` | Client-side ambient aura particle density multiplier (`0.0` disables). |
| `fastCraterMode` | Boolean | `true` | `true / false` | Suppresses interior block neighbor notifications during crater excavation to keep server MSPT smooth. |
| `maxConcurrentAtomics` | Int | **`1`** | `0 – 16` | Maximum simultaneous active Atomic blasts on the server (`0` = unlimited, default `1`). |
| `simpleWeaponSkillsOnly` | Boolean | `false` | `true / false` | Trims large weapon skill lists to 3 normal skills + 1 ultimate (4 slots total) for simpler multiplayer/beginner controls (synced to clients). |
| `possessedNaturalSpawn` | Boolean | `true` | `true / false` | Whether harmless Demon Possessed lumps of flesh spawn naturally in Overworld dark areas, abandoned race villages, and vanilla village churches. |
| `superSlimeBounceMultiplier` | Double | `2.2` | `1.0 – 4.0` | Vertical launch multiplier applied by Super Slime Blocks. |
| `disabledSkills` | List | `[]` | String List | Blacklist of disabled weapon skill IDs or translation keys (e.g., `"all_range"`, synced to clients). |
| `spawnBuildingNpcs` | Boolean | `true` | `true / false` | Whether `/shadowbuild` structures automatically spawn their resident NPCs. |
| `starterOriginSelector` | Boolean | `true` | `true / false` | Whether new players receive an *Origin Selection Grimoire* on first world join. |
| `starterGuideBook` | Boolean | `true` | `true / false` | Whether new players automatically receive the *Shadow Garden Chronicle* guide book on first world join. |
| `commonEnemiesNaturalSpawn` | Boolean | `true` | `true / false` | Whether Bandits, Bandit Archers, and Cult Acolytes spawn naturally in the Overworld. |

### 3.2 Server Combat, PvP, Defense, Progression, Boss & Companion Limits (24 Options)

| Config Key | Type | Default | Valid Range | Detailed Description |
| :--- | :---: | :---: | :---: | :--- |
| `playerSkillDamageMultiplier` | Double | `1.0` | `0.1 – 5.0` | Global multiplier for player weapon skill and mana projectile damage. |
| `pvpSkillDamageMultiplier` | Double | `0.5` | `0.0 – 2.0` | Additional PvP multiplier when player skills/Atomics hit other players (`0.0` disables PvP skill damage). |
| `skillManaCostMultiplier` | Double | `1.0` | `0.0 – 5.0` | Global multiplier applied to weapon skill MP costs (synced to client HUD displays). |
| `skillCooldownMultiplier` | Double | `1.0` | `0.25 – 5.0` | Global multiplier applied to weapon skill cooldowns. |
| `allowAtomicPvp` | Boolean | `true` | `true / false` | Whether player-cast Atomic blasts can damage other players. |
| `atomicAllowedDimensions` | List | `[]` | Dimension ID List | Whitelist of dimension IDs where players may cast Atomic blasts (empty = all dimensions allowed). |
| `atomicSpawnProtectionRadius` | Int | `0` | `0 – 10000` | Horizontal radius in blocks around Overworld world spawn where player Atomic blasts cannot destroy blocks (`0` = disabled). |
| `slimeSuitMaxAbsorption` | Double | `0.55` | `0.0 – 1.0` | Maximum fraction of incoming damage absorbed into MP by a full Tier-2 Slime Bodysuit (Tier-1 and Character Attire scale proportionally). |
| `manaRegenMultiplier` | Double | `1.0` | `0.1 – 5.0` | Global multiplier for player ambient mana regeneration. |
| `enableShadowDash` | Boolean | `true` | `true / false` | Whether double-tap jump Shadow/Rapid aerial dashes are enabled (synced to clients). |
| `enableJustGuardParry` | Boolean | `true` | `true / false` | Whether dedicated `X` Key Slime Guard and Just-Guard Parry counters are enabled. |
| `enableShadowRankBonuses` | Boolean | `true` | `true / false` | Whether defeating bosses grants permanent Shadow Rank passive stat bonuses. |
| `originGrantsStarterWeapons` | Boolean | **`false`** | `true / false` | Whether first-time Origin selection also grants signature weapon(s) (default `false` to preserve vanilla progression, synced to clients). |
| `originGrantsStarterAttire` | Boolean | `true` | `true / false` | Whether first-time Origin selection grants the 4-piece Character Attire (synced to clients). |
| `requireShadowMasteryForOrbAtomic` | Boolean | `true` | `true / false` | Whether casting *All-Range Atomic* from the *Jet-Black Slime Orb* requires defeating Lord Shadow first. |
| `enableManaCompression` | Boolean | `true` | `true / false` | Whether active Mana Compression (Overdrive), Charged Melee Siphon, Staged Meditation, and Mana Burnout are enabled (synced to clients). |
| `bossHealthMultiplier` | Double | `1.0` | `0.25 – 10.0` | Multiplier applied to hostile boss Max HP on spawn. |
| `bossPassiveRegenEnabled` | Boolean | `true` | `true / false` | Whether hostile Shadow and Seven Shadows bosses passively regenerate small amounts of HP during combat. |
| `maxActiveBossesPerWorld` | Int | `0` | `0 – 64` | Maximum concurrent hostile bosses allowed per dimension when summoning via resonators (`0` = unlimited). |
| `allowCompanionRecruitment` | Boolean | `true` | `true / false` | Whether players can recruit defeated bosses as allied companions. |
| `maxCompanionsPerPlayer` | Int | `3` | `0 – 16` | Maximum active companions owned per player per dimension (`0` = unlimited). |
| `companionDamageMultiplier` | Double | `0.75` | `0.1 – 5.0` | Damage multiplier applied to allied companion attacks and skills. |
| `allowPossessedChurchSpawns` | Boolean | `true` | `true / false` | Whether Demon Possessed can spawn inside vanilla village churches. |
| `bossSummonSpawnProtectionRadius` | Int | `0` | `0 – 10000` | Horizontal radius in blocks around Overworld world spawn where hostile bosses cannot be summoned via resonators (`0` = disabled). |

### 3.3 Shadow Storage & Sparring Limits (`v1.1.2`, 4 Common Options)

| Config Key | Type | Default | Valid Range | Detailed Description |
| :--- | :---: | :---: | :---: | :--- |
| `maxShadowStoredNpcs` | Int | `12` | `1 – 32` | Maximum number of Numbers operatives and owned companions a player can store inside their Shadow Roster. |
| `maxSimultaneousSummonedNpcs` | Int | `5` | `1 – 16` | Maximum number of shadow-stored NPCs deployed at once in battle. |
| `shadowSummonReviveCooldownTicks` | Int | `2400` | `0 – 24000` | Recovery cooldown in ticks before a fallen shadow-stored operative can be redeployed (`2400 ticks = 2 min`). |
| `sparringDefaultNonLethal` | Boolean | `true` | `true / false` | Default state for the Sparring Setup GUI's non-lethal safety protection toggle. |

### 3.4 PvP Balance, Mana Economy, Dash & Origin Controls (`v1.1.6`, +9 Common Options -> 59 Total)

| Config Key | Type | Default | Valid Range | Detailed Description |
| :--- | :---: | :---: | :---: | :--- |
| `maxManaMultiplier` | Double | `1.0` | `0.25 – 3.0` | Global multiplier scaling player Max MP pools across builds (`SyncServerRulesPayload` synced). |
| `combatManaRegenMultiplier` | Double | **`0.40`** | `0.10 – 1.00` | Natural MP regeneration multiplier applied for `120 ticks (6.0s)` while in active combat. |
| `pvpMultiHitDecayEnabled` | Boolean | `true` | `true / false` | Scales down damage & Slime Shield drain across rapid multi-hits in PvP (`1.00 → 0.65 → 0.45 → 0.30` within `15t`). |
| `pvpArmorPierceScale` | Double | `0.35` | `0.00 – 1.00` | Scaling factor applied to armor-piercing skill follow-up floors against other players. |
| `pvpDebuffDurationMultiplier` | Double | `0.50` | `0.10 – 1.00` | Duration multiplier for general harmful Potion effects inflicted in PvP (Darkness/Slowness also enforce immunity windows). |
| `universalShadowDash` | Boolean | `true` | `true / false` | Legacy rule synced to clients; all players now share the unified 3-charge dash (`enableShadowDash` toggles dashes globally). |
| `combatTimingPreset` | Enum | `TACTICAL` | `TACTICAL`, `CLASSIC` | `TACTICAL` grants short dash i-frames (`5t`) and soft recovery windows; `CLASSIC` preserves legacy timing (synced to clients). |
| `combatRecoveryScale` | Double | `1.0` | `0.00 – 2.00` | Multiplier scaling tactical skill/dash recovery windows (synced to clients). |
| `originGrimoireAlwaysGrantsStarterKit` | Boolean | `false` | `true / false` | If `false` (default), Origin starter weapons grant only once per player (`originStarterWeaponsClaimed`) rather than on every Origin switch. |

### 3.5 Client UI, Controls & Animation Config (`eminence_shadow-client.toml`, 6 Options)

| Config Key | Type | Default | Valid Values | Detailed Description |
| :--- | :---: | :---: | :--- | :--- |
| `controlMode` | Enum | `CLASSIC` | `CLASSIC`, `COMBAT_HOTBAR` | `CLASSIC` uses `Z` + Right-Click; `COMBAT_HOTBAR` lets the `R` key toggle directly into hotbar `1–9` skill casting. |
| `hudPlacement` | Enum | `BOTTOM_LEFT` | `BOTTOM_LEFT`, `TOP_LEFT`, `TOP_RIGHT`, `BOTTOM_RIGHT`, `HOTBAR_ABOVE` | Screen anchor corner/position for the Mana HUD overlay (also configurable live in Chronicle `06 Settings`). |
| `guardUseShiftFallback` | Boolean | `false` | `true / false` | When `true`, sneaking (`Shift`) also triggers Slime Guard / Just-Guard Parry alongside the dedicated Guard key (`X` by default). |
| `enableCustomWeaponAnimations` | Boolean | `true` | `true / false` | Enables wrist-pivoted 1st-person and full-body 3rd-person anime combat choreography (14 weapon-class combos, guard stance, dash surge, Atomic stances, posture stagger). |
| `enableCombatVfxTrails` | Boolean | `true` | `true / false` | Enables zero-allocation 3D combat VFX trails (crescent slash ribbons, golden parry starbursts, shock rings, steel-thread lattices, dash streaks, and active blade gleam via `CombatVfxRenderer`). |
| `enableCombatCameraTilt` | Boolean | **`false`** | `true / false` | Adds subtle dynamic camera tilt during heavy weapon swings (strictly never during dashes; disabled by default). |

---

## 4. Multiplayer Optimization & Technical Architecture

1. **Asynchronous Slice Precomputation & Lock-Free Fast-Paths (`SphereDestroyer` & `DirectionalDestroyer`)**:
   - Precomputes and caches radial block offset slices on a background `CompletableFuture` thread as soon as chanting starts, skipping empty 16×16×16 `LevelChunkSection` regions to prevent TPS drops.
   - `volatile` lock-free fast-paths (`allDone` / `finished`) once crater excavation completes eliminate `synchronized` monitor lock contention on the server thread during the aftermath phase.
2. **100%-Fidelity Trigonometric LUTs & Zero-Allocation 3D Physics**:
   - `AtomicBlastRenderer`: Static precomputed Look-Up Tables for the `32×48` unit sphere mesh, `16×40` geodesic dome meridian ribs, `48`-segment rings, and `16` perimeter pylons eliminate ~10,000+ `Math.sin` / `Math.cos` calls per frame while preserving identical visual output.
   - `ShadowCoatModel` (`PanelRippleScratch`) & `YukimeAttireModel` (`KitsuneTailScratch`): Reuses zero-allocation scratch structs for the 3-joint 9-panel coat skirt and 36-part (9 tails × 4 segments) Kitsune tail animations, eliminating per-frame heap allocations and GC pressure.
3. **Multiplayer S2C Batch Packet Networking (`ParticleFxPayload` & `SyncEntityMarksPayload`)**:
   - Batches geometric particle rings, shockwaves, and laser lines into compact S2C payloads expanded on the client, and packs all 7 Combat Marks into a single `int` bitmask synchronized only on state change.
4. **Procedural Audio Synthesis & Copyright-Clean Engineering**:
   - Contains zero ripped audio assets—all sound effects are procedurally synthesized in real time by layering pitch- and phase-controlled vanilla sound events.
5. **Responsive `EminenceUiTheme` UI/HUD, Per-Skill Cooldowns & Anime Combat/VFX Engine (`v1.1.6`)**:
   - Clamps all 5 screens and both HUDs down to narrow GUI Scale 4 viewports without overlap, routes `AtomicRenderTypes.GLOW` cleanly for Iris/Oculus shaders, and tracks per-skill cooldowns in a zero-allocation `Long2IntOpenHashMap` (`SkillCooldownTracker`) synced via `SyncSkillCooldownsPayload`.
   - **Combat Choreography & Spatial VFX**: Driven by pure zero-allocation curves and 14 weapon styles in `CombatAnimMath`, unified 3rd-person player/NPC posing via `AnimatedCombatPlayerModel` (supporting both morphed and unmorphed player skins and 26+ NPCs), and fixed ring buffers (`48/24/24`) in `CombatVfxRenderer` for crescent slash ribbons, shock rings, and speed streaks without per-frame heap allocation.

---

## 5. Modpack & Addon Integration API (`EminenceShadowApi`, `v1.1.6`)

External addons, compatibility bridges (e.g., Epic Fight animation events), or KubeJS server scripts can invoke skills, Shadow Dash, and Slime Guard cleanly via `com.khang.eminenceshadow.api.EminenceShadowApi` (identical package/signatures across Forge `1.20.1` and NeoForge `1.21.1`, zero extra mod dependencies):

| Category | Public Methods | Behavior |
| :--- | :--- | :--- |
| **Skill Query** | `getWeaponSkills(stack, player)`, `getActiveSkillIds(stack, player)`, `getSelectedSkillId(stack, player)`, `selectSkill(serverPlayer, hand, skillId)` | Reads full skill metadata, loadout-filtered skill IDs, or selects a skill on an `ISkillWeapon`. |
| **Skill Cast** | `canCastSkill(serverPlayer, hand, skillId[, instantReleaseCharge])`, `castSkill(serverPlayer, hand, skillId[, options])`, `castSelectedSkill(serverPlayer, hand[, options])` | Non-mutating preflight + server-validated execution returning `CastResult` (`SUCCESS`, `CHARGE_STARTED`, `ON_COOLDOWN`, `NOT_ENOUGH_MANA`, `SKILL_LOCKED`, etc.). `CastOptions` supports `preserveSelection`, `instantReleaseCharge` (instant full-charge launch on Atomic / Beta Bow / Orb), and `broadcastModAnim` (`EXTERNAL_ANIM` / `EXTERNAL_ANIM_INSTANT` presets suppress this mod's built-in `SyncCombatAnimPayload`). |
| **Dash** | `triggerDash(serverPlayer[, broadcastModAnim])` | Triggers the unified 3-charge Shadow Dash with optional suppression of `ANIM_DASH_SURGE`. |
| **Blocking / Just Guard** | `setBlocking(serverPlayer, blocking)`, `startBlockingForTicks(serverPlayer, durationTicks, openJustGuardWindow)`, `openJustGuardWindow(serverPlayer, windowTicks[, respectParryCooldown])`, `isBlocking(player)`, `isInJustGuardWindow(player)` | Controls server-authoritative external Slime Guard state isolated from client Shift/Guard key packets (`MAX_EXTERNAL_GUARD_TICKS = 200`, `MAX_JUST_GUARD_WINDOW_TICKS = 20`), auto-cleared on death or logout. |

---

[⬅ Prev: 07. All 66 Crafting Recipes](07-Crafting-Recipes-EN.md) ｜ [🏠 English Wiki Home](Home.md) ｜ [🇯🇵 日本語版はこちら](08-Commands-Config-and-Advancements.md)
