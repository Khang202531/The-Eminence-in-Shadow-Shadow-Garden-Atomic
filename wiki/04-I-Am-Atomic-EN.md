# 04. Ultimate Art: "I am Atomic." — All Modes & Spatial Annihilation Engine

🌐 **Language / 言語切替**: **[🇯🇵 日本語版はこちら](04-I-Am-Atomic.md)** ｜ **🇺🇸 English (Current)**

[⬅ Prev: 03. Combat, Parry & Status Marks](03-Combat-Parry-and-Status-Marks-EN.md) ｜ [🏠 English Wiki Home](Home.md) ｜ [Next: 05. Weapons, Artifacts & Gadgets ➔](05-Weapons-and-Artifacts-EN.md)

---

## 1. Chant, Charge & Presentation Timeline Specification

### Chargeable Activation (`v1.1.2`)
All five *"I am Atomic."* ultimates (*I am Atomic.*, *All-Range Atomic*, *Recovery Atomic*, *Archetype Atomic*, and *Catastrophe Atomic*) now use **Hold Right-Click Charge Casting** (`AtomicChargeHelper`):
- **Charge Thresholds**:
  - **Standard / All-Range / Archetype / Catastrophe**: **`20 ticks` (1.0s)** minimum to ignite → **`60 ticks` (3.0s)** full power.
  - **Recovery Atomic**: **`15 ticks` (0.75s)** minimum to ignite → **`40 ticks` (2.0s)** full power.
- **Scaling with Charge Progress (`0.0 → 1.0`)**:
  - **Damage / Recovery Power**: `0.55×` at minimum charge → `1.00×` at full charge.
  - **Blast Radius**: `0.50×` at minimum charge → `1.00×` at full charge.
  - **MP Cost**: `0.65×` at minimum charge → `1.00×` at full charge.
- **Safe Early Cancel & Visual Feedback**: Releasing Right-Click before the minimum tick threshold cancels cleanly with **`0 MP` consumed and no cooldown**! While charging, mana singularity density is locked without passive decay, camera FOV tightens toward convergence, and a **Crosshair Atomic Charge Bar** displays `CHARGING ATOMIC... → ATOMIC READY! → I AM ATOMIC — MAX POWER`.

### Chant Invulnerability, Upfront Cost & Stance Lock
When you initiate Atomic charging, the **required MP cost is spent upfront and your posture cast mode (`LockedAtomicMode`) is locked in**. Once released above the minimum threshold, the caster levitates into the air and becomes **completely invulnerable until detonation** (Resistance V + full damage cancellation controlled via `mana.isActiveAtomicRunning()`), ensuring your chosen stance (such as crouching for Directional Beam even when aiming upward) executes consistently.

```mermaid
sequenceDiagram
    participant C as Caster
    participant A as Atomic
    participant W as Surroundings
    C->>A: Activate
    A->>W: Chant and magic circles
    alt Zenith
        A->>W: Dome and ground circle expand and collapse
        A->>W: Violet-white light and clear weather
    else Other variants
        A->>W: Apply the damage, healing and terrain effects for the selected variant
    end
```

---

### Visual Preview (Chant Domain & Annihilation Crater)

| Chanting & Domain Convergence | Hemispherical Annihilation Crater |
| :---: | :---: |
| ![All Range Atomic Chant](../docs/images/screenshot_3_atomic_chant.png) | ![Atomic Annihilation Crater](../docs/images/screenshot_4_atomic_crater.png) |

---

## 2. Three Posture-Controlled Canon Modes (Standard `I am Atomic.`)

When casting standard **`I am Atomic.`** with the *Jet-Black Sword*, your **posture at the start of casting (Sneaking takes priority over upward camera pitch)** automatically locks the blast into one of three anime-accurate spatial control modes:

| Cast Mode | Input Condition | Anime Reference | Spatial Destruction & Damage Mechanics |
| :--- | :--- | :--- | :--- |
| **① Directional Beam Mode**<br/>*(Sneak Priority)* | `Right-Click` while **holding `Shift` (Sneak)** *(takes priority even if looking upward)* | **Anime Episode 5** (vs. Zenon in front of Iris & Alexia) | Carves a directional cone beam `48 blocks` long (`Config.blastRadius`) strictly along the caster's line of sight. **All terrain, structures, and entities within 36m behind the caster—and all allied entities—are 100% unharmed.** |
| **② Zenith Sublimation Pillar** | `Right-Click` while **not sneaking and looking skyward (`Pitch <= -45°`)** | **Anime Episode 20** (Colossal pre-blast dome over the Capital & skyward cloud-parting pillar) | The dome and ground circle collapse together, followed by violet-white light. Zenith clears rain and thunderstorms, deals zero damage, and leaves terrain intact. Shadow uses it in rain and thunderstorms. |
| **③ Standard Sphere Mode** | `Right-Click` while **standing upright** (not sneaking, not looking straight up) | Royal Capital Showdown (Standard Form) | Expands a violet-blue singularity sphere up to a `48-block` radius (`Config.blastRadius`), vaporizing all terrain and enemies in 360° around the caster while strictly respecting `mobGriefing = false`, spawn protection, dimension blacklists, Nether portals, and `BlockEvent.BreakEvent`. |

### Zenith Atomic in 1.0.7

1. **Chant and expansion.** The purple hemisphere reaches the configured radius (48 blocks by default) at the “I” vocal beat. A ground magic circle follows the dome radius. The dome uses atomic nuclei, electron orbits and circuit traces, and its boundary contains hostile targets during the chant. A light purple tint applies inside.
2. **Collapse and release.** The dome and its ground circle contract during the final eight ticks before release. Violet-white light follows, and the ground circle reappears at the full dome radius. The caster retains the normal Atomic circle and spherical effects. Four canopy rings spread above the dome as the weather clears.

---

## 3. All 5 Atomic Variants Comparison Table

All offensive Atomic damage values scale dynamically with `Config.blastDamage` (default **`200.0`** = `1.0×` multiplier). Server administrators can further safeguard worlds via `cooldownTicks` (default `1200` = 60s), `maxConcurrentAtomics` (default `1`), `atomicSpawnProtectionRadius` (default `0` = disabled), `atomicAllowedDimensions`, `destroyBlocks` (default `true`), and `requireShadowMasteryForOrbAtomic` (default `true`).

| Ultimate Art | Weapon | Base MP Cost<br/>*(at 99% Suit)* | Chant Duration<br/>*(Silence Window)* | Cooldown | Max Radius | True Damage / Effects | Block Destruction |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :---: |
| **`I am Atomic.`** | *Jet-Black Sword* | `500 MP`<br/>*(`505 MP`)* | `100 ticks` (5.0s)<br/>*(Silence 8t)* | `1,200 ticks`<br/>(60.0s) | `48m`<br/>*(Config)* | **Sphere and beam** deal **`200`** base damage. **Zenith** deals zero damage and clears the weather. | **Yes**<br/>*(None in Zenith Mode)* |
| **`I am the All-Range Atomic.`** | *Jet-Black Sword* / *Jet-Black Slime Orb* | `750 MP`<br/>*(`758 MP`)* | `130 ticks` (6.5s)<br/>*(Silence 14t)* | `1,200 ticks`<br/>(60.0s) | **`60m`**<br/>*(125% of base, max 127m)* | **Fixed `300` True Damage** (Maximum-scale omnidirectional annihilation; Orb casting requires Shadow Path mastery by default via `requireShadowMasteryForOrbAtomic`) | **Yes** |
| **`I am Recovery Atomic.`** | *Jet-Black Sword* | `350 MP`<br/>*(`354 MP`)* | `70 ticks` (3.5s)<br/>*(Freeze 4t)* | `240 ticks`<br/>(12.0s) | `40m` | **[Allies]** 100% Full HP heal + purges all debuffs + full hunger/saturation + **`+300 MP` supply** + Regeneration II (8s), Resistance II (6s) & Speed I (6s).<br/>**[Zombie Villagers / Possessed]** Instantly cures Zombie Villagers into normal Villagers while preserving profession, trades, XP, and gossips (granting trading discount, *Zombie Doctor* advancement, fire/debuff cleansing, full heal & Regen II), and instantly purifies Demon Possessed.<br/>**[Enemies]** Deals **`80`** to regular mobs (**`35`** to bosses when player-cast) × distance falloff (`0.55–1.0×`) + knockback. | **No**<br/>*(100% Non-Destructive)* |
| **`I am Archetype Atomic.`** | *Archetype Shadow Blade* | `260 MP`<br/>*(`263 MP`)* | `70 ticks` (3.5s)<br/>*(Freeze 4t)* | `600 ticks`<br/>(30.0s) | `24–48m` | **Fixed `150` True Damage** + strips enemy Absorption & inflicts Weakness II (8s). **Zero friendly-fire damage**.<br/>**[Caster Rewards]** Heals 25% HP + **Chrono Burst (15s: 1.5× MP regen, +50% cooldown recovery, Haste II)** + **3 Auto-Parry Charges (15s)** + **Slime Barrier (7s: Resistance I & 50% mitigation)** + triggers **[Atomic Unison]** (`10.0 × 5`, 35% pierce) with nearby allied Alpha! | **No**<br/>*(100% Non-Destructive)* |
| **`I am Catastrophe Atomic.`** | *Archetype Shadow Blade* | `420 MP`<br/>*(`424 MP`)* | `70 ticks` (3.5s)<br/>*(Freeze 4t)* | `720 ticks`<br/>(36.0s) | `24–48m` | **Fixed `250` True Damage** + strips Absorption + simultaneously inflicts **[Depravity] (8s)**, **[Hellfire] (5s)**, and **Boss [Posture Break] (5s)**. High-speed 3.5s crimson-violet demonic Atomic that obliterates terrain. | **Yes** |

---

## 4. Asynchronous Crater Engine, Audio & `v1.0.6` LUT Rendering

1. **Asynchronous Slice Precomputation & Lock-Free Fast-Path (`SphereDestroyer` / `DirectionalDestroyer`)**:
   - Precomputes sorted coordinate offset slices on a background thread as soon as chanting starts, skipping empty `LevelChunkSection` (16×16×16) regions and vaporizing up to `blocksPerTick` (default `40,000`) blocks per tick (`v1.0.6` adds a `volatile` lock-free completion flag to eliminate server-thread lock contention during aftermath ticks).
2. **`v1.0.6` Precomputed Trigonometric & Geodesic Look-Up Tables (`AtomicBlastRenderer`)**:
   - Uses static precomputed `32×48` unit sphere vertex tables, `16×40` geodesic dome meridian rib tables, and `48`-segment ring cosine/sine tables, eliminating ~10,000+ `Math.sin` / `Math.cos` calls per frame while preserving 100% identical visual geometry.
3. **Procedural Audio Synthesis & Nakanishi Pre-Blast Silence**:
   - Uses zero copyrighted audio assets—synthesizing the singularity hum, the **8–14 tick client-side acoustic silence window** right before release, and the atmospheric thunder shockwave procedurally from pitch/phase-modulated vanilla sounds.

---

[⬅ Prev: 03. Combat, Parry & Status Marks](03-Combat-Parry-and-Status-Marks-EN.md) ｜ [🏠 English Wiki Home](Home.md) ｜ [🇯🇵 日本語版はこちら](04-I-Am-Atomic.md) ｜ [Next: 05. Weapons, Artifacts & Gadgets ➔](05-Weapons-and-Artifacts-EN.md)
