# 01. Getting Started, Controls & Progression Guide

🌐 **Language / 言語切替**: **[🇯🇵 日本語版はこちら](01-Getting-Started-and-Controls.md)** ｜ **🇺🇸 English (Current)**

[🏠 Return to English Wiki Home](Home.md) ｜ [Next Chapter: 02. Mana, 99% Conductivity & Slime Bodysuit ➔](02-Mana-and-Slime-Bodysuit-EN.md)

---

## 1. System Requirements & Installation

| Requirement | Forge Edition | NeoForge Edition (Shared `v1.1.6` Spec) |
| --- | --- | --- |
| Mod version | `1.1.6` | `1.1.6` |
| Minecraft | `1.20.1` | `1.21.1` |
| Loader | Forge `47.2.0` or later (built with `47.4.28`) | NeoForge `21.1.252` (21.1.x) |
| Java | **17** | **21** |
| Required mods | None | None |

Place the mod JAR into your `mods` folder. Use the exact same version on both client and server in multiplayer. A compatible version of JEI can optionally display crafting recipes in-game.

> **Origin Selection (`origin_selector`)**: With `starterOriginSelector = true`, you receive an **Origin Selection Grimoire** on first join. Right-click it whenever you want to browse **16 characters** with live skin portraits and weapon previews (Shadow, Seven Shadows, John Smith, Victoria, Claire, Beatrix, Yukime, Aurora, Elisabeth, Fenrir) to receive their 4-piece **Character Attire** (`50%` conductivity, `15%` MP shield cap, plus unique passive/combat traits). By default (`originGrantsStarterWeapons = false`), signature weapons are earned through boss defeats/progression; when `originGrantsStarterWeapons = true`, signature weapons are granted **only once on first claim** (`originStarterWeaponsClaimed` NBT; override with `originGrimoireAlwaysGrantsStarterKit = true` or `/mana origin grant_weapons`). Reusing the Grimoire or opening **Chronicle Chapter `06 Settings`** re-attunes carried attire safely **without duplicating items**, and upgrading to a Tier-2 Slime Bodysuit seamlessly preserves your chosen Origin!

![Origin Selection Grimoire GUI](../docs/images/screenshot_6_origin_grimoire.png)
*Origin Selection Grimoire GUI showcasing all 16 character skins and gear previews*

> **Shadow Garden Chronicle (`shadow_chronicle`)**: Automatically granted on first world entry (configurable via `starterGuideBook = true`) and craftable anytime via **Book + Coal**. Features 6 Shadow Garden-styled tabs—**Quick Start (4 Steps)**, **Controls** (with live keybind labels), **Mana & Arts**, **Key Gear**, **Bosses, Allies & Active Server Rules**, and **Chapter `06 Settings`** (safe Origin switcher, **Control Mode** toggle between `CLASSIC` & `COMBAT_HOTBAR`, and **5-position HUD Placement picker with live mini preview**) — plus a persistent **Official Wiki** footer link (`ConfirmLinkScreen`) that opens the English or Japanese Wiki automatically. Navigate with mouse, arrow keys, or `1`–`6`.

---

## 2. Complete Controls & Keybindings Reference

All custom keybindings can be rebound freely in Minecraft under **Options → Controls → Key Binds → The Eminence in Shadow**.

| Action | Default Input | Trigger Conditions & Detailed Mechanics |
| :--- | :---: | :--- |
| **Cycle Weapon Skill / Mode (Next)** | `Z` Key | Cycles the active skill or firing mode of the held mod weapon/artifact forward. The active skill name and effective MP cost are displayed on the HUD (5 configurable positions: `BOTTOM_LEFT`, `TOP_LEFT`, `TOP_RIGHT`, `BOTTOM_RIGHT`, `HOTBAR_ABOVE`). |
| **Cycle Weapon Skill / Mode (Previous)** | `Shift + Z` | Cycles the active skill or firing mode of the held mod weapon/artifact backward in reverse order. |
| **Toggle Combat Hotbar Mode** | `R` Key | Pressing `R` while holding an `ISkillWeapon` switches directly into **`COMBAT_HOTBAR`** mode (vanilla hotbar slots `1–9` become direct skill slots with mouse-wheel cycling). Press `R` again or switch away from the weapon to restore your vanilla hotbar. |
| **Ability Loadout GUI (`SkillLoadoutScreen`)** | `G` Key | Customizes your held weapon's active skills (3 Normal + 1 Ultimate in Simple Mode; up to **9 skills** freely toggled in Full Mode). |
| **Open Shadow Storage Roster** | `N` Key | Opens the **Shadow Storage Roster GUI** to deploy squads, recall stored operatives, switch tactical AI modes, or monitor recovery cooldowns (requires carrying *Shadow Summon Seal* or having stored/recruited members). |
| **Activate Skill / Direct Cast** | `Right-Click` (or unbound **Direct Cast Skill `1–4` / `Ultimate`**) | Spends MP to execute skills with **Per-Skill Individual Cooldowns (`SkillCooldownTracker`)** and an `8-tick` shared GCD (allowing smooth multi-skill combos). Beta's *Jet-Black Snipe Bow* (`32t`), Finger Slime Bow, and **Atomic ultimates** charge on hold `Right-Click` with posture/cost lock (`LockedAtomicMode`); release early to cancel. Six optional unbound keys (`Shadow Dash`, `Direct Cast Skill 1–4`, `Direct Cast Ultimate`) can also be bound in Controls. |
| **Slime Guard** | Hold **`X` Key**<br/>*(Shift disabled by default)* | Active while holding any mod skill weapon or wearing at least 1 Slime Bodysuit piece (`enableJustGuardParry = true`). Mitigates incoming damage by **`60%` (with weapon)** or **`50%` (unarmed in suit)** at **`10.0 MP`** per hit (`30%` if out of MP). Set `guardUseShiftFallback = true` in client config if you also want Sneak (`Shift`) to guard. |
| **Just-Guard Parry Counter** | Press **`X` Key** right before impact | Triggered when hit within **`7 ticks (0.35 seconds)`** of starting a guard. Grants 100% damage immunity, **`+20 MP`**, **1.75×** projectile reflection, weapon counter slash, and **[Posture Break]** on bosses (environmental/DoT hazards such as fall, fire, cactus, wither, thorns, or passive magic DoT cannot be parried). |
| **High-Speed Movement (Unified 3-Charge Dash)** | `Space × 2` (or dedicated **Shadow Dash** key) | Double-tap jump within `8 ticks` or press the dedicated **`Shadow Dash`** bind (`enableShadowDash = true`; excludes Elytra, water, creative flight). **Every player** shares a **Unified 3-Charge Dash** across both ground and air (**`3` charges**, recharging 1 charge per `60 ticks / 3.0s`, **`22 / cond` MP capped at `36 MP`**, `6t` debounce, `7t` air hover, `5t` TACTICAL i-frames). Weapon- and origin-exclusive dashes are abolished (`◆◆◆ (3/3)` diamond meter on HUD). Grants `36 ticks (1.8s)` of fall immunity. |
| **Materialize / Absorb "Jet-Black Sword"** | Full Suit + **Both Hands Empty `Shift + Right-Click`** (Skill 9 to absorb) | After defeating Lord Shadow once, wearing all 4 Slime Bodysuit pieces with **both main hand and offhand empty** and pressing **`Shift + Right-Click`** in mid-air spends `10 MP` to materialize the *Jet-Black Sword*. Skill 9 (*Absorb into Suit*) refunds `10 MP` (`20t` cooldown). |
| **Toggle Slime Suit Exterior / Civilian Disguise** | `V` Key | While wearing the full 4-piece Slime Bodysuit, toggles between the **3D sculpted & glowing Shadow Coat exterior** and your normal player skin (**Civilian Disguise**). **99% Mana Conductivity and all defensive shields remain 100% active while disguised.** |
| **Cycle Companion AI Mode / Mana Heal** | `Right-Click` Companion | If an allied companion's HP is below 92%, transfers `20 MP` to **heal 25% of their Max HP (minimum 20 HP)**. When at full HP, cycles their tactical AI mode (**Follow & Guard → Aggressive Hunt → Hold Position**). |
| **Friendly Sparring (Setup GUI)** | **`Shadow Sparring Baton`** | Use the **`Shadow Sparring Baton`** (`Right-Click` companion) to open the **Training Sparring Setup GUI** and pick duration, phase, and **Non-Lethal Safety Guard**. Empty-hand `Shift + Right-Click` no longer triggers sparring accidentally. |

---

## 3. Recommended Survival Progression Guide (Step-by-Step Route)

The mod features a structured RPG progression system where conquering the canon bosses raises your **Shadow Garden Ranking (Rank 0 → 8)**, permanently boosting your Max MP, MP Regeneration, Melee/Magic Attack Power, and Damage Mitigation.

```mermaid
flowchart TD
    S0["[Preparation] Pick a Starter Origin OR hold Right-Click on Slime Balls to charge Mana-Infused Slime<br/>Craft Member Slime Suit (85%) -> Upgrade to Full Slime Bodysuit (99% Conductivity!)"] --> S1
    S1["[Step 1: Rank 0→1] Summon & Defeat 7th Seat Eta (155 HP, 'Violet Star Magic Resonator')<br/>Reward: 'Eta's Secret Experimental Apparatus' (Enemy Analysis HUD & Slime Drones)"] --> S2
    S2["[Step 2: Rank 1→2] Summon & Defeat 3rd Seat Gamma (185 HP, 'Blue-Gold Mitsugoshi Resonator')<br/>Tip: Guard her clumsy trip explosion and punish her 2-second [Tripped!] vulnerability!"] --> S3
    S3["[Step 3: Rank 2→3] Summon & Defeat 2nd Seat Beta (175 HP, 'Azure-Silver Magic Resonator')<br/>Tip: Watch for the red laser sight & audio cue, then press X Key to Just-Guard Parry and reflect!"] --> S4
    S4["[Step 4: Rank 3→4] Summon & Defeat 5th Seat Epsilon (210 HP, 'Blue-Moon Melody Resonator')<br/>Tip: Parry her compressed sonic blades to shatter her feather-glide and knock her to the ground!"] --> S5
    S5["[Step 5: Rank 4→5] Summon & Defeat 6th Seat Zeta (260 HP, 'Shadow-Cat Stealth Resonator')<br/>Tip: Listen for the backstab chime cue while she is invisible and press X Key to parry!"] --> S6
    S6["[Step 6: Rank 5→6] Summon & Defeat 4th Seat Delta (270 HP, 'Crimson-Wolf Hunt Resonator')<br/>Tip: Time your Just-Guard Parry against her feral leaps and claw combos to break her posture!"] --> S7
    S7["[Step 7: Rank 6→7] Summon & Defeat 1st Seat Alpha (310 HP, 'Silver-Emerald Resonator')<br/>Tip: The leader of the Seven Shadows! Bring defeated Seven Shadows as allied companions to assist."] --> S8
    S8["[Final Showdown: Rank 7→8] Summon & Defeat Lord Shadow (400 HP, 'Jet-Black Resonator')<br/>Reward: 'Jet-Black Sword', Both-Hands-Empty Materialization & Ultimate Art 'I am Atomic.'!"] --> S9
    S9["[Post-Game Extra] Craft 'Archetype Shadow Blade' & 'Jet-Black Slime Orb'; conquer John Smith (340 HP),<br/>Three Heroes, Calamity Witch Aurora, Blood Queen Elisabeth & Cult Executives (Ragnarok 370 HP, Fenrir, Nelson)!"]
```

### Early-Game Survival Tips
1. **Charge Mana-Infused Slime → Craft Member Slime Suit (`85%`) → Upgrade to Full Slime Bodysuit (`99%`)**:
   - Without slime armor (`10%` conductivity), skills cost 10× base MP. Hold `Right-Click` on a **Slime Ball** for 3 seconds to charge it into **Mana-Infused Slime (`mana_infused_slime`)**. You also earn it by holding `Right-Click` (requiring `>= 40` conductivity-scaled MP) on a harmless **Demon Possessed (`possessed`)**—found in vanilla village churches, abandoned race villages, and dark areas (excluding Mushroom Fields & Deep Dark) or lured with a **Cult Distress Seal (`possessed_signal`)**—to cure her. Craft the Tier-1 **Operative Slime Suit (`member_slime_suit_*`, `85%` cond / `30%` cap)**, then upgrade with Super Slime Blocks, Netherite Ingots, and Crying Obsidian into the Tier-2 **Slime Bodysuit (`slime_suit_*`, `99%` cond, `2,000 Max MP` base+suit, default `55%` post-armor Mana Shield cap)**.
2. **Use "Mithril Sword", "Plain Sword", "Trusted Crowbar", and "Jet-Black Slime Orb"**:
   - Holding the **Mithril Sword** guarantees at least **50% Mana Conductivity**, while the inexpensive **Plain Sword** unleashes a hidden `+5.0` magic blade burst on jump critical hits! The **Jet-Black Slime Orb (`black_slime_orb`)** is a ranged black slime focus capable of Finger Slime Bow shots, Tendril Lances, Slime Shell defense, and *I am the All-Range Atomic.* (once Shadow Mastery is unlocked under default server rules).
3. **Recruit Defeated Seven Shadows as Companions Immediately**:
   - Once you defeat any member of the Seven Shadows, wear your full Slime Bodysuit and `Right-Click` them (or `Shift + Right-Click` with their Resonator) to form a Covenant (up to `3` active companions per dimension by default).

---

[🏠 Return to English Wiki Home](Home.md) ｜ [🇯🇵 日本語版はこちら](01-Getting-Started-and-Controls.md) ｜ [Next Chapter: 02. Mana, 99% Conductivity & Slime Bodysuit ➔](02-Mana-and-Slime-Bodysuit-EN.md)
