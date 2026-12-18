# 02. Mana (MP), 99% Conductivity & Slime Bodysuit Specification

🌐 **Language / 言語切替**: **[🇯🇵 日本語版はこちら](02-Mana-and-Slime-Bodysuit.md)** ｜ **🇺🇸 English (Current)**

[⬅ Prev: 01. Getting Started & Controls](01-Getting-Started-and-Controls-EN.md) ｜ [🏠 English Wiki Home](Home.md) ｜ [Next: 03. Combat, Parry & Status Marks ➔](03-Combat-Parry-and-Status-Marks-EN.md)

---

## 1. Mana Conductivity & Actual MP Cost Formula

Faithfully modeling the canon lore of *The Eminence in Shadow*—where ordinary human bodies and steel weapons conduct only ~10% of mana, Mithril conducts ~50%, and Slime conducts 99%—every weapon skill's actual MP cost is dynamically scaled by your current **Mana Conductivity ($C$)**:

$$\text{Actual MP Cost} = \frac{\text{Base Skill MP Cost}}{\max(0.05,\ \text{Mana Conductivity } C)}$$

- **3-Tier Armor Conductivity & Shield Absorption Caps**:
  - **Character Attire (`character_attire_*`)**: **`+10.0%`** per piece (**`50%`** full 4-piece set, `+40 Max MP`/pc, `+0.30 MP/s`/pc, **`15%`** Mana Shield cap).
  - **Tier-1 Operative Suit (`member_slime_suit_*`)**: **`+18.75%`** per piece (**`85%`** full 4-piece set, `+80 Max MP`/pc, `+0.65 MP/s`/pc, **`30%`** Mana Shield cap).
  - **Tier-2 Slime Bodysuit (`slime_suit_*`)**: **`+22.25%`** per piece (**`99%`** full 4-piece set, `+150 Max MP`/pc, `+1.25 MP/s`/pc, default **`55%`** Mana Shield cap, configurable `0.0–1.0` via `slimeSuitMaxAbsorption`).
- **Effective Conductivity $C_{\text{eff}}$ when Holding the *Mithril Sword***:
  $$C_{\text{eff}} = \max(C_{\text{armor}},\ 0.50)$$

| Armor Tier / Pieces Equipped | Mana Conductivity $C$ | Cost Multiplier | Actual Cost of *"I am Atomic."* (Base 500 MP) | Actual Cost of Light Skills (Base 9.9 MP) |
| :---: | :---: | :---: | :---: | :---: |
| **0 Pieces (Unarmored / Normal Armor)** | **10%** (`0.1000`) | 10.00× (90% loss) | `5,000 MP` | `99 MP` |
| **1 Tier-2 Slime Suit Piece** | **32%** (`0.3225`) | ~3.10× | `1,550 MP` | `31 MP` |
| **0–1 Pieces + Mithril Sword / 4 Character Attire** | **50%** (`0.5000`) | 2.00× | `1,000 MP` | `20 MP` |
| **2 Tier-2 Slime Suit Pieces** | **55%** (`0.5450`) | ~1.83× | `917 MP` | `18 MP` |
| **3 Tier-2 Slime Suit Pieces** | **77%** (`0.7675`) | ~1.30× | `651 MP` | `13 MP` |
| **4 Tier-1 Pieces (Member Suit)** | **85%** (`0.8500`) | ~1.18× | `588 MP` | `12 MP` |
| **4 Tier-2 Pieces (Full Slime Bodysuit)** | **99%** (`0.9900`) | **1.01× (Only 1% loss)** | **`505 MP`** | **`10 MP`** |

---

## 2. Dynamic Max MP & Mana Regeneration Scaling

Your Maximum MP and natural regeneration rate (`MP/s`) scale dynamically in real time based on: **① Base Stats (`1,000 MP` / `5.0 MP/s`)**, **② Equipped Slime Bodysuit / Attire Pieces**, **③ Held Weapon Resonance**, **④ Shadow Garden Ranking ($\text{Rank} \in [0, 8]$)**, and **⑤ Active Character Origin Bonus**, scaled globally by `maxManaMultiplier` (default `1.0`). Equipment resonance and your current MP fill percentage (`%`) persist cleanly across hotbar swaps, dimension transitions, and respawn.

$$\text{Max MP} = (1,000 + \text{ArmorBonus} + \text{WeaponBonus} + 50 \times \text{Rank} + \text{OriginBonus}) \times \text{maxManaMultiplier}$$

$$\text{Base Regen (MP/s)} = 5.0 + \text{ArmorRegen} + \text{WeaponRegen} + 0.6 \times \text{Rank} + \text{OriginRegen}$$

### Weapon Resonance Bonuses ($\text{WeaponBonus}$ / $\text{WeaponRegen}$)
- **Holding *Jet-Black Sword* (`atomic_sword`) in Main Hand or Offhand**:
  - Max MP **`+400`** / Base Regeneration **`+3.5 MP/s`**
- **Holding *Jet-Black Slime Orb* (`black_slime_orb`) without *Jet-Black Sword***:
  - Max MP **`+300`** / Base Regeneration **`+2.5 MP/s`**
- **Holding Slime/Shadow-Garden Weapons (Seven Shadows weapons, *Archetype Shadow Blade*, Numbers Slime Blade, etc.)**:
  - Max MP **`+200`** / Base Regeneration **`+1.8 MP/s`** *(Non-slime early weapons such as Plain Sword and Yukime's Fan are excluded)*

### Conductivity Regeneration Amplification (Up to `+25%`)
Higher Slime Bodysuit conductivity accelerates internal mana circulation, multiplying your base regeneration rate by up to **1.25× (+25%)**:

$$\text{Effective Regen (MP/s)} = \text{Base Regen} \times \left(1.0 + 0.25 \times \frac{C - 0.10}{0.99 - 0.10}\right)$$

### State & Buff Regeneration Multipliers

| State / Buff / Debuff | Regen Multiplier | Trigger Condition |
| :--- | :---: | :--- |
| **In-Combat Tag (`combatManaRegenMultiplier`)** | **$\times 0.40$ (-60%)** | Active for **`120 ticks (6.0s)`** after taking combat damage or spending combat MP (`0.10× – 1.00×` configurable) |
| **Meditation (Staged) / Sleeping** | **$\times 1.50 \rightarrow 2.00 \rightarrow 2.75$** | Stationary sneaking while out of hit-stun and not actively charging Atomic (`×1.50` immediately → `×2.00` after 1s → `×2.75` Deep Meditation after 3s + `+8%/s` compression up to `50%`); sleeping uses `×2.00–2.75` immediately (`×1.15` extra for Shadow Origin) |
| **Mana Compression (Tier 1 / Tier 2)** | **$\times 1.15$ / $\times 1.30$** | Active while Mana Compression is `40%+` (Tier 1) or `80%+` (Tier 2 Overdrive) |
| **Chrono Burst** | **$\times 1.50$** | Active for 15 seconds (`300 ticks`) after casting *I am Archetype Atomic.* with the *Archetype Shadow Blade* |
| **Steel Thread Mana Suppression** | **$\times 0.15$ (-85%)** | Inflicted for 6 seconds (`120 ticks`) by boss John Smith's Mana Disruption Wave |
| **Mana Burnout** | **$\times 0.50$ (-50%)** | Inflicted for 3 seconds (`60 ticks`) when Mana Shield shatters from MP depletion; instantly purged on Just-Guard Parry |
| **Server Regen Multiplier (`manaRegenMultiplier`)** | **`0.1× – 5.0×`** | Global server multiplier in `eminence_shadow-common.toml` (default `1.0`) |

### Quick Reference: MP Stats by Loadout & Rank (Base without Origin Bonus)

| Player Loadout & Rank | Conductivity | Max MP | Out-of-Combat Regen | In-Combat Regen (`0.40×`) | Sneak Meditation (`×2.0`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Base State (No Suit, Unarmed, Rank 0) | `10%` | `1,000 MP` | `5.0 MP/s` | `2.0 MP/s` | `10.0 MP/s` |
| Full Slime Bodysuit Only (Unarmed, Rank 0) | `99%` | `1,600 MP` | `12.5 MP/s` | `5.0 MP/s` | `25.0 MP/s` |
| Full Suit + Seven Shadows Weapon (Rank 0) | `99%` | `1,800 MP` | `14.8 MP/s` | `5.9 MP/s` | `29.5 MP/s` |
| Full Suit + Jet-Black Sword (Rank 0) | `99%` | `2,000 MP` | `16.9 MP/s` | `6.8 MP/s` | `33.8 MP/s` |
| **Full Suit + Jet-Black Sword (Rank 8 Master)** | **`99%`** | **`2,400 MP`** | **`22.9 MP/s`** | **`9.2 MP/s`** | **`45.8 MP/s`** |

*(Plus `+50` to `+150` Max MP and `+1.0` to `+3.0 MP/s` base regen depending on your active Character Origin.)*

---

## 2.5 Mana Compression (Overdrive), Combat Circulation, Burnout & HUD Upgrades

When `enableManaCompression = true` (default), mana behaves as a reactive combat-momentum resource rather than a passive battery.

### Mana Compression (`0% – 100%`)
Casting skills (`+6%–18%`), landing charged melee hits (`+8%` / crit `+14%`), absorbing combat hits (`+8%`), executing Just-Guard Parries (`+30%` / `+40%` on Burnout purge), infusing Slimeballs (`+6%`), or holding Deep Meditation for 3+ seconds (`+8%/s` up to `50%`) builds Mana Compression. After a `5.0s` (`100-tick`) grace window without gains, compression decays at `-10%/s`.

| Compression Tier | Density Range | Skill Damage | Melee Damage | Skill MP Cost | Regen Multiplier | Shield Cost |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Tier 0 (Normal)** | `0% – 39%` | `1.00×` | `1.00×` | `1.00×` | `1.00×` | `20.0 MP / DMG` |
| **Tier 1 (Compression I)** | `40% – 79%` | **`1.10×` (+10%)** | **`1.05×` (+5%)** | **`0.90×` (-10%)** | **`1.15×` (+15%)** | `20.0 MP / DMG` |
| **Tier 2 (Overdrive II)** | `80% – 100%` | **`1.22×` (+22%)** | **`1.10×` (+10%)** | **`0.80×` (-20%)** | **`1.30×` (+30%)** | **`16.0 MP / DMG` (-20%)** |

### Charged Melee Mana Siphon & Slimeball Infusion Cost
- **Charged Melee Siphon**: Landing a melee strike (`>= 85%` attack charge, `10-tick` cooldown) while holding a mod weapon restores **`4.0 + 6.0 × C` MP** (`4.6 MP` at 10% → `9.94 MP` at 99% Slime Suit, **`1.35×` = up to `13.4 MP`** on critical strikes) and builds compression.
- **Slimeball Infusion Cost**: Completing a 3-second Slimeball charge into *Mana-Infused Slime* consumes **`20 MP`** in Survival (granting `+6%` compression).

### Mana Burnout & Parry Surge
- **Passive Environment DoT Exemption**: Passive environmental damage (fire, cactus, berry bushes, magma, drowning, starvation, freezing) no longer drains Slime Bodysuit MP.
- **Mana Burnout**: Exhausting your MP pool via Slime Suit damage absorption inflicts **Mana Burnout** for `3.0s` (`60 ticks`), halving natural regeneration (`0.50×`) and halving current compression.
- **Parry Surge**: Successfully landing a **Just-Guard Parry** during Burnout immediately purges the debuff, restores **`+35 MP`** (`+20 MP` normally), and grants **`+40%` Compression**.

### HUD Readability Upgrades
- **Skill Cost Preview & Shortfall Alert**: Highlights the selected skill's MP cost segment directly inside the MP bar (or marks the shortfall & skill card in crimson when MP is insufficient).
- **Compression Sub-Bar & Live Regen**: Adds a 2px Compression sub-bar with `40%` / `80%` tier notches, live `(+X/s)` regen readout while recovering, status chips for Compression / Meditation / Burnout, and fixed Tier-1 Operative Suit Slime conductivity display.

---

## 3. Slime Bodysuit Armor Stats & 5 Core Mechanics

![99% Slime Suit & Shadow Morph](../docs/images/screenshot_2_slime_suit.png)

### 3.1 Per-Piece Armor Parameters

Every piece of the Slime Bodysuit is **fireproof (cannot burn in lava or fire)** and supports high enchantability.

| Armor Tier | Item IDs | Armor Name | Defense (Total) | Toughness | KB Resist | Durability (H/C/L/B) | Enchantability | Cond. / Shield Cap |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Character Attire** | `character_attire_*` | Character Attire Set (16 Origins) | `2/4/3/2` (**`11`**) | `0.0` | `0.0` | `165/240/225/195` | `14` | **`50%`** / **`15%`** |
| **Tier-1 Operative Suit** | `member_slime_suit_*` | Shadow Garden Operative Set | `2/6/5/2` (**`15`**) | `0.5` | `0.0` | `242/352/330/286` | `16` | **`85%`** / **`30%`** |
| **Tier-2 Slime Bodysuit** | `slime_suit_*` | Slime Bodysuit Set | `3/8/6/3` (**`20`**) | `2.0` | `0.1`/pc | `374/544/510/442` | `20` | **`99%`** / **`55%`** *(default)* |

---

### 3.2 The 5 Special Mechanics of the Slime Bodysuit

1. **Post-Armor Mana Conversion Shield (`1.0 Damage = 20.0 MP`)**:
   - When you take damage, vanilla armor, enchantments, **Origin defensive traits, Shadow Garden Rank mitigation (up to 12%), Slime Barrier (50%), and Slime Guard (up to 60%)** are applied first; the suit then absorbs up to its cap out of that final post-armor damage at **`1.0 Damage = 20.0 MP`** (guaranteeing lower absorption caps never spend more MP than 100%; total combined offensive multipliers are capped at **`1.65×`**).
   - **Default Caps (`slimeSuitMaxAbsorption = 0.55`)**: Full **Character Attire** absorbs up to **`15%`**, full **Operative Slime Suit** absorbs up to **`30%`**, and full **Tier-2 Slime Bodysuit** absorbs up to **`55%`**, with the remainder cleanly reaching HP. *(Passive/environmental hazards—fire, cactus, magma, drowning, starvation, freezing, cramping, wither, thorns, `combat_mark`, or indirect magic DoT—do not drain Shield MP.)*
2. **Slime Gel Fall Cushioning**:
   - Wearing at least 1 piece cushions up to `min(75%, 25% + cap)` of fall damage at **`8.0 MP` per point of damage** (or 100% of fall damage for `max(10 MP, damage × 8 MP)` when `slimeSuitMaxAbsorption = 1.0`).
3. **Bio-Mana Assist & Living Gel Self-Repair**:
   - Wearing the full Tier-2 suit grants permanent **Speed I** and **flicker-free Night Vision** (Tier-1 grants Night Vision).
   - While your current MP is `50 MP` or higher, the suit repairs equipped armor durability (`3.0 MP` per point every `40 ticks` on Tier-2 / `60 ticks` on Tier-1) and held slime weapons (*Jet-Black Sword*, Seven Shadows weapons, etc.) for `1.0 MP` per point.
4. **`v1.0.6` 3D Sculpted & Emissive Shadow Longcoat Morph & Civilian Disguise (`V` Key)**:
   - Equipping all 4 pieces transforms your character into the **3D Sculpted Lord Shadow Model (`ShadowCoatModel`)** with a 256×256 texture atlas (`shadow_coat.png`) and a full-bright emissive glow layer (`shadow_coat_glow.png`).
   - **Clear Hood Face Opening & Glowing Crimson Eyes**: The sculpted hood features a transparent front arch cutout (`x=10..17, y=11..17`) and sloped golden brow trim so your character's face and Shadow's glowing crimson eyes remain clearly visible beneath the hood's shadow, crowned by a 45°-rotated 3D golden forehead diamond (`hood_crest_diamond`) and a 2-stage tapered hood tail (`hood_tail_tip` / `hood_tail_point`).
   - **3-Stage Giant Flared Wing Collar, Glowing Amethyst Brooch & 3-Joint Ribbons**: Features a 45°-rotated gold-bezel amethyst throat brooch (`throat_brooch_bezel` / `throat_brooch_gem`) that glows in the dark, 3-joint articulated hood ribbons with gold aglet tips (`hood_ribbon_top -> bot -> aglet`), and a 3-stage purple-lined wing collar swept wide to frame the face.
   - **3-Joint 9-Panel Billowing Skirt Physics & 2-Stage Slime Glider Wings**: Driven by zero-allocation travelling sine-wave physics that react to sprinting, strafing, falling, sneaking, sword swings, and Atomic chanting, all 9 lower-coat panels (including front sweeps `skirt_front_left/right`, each articulated across `_top -> _bot -> _tip` joints) and the 2-stage dorsal slime glider wings (`slime_wing -> slime_wing_outer`) billow smoothly in 3D. Also includes a 3D chevron slime chestplate, X-crossed golden waist belts, 2-stage flared bell cuffs, diamond-filigree thigh plates, and 3D V-winged knee boots.
   - Pressing **`V` (Toggle Slime Suit Exterior / Disguise)** while wearing the full suit switches your visual appearance (and first-person arms) back to your normal player skin (**Civilian Disguise**) across both singleplayer and multiplayer while keeping **99% Mana Conductivity and all shield protections 100% active** (persisting across dimension travel and respawn). Tier-2 Slime Bodysuits also seamlessly preserve your claimed non-Shadow Character Origin's 3D attire, skin morph, and unique traits.
5. **Both-Hands-Empty Sneak Right-Click "Jet-Black Sword" Materialization**:
   - Once you defeat Lord Shadow to unlock mastery, wearing the full suit with **both main hand and offhand empty** and pressing **`Shift + Right-Click`** in the air spends `10 MP` to materialize the *Jet-Black Sword* directly from your suit at any time. Skill 9 (*Absorb into Suit*) refunds `10 MP` (`20-tick` cooldown).

---

[⬅ Prev: 01. Getting Started & Controls](01-Getting-Started-and-Controls-EN.md) ｜ [🏠 English Wiki Home](Home.md) ｜ [🇯🇵 日本語版はこちら](02-Mana-and-Slime-Bodysuit.md) ｜ [Next: 03. Combat, Parry & Status Marks ➔](03-Combat-Parry-and-Status-Marks-EN.md)
