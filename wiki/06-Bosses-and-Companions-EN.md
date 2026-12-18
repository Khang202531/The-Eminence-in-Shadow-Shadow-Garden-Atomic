# 06. All 26 Bosses, World Mobs & Shadow Garden Covenant (Allies)

🌐 **Language / 言語切替**: **[🇯🇵 日本語版はこちら](06-Bosses-and-Companions.md)** ｜ **🇺🇸 English (Current)**

[⬅ Prev: 05. Weapons, Artifacts & Gadgets](05-Weapons-and-Artifacts-EN.md) ｜ [🏠 English Wiki Home](Home.md) ｜ [Next: 07. All 66 Crafting Recipes ➔](07-Crafting-Recipes-EN.md)

---

## 1. Shared Boss Specifications & Immunities (`v1.0.6` Dedicated 3D Models & Glow Maps)

All 26 bosses are summoned 6 blocks in front of the player by `Right-Clicking` their corresponding **Resonator** item (all 26 creative Spawn Eggs are also included).
In addition to Lord Shadow, the Seven Shadows, and John Smith, **all 17 Kagemasu & Anime characters (including Aurora, the 36-part 9×4-joint Golden Nine-Tailed Kitsune Yukime, and 256×256 Ultra-HD Elisabeth & Olivier) feature dedicated 3D attire models (`AbstractAttireModel`) and full-bright emissive glow textures (`*_attire_glow.png`)**. All 26+ NPCs, bosses, and companions also animate through `AnimatedCombatPlayerModel` with archetype-authentic ready stances, skill choreography, Posture Break staggers, and combat-reactive cloth and hair physics impulses (`ShadowCoatModel` / `AbstractAttireModel`).

- **Complete Anti-Cheese Environmental Immunity**: Immune to suffocation, drowning, fall damage, fire, lava, freezing, cactus, sweet berry bushes, and fly-into-wall kinetic damage. If a player attempts to pillar-camp or trap them in water/cobwebs, bosses use **Shadow Step (tactical teleportation)** to blink behind the player.
- **Combat Mark DoT Bypass (`eminence_shadow:combat_mark`)**: Uses a dedicated damage type so percentage-based `[Hellfire]` and stack-based `[Bleed]` DoTs deal consistent damage to all fire/magic-resistant bosses (non-lethal, leaving 1 HP for a direct finishing blow).
- **Anti-One-Shot Single-Hit Damage Cap & Exhibit Bossbar Auto-Hide**: Non-*Atomic* single hits are capped at **`20%` of a boss's Max HP (`28%` during [Posture Break])** (`bossSingleHitDamageCapRatio`). Shadow and Seven Shadows bosses also automatically hide their Boss Bar when summoned with `NoAI:1b` for showcases/exhibits (configurable via `HideBossBar` / `ShowBossBarWhenNoAI` NBT).

---

## 2. Final Showdown Boss: Lord Shadow (`eminence_shadow:shadow`)

![Lord Shadow Boss](../docs/images/screenshot_5_shadow_boss.png)
*Lord Shadow, pinnacle boss clad in the Jet-Black Coat*

- **Summoning Item**: *Jet-Black Resonator* (`shadow_resonator`)
- **Max HP**: **`400.0`** (200 Hearts) ｜ **Knockback Resistance**: `100%` ｜ **Experience**: `1,500 XP`
- **`v1.0.6` 3D Model**: Overhauled `ShadowCoatModel` (3-joint 9-panel skirt, clear hood face arch with glowing crimson eyes, 45° forehead gold diamond & glowing amethyst throat brooch, 3-stage giant wing collar, 2-stage slime wings & full-bright emissive pass)
- **Guaranteed Drops**: **`1× Jet-Black Sword`**, **`1× Slime Bodysuit Coat`**, `1× Netherite Ingot`, `1× Emerald Block`, `1× Golden Apple` + **Permanently Unlocks Empty-Hand "Jet-Black Sword" Materialization Mastery**

### 2.1 Four-Phase Awakening Table (Phase 0 – Phase 3)

> **Vanilla-Aligned Endgame Standard**: Starting in `v1.1.1`, Lord Shadow is tuned around **`400.0 HP`**—standing alongside Minecraft's Wither (300 HP) and Warden (500 HP)—so all bosses, field mobs, and weapon skills integrate cleanly with vanilla progression (adjustable for modded environments via `bossHealthMultiplier` and `bossPowerMultiplier`).

| Phase (Boss Bar Tag) | HP Threshold | Equipped Weapon | Armor (Toughness) | Melee Attack | Move Speed | Mana Slash Power | Physical / Magic Damage Taken | Hardening Immunity Threshold | Afterimage Evade / Arrow Slice |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Phase 0: `[Holding Back]`**<br/>*(手加減)* | `100% – 80%` | Trusted Crowbar | `6.0`<br/>(`2.0`) | `7.0` | `0.36` | `8.0` | Phys `1.00×`<br/>Magic `1.00×` | `0.0` (None) | Evade `14%`<br/>Slice `30%` |
| **Phase 1: `[Serious]`**<br/>*(本気)* | `<= 80%`<br/>(320 HP) | Jet-Black Sword | `12.0`<br/>(`4.0`) | `12.0` | `0.40` | `11.0` | Phys `0.90×`<br/>Magic `0.72×` | **Ignores `< 2.0`** | Evade `18%`<br/>Slice `50%` |
| **Phase 2: `[Hardened]`**<br/>*(硬化・黒鉄)* | `<= 55%`<br/>(220 HP) | Jet-Black Sword<br/>**(Dual-Wield)** | `16.0`<br/>(`6.0`) | `16.0` | `0.44` | `15.0` | Phys `0.85×`<br/>Magic `0.62×` | **Ignores `< 3.0`** | Evade `22%`<br/>Slice `58%` |
| **Phase 3: `[Abyssal Awakening]`**<br/>*(深淵覚醒)* | `<= 25%`<br/>(100 HP) | Jet-Black Sword<br/>**(Dual-Wield)** | **`20.0`**<br/>(`8.0`) | **`20.0`** | **`0.48`** | **`18.0`** | Phys `0.80×`<br/>Magic `0.55×` | **Ignores `< 4.0`** | Evade `25%`<br/>Slice `65%` |

### 2.2 Lord Shadow's Signature Mechanics & Strategy Guide
1. **Phase 0 (Holding Back — Crowbar Martial Arts)**: Every 42 ticks, counters melee attacks with a **Crowbar Just-Parry (`10.0` damage + 2s Blindness + heavy knockback)** and unleashes a crowbar shockwave on every 3rd swing.
2. **Phase 1 (Drawing the Jet-Black Sword)**: Summons lightning and materializes the *Jet-Black Sword*. Uses flash-step teleports to unleash **3 simultaneous afterimage crescent slashes** and a pulling **Jet-Black Slime Tentacle Lance + slime needles**.
3. **Phase 2 (Dual-Wielding, Black-Iron Hardening, Sky Meteor Dive & Normal/Zenith/Recovery Atomic)**:
   - Shifts the weather to a thunderstorm and dual-wields two *Jet-Black Swords*. Executes **Sky Command: Meteor Dive** from high altitude, slamming down with a crater impact and 6-way shockwaves.
   - In Phase 2, Shadow casts **I am Atomic.** with sphere mode. In rain or thunderstorms he uses **Zenith Atomic** to clear the weather with zero damage. At or below 42% HP, he casts **I am Recovery Atomic.** once to restore 30% of his max HP.
4. **Phase 3 (Abyssal Awakening — 44m Escape-Proof Barrier Dome & All-Range Atomic)**:
   - Encases the battlefield in an **inescapable 44m violet-black barrier dome**! Attempting to leave teleports you back inside, **Ender Pearls thrown toward the boundary are shot down mid-air, and Elytra flight is forcibly disabled**.
   - Inside this arena, chants **`I am the All-Range Atomic.`** (with shield disable and MP drain shock).
5. **🎯 How to Defeat Lord Shadow**:
   - **Land a `Just-Guard Parry` against Shadow's melee strikes, tentacle lances, or mana slashes to trigger [Posture Break (3.0s)], reducing his Armor by `-8.0`, disabling his Black-Iron immunity threshold, halving his hardening mitigation, multiplying damage taken by `1.45×`, and locking out his afterimage evasion!**
   - To survive his *I am Atomic* detonation: **① Time a Just-Guard Parry right at detonation (grants 24 ticks of invulnerability)**, **② Use a Mist Form invulnerability skill**, or **③ Activate Slime Barrier (50% mitigation) while wearing the full 99% Slime Bodysuit**!

---

## 3. The Seven Shadows (All 7 Bosses) Stats & Strategy Guide

Defeating each member of the Seven Shadows drops **their exclusive 3D weapon (`1×`)**, `1× Diamond (+)`, `2× Mana-Infused Slime`, `3× Amethyst Shard (+)`, and `1× Golden Apple` (bosses with `>= 250 Max HP` also drop `1× Netherite Scrap`), while advancing your **Shadow Garden Ranking (Rank: `+3%` Attack/Skill damage per rank [up to `+24%`], `+1.5%` Slime Mitigation per rank [up to `+12%`], `+50 Max MP` [up to `+400`] & `+0.6 MP/s` [up to `+4.8/s`] per rank)**.

| Seat & Name (ID) | Recommended Order | Max HP | Attack | Armor (Tough) | Move Speed | Arrow Deflect | Slime Mitigation | Awaken HP | Signature Mechanics, Tag Synergies & Weakness (Counter Strategy) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **7th Seat Eta**<br/>`eta` | **Step 1**<br/>(Rank 0+) | **`155`** | **`7.0`** | `6.0`<br/>(`2.0`) | `0.27` | `12%` | `15%` | `<= 60%`<br/>(93 HP) | **[Gravity Analysis, Autonomous Drones & Slime Eruption]** Deploys destructible *Magic Slime Drones (14 HP / 5.0 DMG)*, erupts ground-to-air Slime Swords, and unleashes **Mana Jamming Fields (`[Depravity]` + `[Magic Inhibition]` + full buff wipe when awakened)**.<br/>💡 **Counter**: Watch for spreading ground slime, sweep her drones with AoE slashes, and pressure her in close quarters. |
| **3rd Seat Gamma**<br/>`gamma` | **Step 2**<br/>(Rank 1+) | **`185`** | **`8.5`** | `8.0`<br/>(`2.0`) | `0.25` | **`0%`** | `22%`<br/>*(8% tripped)* | `<= 55%`<br/>(102 HP) | **[Overwhelming Mana & Clumsy Trip]** Periodically deploys Absorption & projectile-erasing barriers. Clumsy swings cause her to trip and fall, triggering a **surrounding mana explosion**!<br/>💡 **Counter**: Ranged attacks never get deflected (`0%`). **Right after tripping, Gamma enters a `[Tripped!]` state where her mitigation drops from 22% → 8%** and her barriers lock out—punish immediately! |
| **2nd Seat Beta**<br/>`beta` | **Step 3**<br/>(Rank 2+) | **`175`** | **`8.0`** | `7.0`<br/>(`2.0`) | `0.37` | `18%` | `16%` | `<= 60%`<br/>(105 HP) | **[Tactical Sniping & Lock-On]** Vaults away with silver-mist blasts when approached and heals with Healing Rain. Every 3rd shot triggers `[Target Locked]` rapid fire.<br/>💡 **Counter**: **`10 ticks (0.5s)` before firing, a red laser sight and audio cue appear**—press `X` Key to Just-Guard Parry and reflect her snipe arrow right back at her!<br/>🤝 **Synergy**: Triggers **[Rival Concerto]** with Epsilon. |
| **5th Seat Epsilon**<br/>`epsilon` | **Step 4**<br/>(Rank 3+) | **`210`** | **`9.0`** | `8.0`<br/>(`2.0`) | `0.38` | `28%` | `20%` | `<= 58%`<br/>(122 HP) | **[Sky-Walk & 99% Compressed Sonic Blades]** Glides mid-air (`[Aerial Control]`) in circular orbits while firing 35% armor-piercing sonic discs and 7-arc Moonlight Symphonies.<br/>💡 **Counter**: Breaking her posture with a parry **immediately shatters her feather-glide, scattering slime pads with a unique voice line and knocking her to the ground**! |
| **6th Seat Zeta**<br/>`zeta` | **Step 5**<br/>(Rank 4+) | **`260`** | **`10.5`** | `9.0`<br/>(`3.0`) | `0.44` | `25%` | `18%` | `<= 55%`<br/>(143 HP) | **[Complete Stealth & Blind-Spot Ambush]** Erases footsteps and particles while invisible to deliver a **2.0× backstab (35% armor-piercing when awakened)**.<br/>💡 **Counter**: **`8 ticks (0.4s)` before her ambush lands, a chime sound and crimson eye glint trigger behind you**—press `X` Key on the audio cue to parry her out of stealth! |
| **4th Seat Delta**<br/>`delta` | **Step 6**<br/>(Rank 5+) | **`270`** | **`11.5`** | `10.0`<br/>(`3.0`) | **`0.45`** | `12%` | `18%` | `<= 60%`<br/>(162 HP) | **[Crimson Wolf Frenzy, MP Shred & Lifesteal]** Sniffs out and cancels player invisibility, heals `+2.0–3.5 HP` on hit, and **shreds `-12 to -15 MP` per hit**!<br/>🤝 **Synergy**: Shares **[Twin Fang Stamp]** stacks with Zeta.<br/>💡 **Counter**: Parry her linear feral leaps and claw combos to inflict Posture Break. |
| **1st Seat Alpha**<br/>`alpha` | **Step 7**<br/>(Rank 6+) | **`310`** | **`11.0`** | **`12.0`**<br/>(`4.0`) | `0.42` | **`35%`** | **`25%`** | `<= 55%`<br/>(170 HP) | **[Leader of the Seven Shadows, Tri-Form & Imitation Atomic]** Morphs her slime weapon between 3 forms on every strike and casts **Imitation Art: `I am Atomic!`** below 35% HP!<br/>💡 **Counter**: Time your Just-Guard Parry right as she materializes from Mist Form to attack. |

---

## 4. Super Elite Agent "John Smith" (`eminence_shadow:john_smith`)

- **Summoning Item**: *John Smith's Forged Contract* (`john_smith_resonator`)
- **Base Stats**: Max HP **`340.0`** ｜ Attack **`12.0`** ｜ Armor **`11.0`** (Toughness `4.0`) ｜ Move Speed **`0.42`**
- **Arrow Deflect**: `45%` (**`65%`** after mask break) ｜ **Slime Mitigation**: `35%` (**`45%`** after mask break)
- **Guaranteed Drops**: **`1× John Smith's Micro Steel Threads`** + **`1× Shadow's Encrypted Memo (SS+ Artifact)`**
- **Signature Mechanics & Canon Synergies**:
  1. **[Steel Thread Counter Stance]**: Wraps himself in `[Steel Thread]` stacks (up to 3), intercepting melee attackers with a **3-second (60t) full stun snare + counter damage** (bypassed by Alpha during Mist Form).
  2. **[Mana Disruption Wave (-85% MP Regen)]**: Unleashes an 8-way thread wave (10m) that suppresses player MP regeneration by **`-85%` for `6.0 seconds (120 ticks)`**.
  3. **[Timed Wire Cage (Ten Steel Threads)]**: Collapses for burst damage + Slowness (**deals `1.35×` bonus damage and heavy snare against Therianthropes [Delta, Lili, Yukime, Fenrir]**, with canon dialogue against Delta).
  4. **[Mask Shattered]**: Below `50%` HP or when struck by **Alpha**, his mask shatters off his 3D model and he enters high-evasion serious mode.
  5. **[Yukime Co-Op Synergy]**: Fighting within 18m of an allied Yukime grants both of them permanent **Strength I & Speed I**.

---

## 5. Kagemasu Heroes, Three Heroes, Numbers & Cult Executives (All 17 Bosses)

All 17 characters below feature **dedicated 3D attire models (`*_attire.png`) and full-bright emissive glow layers (`*_attire_glow.png`)**.

| Category | Boss Name & ID | Max HP | Attack | Armor | Speed | Deflect / Mitigation | Weapon Drop | Recruitable | Signature Mechanics & 3D Model Highlights |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: | :--- |
| **Cid Persona** | **Mundane Mann (Jimina)**<br/>`jimina_seinen` | **`275`** | **`10.0`** | `8.0` | `0.30` | Deflect `22%`<br/>Mitig `15%` | *Plain Sword* | **Yes** | Roleplays a weak mob in Phase 1; **below 50% HP releases his limiter** and unleashes behind-the-back 3-slash teleports! (3D cape & scarf attire model) |
| **Cid Persona** | **Jack the Ripper**<br/>`jack_ripper` | **`305`** | **`11.5`** | `9.0` | `0.46` | Deflect `32%`<br/>Mitig `22%` | *Bloodstained Cards* | **Yes** | Dual-wields cards and crowbar; Mist backstabs + `[Bleed]` + **18-tick delayed execution card bombs**. (3D jester mask, top hat & tailcoat model) |
| **Numbers** | **No. 559 Victoria**<br/>`victoria` | **`225`** | `9.5` | `9.0` | `0.42` | Deflect `30%`<br/>Mitig `22%` | *Standard Slime Sword* | **Yes** | **[Zealous Devotion]** Fighting near Lord Shadow, John Smith, or a full-suit player boosts her **Attack & Speed**! (3D saint veil & gold-trimmed slime vestments) |
| **Numbers** | **Drill Instructor Lambda (No. 11)**<br/>`lambda` | **`195`** | **`8.5`** | `8.0` | `0.40` | Deflect `28%`<br/>Mitig `20%` | *Lambda's Black Whip* | **Yes** | **[Instructor's Command]** Commander buffer granting nearby allies **permanent Strength & Speed**. (3D officer cap & gold-epaulette coat) |
| **Numbers** | **No. 13 Nu**<br/>`nu` | **`180`** | **`8.0`** | `7.0` | `0.42` | Deflect `25%`<br/>Mitig `18%` | *Standard Slime Sword* | **Yes** | **[Master of Disguise]** Her ultimate **strips enemy beneficial buffs** while cleansing ally debuffs. (Dual-form 3D combat slime suit & Mitsugoshi attire) |
| **Lawless City** | **Golden Nine-Tailed Yukime**<br/>`yukime` | `245` | `9.5` | `9.0` | `0.44` | Deflect `28%`<br/>Mitig `20%` | *Spirit Fox Iron Fan* | **Yes** | **[36-Part (9 Tails × 4 Segments) 3D Nine-Tails Model]** 9 golden tails wave with independent physics! Unleashes 9-fan barrages & **`[Depravity]`**. |
| **Lawless City** | **Crimson Blood Queen Elisabeth**<br/>`elisabeth` | **`325`** | `11.5` | `11.0` | `0.43` | Deflect `35%`<br/>Mitig `28%` | *Crimson Queen's Scythe* | **Yes** | Enters mist form for her ultimate and creates blood pools that launch homing lances. Applies Bleed & Magic Inhibition and follows with crossing blood slashes. (Crimson hair, dark bows, rose-lace burgundy lolita gown & blood wings) |
| **Ancient Legend** | **Calamity Witch Aurora**<br/>`aurora` | **`340`** | `12.5` | `12.5` | `0.45` | Deflect `36%`<br/>Mitig `30%` | *Calamity Witch's Scythe* | **Yes** | Fires homing jets from a crimson mana orb. Her ultimate applies Bleed, Magic Inhibition and Poison, adding crossing scythe waves when awakened. (Plum hair veiling left violet eye, emerald pendant, sage-ruffled dark gown) |
| **Three Heroes** | **First Paladin Olivier**<br/>`olivier` | `310` | `11.5` | `12.0` | `0.42` | Deflect `38%`<br/>Mitig `25%` | *Hero's Sword* | **Yes** | **[256×256 Canon Valkyrie Steel-Blue/Gold Armor, Cheek Guards & Turquoise Forehead Emblem]** Paladin parry counter (`18.0` azure counter) & awakened `[Hellfire]` 7-wave overdrive. |
| **Three Heroes** | **Hero Freya**<br/>`freya` | `285` | `10.5` | `10.0` | `0.42` | Deflect `30%`<br/>Mitig `22%` | *Wedge of Ego* | **Yes** | Empowers herself with **`[Calamity Break]`** to deliver armor-piercing guard-crushing charges. (3D crimson plate armor & cape) |
| **Three Heroes** | **Saint Lili**<br/>`lili` | `235` | `9.0` | `8.5` | `0.43` | Deflect `28%`<br/>Mitig `20%` | *Ancient Holy Staff* | **Yes** | Heals allies within 14m for **10% Max HP + cleanses debuffs + grants Absorption**. (3D beast ears, saint veil & white-gold vestments) |
| **Sword Saint** | **War Goddess Beatrix**<br/>`beatrix` | **`295`** | `10.5` | `10.5` | `0.45` | Deflect **`38%`**<br/>Mitig `22%` | *War Goddess's Greatsword* | **Yes** | Highest arrow deflection rate (`38%`) + godspeed behind-the-back 3-slash combo. (3D elf ears, silver tiara & sword-saint tunic) |
| **Sword Saint** | **Wandering Blademaster Annerose**<br/>`annerose` | **`205`** | `9.0` | `8.5` | `0.44` | Deflect `32%`<br/>Mitig `18%` | *Annerose's Sword* | **Yes** | *Azure Sky Soar* **dispels up to 5 beneficial buffs from her target at once**. (3D bandana & azure traveler jacket) |
| **Heroine** | **Claire Kagenou**<br/>`claire` | **`165`** | **`7.5`** | `8.0` | `0.42` | Deflect `22%`<br/>Mitig `18%` | P1: *Mithril Sword*<br/>P2: *Witch's Scythe* | **Yes** | Misfires *"...I am Atomic"* below 55% HP; below 50% HP, Aurora awakens in her left arm with glowing sigils! (3D Midgar uniform) |
| **Rounds 5th Seat** | **Fenrir**<br/>`fenrir` | `295` | `11.0` | `11.0` | `0.46` | Deflect `30%`<br/>Mitig `25%` | *Demon Sword: Bloodfang* | **No** | Unleashes a fiery crimson odachi wave alongside 5 Utsusemi Bloodfang homing blades. Two area hits during his 90-tick window trigger a 100-tick Posture Break. (Ash-silver hair, snow-white fur mantle, obsidian-gold Cult coat) |
| **4th Demon King** | **Ragnarok**<br/>`ragnarok` | **`370`**<br/>*(#2 After Shadow)* | **`13.5`** | **`14.0`** | `0.36` | Deflect `15%`<br/>Mitig **`32%`** | **`1× Nether Star, 2× Super Slime Block, 2× Netherite Scrap`** | **No** | **[Demon Realm Break Armor]** Normally immune to `I am Atomic.` and takes only `0.50×` damage (50% reduction), but **a single Parry or `[Calamity Break]` hit shatters his armor for `90 ticks (4.5s)`, causing him to take a `1.80×` base multiplier!** (Obsidian chitin, bone-ash horns & fanged jaw, indigo-violet eye-orbs & blood claws) |
| **Rounds 11th Seat** | **Nelson (The Sanctuary)**<br/>`nelson` | **`175`** | **`7.5`** | `10.0` | `0.34` | Deflect `22%`<br/>Mitig `24%` | *Sanctuary Magic Staff* | **No** | **[Sanctuary Mana Drain & Hero Clones]** Drains `35.0 MP` every 2s from players below 99% conductivity and reduces non-99% damage to `0.25×`. Summons up to 2 **Hero Olivier Clones (175 HP cap)**. **99% full Slime Suit deals 100% full damage, and casting `I am Atomic.` shatters his Sanctuary mana drain!** (`+12 Mana-Infused Slime` awarded on first Sanctuary clear.) |

---

## 6. Overworld Mobs, Possessed Rescue & Race Villages

| Entity (ID) | Max HP | Attack | Spawn & Mechanics Overview |
| :--- | :---: | :---: | :--- |
| **Bandit / Bandit Archer**<br/>`bandit` / `bandit_archer` | `20` / `18` | `4.0` / `3.5` | Natural Overworld hostiles (`commonEnemiesNaturalSpawn = true`, excluding Mushroom Fields & Deep Dark). |
| **Diabolos Cult Acolyte**<br/>`cult_acolyte` | `28` | `5.0`<br/>*(Bolt `3.5`)* | Low-tier Cult mage spawning naturally (excluding Mushroom Fields & Deep Dark); casts ranged magic bolts. |
| **Demon Possessed**<br/>`possessed` | `60` | `None` | Spawns in vanilla village churches (`allowPossessedChurchSpawns = true`), abandoned race villages, dark areas (excluding Mushroom Fields & Deep Dark), or via `possessed_signal`. **Hold `Right-Click` (requires `>= 40` conductivity-scaled MP)** or cast *I am Recovery Atomic.* to cure her, earning **`Mana-Infused Slime`** and recruiting a Shadow Garden Member (unique members `664/665/Omega/Chi/Pi` never clone nearby duplicates and fall back cleanly to `STANDARD`). |
| **Shadow Garden Members & Villagers**<br/>`shadow_garden_member` / 3 Race Villagers | `36–68` | `4.0–10.0` | Beastkin (`beastkin_villager`), Elf (`elf_villager`), and Human (`human_villager`) villagers inhabit randomly generated race villages (including abandoned ruins with safe plaza spawn offsets and clean orientation). Purified members spawn as Standard, 665, 664, or rare Numbers **Chi / Omega / Pi** without duplicate unique cloning! All 17 Kagemasu/Hero bosses are also differentiated into `RANGED_CASTER`, `COUNTER_GUARDIAN`, and `MELEE_RUSHER` AI styles with `>= 14t` telegraphed ultimates. |

---

## 7. Shadow Garden Covenant (Recruitment, AI Tactics, Sparring & Unison)

Out of all 26 bosses, **22 characters** (every character except the hostile Cult Executives and Lord Shadow himself) can be recruited as AI companions (controlled by `allowCompanionRecruitment` and `maxCompanionsPerPlayer = 3`).

<details>
<summary>⚠ Spoiler Warning: Non-Recruitable Bosses (Click to expand)</summary>

- Excluded from recruitment (4 bosses): the 3 Cult of Diablos Executives (**Fenrir**, **Ragnarok**, **Nelson**) and **Lord Shadow** himself.

</details>

1. **How to Recruit**:
   - Wear the full 4-piece Slime Bodysuit and **`Right-Click`** a boss you have previously defeated (or weakened below **`15%` HP** during combat).
   - Or wear the full Slime Bodysuit and **`Shift + Right-Click` with a defeated boss's Resonator** to summon them directly as an allied companion.
2. **Tactical AI Mode Cycling** (`Right-Click` ally above `92%` HP):
   - 🟢 **Follow & Guard**: Follows at 6.5m and safely teleports if more than 26m away.
   - 🔴 **Aggressive Hunt**: Actively seeks out and engages hostile mobs and modded bosses within a 28m radius.
   - 🟡 **Hold Position**: Saves their anchor coordinates in NBT and defends a 12–14m perimeter without teleporting after you.
3. **Mana Supply Healing** (`Right-Click` ally below `92%` HP): Holding any mod item transfers `20 MP` to **instantly heal 25% of the companion's Max HP (minimum `20 HP`)**.
4. **Improved Friendly Sparring (`SparringSetupScreen` & `sparring_baton`)**:
   - Right-Clicking an owned companion with the **Shadow Sparring Baton** opens the **Sparring Setup Screen** (empty-hand `Shift + Right-Click` no longer opens sparring by accident):
     - **Timer Presets**: **3 Min** (`3,600t`), **5 Min** (`6,000t`), or **Unlimited** (live timer displayed on the Bossbar as `[Sparring MM:SS]`).
     - **Intensity**: **Phase 1 (Standard)** or **Awakened (Serious)**.
     - **Non-Lethal Safety Guard** (`sparringDefaultNonLethal = true`): Keeps your `ownerUUID` bound safely and automatically ends the duel safely at `1.0 HP` against any otherwise-lethal blow!
   - **Baton Control**: Use the **Shadow Sparring Baton** (hit, Right-Click partner, or use in air) to stop a duel cleanly at any time, or walk out of the 72-block arena for 5 seconds (`OUT_OF_RANGE`).
5. **Shadow NPC Storage & Squad Summoning (`ShadowStorageScreen` & `shadow_summon_seal`)**:
   - Use the **Shadow Summon Seal** (`Right-Click` ally or **Store Nearby**) to store purified **Shadow Garden Numbers** operatives and owned Seven Shadows/Kagemasu companions inside your shadow (`PlayerMana` NBT — persists across death and dimensions; default max `12` stored / respects both `maxSimultaneousSummonedNpcs = 5` and `maxCompanionsPerPlayer` on deployment).
   - Press **`N`** (while carrying the *Shadow Summon Seal* or having stored/active members) or use the Seal to open the **Shadow Storage Roster GUI** to **Deploy Squad** in formation around you, **Recall All**, deploy/recall individually, cycle **AI Mode** (`Guard` / `Hunt` / `Hold`), or release entries safely with **2-step confirmation**.
   - Deployed operatives gain signature combat equipment, target Ender Dragon / Warden / Monsters with **ranged `ManaBoltEntity` support** when airborne or distant, regenerate slowly while resting in shadow (`+1 HP / 100t`), and retreat into shadow on fatal defeat for recovery cooldown (`2,400 ticks` default) rather than being permanently lost. Stale duplicate entities across chunks/dimensions are automatically discarded on load.
6. **Pair Banter & Unison Combos**: Nearby paired companions engage in canon ambient banter out of combat (e.g., Alpha & Beta, Delta & Zeta), and allied Alpha links with *Archetype Shadow Blade* ultimates for **[Atomic Unison]**.

---

[⬅ Prev: 05. Weapons, Artifacts & Gadgets](05-Weapons-and-Artifacts-EN.md) ｜ [🏠 English Wiki Home](Home.md) ｜ [🇯🇵 日本語版はこちら](06-Bosses-and-Companions.md) ｜ [Next: 07. All 66 Crafting Recipes ➔](07-Crafting-Recipes-EN.md)
