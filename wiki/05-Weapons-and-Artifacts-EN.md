# 05. Weapons, Artifacts & Slime Gadgets Catalog

🌐 **Language / 言語切替**: **[🇯🇵 日本語版はこちら](05-Weapons-and-Artifacts.md)** ｜ **🇺🇸 English (Current)**

[⬅ Prev: 04. Ultimate Art "I am Atomic."](04-I-Am-Atomic-EN.md) ｜ [🏠 English Wiki Home](Home.md) ｜ [Next: 06. All 26 Bosses, World Mobs & Allies ➔](06-Bosses-and-Companions-EN.md)

---

> [!NOTE]
> - **Attack Damage** values list total in-game melee physical attack damage (including the player's `1.0` base fist damage); **Attack Speed** lists effective swings per second from the `4.0` player base.
> - **Bonus Magic Hit** is additional magic damage dealt on every melee swing for **`10 MP`** (at 99% suit conductivity, `9.9` base), bypassing physical invulnerability frames.
> - **MP Cost** lists the base skill cost (multiply by `1.01×` when wearing the full 99% Slime Bodysuit, except skills whose base constant already includes `0.99`).
> - Cooldowns use **Per-Skill Individual Cooldowns (`SkillCooldownTracker`)** plus a brief `8-tick` GCD (and scale with `skillCooldownMultiplier`, default `1.0`, and **Chrono Burst** `+50%` cooldown recovery speed).
> - **Anime Combat Choreography, Blade Gleam & Projectile VFX**: All 27 mod weapons share **14 distinct weapon-class 3-to-4-hit melee combos**, bespoke skill animations (covering all Seven Shadows, John Smith steel threads, Jack's cards, Crowbar tonfa strikes, and all 13 `KagemasuRelicSwordItem` themes), additive active blade-edge gleam (`EminenceItemRenderer`), and upgraded 3D visuals across all 10 projectile and summon renderers (controlled by `enableCustomWeaponAnimations` and `enableCombatVfxTrails`).

![Shadow Garden Arsenal](../docs/images/screenshot_1_arsenal.png)
*Custom 3D weapons and artifacts showcase (Cid's Crowbar, Black Rose / Shinuchi, and Seven Shadows' signature gear)*

---

## 1. Shadow / Cid Kagenou Weapons & Artifacts (10 Items)

### ① Jet-Black Sword (`eminence_shadow:atomic_sword`)
- **Acquisition**: Dropped by Lord Shadow / Materialized via Both-Hands-Empty `Shift + Right-Click` in mid-air while wearing a full Slime Bodysuit after defeating Lord Shadow
- **Base Stats**: Attack Damage **`12.0`** ｜ Attack Speed **`2.00`** ｜ Reach **`+1.00`** ｜ Move Speed **`+5%`** ｜ Bonus Magic Hit **`+4.0` Magic DMG**
- **Passive Perks**: **`+400` Max MP & `+3.5 MP/s` Regen Resonance** / Living Gel Self-Repair in full suit *(Unified 3-Charge Dash applies globally regardless of gear)*

| Skill # | Skill Name (EN / JA) | Base MP | Cooldown | Detailed Effect & Power |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **Phantom Blade**<br/>*(ファントムブレード)* | **`10 MP`** *(9.9)* | `0.5s` (`10t`) | Fires a high-speed jet-black crescent mana wave (**`15.0` damage**, pierces up to 5 targets). |
| **2** | **Overload Barrage**<br/>*(オーバーロード連斬)* | **`40 MP`** *(39.6)* | `1.7s` (`34t`) | Unleashes a wide fan of 7 simultaneous jet-black mana blades (**`9.0 × 7` = up to `63.0` damage**). |
| **3** | **Shadow Lurker Blitz**<br/>*(陰に潜む閃撃)* | **`75 MP`** *(74.25)* | `1.9s` (`38t`) | Grants **Mist Form invulnerability (0.9s / 18t)**, teleports behind an enemy within 18m, and delivers a point-blank **`22.0`** magic strike + 3-blade fan (**`16.0 × 3`**). |
| **4** | **Slime Barrier**<br/>*(スライム防壁展開)* | **`110 MP`** *(108.9)* | `11.0s` (`220t`) | Deploys a Slime Barrier and Resistance I for **`7.0s (140 ticks)`**, **reducing all incoming damage by 50%**. |
| **5** | **Atomic Cicada Shell**<br/>*(空蝉の亜斗美吊苦)* | **`95 MP`** *(94.05)* | `2.9s` (`58t`) | Nine upward blades become nine dragons in sequence from tick 15 to tick 39. Each tracks a target and bites twice. The cast splits **`45.0`** base damage among the nine dragons and uses 45% armor penetration. |
| **6** | **I am Recovery Atomic.** | `350 MP` | `12.0s` (`240t`) | 40m sanctuary wave. Fully restores 100% HP & hunger, purges all debuffs, supplies **`+300 MP`** to allies, grants Regen II/Resist II/Speed I, cures Zombie Villagers & Possessed, and deals **`80`** (`35` to bosses) × distance falloff damage to enemies. Non-destructive. |
| **7** | **I am Atomic.** | `500 MP` | `60.0s` (`1200t`) | Five-second chant with upfront MP payment and posture lock (Sneak-priority Directional Beam, skyward Zenith, or upright Sphere). Sphere and beam deal **`200`** base damage (`48m`); Zenith clears weather for zero damage. |
| **8** | **I am the All-Range Atomic.** | `750 MP` | `60.0s` (`1200t`) | 6.5s chant omnidirectional annihilation art. Vaporizes a 60m radius (125% scale, max 127m) and deals **fixed `300` true damage** to all hostiles. |
| **9** | **Absorb into Suit**<br/>*(スライム収納)* | `0 MP` *(+10 MP refund)* | `1.0s` (`20t`) | *(Full Slime Bodysuit only)* Absorbs the *Jet-Black Sword* back into your suit and **refunds its `10.0 MP` summoning cost** (`20-tick` cooldown). |

### ② Jet-Black Slime Orb (`eminence_shadow:black_slime_orb`)
- **Acquisition**: Craft (`4× Mana-Infused Slime (2×2 grid)`) / Shadow Origin (`originGrantsStarterWeapons=true`)
- **Core Role**: A spherical pure black slime ranged weapon. Grants **`+300 Max MP` & `+2.5 MP/s`** regen resonance.

| Skill # | Skill Name (EN / JA) | Base MP | Cooldown | Detailed Effect & Power |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **Finger Slime Bow**<br/>*(指スライム弓)* | **`16 MP`** (Full **`24 MP`**) | `0.4s–0.8s` | Forms a miniature slime bow on your finger and fires a piercing slime shot (**`7.0`** tap / **`16.0`** full 14t charge). |
| **2** | **Finger Rapid Shot**<br/>*(指連射弾幕)* | **`38 MP`** | `1.6s` (`32t`) | Rapid-fires a 5-pellet burst of slime shots (**`5.0 × 5`**). |
| **3** | **Slime Tendril Lance**<br/>*(スライム触手槍)* | **`44 MP`** | `1.3s` (`26t`) | Thrusts a 12m black slime tendril lance dealing **`15.0`** damage + Slowness II (2.5s). |
| **4** | **Slime Shell**<br/>*(スライムシェル防御)* | **`85 MP`** | `9.0s` (`180t`) | Wraps the caster in a `5.0s (100t)` Slime Barrier (50% mitigation) + Resistance I + Speed I + `8t` Mist invulnerability. |
| **5** | **I am the All-Range Atomic.** | `750 MP` | `60.0s` | Unleashes **`I am the All-Range Atomic.`** (default 60m radius, **fixed `300` damage**) directly from the black slime orb (gated by `requireShadowMasteryForOrbAtomic`, default `true`). |

### ③ Archetype Shadow Blade (`eminence_shadow:archetype_slime_blade`)
- **Acquisition**: Crafting (`Nether Star` + `2× Ender Pearl` + `Jet-Black Sword` + `Super Slime Block`)
- **Base Stats**: Attack Damage **`11.5`** ｜ Attack Speed **`2.05`** ｜ Reach **`+1.00`** ｜ Move Speed **`+6%`** ｜ Bonus Magic Hit **`+3.5` (Crit `+5.5`)**
- **Passive Perk**: **`+200 Max MP & +1.8 MP/s`** resonance. Casting Skill 3 or Skill 5 within 16m of an allied 1st Seat Alpha triggers **[Atomic Unison]**, causing Alpha to follow up with a 5-hit golden slash combo (`10.0 × 5`, 35% armor-piercing)!

| Skill # | Skill Name (EN / JA) | Base MP | Cooldown | Detailed Effect & Power |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **Phantom Strike** | **`30 MP`** | `1.4s` (10t) | Grants **[Calamity Break (Zekka)] (4s)**, dashes forward, **strips all enemy Absorption & Resistance buffs, disables shields**, and deals **`15.0`** magic damage in a 6m radius. |
| **2** | **Pre-Atomic** | **`42 MP`** | `2.1s` (12t) | Fires 6 radial 45% armor-piercing violet lightning slashes (**`13.0 × 6`**) + **`10.0`** AoE damage (8.5m), Slowness VI (3s), and Weakness II (5s). |
| **3** | **I am Archetype Atomic.** | `260 MP` | `30.0s` (`600t`) | 3.5s fast chant, **zero block destruction, zero friendly fire**. Deals **fixed `150` true damage**, strips Absorption, and grants the caster **25% HP heal + Chrono Burst (15s) + 3 Auto-Parry Charges (15s) + Slime Barrier (7s: Resistance I & 50% mitigation)**. |
| **4** | **I am Catastrophe Atomic.** | `420 MP` | `36.0s` (`720t`) | 3.5s fast chant, **destroys terrain**. Deals **fixed `250` true damage** (up to 48m) + strips Absorption and inflicts **[Depravity] (8s), [Hellfire] (5s), and Boss [Posture Break] (5s)**. |
| **5** | **Apocalypse Drive** | **`72 MP`** | `2.7s` (14t) | Grants **[Calamity Break (Zekka)] (7s) + Strength I (7s)** and fires twin 45% armor-piercing cross slashes (**`20.0 × 2`**). |

### ④ John Smith's Micro Steel Threads (`micro_threads`)
- **Base Stats**: Attack **`7.5`** ｜ Speed **`2.20`** ｜ Reach **`+0.65`** ｜ Move **`+6%`** ｜ Bonus Hit **`+2.0` (Crit `+3.5`)**
- **Skill 1 (False Defensive Stance / `18 MP` / CT `0.7s`)**: 15m 3D grapple leap with `36t` fall immunity.
- **Skill 2 (Super Elite Agent / `44 MP` / CT `1.5s`)**: 1st press snares up to 10 enemies within 15m; 2nd press snaps fingers to sever them all for **`14.0`** damage (holding *Shadow's Encrypted Memo* refunds 15% MP and boosts damage to **`18.0` + 3s Stun**).
- **Skill 3 (Steel Thread Disruption Wave / `28 MP` / CT `1.0s`)**: Fires 5 thread darts (**`7.0 × 5`**, 20% armor-piercing).

### ⑤ Shadow's Encrypted Memo (`shadow_encrypted_memo`)
- Passively upgrades *Micro Steel Threads* while in hotbar/offhand. Right-click (`18 MP` / CT `7.0s`) to gain **Slime Barrier (4.5s) + 2 [Steel Thread] counter stacks (`8.0` counter DMG) + Speed I (5s)**.

### ⑥ Plain Sword (`plain_sword`)
- **Base Stats**: **Iron Tier** ｜ Attack **`6.0`** ｜ Speed **`2.00`** ｜ Reach **`+0.35`** ｜ Move **`+3%`** ｜ Bonus Hit **`+1.5` (Jump Crit `+5.0`)**
- **Skill 1 (Nameless Flash / `18 MP` / CT `0.8s`)**: Armor-piercing wave (`7.0` base DMG) ／ **Skill 2 (...An Afterimage / `44 MP` / CT `1.8s`)**: 0.7s Mist invulnerability + back-teleport strike (`8.5` base DMG).

### ⑦ Jack the Ripper's Bloodstained Cards (`jack_cards`)
- **Skill 1 (Crimson Card Flurry / `18 MP` / CT `0.6s`)**: Throws 5 cards (**`6.0 × 5`**, 20% armor-piercing) + `[Bleed] +1`.
- **Skill 2 (Blood-Mist Execution / `48 MP` / CT `2.2s`)**: 0.7s Mist invulnerability + back-teleport + `[Bleed] +2` + **`15.0 × (1 + 0.16 × Bleed)`** (triggers an extra 4.5m **`7.0 × Bleed`** blood-mist explosion at 2+ Bleed stacks).

### ⑧ Mithril Sword (`mithril_sword`)
- **Base Stats**: Attack **`6.5`** ｜ Speed **`1.70`** ｜ Reach **`+0.25`** ｜ Move **`+2%`** ｜ Bonus Hit **`+1.5` (Crit `+2.5`)** ｜ Guarantees at least **`50%` Mana Conductivity**.
- **Skill 1 (Azure-Silver Mana Slash / `20 MP` / CT `0.9s`)**: **`9.0`** wave ／ **Skill 2 (Mana Thrust Blitz / `38 MP` / CT `1.7s`)**: **`12.0`** dash strike.

### ⑨ Shadow's Trusted Crowbar (`crowbar`) & ⑩ 48 Mob-Fu Secret Arts (`mob_secret_arts`)
- **Trusted Crowbar**: Attack **`6.0`** ｜ Speed **`1.70`** ｜ Heavy knockback + 100% shield disable on hit.
- **48 Mob-Fu Secret Arts**: Skill 1 *10-Minute Near-Death Heart Stop* (`12 MP` / CT `12.0s (240t)`: `2.5s (50t)` feign death, invisibility, Resistance I, aggro drop & `20t` skill lock) ／ Skill 2 *Corkscrew Blood-Spray Evasion* (`8 MP` / CT `1.8s`: 0.7s Mist invulnerability + backward flip).

---

## 2. Seven Shadows Exclusive 3D Weapons (7 Weapons × 5–6 Skills Each)

### ① 1st Seat Alpha: Blade of Shadow (`alpha_sword`)
- **Base Stats**: Attack **`10.0`** ｜ Speed **`2.05`** ｜ Reach **`+1.10`** ｜ Move **`+8%`** ｜ Bonus Hit **`+2.5` (Crit `+4.5`)**
- **Passives**: **`+200` Max MP & `+1.8 MP/s` Regen** / Parry Counter (`14.0` AoE + `+1.5 HP` heal + `12.0` golden slash) *(exclusive rapid dash removed in favor of global Unified 3-Charge Dash)*

| # | Skill Name | MP | CT | Effect & Power |
| :-: | :--- | :-: | :-: | :--- |
| **1** | **Crescent Moon** | **`10`** | `0.6s` | Rapid-fires 4-angle cycling golden-black crescent waves (**`12.0`**) |
| **2** | **Mist Flash Step** | **`34`** | `1.8s` | 0.9s Mist invulnerability + 14m behind-the-back teleport strike (**`16.0`**) |
| **3** | **Enchanted Waltz** | **`34`** | `2.0s` | 7-blade forward fan barrage (**`9.5 × 7` = up to `66.5`**) |
| **4** | **Slime Whip Snare** | **`48`** | `2.6s` | 0.6s Mist invulnerability + 3 whip lances (**`13.5 × 3`**) + 6.5m pull vortex (**`18.0`**) |
| **5** | **Last Burnout** | `180` | `8.0s` | **[Ultimate]** 1.2s Mist invulnerability + full debuff cleanse + 18m back-teleport 9-slash combo (**`14.0 × 9`**) + **`34.0`** golden burst |

### ② 2nd Seat Beta: Jet-Black Snipe Bow (`beta_bow`)
- **Base Stats**: Durability `2,500` (Requires no physical arrows; *Infinity* enchantment reduces all MP costs by **`-35%`**) ｜ Full Draw `16t` ｜ Parry Counter (4.5m `12.0` blast + 3× `5.0` counter arrows)

| # | Firing Mode | MP *(Infinity)* | CT | Effect & Power |
| :-: | :--- | :-: | :-: | :--- |
| **1** | **Paralyze Shot** | **`12`** *(8)* / Overcharge **`26`** *(17)* | `(8t)` | Base `6.5` (speed 3.2), Pierce 2. **Hold 1.6s (32t) for Overcharged Fatality** (Base `9.0`, speed 4.2, Pierce 3, 4.2m detonation) |
| **2** | **Slash & Strike** | **`28`** *(18)* | `(12t)` | 5-arrow horizontal spread volley (Base **`5.5 × 5`**) |
| **3** | **Healing Rain** | **`36`** *(23)* | `(14t)` | Grants caster Regen I (5s) + spawns a healing sanctuary dome on impact that heals allies (`+4.0` direct / `+2.0` pulse) & extinguishes fire |
| **4** | **Silver-Mist Vault Shot** | **`30`** *(19)* | `(14t)` | Backward leap + Speed II (4s) + Silver-Mist Snipe Arrow (Base `6.5`, Pierce 2 + silver-mist detonation) |
| **5** | **Angelic Rain** | `160` *(104)* | `7.0s` | **[Ultimate]** Fires 9 Pierce-3 Overcharged arrows (Base `7.5 × 9`) + heals caster & allies within 16m for **`+6.0 HP` + Regen I (caster 7s / allies 6s) + caster Speed I (7s)** |

### ③ 3rd Seat Gamma: Odachi of Shadow (`gamma_greatsword`)
- **Base Stats**: Attack **`9.0`** ｜ Speed **`1.10`** ｜ Reach **`+0.50`** ｜ Bonus Hit **`+1.5` (Crit `+2.5`)** ｜ Passives (25% clumsy trip explosion 3.8m `4.0`/`5.0`; Parry `14.0` + `12.0` wave)

| # | Skill Name | MP | CT | Effect & Power |
| :-: | :--- | :-: | :-: | :--- |
| **1** | **Rock Blast** | **`10`** | `0.7s` | 4.5m **`11.0`** smash + Slowness II & orb (25% chance to trip into a 5.5m **`16.0`** blast) |
| **2** | **Erratic Mana Slash** | **`24`** | `1.4s` | Unleashes 3 erratic heavy mana waves (**`10.0 × 3`**) |
| **3** | **Activation** | **`42`** | `2.4s` | Restores **8% Max HP & `+25.0 MP`** to self + Strength I/Resist I/Absorb I + 6.5m **`15.0`** shockwave |
| **4** | **Assault Order** | **`78`** | `4.8s` | **[Ultimate]** 12m **`34.0`** explosion + 8 radial waves (**`12.0 × 8`**) + Resistance II & Absorption II |
| **5** | **Excess Mana Aegis** | **`34`** | `4.5s` | Erases enemy projectiles within 6m, grants Resistance I & Regen I to allies within 12m, and deals **`16.0`** impact damage |

### ④ 4th Seat Delta: Claws of Shadow (`delta_greatblade`)
- **Base Stats**: Attack **`10.5`** ｜ Speed **`1.60`** ｜ Reach **`+1.00`** ｜ Move **`+8%`** ｜ Bonus Hit **`+2.5` (Crit `+4.0` + Wither I) + Lifesteal `+0.75`/`+1.5` & `[Twin Fang] +1`** ｜ Parry (`16.0` + `+1.5 HP` + X-slash `12.0 × 2`)

| # | Skill Name | MP | CT | Effect & Power |
| :-: | :--- | :-: | :-: | :--- |
| **1** | **Shadow Rush** | **`10`** | `0.5s` | Speed I + twin crossing claw waves (**`11.0 × 2`**) |
| **2** | **Feral Beast Leap** | **`24`** | `1.3s` | Resistance I + high-speed leap slam (5.0m **`16.0`** + Wither I) |
| **3** | **Raging Twin Fangs** | **`38`** | `1.9s` | Strength I & Speed I + X-shaped execution waves (**`16.0 × 2`**, pierces 6) |
| **4** | **Destruction** | **`75`** | `4.0s` | **[Ultimate]** 6.8m **`32.0` slam + detonates `[Twin Fang]` stacks (`12.0` base × stack multiplier)** + HP heal + **`18.0 × 2`** twin waves |
| **5** | **Enhance Roar** | **`28`** | `3.5s` | Strips invisibility within 16m + 9m **`15.0`** roar + Speed II & Strength I |

### ⑤ 5th Seat Epsilon: Scythe of Shadow (`epsilon_rapier`)
- **Base Stats**: Attack **`8.5`** ｜ Speed **`2.20`** ｜ Reach **`+1.10`** ｜ Bonus Hit **`+1.5` (Crit `+2.5`)** ｜ Passives (Crit restores `+2.0 MP`; Parry restores extra `+8.0 MP` + `14.0` + 3 sonic discs `10.0 × 3`)

| # | Skill Name | MP | CT | Effect & Power |
| :-: | :--- | :-: | :-: | :--- |
| **1** | **Cresc. Presto** | **`10`** | `0.5s` | Velocity-3.5 sonic disc (**`13.0`**, pierces 6 targets) |
| **2** | **Cresc. Con Brio** | **`22`** | `1.1s` | 3 azure-silver harmonic waves (**`10.0 × 3`**) |
| **3** | **Moonlight Mana Slash** | **`38`** | `1.7s` | Resistance I & Absorption I + 7-arc moonlight symphony (**`11.0 × 7` = up to `77.0`**) |
| **4** | **Cresc. Finale** | **`68`** | `3.4s` | **[Ultimate]** 5-beam 55% armor-piercing laser (**`13.0 × 5`**) + 5.5m sonic sphere (**`28.0`**) + **`+12.0 MP` refund** |
| **5** | **99% Precision Sky-Walk** | **`28`** | `2.4s` | Aerial sky-walk leap + 5.2m **`10.0`** pulse + 3 downward sonic rings (**`12.0 × 3`**) |

### ⑥ 6th Seat Zeta: Daggers of Shadow (`zeta_dagger`)
- **Base Stats**: Attack **`7.5`** ｜ Speed **`2.40`**（Fastest） ｜ Move **`+10%`**（Fastest） ｜ Bonus Hit **`+1.5` (Crit `+2.5`; `2.25×` from behind/invisible + Poison II, Blindness & `[Twin Fang] +1`)** ｜ Parry (3s Invisibility & back-teleport `14.0` + Poison II)

| # | Skill Name | MP | CT | Effect & Power |
| :-: | :--- | :-: | :-: | :--- |
| **1** | **Shadow Fang Flurry** | **`10`** | `0.6s` | 4-target piercing phantom dart (**`9.0`**) |
| **2** | **Stealth Ambush** | **`32`** | `2.4s` | Invisibility (3s) & Speed III (4s) + 14m behind-the-back ambush (**`12.0`**) + Poison II |
| **3** | **Twin Fang Shadow Blade** | **`42`** | `2.0s` | Golden & jet-black cross slash (**`11.0 × 2`**) |
| **4** | **Shadow Dance Slash** | **`88`** | `5.5s` | **[Ultimate]** 1s Mist invulnerability & 6s Invisibility + 20m blind-spot execution (**`26.0` + `[Twin Fang]` detonation `10.0` base**) + **`12.0 × 2`** slashes |
| **5** | **Mist Poison Dispersal** | **`38`** | `3.0s` | 0.7s Mist invulnerability + backflip disengagement & 8-way poison-mist darts (**`10.0 × 8`**) |

### ⑦ 7th Seat Eta: Eta's Secret Experimental Apparatus (`eta_artifact`)
- **Base Stats**: Attack **`8.0`** ｜ Speed **`1.80`** ｜ Reach **`+1.40`** ｜ Bonus Hit **`+1.0` (Crit `+2.0` + Glowing & Weakness I)** ｜ Passives (Real-time Enemy Analysis HUD; Parry `12.0` + Levitation II + `10.0` beam)

| # | Skill Name | MP | CT | Effect & Power |
| :-: | :--- | :-: | :-: | :--- |
| **1** | **"In the way..."** | **`10`** | `0.5s` | Fires an analysis pulse beam (**`10.0`**, pierces 5 targets) |
| **2** | **"I'll try..."** | **`24`** | `1.4s` | Auto-targeting 4-laser burst (**`8.5 × 4`**) + **summons 2 Autonomous Magic Slime Drones** (`5.0`/shot, up to 4 active) |
| **3** | **Frenzy Test** | **`38`** | `2.2s` | 8.0m gravity field (**`12.0`** + Levitation I 2.25s & Slowness IV) + 6.5m gravity orb (**`13.0`**) |
| **4** | **"Disappear..."** | **`72`** | `4.2s` | **[Ultimate]** Strips all beneficial enemy buffs within 12m + **`24.0`** + Levitation I (2.75s) + fires 6 linear gravity orbs (**`10.0 × 6`**, 4m AoE, pierces 5) |
| **5** | **Ancient Artifact: Mana Seal** | **`34`** | `3.6s` | Strips invisibility within 14m + commands all drones to fire synchronized lasers (`5.5`/shot) + 2 high-output beams (**`13.0 × 2`**) + **`+10.0 MP` recovery** |
| **6** | **Slime Eruption: Falling Blades** | **`44`** | `2.3s` | 0.9s Mist invulnerability + spreads a ground slime pool beneath the target, erupts **6 rising slime swords (`10.0` + upward launch)**, then drops **6 falling blades from overhead (`12.0`, 28% armor-piercing)** |

---

## 3. Three Heroes, Legends, Kagemasu, Numbers & Cult Executive Weapons (12 Weapons)

| Weapon Name & ID | Attack | Speed | Reach / Move | Bonus Hit (Crit) | Skill 1 (MP / CT / Effect) | Skill 2 (MP / CT / Effect) |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **Hero's Sword (Olivier)**<br/>`holy_sword_olivier` | `9.5` | `1.95` | `+0.85` / `+5%` | `+2.5`<br/>(`+4.5` + Hellfire) | **Holy Blade Overdrive** (**`28`**/`1.0s`)<br/>`[Calamity]`(4s) + 3 waves (`12.0×3`) + `10.0` & `[Hellfire]`(5s) | **Progenitor Paladin: Hellfire Release** (**`64`**/`7.0s (140t)`)<br/>Barrier(4s) + **2 Auto-Parry(9s)** + `[Calamity]`(4s) + 8m `15.0` & `[Hellfire]`(6s) |
| **Wedge of Ego (Freya)**<br/>`freya_wedge_blade` | `10.0` | `1.80` | `+0.95` / `+4%` | `+2.8`<br/>(`+4.8` + Calamity) | **Break Assault** (**`28`**/`1.0s`)<br/>Dash wedge slash (`12.0`) + shield break, `10.0` & Weakness II | **Calamity Break Release** (**`66`**/`2.1s`)<br/>**`[Calamity Break]`(5s)** + 6 radial waves (`12.0×6`) + 7m `14.0` & shield break |
| **Ancient Holy Staff (Lili)**<br/>`lili_holy_staff` | `8.0` | `1.95` | `+0.85` / `+5%` | `+2.0`<br/>(`+3.5` + Heal 0.75) | **Saint's Prayer** (**`30`**/`1.2s`)<br/>14m allies: **10% Max HP heal (min 3.0) + cleanses up to 8 debuffs + Absorption I (6s)** | **Salvation Holy Light** (**`56`**/`1.8s`)<br/>4 holy beams (`11.0×4`) + grants 14m allies **Strength I & Speed I (6s)** |
| **Calamity Witch's Scythe (Aurora)**<br/>`calamity_witch_scythe` | `10.5` | `2.05` | `+1.00` / `+6%` | `+3.5×Bleed` (crit `+5.5×Bleed` and Magic Inhibition) | **Crimson Lance Assault** (**48 MP** / 2.6s)<br/>A crimson orb fires five curving homing jets. Each has **`6.0`** base damage (`0.70×` vs PvP players), respects armor with 24% armor penetration, and applies +1 Bleed & Magic Inhibition. | **Fragment of Calamity: Dark Scythe** (**84 MP** / 3.5s)<br/>Three shadow slashes at **`15.0`** base damage and two blood cross-slashes at **`15.75`**. A 6.5-block pulse adds **`15.0`** base damage, +2 Bleed and Magic Inhibition. |
| **Crimson Queen's Scythe (Elisabeth)**<br/>`crimson_queen_blade` | `10.0` | `1.95` | `+0.85` / `+5%` | `+2.5×Bleed` (crit `+4.5×Bleed` and 0.75 HP heal) | **Blood Downpour** (**40 MP** / 2.0s)<br/>Five airborne blood pools launch homing lances. Each has **`6.5`** base damage (`0.70×` vs PvP players) and 26% armor penetration. Applies +2 Bleed and heals the caster for 1.5 HP when targets are found. | **Blood Twin Shadows** (**80 MP** / 3.4s)<br/>Six airborne blood pools (**`7.5`** lance, 30% pierce) and three blood slashes (**`11.0×2 + 12.1`**), 42–46% slash pierce. Grants 0.9s mist form, +3 Bleed, Magic Inhibition, and 2.5 HP heal. |
| **Spirit Fox Iron Fan (Yukime)**<br/>`yukime_iron_fan` | **`7.5`** *(Diamond)* | `1.95` | `+0.75` / `+6%` | `+2.2`<br/>(`+4.0` + Depravity) | **Snow Fox Fan Dance** (**`24`**/`0.9s`)<br/>3 golden winds (`11.0×3`) + Speed II (5s) | **Golden Nine-Tails: Dance of Depravity** (**`60`**/`2.0s`)<br/>9-fan barrage (`9.0×9`) + 7m `10.0` & **`[Depravity]` (7s)** |
| **War Goddess's Greatsword (Beatrix)**<br/>`beatrix_greatsword` | `10.0` | `1.85` | `+1.00` / `+5%` | `+2.8` (`+4.5`) | **Weeping Heavens** (**`28`**/`1.0s`)<br/>3 slashes (`12.0×3`) + Weakness II (6s) | **Godspeed Flash** (**`64`**/`2.0s`)<br/>14m back-teleport + 50% armor-piercing 3-slash combo (`13.0×3`) + knockback |
| **Annerose's Sword**<br/>`annerose_sword` | `8.5` | `2.15` | `+0.85` / `+6%` | `+2.2` (`+4.0`) | **Seven Blades: Thunder Thrust** (**`24`**/`0.9s`)<br/>Speed II (5s) + 45% armor-piercing twin thrust (`11.0×2`) | **Azure Sky Soar** (**`58`**/`1.8s`)<br/>Sky leap + **dispels up to 5 enemy buffs** (`10.0`) + 52% armor-piercing slash (`14.0`) |
| **Demon Sword: Bloodfang (Fenrir)**<br/>`fenrir_katana` | `9.5` | `2.05` | `+1.55` / `+6%` | `+2.4×Bleed` (crit `+4.2×Bleed` + Flame) | **Utsusemi Bloodfang** (**38 MP** / 1.7s)<br/>Unleashes a fiery crimson odachi sweep (`5.0`) alongside 5 homing blades (`5.5` each, 36% armor penetration). | **Bloodfang Crimson Cataclysm** (**76 MP** / 3.2s)<br/>Unleashes the true crimson flame of Bloodfang as a sweeping 5-wave odachi storm (42% armor penetration). |
| **Sanctuary Magic Staff (Nelson)**<br/>`sanctuary_staff` | `8.0` | `1.85` | `+0.90` / `+4%` | `+2.2`<br/>(`+3.8` + Inhibit) | **Sanctuary Mana Drain** (**`28`**/`1.1s`)<br/>8m `8.0` + `[Inhibition]` & **absorbs `15 + (5 × hits)` [up to `35`] MP** | **Remnants of the Hero** (**`64`**/`2.0s`)<br/>6 radial orbs (`11.0×6`) + 7m `12.0` & `[Inhibition]` (6s) |
| **Numbers Standard Slime Sword**<br/>`numbers_slime_sword` | `8.5` | `2.05` | `+0.85` / `+5%` | `+2.4` (`+4.0`) | **Jet-Black Triple Slash** (**`24`**/`0.9s`)<br/>3 jet-black waves (`11.0×3`) | **Sword of Judgment** (**`58`**/`1.8s`)<br/>Strength I (5s) + 5 judgment waves (`13.0×5` = `65.0`) |
| **Lambda's Black Whip**<br/>`lambda_whip` | `9.0` | `2.15` | `+1.85` / `+5%` | `+2.5×Bleed` (crit `+4.5×Bleed` + Blind/Weak) | **Battle Command** (**`26`**/`1.0s`)<br/>Pulling whip spear (`11.0`, 38% pierce) + 4.6m `9.0`, +2 Bleed, Blind/Weak + 12m ally 2 HP heal & Strength I | **Raging Whip** (**`62`**/`2.0s`)<br/>3 slashes (`12.0×3`) + twin pulling spears (`10.0×2`) + 7.5m `11.0`, +3 Bleed, Depravity, Blind + 14m ally 10% heal (min 3.0), Strength I, Speed I & Absorption I |

---

## 4. Mitsugoshi Rations, Rescue Gear, Guide Book, Legion Seals & Slime Gadgets (12 Items)

Includes `alwaysEdible` Mitsugoshi foods plus Origin selection, the enhanced Chronicle hub, Shadow Roster & Sparring management artifacts, Possessed rescue tools, core slime material, and utility/bounce gear:

| Item Name & ID | Category | Effects & Usage |
| :--- | :---: | :--- |
| **Mitsugoshi Special Chocolate** (`mitsugoshi_chocolate`) | Consumable | **`+60.0 MP`** instant recovery (Hunger `5` / `0.8`) + Speed I (10s) & Regen I (5s) |
| **Mitsugoshi Roasted Blend Coffee** (`mitsugoshi_coffee`) | Consumable | **`+90.0 MP`** instant recovery (Hunger `4` / `0.6`) + Haste I (15s) & Night Vision (20s) |
| **Origin Selection Grimoire** (`origin_selector`) | Origin UI | Granted on first join by default and also craftable. Right-click to open the selection screen. Initial pick awards 4-piece Character Attire (and signature weapon(s) only when `originGrantsStarterWeapons = true`, default `false`); subsequent Survival uses switch Origin & re-attune attire safely without duplicating gear. |
| **Shadow Garden Chronicle** (`shadow_chronicle`) | Hub & Guide | Granted on first world join (`starterGuideBook`, craftable via **Book + Coal**). Includes 6 tabs: Quick Start, Controls, Mana & Arts, Key Gear, Bosses/Rules, and **`06 Settings`** (Origin switcher without item duplication, Control Mode toggle, 5-position HUD preview) plus a persistent **Official Wiki** link button. |
| **Shadow Summon Seal** (`shadow_summon_seal`) | Squad Tool | `Right-Click` an owned Seven Shadows companion or Numbers operative to store them in your shadow roster; `Use` opens the **Shadow Storage Roster GUI** (`N` key shortcut); `Shift + Use` deploys or recalls your entire squad! |
| **Shadow Sparring Baton** (`sparring_baton`) | Sparring Tool | `Right-Click` an owned companion to open **Training Sparring Setup** (3m / 5m / Unlimited, Phase 1 / Awakened, Non-Lethal safety); left-click, right-click a sparring partner, or use in air to halt any active sparring match immediately. |
| **Cult Distress Seal** (`possessed_signal`) | Encounter Seal | `Right-Click` to summon a nearby Demon Possessed (a harmless, non-aggressive lump of flesh); hold `Right-Click` on her for 5 seconds to cure her. |
| **Mana-Infused Slime** (`mana_infused_slime`) | Core Material | High-purity slime made by holding `Right-Click` on a plain Slime Ball for 3 seconds (also a reward for curing Demon Possessed). Crafts into the Jet-Black Slime Orb (2×2), Slime Bodysuits & gadgets. |
| **Slime Multitool** (`slime_multitool`) | Utility Tool | Combines Pickaxe, Axe, Shovel & Hoe; auto-morphs on block use/mining or cycle manually with `Shift + Right-Click` in the air. |
| **Slime Dart** (`slime_dart`) | Gadget | `Right-Click` to throw—ricochets off `Super Slime Blocks` and triggers Target Blocks (outputs score), bells & buttons! |
| **Super Slime Block** (`super_slime_block`) | Utility Block | High-bounce launchpad (default `2.2×` bounce, negates fall damage & ricochets Slime Darts). |
| **Skill Tuning Table** (`skill_tuning_table`) | Utility Block | Base & guild-house resonance tuning workstation block. |

---

[⬅ Prev: 04. Ultimate Art "I am Atomic."](04-I-Am-Atomic-EN.md) ｜ [🏠 English Wiki Home](Home.md) ｜ [🇯🇵 日本語版はこちら](05-Weapons-and-Artifacts.md) ｜ [Next: 06. All 26 Bosses, World Mobs & Allies ➔](06-Bosses-and-Companions-EN.md)
