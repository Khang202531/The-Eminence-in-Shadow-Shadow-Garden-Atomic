# Changelog — v1.1.6, v1.1.5, v1.1.2, v1.1.1, v1.1.0 & Previous Releases (Forge 1.20.1 / NeoForge 1.21.1)

## [1.1.6] - PvP Balance Overhaul, Mana Economy (1–3 Min Pacing), Unified 3-Charge Dash, Per-Skill Cooldowns, Anime Combat Choreography / 3D VFX & Public API (Forge 1.20.1 / NeoForge 1.21.1)

> Released as a unified shared specification across **Minecraft `1.20.1` (Forge `47.4.28`)** and **Minecraft `1.21.1` (NeoForge `21.1.252`)** (`1,157` synchronized EN/JA keys).

### English
- **PvP Balance & Competitive Preset (`pvp-competitive`)**:
  - Added 15-tick multi-hit damage & Slime Shield drain decay (`1.00× → 0.65× → 0.45× → 0.30×`) via `PvpCombatRules`, PvP armor-pierce scaling (`pvpArmorPierceScale = 0.35`), strict CC diminishing returns & immunity windows (`PvpDebuffPolicy`: Darkness/Blindness `30t` cap + `160t` immunity, Slowness max Lv II `35t` + `120t` immunity, Zeta melee `60t` internal CD, `pvpDebuffDurationMultiplier = 0.50`, plus Zeta parry, Lambda, Beatrix & Delta debuffs), Bleed PvP scaling cap (`1.35×`), Magic Inhibition PvP heal floor (`0.55×`), and Aurora/Elisabeth homing barrage rebalancing (armor-respecting player projectiles, `6.0`/`6.5` base damage with `0.70×` PvP homing scale, `24%`/`26%` pierce, `48 MP` / `52t` CD on *Crimson Lance Assault*, and `0.28` PvP turn-rate cap).
  - Added the 5th bundled server preset: [`docs/server-presets/eminence_shadow-common.pvp-competitive.toml`](docs/server-presets/eminence_shadow-common.pvp-competitive.toml).
- **Mana Economy (1–3 Min PvP Pacing) & In-Combat Regen Scaling**:
  - Rebalanced Base MP Regen (`5.0 MP/s`), Slime Suit / Attire regen (`+1.25 / +0.65 / +0.30` per piece), armor/weapon Max MP (`1,000` base + `+150/+80/+40` armor + `+400/+300/+200` weapon, max `2,400 MP` at Rank 8), Shadow Rank (`+50 MP` & `+0.6 MP/s`), conductivity amplification (`+25%` at 99%), Slime Shield (`20.0 MP/DMG`, `16.0` at Overdrive Tier 2), Slime Guard (`10.0 MP/hit`), and added `maxManaMultiplier` + 6-second (`120t`) **in-combat regen scaling (`combatManaRegenMultiplier = 0.40`)**.
  - Eliminated 1 MP small-skill spam (`10 MP` floor) and rebalanced MP costs and cooldowns across Alpha, Beta, Gamma, Delta, Epsilon, Zeta, Eta, Jet-Black Sword, Black Slime Orb, and all Relic weapons.
- **Per-Skill Individual Cooldowns, Unified 3-Charge Shadow Dash & Direct Cast Keybinds**:
  - Replaced single-item cooldown lockouts with zero-allocation per-(weapon, skill) cooldowns (`SkillCooldownTracker`, shared `atomicGroupKey`, `8t` default GCD) synced to HUD overlays (`SyncSkillCooldownsPayload`).
  - Abolished weapon/origin-exclusive dashes and infinite dashes in favor of a **Unified 3-Charge Shadow Dash** shared across ground and air (`3` charges, `60t / 3.0s` recharge/charge, `22/C` capped `36 MP`, `6t` debounce, `7t` air hover, `5t` `TACTICAL` i-frames, client-synced soft recovery scaled by `combatRecoveryScale` + brief skill lock, HUD `◆◆◆ (3/3)` diamond meter), plus **6 unbound direct-cast & dash keys** (`shadow_dash`, `cast_skill_1..4`, `cast_ultimate`).
- **Anime Combat Choreography Overhaul, Zero-Alloc 3D Combat VFX & Camera-Tilt Fix**:
  - Upgraded the full animation stack (`CombatAnimMath`, `ClientCombatAnimCache`, `FirstPersonCombatAnimator`, `ThirdPersonCombatPoseApplier`, `AnimatedCombatPlayerModel`) with wrist-pivoted 1st-person 4-beat swings (`Anticipation -> Snap -> Zanshin -> Return`), zero-latency client melee/dash prediction (4-tick echo dedup), smooth Slime Guard blend & recoil, **14 weapon-class melee combos** across all 27 weapons (including dedicated `BEAST_CLAW` knuckle/claw flurry for Delta, rapid 8t combos for Zeta/Delta, and `ANIM_IAI_FLASH` for Phantom Blade), per-skill signatures (including all Seven Shadows, John Smith threads, Jack cards, Crowbar tonfa, and all 13 `KagemasuRelicSwordItem` themes), canon Atomic Sphere/Directional/Zenith stances, `[POSTURE BROKEN!]` stagger animation (`<= 120t`), unmorphed player 3rd-person sync, and full choreography across all 26+ NPCs & bosses (with `enableCombatCameraTilt = false` default and zero camera tilt on dashes).
  - Added zero-allocation in-world 3D combat VFX (`CombatVfxRenderer`: 48/24/24 ring buffers for progressive crescent slash ribbons with geometric circuits, thrust cones, thread lattices, golden parry starbursts, shock rings, dash speed streaks — toggled via `enableCombatVfxTrails = true`), additive active blade-edge gleam (`EminenceItemRenderer`, with automatic GUI/hotbar bypass when resource packs supply 2D `separate_transforms` or flat 2D item models), additive combat cloth/hair impulses (`ShadowCoatModel`, `AbstractAttireModel`), and upgraded all 10 projectile/summon entity renderers.
  - Auto-hid bossbars for `NoAI:1b` exhibits (`ShowBossBarWhenNoAI` NBT override), fixed `ShadowCoatLayer` classic `4px` arms and Origin emissive Z-fighting, added one-time starter weapon claim tracking (`originStarterWeaponsClaimed` + `originGrimoireAlwaysGrantsStarterKit`), and expanded `/mana origin reset|set|grant_weapons [<targets>]`.
- **Addon & Modpack Public Integration API (`com.khang.eminenceshadow.api.EminenceShadowApi`)**:
  - Added dependency-free server-side integration API across both `1.20.1` and `1.21.1` for external animation/combat mods (e.g., Epic Fight) and KubeJS scripts: non-mutating `canCastSkill(...)` preflight, `castSkill(...)` / `castSelectedSkill(...)` with `CastOptions` (`preserveSelection`, `instantReleaseCharge`, `broadcastModAnim` suppression), `triggerDash(...)`, and isolated external Slime Guard / Just-Guard parry window controls (`setBlocking`, `startBlockingForTicks`, `openJustGuardWindow`, `isBlocking`, `isInJustGuardWindow`).
- **9 New Common Configs, 6 Client Configs & 11 Synced Rules**:
  - Expanded common config to **59 options** and client config to **6 options** (`enableCombatVfxTrails` added alongside `enableCustomWeaponAnimations` and `enableCombatCameraTilt`), syncing 11 rules cleanly on login and config reload via `SyncServerRulesPayload`.

### 日本語
- **PvPバランス再構築 ＆ 第5プリセット `pvp-competitive` 追加**:
  - `PvpCombatRules` による `15 ticks` 以内の連続ヒット（HPダメージ＆シールド消耗）減衰（`1.00× → 0.65× → 0.45× → 0.30×`）、PvP貫通倍率（`pvpArmorPierceScale = 0.35`）、`PvpDebuffPolicy` によるCC逓減＆免疫（暗闇/盲目 `30t`＋`160t`免疫、鈍足Lv II上限 `35t`＋`120t`免疫、ゼータ近接 `60t`CT、`pvpDebuffDurationMultiplier = 0.50`、さらにゼータ反撃・ラムダ・ベアトリクス・デルタの対人デバフ制御）を導入しました。
  - 対人戦での『出血』共鳴上限（`1.35×`）・『魔力阻害』回復下限（`0.55×`）・アウロラ／エリザベート追尾弾（防具適用・基礎威力 `6.0`/`6.5`・対人倍率 `0.70×`・貫通 `24%`/`26%`・*Crimson Lance Assault* `48 MP`/`52t` CT・対人旋回上限 `0.28`）を調整し、競技PvP向けプリセット `pvp-competitive.toml` を同梱しています。
- **魔力経済の全面再計算（平均1分・最大3分ペース）＆ 戦闘時自然回復補正 (`combatManaRegenMultiplier = 0.40`)**:
  - 基礎自然回復（`5.0 MP/s`）・防具リジェネ（`+1.25/+0.65/+0.30`）・武器リジェネ（`+3.5/+2.5/+1.8`）・最大MP（素体 `1,000`＋防具 `+150/+80/+40`＋武器 `+400/+300/+200`・最大 `2,400 MP`）・ランク共鳴（`+50 MP` / `+0.6 MP/s`）・伝導増幅（最大 `+25%`）・シールド効率（`20.0 MP/DMG`・オーバードライブ時 `16.0`）・ガード（`10.0 MP/hit`）を見直し、`maxManaMultiplier` と 6秒間（`120t`）の戦闘時リジェネ倍率（`0.40×`）を導入しました。
  - 小技の 1 MP 連打を廃止（基礎消費 `10 MP` 以上へ引き上げ）し、七陰・漆黒の剣・黒スライム球・各種レリックの消費MP・CTを最適化しています。
- **技別個別クールダウン・全員統一3回チャージダッシュ・直接発動キー（6種）**:
  - 武器全体の固定ロックを廃し、ゼロアロケーションの **技別個別クールダウン（`SkillCooldownTracker`）＋ 8t GCD** とHUDタイマー表示（`SyncSkillCooldownsPayload`）へ刷新。武器・起源固有ダッシュおよび無制限ダッシュを廃止し、地上/空中共通の **統一3回チャージ制シャドウダッシュ（3回分・`60t / 3.0秒` 毎に1回復・`22/C` 上限 `36 MP`・`6t` 連打防止・空中ホバー `7t`・`TACTICAL` 無敵 `5t`＋後隙・HUD `◆◆◆ (3/3)` 表示）** と、**専用影ダッシュ＋技1〜4・奥義の直接発動キー（初期未割当・6種）** を実装しました。
- **アニメ準拠・剣戟モーション＆3D空間VFX刷新 ＆ ダッシュ時カメラ傾き修正・不具合修正**:
  - 一人称/三人称アニメーション（`CombatAnimMath` / `ClientCombatAnimCache` / `FirstPersonCombatAnimator` / `ThirdPersonCombatPoseApplier` / `AnimatedCombatPlayerModel`）を全面刷新。手首軸の4拍子剣戟（溜め→斬り抜け→残心→復帰）、クライアント即時予測（`4t` 重複抑止）、スライムガード補間＆反動、全27種武器の **14系統近接コンボ**（デルタ専用 `BEAST_CLAW` 爪連撃、ゼータ/デルタの `8t` 高速連撃、ファントムブレード `ANIM_IAI_FLASH` 含む）＆全固有スキルモーション（七陰・鋼糸・トランプ・バール・カゲマス遺物13系統含む）、Atomic 3形態詠唱姿勢、体勢崩しよろめき（最大 `120t`）、スーツ未変身プレイヤーおよび全26体以上NPCへの全身同期を実装し、ダッシュ時の画面傾きを完全に廃止しました（`enableCombatCameraTilt` 既定 `false`）。
  - ゼロアロケーション3D空間VFX（`CombatVfxRenderer`：幾何学回路帯付き三日月斬撃リボン・突進円錐・鋼糸格子・パリィ黄金閃光・衝撃波・速度線、`enableCombatVfxTrails = true` で切替可）・刀身発光エッジ（`EminenceItemRenderer`、2D `separate_transforms` / フラット2Dリソースパック使用時のGUI自動バイパス対応）・戦闘連動の加算型コート/裾/九尾/髪揺れインパルス・全10種魔力弾/召喚エンティティレンダラー強化を実装しています。
  - `NoAI:1b` 展示個体のボスバー自動非表示（`HideBossBar` / `ShowBossBarWhenNoAI` NBT）、シャドウコート腕幅（`4px`）＆起源発光目のZファイティング修正、起源専用武器の初回限定付与（`originStarterWeaponsClaimed` ＋ `originGrimoireAlwaysGrantsStarterKit`）、`/mana origin reset|set|grant_weapons [<targets>]` に対応しています。
- **外部連携用 Public API（`com.khang.eminenceshadow.api.EminenceShadowApi`）**:
  - Epic Fight 等の外部戦闘・アニメーションMODや KubeJS サーバー側スクリプトから追加前提MODなしで連携できるよう、`1.20.1` / `1.21.1` 完全共通の公開APIを実装（副作用なしの事前判定 `canCastSkill(...)`、`CastOptions` で選択維持・チャージ技即時解放・本MODアニメパケット抑制を制御できる `castSkill(...)` / `castSelectedSkill(...)`、`triggerDash(...)`、クライアント入力パケットと競合しない外部ガード／ジャストガード窓制御 `setBlocking` / `startBlockingForTicks` / `openJustGuardWindow` / `isBlocking` / `isInJustGuardWindow`）。
- **設定拡張＆同期（共通59項目・クライアント6項目・サーバー11ルール同期・日英 `1,157` キー一致）**:
  - `eminence_shadow-common.toml` を59項目、`eminence_shadow-client.toml` を6項目（`enableCombatVfxTrails` 追加）へ拡張し、`SyncServerRulesPayload` による11ルールのログイン／リロード時同期と日英 `1,157` 翻訳キーの完全一致を達成しています。

---

## [1.1.5] - Combat Overhaul, Responsive UI/HUD, Boss AI Styles & Cross-Edition Parity (Forge 1.20.1 / NeoForge 1.21.1)

> **Platform Parity**: `v1.1.5` establishes unified gameplay, asset, UI, balance, and regression-verified parity across **Minecraft Forge 1.20.1 (`47.4.28`)** and **Minecraft NeoForge 1.21.1 (`21.1.252`)**.

### English
- **Phase P0 — Security, Anti-Grief, Sparring Safety & Lore Accuracy**:
  - **Multiplayer Validation**: Hardened all C2S network handlers (`SelectCharacterOrigin`, `ShadowRosterAction`, `StartSparring`, `Dash`, etc.) with `isSpectator()`, `isAlive()`, item/ownership checks, server-enforced look vectors, and per-player cooldown/rate limits.
  - **World & Companion Protection**: `SphereDestroyer` / `DirectionalDestroyer` now respect `mobGriefing`, fire `BlockEvent.BreakEvent`, use `Clearable.tryClear` before clearing containers, allow clearing Nether Portals cleanly, and honor Overworld spawn protection on hostile Shadow spawns.
  - **Sparring & Friendly Fire Guards**: Non-lethal sparring tracks starting HP cleanly (closing 1-tick heal loopholes), protects players from any fatal hit mid-duel, resets combat marks/delayed coin bombs on duel end, removes accidental empty-hand `Shift + Right-Click` sparring trigger, and prevents Shadow from targeting protected allies/companions.
  - **Canon Lore & Tooltip Cleanups**: Fixed Gamma's villager race kinship to **Elf** (excluding Elisabeth from Human), eliminated inaccurate *"Locust Shell"* / `v1.1.0` stale tooltips & meta lines (`99%`, `buff`, etc.), unified *"Cicada Shell"* / *"Utsusemi"* translations across EN/JA (`1,145` synchronized keys), and added dedicated drops for Ragnarok.
- **Phase P1 — Progression Rebalance, Control Unification & Full 9-Skill Loadout**:
  - **Tier-Aligned Gear & Crafting**: Rebalanced early/mid progression (`Plain Sword` `6.0`, `Yukime's Iron Fan` & `Micro-Thread` `7.5`, restricted `+500 MP` weapon resonance to Slime/Seven Shadows/Shadow armaments, updated `14` recipes including Tier-2 Slime Bodysuit & legendary relics, and required `40 MP` scaled to cure Demon Possessed while preventing unique 664/665/Omega/Chi/Pi clones).
  - **Canon Boss & Seven Shadows Hierarchy**: Updated boss ladders (`Ragnarok 370`, `Aurora 340`, `John Smith 340`, `Elisabeth 325`, `Olivier 310`, `Alpha 310`, `Fenrir 295`, `Beatrix 295`, `Delta 270`, `Zeta 260`, `Epsilon 210`, `Annerose 205`, `Lambda 195`, `Gamma 185`, `Nu 180`, `Beta 175`, `Nelson 175`, `Claire 165`, `Eta 155`) and fixed Olivier (`18.0` counter) & John Smith/Alpha tuning mismatches.
  - **Dedicated Guard Key (`X`) & Combat Hotbar Refinement**: Separated Slime Guard / Just-Guard Parry onto the dedicated **`X`** key (`key.eminence_shadow.slime_guard`, optional `guardUseShiftFallback = false` default), blocked accidental `Shift` conflicts during Atomic charge, required both hands empty for Slime Sword materialization, barred Air Dash (`max 2` charges) while gliding/submerged, and fixed `SkillLoadout` / `SkillLoadoutScreen` to persist and display **up to 9 skills** cleanly in Full Mode.
- **Phase P2 — Responsive UI Design System (`EminenceUiTheme`), VFX/Audio Safety & Boss AI Styles**:
  - **Unified Responsive UI & HUD (`EminenceUiTheme`, `ManaHudLayout`)**: Rebuilt all GUIs (`CharacterSelectionScreen`, `ShadowChronicleScreen`, `SkillLoadoutScreen`, `ShadowStorageScreen`, `SparringSetupScreen`) and HUD overlays (`ManaHudOverlay`, `CombatHotbarOverlay`) with clamping/overflow safety down to narrow GUI Scale 4 viewports, 2-step **Confirm Release** in Shadow Storage, and non-overlapping centered banners/charge bars.
  - **Atomic VFX, Audio & Shader Compatibility**: Scoped pause-silence to finite range without muting UI/ambient/mod sounds, auto-scaled long translated chants inside narrow viewports, clamped Atomic camera FOV zoom safely when scoped, guarded GUI `flush()` around HUD Z-offset, and routed `AtomicRenderTypes.GLOW` cleanly for Iris/Oculus shader pipelines.
  - **Kagemasu 17-Archetype Combat AI & World Polish**: Differentiated `KagemasuHeroEntity` into `RANGED_CASTER`, `COUNTER_GUARDIAN`, and `MELEE_RUSHER` engagement behaviors with telegraphed signature ultimates (`>= 14 ticks` windup, bounded range), improved Race Village path orientation/roofs/plaza offsets (keeping `3×3` centerpieces clear), and cached `PossessedChurchSpawns` chunk scans.
- **Phase P3 — Code Modularization, Zero-Allocation Models & `1.21.1` NeoForge Sync**:
  - Modularized heavy classes into clean helpers (`AtomicBlastLogic`, `CraterDestructionHelper`, `SlimeCombatMath`, `PlayerManaSerializer`, `SlimeEquipmentTracker`, `ShadowRosterService`, `ManaHudLayout`), moved all 3D coat/attire physics models to zero-allocation scratch structs, removed dead `KagemasuAttireModel` & duplicate resonator OBJs in favor of shared `resonator_core.obj` (`mtl_override`), kept armor items strictly client-free, and synchronized every change across **Forge 1.20.1** and **NeoForge 1.21.1**.

### 日本語
- **Phase P0 — セキュリティ・荒らし対策・模擬戦安全保護・原作考証修正**:
  - **マルチプレイ検証強化**: 全C2Sパケットへ `isSpectator()`・`isAlive()`・アイテム/所有権チェック・サーバー強制視線・クールダウン検証を導入しました。
  - **ワールド破壊＆仲間保護**: `SphereDestroyer` / `DirectionalDestroyer` で `mobGriefing` 厳守・`BlockEvent.BreakEvent` 発火・`Clearable.tryClear`（チェスト中身散乱防止）・ネザーポータル破壊・スポーン保護・仲間/味方誤射遮断を実装しました。
  - **模擬戦＆原作修正**: 模擬戦中の全致死ダメ保護＋終了時タイマー/遅発弾リセット＋素手誤開始廃止を実施。ガンマをエルフ判定へ訂正、エリザベート人間判定除外、`Locust Shell` や古い `v1.1.0` 誤説明・メタ台詞を一掃（日英 `1,145` キー完全一致）、ラグナロク固有ドロップを追加しました。
- **Phase P1 — 進行バランス再編・操作統合・Full Mode 9スキル対応**:
  - **装備/レシピ＆進行適正化**: `Plain Sword` (`6.0`)・`ユキメの鉄扇`/`極細鋼糸` (`7.5`) 再調整、`+500 MP` 共鳴のスライム系限定、Tier-2 スーツや伝説武器など14種レシピ見直し、悪魔憑き治療への `40 MP` 要件追加、固有隊員（664/665/オメガ/カイ/パイ）複製防止を行いました。
  - **ボス序列再編**: 原作準拠の HP/ATK 階層（ラグナロク `370` ＞ アウロラ `340` / ジョン・スミス `340` ＞ エリザベート `325` ＞ オリヴィエ `310` / アルファ `310` ＞ フェンリル `295` / ベアトリクス `295` 等）へ統一し、オリヴィエ反撃（`18.0`）等の未調整箇所を修正しました。
  - **専用ガードキー (`X`) ＆ 操作整理**: スライムガードを **`X` キー**（既定 `guardUseShiftFallback = false`）へ分離し `Shift` 競合を解消。両手空時の武器具現化、滑空/水中ダッシュ抑止、空中瞬駆2回上限、および `SkillLoadoutScreen` の **Full Mode 最大9スキル保存/表示** に対応しました。
- **Phase P2 — 共通レスポンシブUI（`EminenceUiTheme`）・VFX/音響最適化・カゲマス17体AI差別化**:
  - 全5画面＋2 HUDを小解像度（Scale 4）でもはみ出し・重なりゼロの動的レイアウトへ刷新し、影格納GUI「解放」へ2段階確認を追加しました。
  - Atomic 静寂半径限定・UI/環境音保護・詠唱字幕幅自動縮小・望遠FOV安全クランプ・Iris/Oculus 互換描画を実装しました。
  - カゲマス17体を **遠距離型 (`RANGED_CASTER`)・反撃守護型 (`COUNTER_GUARDIAN`)・近接突撃型 (`MELEE_RUSHER`)**＋予備動作テレグラフ付き奥義へ差別化し、種族村の建築向き/広場オフセットおよび廃教会チャンク走査キャッシュを改善しました。
- **Phase P3 — モジュール分割・ゼロアロケーション化・`1.21.1` NeoForge 完全同期**:
  - `AtomicBlastLogic` / `SlimeCombatMath` / `PlayerManaSerializer` / `SlimeEquipmentTracker` / `ManaHudLayout` 等のヘルパー分割、全3D衣装モデルのゼロアロケーション計算化、未使用アセット削減＆ `resonator_core.obj` 共通化、防具クラスのクライアント依存排除を実施し、**Forge 1.20.1 / NeoForge 1.21.1** の両版を完全同期しました。

## [1.1.2] - Shadow Legion Storage, Improved Sparring, Chargeable Atomic, Dual Controls & Chronicle Hub (Forge 1.20.1 / NeoForge 1.21.1)

> **Platform Parity**: This `v1.1.2` specification targets **Minecraft Forge 1.20.1 (`47.4.28`)** and **Minecraft NeoForge 1.21.1 (`21.1.252`)**.

### English
- **Shadow NPC Storage & Squad Summoning (`shadow_summon_seal`, `ShadowRoster`, `ShadowStorageScreen`, `N` Key)**:
  - Craft the **Shadow Summon Seal** (`shadow_summon_seal`, custom 3D emblem + glow model) to store purified **Shadow Garden Numbers** operatives and owned companions inside your shadow (`PlayerMana` persistent NBT across dimensions and death, default `maxShadowStoredNpcs = 12` / `maxSimultaneousSummonedNpcs = 5`).
  - Open `ShadowStorageScreen` via **`N`** or Seal Right-Click to **Deploy Squad** in formation around you, **Recall All**, deploy/recall individual allies, cycle AI mode (`Guard` / `Hunt` / `Hold`), rest-heal (`+1 HP / 100t`), and monitor death retreat recovery cooldowns (`shadowSummonReviveCooldownTicks = 2400`).
  - Upgraded `ShadowGardenMemberEntity` with signature combat loadouts (`numbers_slime_sword` / `plain_sword`), ranged `ManaBoltEntity` support against flying bosses like the Ender Dragon & Warden, non-friendly-fire checks, and stale entity deduplication (`ShadowRosterService#handleEntityJoinLevel`).
- **Improved Sparring System (`SparringSetupScreen` & `sparring_baton`)**:
  - Replaced immediate Sneak+Right-Click sparring with **`SparringSetupScreen`** featuring **3 Min / 5 Min / Unlimited** timers (with live Bossbar `[Sparring MM:SS]` countdown), **Phase 1 vs. Awakened** intensity, and **Non-Lethal Safety Guard** (`sparringDefaultNonLethal = true`) preserving `ownerUUID` and ending duels cleanly at `1.0 HP` for both player (`LivingDamageEvent`) and NPC (`actuallyHurt`).
  - Ignored accidental Sneak+Right-Click mid-sparring and added the craftable 3D **Shadow Sparring Baton** (`sparring_baton`) to configure duels or halt active matches anytime via left-click, right-click, or air-use.
- **Chargeable `I am Atomic.` (`AtomicChargeHelper` & Crosshair Charge Bar)**:
  - Added hold Right-Click charging across `AtomicSwordItem` (`RECOVERY_ATOMIC`, `I_AM_ATOMIC`, `ALL_RANGE_ATOMIC`), `BlackSlimeOrbItem` (`ALL_RANGE_ATOMIC`), and `ArchetypeBladeItem` (`ARCHETYPE_ATOMIC`, `CATASTROPHE_ATOMIC`): **`20t` min / `60t` full** (Recovery **`15t` min / `40t` full**).
  - Scales damage/recovery (`0.55×–1.00×`), blast radius (`0.50×–1.00×`), and MP cost (`0.65×–1.00×`) with camera FOV convergence, singularity lock, and a dedicated crosshair Charge Bar; releasing before minimum charge cancels cleanly with `0 MP` and no cooldown.
- **Dual Skill Control System (`CLASSIC` vs. `COMBAT_HOTBAR`) & 5-Position HUD Placement (`ClientConfig`)**:
  - Added `eminence_shadow-client.toml` with `controlMode` (`CLASSIC` / `COMBAT_HOTBAR`) and `hudPlacement` (`BOTTOM_LEFT`, `TOP_LEFT`, `TOP_RIGHT`, `BOTTOM_RIGHT`, `HOTBAR_ABOVE`).
  - In `COMBAT_HOTBAR` mode, pressing **`R`** swaps the vanilla hotbar for **`CombatHotbarOverlay`**, casting/selecting weapon skills directly on slots `1–9` and cycling via mouse wheel.
- **Shadow Garden Chronicle Hub Upgrades (`ShadowChronicleScreen` Chapter `06 Settings` + Official Wiki Link)**:
  - Added persistent footer **Official Wiki** link (`ConfirmLinkScreen` auto-selecting EN `/Home` or JA `/Home-JA`) and Chapter **`06 Settings`** to switch Character Origin safely **without duplicating starter items** (`REATTUNE_ONLY`), toggle Control Mode, and preview all 5 Mana HUD placements live.
- **Assets, Configs & Verification**: Expanded `eminence_shadow-common.toml` & all 4 server presets to **50 options**, added **2 new recipes (`66` total)** unlocked in `slime_core_recipes.json`, and added `Version112UpdateTest.java`.

### 日本語
- **影格納＆精鋭部隊召喚システム（`shadow_summon_seal` / `ShadowRoster` / `ShadowStorageScreen` / `N`キー）**:
  - 3D発光モデル付きの **『影召喚の印章』** を追加。救出したナンバーズ隊員や仲間の七陰をプレイヤーの影（`PlayerMana` NBT永続保存、既定格納上限 `12` 人・同時出撃上限 `5` 人）へ格納・展開・帰還・AI切替・回復待機管理できます。
  - ナンバーズ隊員（`ShadowGardenMemberEntity`）に制式武器装備、エンダードラゴン／ウォーデン等の遠距離・浮遊敵へ向けた **`ManaBoltEntity` 遠距離支援攻撃**、同士討ち防止、次元移動時などの重複自動回収を実装しました。
- **模擬戦（手合わせ）システムの抜本改善（`SparringSetupScreen` ＆ `sparring_baton`）**:
  - `Shift + 右クリック` による即戦を廃止し、**3分 / 5分 / 無制限タイマー**（ボスバー残時間表示）・**第1段階 / 覚醒**・**非致死安全保護**（既定 `ON`、双方とも `HP 1.0` で安全勝敗決着＆所有権維持）を選べる **模擬戦設定GUI** を実装しました。
  - 試合中の誤 `Shift + 右クリック` を無視し、**『手合わせ訓練バトン』**（攻撃・右クリック・空中使用）でいつでも即中止可能にしました。
- **チャージ式『I am Atomic.』（`AtomicChargeHelper` ＆ 照準チャージバー）**:
  - 通常・Recovery・All-Range・Archetype・Catastrophe を **右クリック長押しチャージ制**（通常 `20t` 最小 / `60t` 最大、Recovery `15t` 最小 / `40t` 最大）へ刷新。チャージ率に応じ出力（`0.55×〜1.00×`）・範囲（`0.50×〜1.00×`）・消費MP（`0.65×〜1.00×`）が変動し、最小時間未満の解除は **0 MP・CTなし** で安全キャンセルされます。
- **2種類のスキル操作切替（`CLASSIC` / `COMBAT_HOTBAR`）＆ HUD 5箇所配置設定（`ClientConfig`）**:
  - クライアント設定 `eminence_shadow-client.toml` を新設。**戦闘ホットバー (`COMBAT_HOTBAR`)** 選択時は **`R` キー** でホットバー `1〜9` をスキル直接発動バーへ切替＋ホイール順送りが可能です。さらに魔力HUDを **5箇所** から自由配置できます。
- **『シャドウガーデン攻略録』第6章「設定・切替」＆公式Wikiボタン追加**:
  - 日英自動対応の **公式Wikiボタン**（確認画面付き）と第6章を追加し、**初期アイテム非複製の起源切替**・操作方式切替・HUD配置ライブプレビューをゲーム内で完結させました。
- **設定・レシピ・テスト拡充**: 共通コンフィグ計50項目＋4種プリセット更新、新レシピ2種（合計 `66` 種）、`Version112UpdateTest.java` を追加しました。

## [1.1.1] - Vanilla-Aligned Progression Rebalance & Extensive Server Configs (Forge 1.20.1)

### English
- **Vanilla-Aligned Combat & Progression Rebalance**:
  - **Weapons (`6.0–12.0` Attack Damage & Rebalanced Skills)**: Aligned weapon damage cleanly above vanilla iron/diamond/netherite tiers without breaking survival combat — **Plain Sword / Crowbar (`6.0`) → Mithril Sword (`6.5`) → Zeta Dagger (`7.5`) → Eta (`8.0`) → Epsilon (`8.5`) → Gamma (`9.0`) → Alpha (`10.0`) → Delta (`10.5`) → Archetype Blade (`11.5`) → Jet-Black Sword (`12.0`)**. Skill projectiles, combos, and counters (Alpha, Beta Bow, Zeta Dagger, Atomic Sword, Black Slime Orb, and Kagemasu Relics) were rebalanced proportionally alongside cooldown scaling.
  - **3-Tier Armor, Mana Shield & Parry Progression**: Separated defensive growth into three clear tiers: **Character Attire** (`11` Armor / `50%` Conductivity / `15%` max MP absorption) → **Member Slime Suit** (`15` Armor / `85%` Conductivity / `30%` max MP absorption) → **Slime Bodysuit** (`20` Armor, `2.0` Toughness, `0.1` Knockback Resistance / `99%` Conductivity / `55%` default max MP absorption, configurable via `slimeSuitMaxAbsorption`). Dynamic mana regen scales cleanly (`10 MP/s` base, `+50%` conductivity bonus, `15 MP/DMG` shield cost, proportional fall absorption, `+20 MP` Parry reward, `60%/50%/30%` Guard mitigation, `50%` Slime Barrier DR).
  - **Early-Game Origin Progression**: `CharacterOrigin` passive bonuses now sit in a gentle survival range (`+50` to `+130` Max MP, `+1.0` to `+3.0 MP/s`), while starter weapons are disabled by default (`originGrantsStarterWeapons = false`) so claiming an Origin grants Character Attire (`originGrantsStarterAttire = true`) while players still progress toward weapons naturally (or can enable starter weapons via config).
  - **Lord Shadow `400 HP` & Balanced Boss/Mob Ladder**: Anchored **Lord Shadow** (`shadow`) at **`400.0` Max HP** (`12.0` Armor / `12.0` ATK, phase armor `6–20` / ATK `7–20`, `80.0` single-hit cap) and recalibrated all 26 bosses and 17 Kagemasu archetypes (**Ragnarok `380`**, **Aurora `345`** strictly above **Fenrir `295`**, **Elisabeth `320`**, **Alpha `310`**, **John Smith `280`**, **Delta `260`**, **Zeta `220`**, **Epsilon `195`**, **Gamma `180`**, **Beta `160`**, **Eta `140`**), field mobs (**Bandit `20` / Bandit Archer `18` / Cult Acolyte `28` / Demon Possessed `60` / Shadow Garden Member `36–68`**), and Shadow Rank passive bonuses (`+3%` DMG, `+1.5%` mit up to `12%`, `+100 MP`, `+2 MP/s` per rank).
  - **`I am Atomic.` Vanilla-Friendly Defaults**: Calibrated default blast power to **`200.0`** (`300.0` All-Range / `150.0` Archetype / `250.0` Catastrophe / `80.0` enemy / `300 MP` ally Recovery), **`48m`** default radius, and `1,200` tick (`60s`) cooldown, with full server customizability.
- **23 New Server Configuration Options (`44` Total in `eminence_shadow-common.toml`) & 4 Server Presets**:
  - **Skill, PvP & Atomic Rules**: `playerSkillDamageMultiplier`, `pvpSkillDamageMultiplier`, `skillManaCostMultiplier`, `skillCooldownMultiplier`, `allowAtomicPvp`, `atomicAllowedDimensions`, `atomicSpawnProtectionRadius`, plus tuned defaults (`crossModNonPlayerScale = 1.5`, `challengeModdedBosses = false`, `maxConcurrentAtomics = 1`, `bossPowerMultiplier` range widened to `0.25–10.0`).
  - **Mana, Suit & Progression Rules**: `slimeSuitMaxAbsorption`, `manaRegenMultiplier`, `enableShadowDash`, `enableJustGuardParry`, `enableShadowRankBonuses`, `originGrantsStarterWeapons`, `originGrantsStarterAttire`, `requireShadowMasteryForOrbAtomic`.
  - **Boss, Companion & World Rules**: `bossHealthMultiplier`, `bossPassiveRegenEnabled`, `maxActiveBossesPerWorld`, `allowCompanionRecruitment`, `maxCompanionsPerPlayer`, `companionDamageMultiplier`, `allowPossessedChurchSpawns`, `bossSummonSpawnProtectionRadius`.
  - **Multiplayer Sync (`SyncServerRulesPayload`)**: Expanded client synchronization to 6 fields (`simpleWeaponSkillsOnly`, `disabledSkills`, `originGrantsStarterWeapons`, `originGrantsStarterAttire`, `enableShadowDash`, `skillManaCostMultiplier`).
  - **Server Config Presets (`docs/server-presets/`)**: Updated `default`, `multiplayer-safe`, and `multiplayer-simple`, and added **`eminence_shadow-common.lore-overpowered.toml`** for servers wanting high-power anime/v1.1.0-style numbers.

### 日本語
- **バニラ準拠のゲーム進行・戦闘バランス全面見直し**:
  - **武器性能（攻撃力 `6.0〜12.0` ＆ 技威力再調整）**: バニラの鉄〜ネザライト装備の進行を壊さず上位互換として気持ちよく機能する数値へ統一しました（**普通の剣 / バール `6.0` → ミスリル `6.5` → ゼータ `7.5` → イータ `8.0` → イプシロン `8.5` → ガンマ `9.0` → アルファ `10.0` → デルタ `10.5` → 開闢の漆黒剣 `11.5` → 漆黒の剣 `12.0`**）。アルファ剣・ベータ弓・ゼータ短剣・漆黒の剣・黒スライム球・カゲマス武器の全スキル威力・追撃・パリィ反撃・クールダウンも連動して再設計しています。
  - **3段階防具・魔力変換シールド・パリィの段階成長**: 防具性能を3段階で明確に差別化しました（**キャラクター専用装束**: 防御 `11` / 伝導率 `50%` / MP吸収上限 `15%` → **一般隊員スライムスーツ**: 防御 `15` / 伝導率 `85%` / MP吸収上限 `30%` → **正規スライムスーツ**: 防御 `20`・タフネス `2.0`・ノックバック耐性 `0.1` / 伝導率 `99%` / MP吸収上限 `55%`（`slimeSuitMaxAbsorption` で変更可））。基本自然回復 `10/s`・伝導率回復ボーナス最大 `+50%`・シールド消費 `15 MP/DMG`・パリィ回復 `+20 MP`・スライムガード軽減 `60%/50%/30%`・スライム防壁 `50%` 軽減へ調整しています。
  - **序盤起源選択のバニラ調和**: 16起源のパッシブ補正を控えめな数値（`+50〜+130 MP`、`+1.0〜+3.0 MP/s`）に抑え、既定では**専用装束のみ配布**（`originGrantsStarterAttire = true`, `originGrantsStarterWeapons = false`）とすることで、序盤の武器クラフト・探索価値を残しました（Config で武器配布有効化も可）。
  - **シャドウ `400 HP` 基準＆全26体ボス・雑魚・Rank補正の再構築**: **頂点ボス「シャドウ」** を **`400.0 HP`**（基礎防御 `12`・攻撃 `12`、覚醒段階防御 `6〜20` / 攻撃 `7〜20`、単発上限 `80.0`）へ調整し、全26体ボス（**ラグナロク `380`**・**アウロラ `345`** ＞ **フェンリル `295`**・**エリザベート `320`**・**アルファ `310`**・**ジョン・スミス `280`**・**デルタ `260`**・**ゼータ `220`**・**イプシロン `195`**・**ガンマ `180`**・**ベータ `160`**・**イータ `140`**）、雑魚敵（**山賊 `20`・弓兵 `18`・教団員 `28`・悪魔憑き `60`・一般隊員 `36〜68`**）、仲間火力、およびシャドウRank補正（1Rankあたり `+3%` ダメージ / `+1.5%` 軽減（最大 `12%`）/ `+100 MP` / `+2 MP/s`）を一貫見直しました。
  - **`I am Atomic.` 既定値適正化**: 既定威力を **`200.0`**（All-Range `300.0` / Archetype `150.0` / Catastrophe `250.0` / Recovery 敵 `80.0`・味方 `+300 MP`）、既定半径 **`48m`**、クールダウン `1200 ticks (60秒)` へ引き下げ、サバイバルでの扱いやすさとサーバー安全性を両立しました。
- **サーバー用コンフィグ23項目追加（全44項目・`eminence_shadow-common.toml`）＆ 4種プリセット**:
  - **戦闘・PvP・Atomic 制限**: `playerSkillDamageMultiplier`、`pvpSkillDamageMultiplier`、`skillManaCostMultiplier`、`skillCooldownMultiplier`、`allowAtomicPvp`、`atomicAllowedDimensions`、`atomicSpawnProtectionRadius` を新設し、既存既定値（`crossModNonPlayerScale = 1.5`、`challengeModdedBosses = false`、`maxConcurrentAtomics = 1`、`bossPowerMultiplier` 範囲 `0.25〜10.0`）も調整しました。
  - **魔力・スーツ・進行ルール**: `slimeSuitMaxAbsorption`、`manaRegenMultiplier`、`enableShadowDash`、`enableJustGuardParry`、`enableShadowRankBonuses`、`originGrantsStarterWeapons`、`originGrantsStarterAttire`、`requireShadowMasteryForOrbAtomic` を追加しました。
  - **ボス・仲間・ワールド制限**: `bossHealthMultiplier`、`bossPassiveRegenEnabled`、`maxActiveBossesPerWorld`、`allowCompanionRecruitment`、`maxCompanionsPerPlayer`、`companionDamageMultiplier`、`allowPossessedChurchSpawns`、`bossSummonSpawnProtectionRadius` を追加しました。
  - **クライアントルール同期拡張 (`SyncServerRulesPayload`)**: `simpleWeaponSkillsOnly`・`disabledSkills` に加え、`originGrantsStarterWeapons`・`originGrantsStarterAttire`・`enableShadowDash`・`skillManaCostMultiplier` の計6項目をログイン／リロード時に自動同期します。
  - **サーバープリセット刷新 (`docs/server-presets/`)**: `default` / `multiplayer-safe` / `multiplayer-simple` の全44項目対応に加え、旧版相当の圧倒的原作無双設定に戻せる **`eminence_shadow-common.lore-overpowered.toml`** を新設しました。

## [1.1.0] - 16-Origin Selection, Jet-Black Slime Orb, Shadow 1,000 HP Apex Rebalance, Race Villages & Official Character Art Overhaul (Forge 1.20.1)

### English
- **Demon Possessed encounters**. Each vanilla village church has an 80% chance to spawn one Possessed, including churches in existing worlds. Increased the chance in abandoned race villages from 65% to 90% and the natural spawn weight in dark areas from 10 to 30.
- **16-Character Playable Origin Selection System (`origin_selector`, `CharacterOrigin`, `CharacterOriginTraits`, `CharacterSelectionScreen`)**:
  - Receive the **Origin Selection Grimoire (`origin_selector`)** on first join when `starterOriginSelector = true`. Right-click it whenever you want to choose a character.
  - Interactive UI displaying **all 16 playable Origins** (**Shadow, Alpha, Beta, Gamma, Delta, Epsilon, Zeta, Eta, John Smith, Victoria, Claire, Beatrix, Yukime, Aurora, Elisabeth, Fenrir**) with live 64×64 skin head portraits, rotating 3D full-body character model previews, signature weapon icons, and trait breakdowns.
  - **Initial Starter Kit & Survival Anti-Duplication**: Selecting an Origin for the first time grants its 4-piece **Character Attire** set (`character_attire_helmet`, `character_attire_chestplate`, `character_attire_leggings`, `character_attire_boots`, `85%` Mana Conductivity, origin-tinted icons, 3D attire rendering) plus signature weapon(s). Reusing the Grimoire later in Survival switches Origin and re-attunes carried attire without duplicating weapons, while upgrading to Tier-2 Slime Bodysuit seamlessly preserves your chosen Origin and active traits.
  - **Multiplayer Sync & 1st-Person Hand Morph**: Added `OpenOriginSelectionPayload`, `SelectOriginPayload`, `SyncPlayerAppearancePayload`, `PlayerAppearanceCache`, and `ClientPlayerMorphHooks` so vanilla player bodies and first-person arms (`RenderArmEvent`) morph across multiplayer clients.
  - **Origin Traits, Companion Reactions & Admin Controls**: Added per-origin passive combat/mana traits (`CharacterOriginTraits`), origin-aware dialogue from `KagemasuHeroEntity` and `RaceVillagerEntity`, `/mana origin reset` & `/mana origin set <origin>` commands, and custom advancement `origin_awakened` (*A Shadow's New Path*).
- **Jet-Black Slime Orb (`black_slime_orb`) & Slime Equipment Expansion**:
  - Added the spherical malleable black slime weapon (`BlackSlimeOrbItem`, `BlackSlimeShotEntity`, `BlackSlimeShotRenderer`) granting `+1,000` Max MP resonance, `+16.0 MP/s` regen, unlimited Shadow Dash (`Space × 2`), and 5 skills: **Finger Slime Bow** (tap `14.0` / charged `36.0` piercing shot), **Finger Rapid Shot** (5-bolt volley `10.0 × 5`), **Slime Tendril Lance** (14m pulling lance `34.0`), **Slime Shell** (Slime Barrier defense), and **`I am the All-Range Atomic.`** (`750 MP`, 125m radius `1,500` fixed DMG).
  - Added **2-Tier Slime Suit Progression** (`member_slime_suit_*` 85% -> `slime_suit_*` 99%), **`mana_infused_slime`** (hold Right-Click on a plain Slime Ball for 3 seconds to charge it; the Jet-Black Slime Orb is crafted from 4 of them in a 2×2 grid), **`possessed_signal`**, **`slime_multitool`**, **`slime_dart`** (`SlimeDartEntity`), **`super_slime_block`** (`superSlimeBounceMultiplier = 2.2`, advancement `super_slime_bounce`), and **`skill_tuning_table`** (in-world `SimpleWeaponSkillsOnly` 3+1 skill mode tuning).
  - Fixed `beta_bow` hand-transform orientation (`testBetaBowHandTransformOrientation`).
- **Lord Shadow `1,000 HP` Apex Rebalance**:
  - Anchored **Lord Shadow** (`shadow`) at **`1,000.0` Max HP** (`BOSS_MAX_HEALTH = 1000.0D`) as the strongest pinnacle entity across the entire mod.
  - Systematically rebalanced all 26 bosses (e.g., Eta `300`, Gamma `420`, Beta `360`, Epsilon `460`, Zeta `520`, Delta `620`, Alpha `740`, John Smith `680`, Ragnarok `950`, Aurora `820`, Elisabeth `760`, Fenrir `700`), field mobs, player weapons, parry counters, Shadow Garden Rank bonuses, and `I am Atomic.` (`1,000` Normal / `1,500` All-Range / `1,250` Catastrophe / `750` Archetype).
- **Worldgen Race Villages, Abandoned Ruins, Possessed Rescue, Field Enemies & `/shadowbuild`**:
  - Added procedural **Beastkin Villages**, **Elf Villages**, and **Human Villages** (with **Abandoned Village** variants containing probability-spawned **Demon Possessed** `possessed` — a harmless, non-aggressive lump of flesh, `120 HP`).
  - Added natural Overworld enemies: **`bandit`** (`28 HP`), **`bandit_archer`** (`24 HP`), and **`cult_acolyte`** (`40 HP`), plus racial villagers (`beastkin_villager`, `elf_villager`, `human_villager`) with 3D ears/tails (`RaceVillagerEarModel`).
  - Hold `Right-Click` on a **Demon Possessed** for 5 seconds (no medicine needed; *I am Recovery Atomic.* also works) to harvest `mana_infused_slime` and purify her into an allied `shadow_garden_member` (including standard, `665`, `664`, and rare Numbers **Chi / Omega / Pi** with custom trades and `possessed_rescue` / `rare_member_rescued` advancements).
  - Added 12 canonical `.nbt` building templates (`01_alexandria_sanctum` through `12_baron_kagenou_manor`) via `/shadowbuild place` with resident NPCs and `/shadowbuild undo`.
- **Official Anime / Game / LN Faithful Character Art & Attire Overhaul**:
  - Reconstructed canonical `64×64` skins, emissive `_glow.png` maps, and 3D attire atlases (`*_attire.png`) for **Aurora**, **Elisabeth**, **Fenrir**, **Ragnarok**, **Nelson**, and **Olivier** from official anime, mobile game (*Master of Garden*), light novel, and manga visuals:
    - **Aurora**: Dark plum-violet asymmetrical hair with golden bundle cuffs veiling her left violet eye, diamond chest cutout, emerald pendant/waist clasp, sage-teal ruffled skirt cascade, double gold-pinstriped robe sleeves & matte dark pumps (also fixed `AuroraAttireModel` lower-skirt UV overlap).
    - **Elisabeth**: Vibrant straight crimson-ruby hair with temple braid, dark side bows & twin chest locks, crimson eyes, porcelain shoulders with choker/sheer yoke, multi-tiered rose-magenta & burgundy gothic lolita dress, and dark burgundy tights/slippers.
    - **Fenrir**: Serious youthful look with crimson eyes, long ash-silver-white hair with choppy cross-bangs & tied twin front side-locks, high white Cult collar over obsidian gold-filigreed uniform, white surcoat split, snow-white fur shoulder mantle & black-gold pauldrons.
    - **Ragnarok**: Anime Season 2 *Black Rose Demon Beast* aesthetic — bone-ash horns & fanged skull jaw, obsidian chitin carapace, exposed crimson muscular striations, glowing indigo-violet chest/shoulder/wing eye-orbs, dorsal bone spines & blood-red claws.
    - **Nelson**: Authentic shiny bald scalp with spiky ash-grey side/back hair & bushy moustache, wide white Archbishop vestments lined in deep teal & gold with puffy pleated white silk jabot (`bishop_mitre` UV kept transparent to expose his bald crown cleanly).
    - **Olivier**: Pale butter-cream blonde bangs with bronze-gold & turquoise Sanctum forehead emblem, metallic cheek guards, azure eyes, black turtleneck, gold cuirass, dusty steel-blue pleated tunic skirt (black & gold border), white-inlaid gauntlets, bare thigh + garter + steel-blue knee greaves, and double gold-trimmed white cape.
- **New Config Rules (`eminence_shadow-common.toml`) & Advancements**:
  - Added synced & worldgen config options (`simpleWeaponSkillsOnly`, `possessedNaturalSpawn`, `superSlimeBounceMultiplier`, `disabledSkills`, `spawnBuildingNpcs`, `starterOriginSelector`, `commonEnemiesNaturalSpawn` — 21 total options) and expanded total advancements to **19 gameplay + 6 recipe-unlock** advancements.

### 日本語
- **悪魔憑きの出現条件を更新**。既存ワールドを含め、バニラ村の各教会で80%の確率で1体出現します。種族村の廃村では65%から90%に、暗所の自然湧きの重みは10から30に引き上げました。
- **16キャラクター対応「転生選択の魔導書」起源選択＆専用装束システム (`origin_selector`, `CharacterOrigin`, `CharacterOriginTraits`, `CharacterSelectionScreen`)**:
  - 初回参加時（`starterOriginSelector = true`）に**『転生選択の魔導書』(`origin_selector`)**を配布。好きなタイミングで右クリックすると選択画面が開きます。
  - **全16キャラクター**（**シャドウ、七陰7名、ジョン・スミス、ウィクトーリア、クレア、ベアトリクス、ユキメ、アウロラ、エリザベート、フェンリル**）を `64×64` スキン顔アイコン・回転3D全身モデル・代表武器アイコン・特性一覧付きで選択可能。
  - **初回配布＆サバイバル複製防止／Tier-2 継承**: 初回選択時のみ専用装束4部位（`character_attire_*`・魔力伝導率 `85%`・キャラ固有テーマ色アイコン・3D衣装モデル）と代表武器一式を配布。2回目以降のサバイバル再使用時は起源と所持装束の見た目・特性のみを安全に切り替え（武器複製を防止）、上位の正規 **スライムスーツ (`99%`)** へ強化した後も選択した起源の姿・固有特性を継承できます。
  - **マルチプレイ外見同期＆一人称腕置換**: `OpenOriginSelectionPayload` / `SelectOriginPayload` / `SyncPlayerAppearancePayload` / `PlayerAppearanceCache` / `ClientPlayerMorphHooks` により、マルチサーバーでも他プレイヤーの外見・3D衣装および一人称の手 (`RenderArmEvent`) を正確に置換同期。
  - **固有特性・NPC反応・コマンド・進捗**: 各起源の戦闘/魔力特性 (`CharacterOriginTraits`)、仲間や種族村人の専用反応セリフ、`/mana origin reset`・`/mana origin set <origin>` コマンド、進捗 `origin_awakened`（**陰の始まりを継ぐ者**）を追加。
- **丸い黒スライム武器『漆黒のスライム球』(`black_slime_orb`) ＆ スライム便利ギア・ブロック群**:
  - 球状の純粋黒スライム武器 `BlackSlimeOrbItem`（`BlackSlimeShotEntity`）を実装。所持中に最大MP `+1,000`・回復 `+16.0/s`・無制限の瞬駆（`Space × 2`）が可能で、**① 指スライム弓**（タップ `14.0` / チャージ `36.0` 貫通弾）、**② 指連射弾幕**（`10.0 × 5`）、**③ スライム触手槍**（射程14m引き寄せ `34.0`）、**④ スライムシェル防御**（被ダメ75%減＋飛び道具遮断）、**⑤ `I am the All-Range Atomic.`**（`750 MP`・半径125m固定 `1,500` ダメージ）の5スキルを切り替えて発動可能。
  - 2段階スーツ強化（`member_slime_suit_*` `85%` → `slime_suit_*` `99%`）、**『魔力を込めたスライム』**（スライムボールを右クリック長押し3秒でチャージ。4個を2×2でクラフトして漆黒のスライム球に）、**『教団反応の共鳴札』**、**『スライムマルチツール』**、**『スライムダート』**、**『スーパースライムブロック』**（`2.2倍` 跳躍・落下ダメ無効・進捗 `super_slime_bounce`）、**『スキル調整台』**（ゲーム内 `SimpleWeaponSkillsOnly` 簡略モード切替）を追加し、ベータ弓の構え向き（`testBetaBowHandTransformOrientation`）も修正。
- **最高峰「シャドウ `HP 1,000`」基準の全体バランス全面再設計**:
  - **陰の実力者「シャドウ」** を最大体力 **`1,000.0`**（`BOSS_MAX_HEALTH = 1000.0D`）の最上位基準に据え、全26体ボス（イータ `300`・ガンマ `420`・ベータ `360`・イプシロン `460`・ゼータ `520`・デルタ `620`・アルファ `740`・ジョン・スミス `680`・ラグナロク `950`・アウロラ `820`・エリザベート `760`・フェンリル `700` 等）・通常敵・全武器スキル・パリィ・格付けRank補正・`I am Atomic.`（通常 `1,000` / All-Range `1,500`）の戦闘数値を一貫調整。
- **種族村・廃村・悪魔憑き救出・雑魚敵＆ `/shadowbuild` 12種建築システム**:
  - オーバーワールドに **獣人村・エルフ村・人間の村** および **廃村**（確率で無害な肉塊 **悪魔憑き** `possessed` が佇む）がランダム生成。各種族村人（`beastkin_villager` / `elf_villager` / `human_villager`）には3D獣耳・尻尾/エルフ耳モデル（`RaceVillagerEarModel`）を実装。
  - 一般敵として **山賊 (`bandit`)**・**山賊弓兵 (`bandit_archer`)**・**ディアボロス教団員 (`cult_acolyte`)** が自然湧き。
  - **悪魔憑き救出ループ**: 攻撃も暴走もしない肉塊の **悪魔憑き (`120 HP`)** を **右クリック長押し（5秒）**（薬は不要・*Recovery Atomic* でも可）で治療すると **`魔力を込めたスライム`** をドロップし、`shadow_garden_member`（一般・665・664・希少ナンバーズ **カイ / オメガ / パイ**）へと浄化仲間化（専用取引・進捗 `possessed_rescue` / `rare_member_rescued` 対応）。
  - 全12種の原作建築 `.nbt`（`01_alexandria_sanctum`〜`12_baron_kagenou_manor`）を配置／戻せる `/shadowbuild place`・`/shadowbuild undo`（NPC自動配置対応）を収録。
- **公式アニメ／ゲーム／原作準拠キャラクターテクスチャ＆3D衣装の全面再現**:
  - 公式アニメーション・『カゲマス』・原作小説/漫画版ビジュアルに基づき、**アウロラ・エリザベート・フェンリル・ラグナロク・ネルソン・オリヴィエ** の `64×64` スキン、発光マップ (`_glow.png`)、および 3D 衣装アトラス (`*_attire.png`) を再構築：
    - **アウロラ**: 左目（紫瞳）を前髪で半遮蔽した暗紫ロング＆金髪留めカフ、首エメラルドペンダント、金縁ひし形胸元カットアウト、エメラルド腰飾り、セージ系グリーンの多層フリル＆黒コート（`AuroraAttireModel` 背面スカートの UV 重複も修正）。
    - **エリザベート**: 編み込み・黒リボン・胸元垂れ毛を備えた艶のある深紅ロング、紅瞳、肩出し黒チョーカー＆透けヨーク、ローズマゼンタ縁のボルドーゴシックドレス＆濃ワインタイツ。
    - **フェンリル**: 青年期の鋭い紅瞳、不揃い前髪と胸元ツインお下げの銀白長髪、黒金コート下の白立ち襟＆白内裾、雪白の毛皮肩マント＆黒金肩当て。
    - **ラグナロク**: アニメ2期『黒薔薇の悪魔』準拠の灰白色の角・牙付き頭骨顔・漆黒キチン装甲・露出紅筋繊維・胸/肩/翼の青紫発光目玉オーブ・背骨突起＆血紅鉤爪。
    - **ネルソン**: 光沢のあるスキンヘッド・逆立つ灰白側頭部・太眉＆口髭に、白地＋深青緑裏地＆帯・金装飾・白プリーツジャボの大司教法衣（偽司教帽 UV を透過化しスキンヘッドを露出）。
    - **オリヴィエ**: ペールブロンド切り揃え前髪＋聖域ターコイズ金額装飾＋金属頬当て＋青瞳に、黒ハイネック・金胸当て・ダスティスチールブルーのスカート（黒×二重金裾）・黒白籠手・ガーター＆青銀膝当てブーツ・二重金縁白マント。
- **新規コンフィグ7項目 ＆ 進捗拡張**:
  - `eminence_shadow-common.toml` に7種の新設定（計21項目、`simpleWeaponSkillsOnly`・`disabledSkills` のサーバー同期対応を含む）を追加し、進捗を **ゲームプレイ19種＋レシピ自動解放6種** へ拡張。

---

## [1.0.8] - Demon Sword: Bloodfang, Lambda's Black Whip, Eta Eruption, Dimension Mana Fix & HUD Overhaul (Forge 1.20.1)

### English
- **Demon Sword: Bloodfang (`fenrir_katana`) Odachi Overhaul & Blade Orientation Fix**:
  - Investigated Utsusemi sword orientation (first-person and third-person) alongside canon **Demon Sword: Bloodfang**, and rebuilt `build_fenrir_katana()` as a towering fiery blood-red odachi (`2.305` model units, `4.35` blocks world 3rd-person length exceeding wielder height, `652` base faces / `252` glow faces, `display_overrides` support in `write_item_obj_json()`).
  - Corrected `+X` upper-edge curvature (*sori* `0.000 -> +0.242`) so the glowing crimson cutting edge and flame surges sit cleanly on the upper side and the obsidian spine on the `-X` lower side across both 1st-person (`[2.4, 3.8, 0.20]`) and 3rd-person views, with GUI scale `0.68`.
  - Kept registry ID `fenrir_katana` (`29.5D` total damage) with expanded odachi reach (`extraReach` `0.95D -> 1.55D`, exposed via `getExtraReach()`), added critical hit 2-stack Bleed + flame spark particles, added a `2.15F` blood-flame odachi slash (`22.0F`) to Skill 1 (`Bloodfang Utsusemi`) alongside 5 homing `UtsusemiSwordEntity` blades, added flame aura to Skill 2 (`Atomic Utsusemi`), and added a directed `2.10F` wave (`34.0F`) alongside 5 homing blades for `KagemasuHeroEntity` (`FENRIR`).
  - Updated EN/JA names, lore, passive text, and summon dialogue to canon `Demon Sword: Bloodfang`.
- **GUI / HUD Z-Order Above Chat Screen (`ChatScreen`)**:
  - Updated `ManaHudOverlay` (`HUD_Z_OFFSET = 500.0F`) and `AtomicClientEffects` (`ATOMIC_OVERLAY_Z_OFFSET = 400.0F`) with `ScreenEvent.Render.Post` hooks so the mana HUD and Atomic overlays render above the chat GUI rather than being obscured behind `ChatScreen`.
- **Bilingual EN/JA Canon Terminology & Translation Review**:
  - Reviewed and unified `en_us.json` and `ja_jp.json` while maintaining 100% key parity: `Mitsugoshi Trading Co.` / `ミツゴシ商会`, `Bushin Festival` / `武神祭`, Mob-Fu techniques, `Diablos` / `Cult of Diablos`, `Mundane Mann`, `Lord Shadow`, `The Chronicles of Master Shadow`, `Velgalta`, `Thirteen Nightblades`, `Bloodfang Utsusemi`, `Atomic Utsusemi`, `I am Atomic.`, and related skill/dialogue/lore strings.
- **Lambda's Black Whip (`lambda_whip`)**:
  - Implemented `ModItems.LAMBDA_WHIP` (`KagemasuRelicSwordItem.RelicTheme.LAMBDA_WHIP`: `+20.5F` bonus damage, `-1.80F` attack speed, `extraReach = 2.25D`, `0.08D` speed bonus), glowing 3D model (`build_lambda_whip`, `EminenceItemRenderer`), crafting recipe (`lambda_whip.json`), sword tag (`data/minecraft/tags/items/swords.json`), advancement unlock (`netherite_relic_weapons.json`), Creative tab entry, and `KagemasuHeroEntity` (`LAMBDA`) weapon assignment.
  - Added Bleed/Blindness/Weakness melee lashes, Skill 1 **Battle Command** (pulling slime spear + AoE damage/debuffs + ally heal/Strength rally), and Skill 2 **Raging Whip** (triple sweeping slashes + twin pulling spears + Daraku/Bleed/Blindness + ally heal/Strength/Speed/Absorption).
- **Eta's Slime Ground-Eruption & Overhead Falling Swords (`EtaSlimeSwordEntity`)**:
  - Added `EtaSlimeSwordEntity` & `EtaSlimeSwordRenderer` (`GROUND_SWORD_COUNT = 5`, `AWAKENED_SWORD_COUNT = 7`, `POOL_SPREAD_TICKS = 12`, `LAUNCH_UPWARD_VELOCITY = 1.05D`, `OVERHEAD_DROP_HEIGHT = 7.0D`): spreads a slime pool beneath enemies, erupts upward slime swords to launch them into the air, and drops summoned swords from overhead.
  - Added as Skill 6 (`Slime Eruption: Falling Blades`, `COST_SLIME_SWORD_ERUPTION = 28.0F * SLIME_CONDUCTIVITY`) on `EtaArtifactItem` and integrated into `EtaEntity` AI (`LabAction.SLIME_SWORD_ERUPTION`).
- **Aurora Increased Red Mana Orbs & Glow Halo**:
  - Increased red mana orb counts in `AuroraMagicAttackEntity` (`PLAYER_RED_ORB_COUNT = 5`, `BOSS_SPECIAL_ORB_COUNT = 5`, `BOSS_ULTIMATE_ORB_COUNT_PHASE1 = 6`, `BOSS_ULTIMATE_ORB_COUNT_AWAKENED = 8`) and added an outer glow halo in `AuroraMagicAttackRenderer`.
- **3D Model Asset Hygiene**:
  - Removed unused comments from the OBJ and MTL model files.
- **Dimension-Change Mana Cap & Slime Suit Disguise Fix (`PlayerManaCapabilitySlot`, `ModCapabilities`, `PlayerMana`, `SlimeArmorEvents`)**:
  - Fixed `PlayerManaProvider` returning an invalidated `LazyOptional` after dimension transfers (Nether / End return) and respawn `reviveCaps()` by backing it with `PlayerManaCapabilitySlot` and guarding `AttachCapabilitiesEvent<Entity>` against duplicate attachment.
  - Preserved Slime Bodysuit piece count, held-weapon Max MP / regeneration resonance bonuses, and `V`-key Civilian Disguise state across NBT serialization (`deserializeNBT`), network sync (`syncFrom`), server clones (`resetTransientStateAfterClone`), client clones (`ClientPlayerNetworkEvent.Clone`), and dimension transitions (`SlimeArmorEvents.refreshAndSyncMana`).
- **Ergonomic HUD & Screen FX Overhaul (`ManaHudOverlay`, `AtomicClientEffects`)**:
  - Enforced WCAG 2.1 AAA (>= 7:1) contrast ratios (`ensureMinContrastOnDark`), toned border colors, compact obsidian cards, responsive layout calculation (`computeLayout`) avoiding offhand hotbar and subtitle overlaps across GUI scales, side-by-side Tactical Action row with Alpha Dash recharge stripe, Eta Target HP bar with zero-overlap Target Marks pill, and concise EN/JA HUD labels.
  - Replaced harsh 6px solid Atomic Mist/Barrier screen borders with a 3-step soft edge vignette, eased pre-detonation blackout alpha (`0.98F -> 0.86F`), and capped release flash alpha (`0.72F`).
- **Gameplay Audit Fixes & Rendering/Networking/Asset Optimizations**:
  - Fixed Beta/Zeta resonator guidance tooltips, Alpha Sword / Beta Bow tooltips, Recovery Atomic ally filtering (treating Fenrir, Ragnarok, Nelson, and Sanctuary Olivier clones as Shadow's hostiles), fan-slash yaw ordering, Mist / near-death / Atomic invulnerability & auto-parry retention across hotbar swaps, `MobSecretArtsItem` skill lock, Gamma trip & Jimina Phase 1 self-Slowness exemptions, Aurora ultimate caster Speed buff, combat mark cleanup & resync, Zeta backstab & particle/sound polish, Beta overcharge audio & Healing Rain duplicate heal, and Eta particle line / spawn accuracy.
  - Skipped buffer writes on empty Atomic overlays, reused HUD/chant text widths, 48 attire-model physics scratch vectors, and 4 projectile quaternions, consolidated player capability caching, batched Lambda whip particles from 8 packets to 1 packet per recipient (`WhipTrailPayload`), compressed `.obj` / `.png` assets, and removed 38 unreferenced legacy icon textures (`-133,311 bytes` raw assets).

### 日本語
- **魔剣『血牙』（`fenrir_katana`）原作準拠の大太刀リファイン ＆ 刀身の向き修正**:
  - 1人称・3人称の双方で空蝉の剣の向き（赤い刃と灰色の棟の上下逆転）を調査し、原作の**魔剣『血牙』**として `build_fenrir_katana()` を再構築（モデル長 `2.305`、3人称実寸 `4.35` ブロックの身の丈超え血紅色大太刀、ベース `652` 面 / 発光 `252` 面、`write_item_obj_json()` に `display_overrides` を追加）。
  - `+X` 側を上刃・反り方向（`0.000 -> +0.242`）として統一し、高輝度の血紅色刃・炎エフェクトを `+X`（上側）、黒曜石の棟を `-X`（下側）に配置。1人称フレーミング `[2.4, 3.8, 0.20]`、GUI スケール `0.68` で 1人称／3人称どちらでも正しく上刃になるよう修正。
  - レジストリ ID `fenrir_katana`（合計攻撃力 `29.5D`）を維持しつつ大太刀リーチを拡大（`extraReach` `0.95D -> 1.55D`、`getExtraReach()` 追加）、クリティカル時 2 スタック出血＋炎粒子を追加、スキル 1「空蝉の血牙」に追尾剣 5 本に加えて `2.15F` 血炎大太刀斬撃（`22.0F`）を追加、スキル 2「空蝉の亜斗美吊苦」に炎オーラを追加、`KagemasuHeroEntity`（`FENRIR`）の特殊技に追尾剣 5 本＋方向性波動（`2.10F` / `34.0F`）を追加。
  - 日英アイテム名・説明文・パッシブ・召喚台詞を原作準拠の「魔剣『血牙』 / Demon Sword: Bloodfang」へ更新。
- **GUI / HUD の最前面描画（チャット欄による被り防止）**:
  - `ManaHudOverlay`（`HUD_Z_OFFSET = 500.0F`）および `AtomicClientEffects`（`ATOMIC_OVERLAY_Z_OFFSET = 400.0F`）に `ChatScreen` 表示中の `ScreenEvent.Render.Post` 描画と Z オフセットを実装し、チャット画面の下に埋もれないよう最前面へ引き上げ。
- **日英翻訳・原作固有名詞の全面見直し（キー 100% 一致維持）**:
  - `en_us.json` / `ja_jp.json` のキー完全一致を保ったまま、原作各言語版の公式表記を精査・統一（`ミツゴシ商会`、`武神祭`、モブ式奥義、`Diablos` / `Cult of Diablos`、`Mundane Mann`、`Lord Shadow`、`The Chronicles of Master Shadow`、`Velgalta`、`Thirteen Nightblades`、`Bloodfang Utsusemi`、`Atomic Utsusemi`、`I am Atomic.` など）。
- **ラムダの黒鞭（`lambda_whip`）の実装**:
  - `ModItems.LAMBDA_WHIP`（`KagemasuRelicSwordItem.RelicTheme.LAMBDA_WHIP`: 攻撃補正 `+20.5F`、攻撃速度 `-1.80F`、`extraReach = 2.25D`、移動速度 `+0.08D`）、発光 3D モデル（`build_lambda_whip` / `EminenceItemRenderer`）、クラフトレシピ（`lambda_whip.json`）、剣タグ（`swords.json`）・レシピ解放進捗（`netherite_relic_weapons.json`）・クリエイティブタブ登録、`KagemasuHeroEntity`（`LAMBDA`）装備設定を追加。
  - 通常攻撃で出血（クリティカル時は暗闇・弱体化追加）、スキル 1「バトルコマンド」（引き寄せスライム鞭槍＋範囲出血/暗闇/弱体化＋味方回復・攻撃上昇）、スキル 2「レイジングウィップ」（3 連斬撃＋引き寄せ双槍＋出血/堕落/暗闇＋味方全体回復・攻撃/俊敏/衝撃吸収バフ）を実装。
- **イータのスライム地裂・上空落剣攻撃（`EtaSlimeSwordEntity`）の実装**:
  - 新エンティティ `EtaSlimeSwordEntity` / `EtaSlimeSwordRenderer` を追加（`GROUND_SWORD_COUNT = 5`、覚醒時 `AWAKENED_SWORD_COUNT = 7`、`POOL_SPREAD_TICKS = 12`、`LAUNCH_UPWARD_VELOCITY = 1.05D`、`OVERHEAD_DROP_HEIGHT = 7.0D`）。地面にスライムを撒き散らし、下から生える生成剣で敵を打ち上げた後、上空から剣を落として追撃。
  - プレイヤー用 `EtaArtifactItem` に第 6 スキル「スライム剣・地裂落剣」（`COST_SLIME_SWORD_ERUPTION = 28.0F * SLIME_CONDUCTIVITY`）を追加し、`EtaEntity` ボス AI にも `LabAction.SLIME_SWORD_ERUPTION` を統合。
- **アウロラの魔力の塊（赤い魔力オーブ）増加と発光輪強化**:
  - `AuroraMagicAttackEntity` の赤い魔力オーブ生成数を増加（`PLAYER_RED_ORB_COUNT = 5`、`BOSS_SPECIAL_ORB_COUNT = 5`、`BOSS_ULTIMATE_ORB_COUNT_PHASE1 = 6`、`BOSS_ULTIMATE_ORB_COUNT_AWAKENED = 8`）し、`AuroraMagicAttackRenderer` に外周ハロー（光環）描画を追加。
- **3D モデルメタデータの整理（モデラー共有対応）**:
  - OBJ・MTLモデルファイルから不要なコメントを削除。
- **別ディメンション移動時のマナ上限固定＆スライムスーツ偽装不具合の修正**:
  - `PlayerManaCapabilitySlot` 導入と `AttachCapabilitiesEvent` 二重登録ガードにより、ネザー／エンド往復やリスポーン（`reviveCaps()`）後に `LazyOptional` が無効化され、最大 MP が `1,000` に固定されたり `V` キーでの日常服偽装切替が効かなくなる不具合を修正。
  - `deserializeNBT` / `syncFrom` / `resetTransientStateAfterClone` / `ClientPlayerNetworkEvent.Clone` / `SlimeArmorEvents.refreshAndSyncMana` を整備し、スライムスーツ部位ボーナス・武器共鳴ボーナス・偽装状態をディメンション移動や死亡リスポーン後も正確に復元・即時同期。
- **HUD / 画面エフェクトの視認性・操作性全面改善（WCAG AAA 高コントラスト＆非重畳レイアウト）**:
  - `ManaHudOverlay` で WCAG 2.1 AAA 基準（コントラスト比 7:1 以上：`ensureMinContrastOnDark`）の配色・境界線トーン制御・コンパクトカード化・GUI スケール／オフハンド／字幕との重なりを回避するレスポンシブ配置（`computeLayout`）・アルファ剣「連閃」チャージバー・イータ解析対象 HP バー・重なりなしの刻印ピルを実装し、EN/JA の HUD 表示文言も簡潔化。
  - `AtomicClientEffects` の霧化／スライム防壁の 6px 単色ベタ枠を 3 段階ソフトビネットへ刷新し、Atomic 解放直前の暗転アルファ（`0.98F -> 0.86F`）および閃光最大アルファ（`0.72F`）を緩和して目の疲労を軽減。
- **実装監査不具合修正・描画/通信/配布アセットの軽量化**:
  - ベータ/ゼータ共鳴器の攻略案内・アルファ剣/ベータ弓ツールチップ修正、フェンリル/ラグナロク/ネルソン/オリヴィエ複製体の敵味方判定修正、発動中持ち替え時の無敵・自動パリィ維持（モブ式奥義ロック・ガンマ転倒/ジミナ自己鈍足除外・アウロラ俊敏付与先修正含む）、刻印削除/再同期、ゼータ/ベータ/イータ/アウロラの粒子・音量・座標精度を修正。
  - 空オーバーレイのバッファ操作省略、HUD 文字幅/衣装モデル物理演算 48 箇所/飛翔体 4 種のスクラッチ再利用、プレイヤー能力キャッシュ集約、ラムダ鞭パーティクル送信の 1 パケット集約（`WhipTrailPayload`）、OBJ/PNG 圧縮および未使用アイコン 38 点削除（`133,311` バイト削減）を実施。

---

## [1.0.7] - Zenith Atomic Overhaul, Utsusemi Homing Blades & Dragon, Aurora Blood Magic & Balance (Forge 1.20.1)

### English
- **Skyward "I am Atomic" (`CAST_MODE_ZENITH`) Overhaul**:
  - Changed skyward Zenith Atomic to deal zero entity damage (`doesCastModeDealDamage`).
  - Added rapid pre-release dome collapse (`computeZenithCollapseScale`) followed immediately by sustained purple-white light emission (`computeZenithLightEmissionIntensity`).
  - Emphasized deep purple dome hues and added digital/geometric shell effects evoking an atomic nucleus, orbiting electron orbitals, and stepped PCB electronic circuit traces (`AtomicBlastRenderer`), alongside a dome-sized ground magic circle matching the dome radius while keeping the effects around the caster identical to Normal Atomic.
  - Reduced interior screen overlay & fog tinting inside the dome to a subtle light-purple wash (`AtomicClientEffects.computeZenithInteriorTintAlpha`).
- **Utsusemi Blood Fang (`空蝉の血牙`) & Utsusemi Atomic (`空蝉の亜斗美吊苦`) Overhaul**:
  - Implemented `UtsusemiSwordEntity` & `UtsusemiSwordRenderer`:
    - *Utsusemi Blood Fang* summons 5 swords around the caster, points their blade tips toward the target, and launches them in homing arcs.
    - *Utsusemi Atomic* (Fenrir's Katana & Jet-Black Sword) summons 9 swords with all tips pointing straight upward (`+90°`), then transforms them sequentially one by one into 9 `UtsusemiDragonEntity` (`UtsusemiDragonRenderer`) dragons that swarm, chase targets, and execute two-stage jaw crunch attacks.
- **Witch's Scythe (`魔女の大鎌`) & Blood Queen's Scythe (`血の女王の鎌`) Overhaul (`AuroraMagicAttackEntity` & `AuroraMagicAttackRenderer`)**:
  - *Witch's Scythe — Crimson Lance Assault (`赤き槍の強襲`)*: Spawns a pulsing crimson mana orb that shoots fluid, water-like magic jets curving in mid-air to track targets.
  - *Witch's Scythe — Fragment of Calamity: Dark Scythe (`災厄の一端・暗き大鎌`)*: Unleashes dark crimson-violet scythe waves, Bleed + Magic Inhibition, and blood-lightning bursts.
  - *Blood Queen's Scythe — Blood Downpour (`血の驟雨`)*: Manifests airborne undulating blood pools that extend curved blood lances bending through mid-air to track and impale targets.
  - *Blood Queen's Scythe — Blood Twin Shadows (`血の双影`)*: Enriched with abundant blood effects—erupting 6 airborne blood pools with curving lances alongside two crossing slashes and a central slash, deep Bleed (`+3`), Magic Inhibition, dual blood rings, and vampiric healing.
- **Game Balance Adjustments**:
  - Tuned Aurora (boss stats & *Witch's Scythe*) to be strictly stronger than Utsusemi/Fenrir (*Demon Katana: Utsusemi* & *Jet-Black Sword* Utsusemi Atomic).
  - Scaled Zeta's (`ZetaEntity` and `ZetaDaggerItem`) overall attack damage, melee magic bonuses, and skill/parry damage to `0.8x`.

### 日本語
- **空に向かって放つ「I AM ATOMIC」(`CAST_MODE_ZENITH`) の改修**:
  - ダメージを与えない仕様へ変更しました。
  - 発動時にドームが一瞬で収縮し、直後に瞬時発光して一定時間維持する演出へ刷新しました。
  - ドームの紫色を強調し、原子核・電子軌道・電子回路を連想させるデジタル＆幾何学エフェクトでドームを包むとともに、ドーム展開と同じ円の大きさの魔法陣を地面に展開し、プレイヤー周囲の演出は通常のアトミックと共通化しました。
  - ドーム内部の画面・霧の着色を、視界を妨げない薄紫程度に抑えました。
- **空蝉の血牙の改修 (`UtsusemiSwordEntity`)**:
  - 使用者周囲に5本の剣を召喚し、剣先が攻撃対象の方向を向いたうえで、各剣が対象を追尾しながら飛翔して攻撃するよう刷新しました。
- **空蝉の亜斗美吊苦の改修 (`UtsusemiSwordEntity` / `UtsusemiDragonEntity`)**:
  - 使用者の周囲に9本の剣をすべて剣先上向きで召喚し、発動時に剣が1本ずつ順番に9体のドラゴンへと変化して、9体それぞれが対象を追尾し噛み砕くように攻撃する仕様へ刷新しました（『妖刀・空蝉』および『漆黒の剣』へ実装）。
- **魔女の大鎌＆血の女王の鎌の改修 (`AuroraMagicAttackEntity`)**:
  - **魔女の大鎌『赤き槍の強襲』**: 赤い魔力の球を生成し、水を噴射するような流動的エフェクトの魔力を放出して空中で曲がりながら対象を追尾します。第2スキルは **『災厄の一端・暗き大鎌』** として暗紅紫の大鎌連撃＆紫電血魔力バーストを放ちます。
  - **血の女王の鎌『血の驟雨』**: 空中に血液の溜まりを生成し、そこから伸びた血液の槍が空中で軌道を曲げながら対象を追尾して突き刺さります。
  - **血の女王の鎌『血の双影』**: 血液演出を大幅強化し、空中の血液溜まり6基からの曲折追尾槍・深紅の交差斬撃2発と中央斬撃1発・出血3スタック・血霧＆吸血回復を放ちます。
- **ゲームバランス調整**:
  - 空蝉の技のオリジナルであるアウロラ（ボス性能・『魔女の大鎌』）が、フェンリル／『妖刀・空蝉』／空蝉の亜斗美吊苦より強くなるよう性能を調整しました。
  - ゼータ（ボス『ゼータ』および『影の双剣』）の全体の攻撃力・スキル火力を `0.8倍` に調整しました。

---

## [1.0.6] - Visual Overhaul, Ep. 20 Dome Atomic & Dedicated 3D Models (Forge 1.20.1)

### English
- **New Mod Icon**:
  - Updated `logo.png` and documentation/release icon assets (`400x400` RGBA PNG) with the newly provided Shadow artwork.
- **3D Sculpted Shadow Coat Overhaul & Dynamic Billowing Physics (`ShadowCoatModel`, `SlimeArmorModel`)**:
  - Overhauled Shadow's 3D coat geometry and `256x256` double-sided texture (`shadow_coat.png`) + full-bright emissive overlay (`shadow_coat_glow.png`) and custom Slime Suit armor item icons (`slime_suit_*.png`):
    - **Hood & Gold-Aglet Ribbons**: 45-degree rotated 3D forehead diamond crest (`♦`), sloped purple-lined brow arches, neck drapes, 2-stage tapered assassin hood peak, and 3-joint billowing ribbons terminating in 3D gold aglet ornaments.
    - **3-Stage Giant Wing Collar, Amethyst Brooch & Chevron Breastplate**: Continuous throat-to-shoulder collar sweeps, recessed royal-purple inner liners, pointed wing apexes, rear gold collar crest, 45-degree gold-bezeled glowing amethyst throat brooch (`♦`), 3D chevron-ribbed slime breastplate, gold-notched lapels, enclosed side walls, dorsal spine diamond core, and wrapped front/back X-belts.
    - **Sleeves, 3-Joint 9-Panel Tattered Skirt, Glider Wings & V-Winged Boots**: Bicep strap buckles, twin raised forearm gold rings, 2-stage flared royal-purple bell cuffs, 3-joint 9-panel tattered trench coat skirt (adding front-diagonal lapel sweeps and alpha-cutout ragged streamer tips `_tip`), 2-stage articulated slime glider wings, diamond-filigree thigh plates, and 3D V-winged knee boots.
  - Added traveling multi-panel wind wave physics (`CoatPhysics.computePanelRipple`) across all coat skirt panels with phase offsets, organic wind-gust envelopes, and amplified amplitude while sprinting, charging *I am Atomic*, or gliding.
- **Episode 20 Colossal Pre-Blast Dome & Zenith Sublimation Pillar**:
  - Faithfully reproduced the TV Anime Season 1 Episode 20 sequence (`CAST_MODE_ZENITH`) in `AtomicBlastEntity`, `AtomicBlastRenderer`, and `AtomicClientEffects`: **prior to the explosion**, a colossal city-enclosing hemispherical mana dome (`computeZenithPreDomeRadius`, expanding rapidly to 100% `maxRadius` by `"I"`) unfolds over the entire battlefield with 3 concentric dome shells, 16 geodesic meridian circuit ribs, 5 latitude rings, 16 vertical perimeter Nakanishi pylons, city-wide ground circuit traces, ascending zenith convergence waves, a top apex crown seal, and dome boundary containment.
  - Upon `"atomic"` release, instead of cratering the ground, the pre-deployed colossal dome redirects and sublimates straight upward into a massive 3-layer **Zenith Sublimation Pillar** (`computeZenithPillarRadius`) with counter-rotating double helices and 4-tier cloud-parting sky canopy rings—clearing rain/thunderstorms into a starry sky while keeping ground blocks 100% intact.
  - Updated Boss Shadow (`ShadowEntity`) to automatically unleash the Episode 20 Zenith Dome Atomic when casting Normal Atomic during rain or thunderstorms.
- **Dedicated High-Detail Skins, Glow Maps & 3D Attire Models**:
  - **Aurora (`AuroraAttireModel`, `aurora.png`, `aurora_glow.png`, `aurora_attire.png`)**: Rebuilt Aurora's 64×64 slim skin (ruby-crimson eyes, gothic corset with crimson cross-lacing, velvet choker, thigh-high stockings) and added a dedicated 3D model featuring a crimson rose hairpin, 2-joint cheek locks, 3-stage flowing violet hair, 6-panel billowing gothic dress, undulating blood-mana tendrils, detached bell sleeves, and buckled boots.
  - **Yukime — Legendary Golden Nine-Tailed Kitsune (`YukimeAttireModel`, `yukime_glow.png`, `yukime_attire.png`)**: Added sky-blue eye & obi glow map and a dedicated 3D model (`256x256` atlas) featuring 2-stage fox ears, ornate Oiran kanzashi hairpins & chignon, plush white-gold fox-fur shoulder stole, sapphire-indigo & gold brocade Oiran Obi, 5-panel kimono skirt, **9 × 4-segment voluminous golden-furred Kitsune tails** with golden prayer-bead rings, gravity-draped furisode sleeves, white tabi, and lacquered black-gold geta sandals.
  - **Complete 17-Character Canon Skins, Glow Maps & Dedicated 3D Models**: Replaced every remaining shared placeholder (`KagemasuAttireModel`) with anime / *Master of Garden* bespoke 64×64 skins, emissive glow overlays (`lambda_glow.png`, `freya_glow.png`, `lili_glow.png`, `beatrix_glow.png`, `annerose_glow.png`, etc.), dedicated attire atlases (`128x128` / `256x256`), and articulated `AbstractAttireModel` classes across all 17 `KagemasuArchetype` entities:
    - **No. 559 Victoria (`VictoriaAttireModel`)**: Lavender bangs shadowing her left eye, dark veil headpiece with blue diamond gem & horns, gold-trimmed Shadow Garden collar, and 5-panel tattered cape with pale-pink inner lining.
    - **No. 11 Lambda (`LambdaAttireModel`)**: Tanned dark-elf drill instructor skin, ash-grey swept hair, right black eyepatch, officer epaulets & crimson-gold aiguillette cord, belt pouches, and 3-panel split military coat.
    - **No. 13 Nu (`NuAttireModel`)**: Seamless dual-form toggle between Shadow Garden stealth assassin attire (shawl, dagger belt, 3-panel coat) and Mitsugoshi clerk disguise (ribbon tie & vest lapels) with persistent 3-stage chestnut hair.
    - **Blood Queen Elisabeth (`ElisabethAttireModel`, upgraded `256x256`)**: Blood-Moon tiara with ruby veil chains, tall crimson-lined vampire wing collar, 3-stage cascading snow-white hair + side hair wings, floating Blood-Moon sovereign halo, dual-layered progenitor bat wings, undulating crimson blood ribbons, and 5-panel velvet ballgown.
    - **Olivier (`OlivierAttireModel`, `256x256`)**: Elf ears, golden paladin circlet with azure gem, white-gold pauldrons & cuirass, 3-joint radiant angel light wings, floating Sanctum Halo, cerulean-lined cape, and armored skirt.
    - **Hero Freya (`FreyaAttireModel`)**: Royal gold crown-diadem, platinum-silver braids, sovereign mantle & lion-crest pauldrons, 3-joint golden-crimson heroic wings, crimson-lined royal cape, and tassets.
    - **Saintess of Salvation Lili (`LiliAttireModel`)**: 2-stage golden leopard ears, saintess circlet & veil, white-gold priestess shawl, 3-joint radiant saintess wings, 3-segment golden leopard tail, and 4-panel flowing saintess robes with front sash.
    - **War Goddess Beatrix (`BeatrixAttireModel`)**: Elf ears, pale platinum-blonde locks, lowered traveler hood collar & shoulder mantle, 5-panel billowing traveler cloak, slim combat bracers, and thigh-high riding boots.
    - **Claire Kagenou (`ClaireAttireModel`)**: Jet-black hair with crimson rear ribbon, Midgar navy-gold academy collar & ribbon, pleated skirt, glowing left-arm Aurora stigma band, plus awakened Aurora mana veil ribbons & seal ring.
    - **Annerose Nichtsehen (`AnneroseAttireModel`)**: Cobalt-blue bob cut with silver-gold hairband, silver-cobalt Vegalta cuirass, asymmetric pauldrons, articulated half-cape, and pleated combat tunic skirt.
    - **Jack the Ripper (`JackRipperAttireModel`)**: Cracked porcelain jester mask, 2-joint drooping bell hat tails, crimson ruffled collar, 4-panel harlequin coattails, 3 orbiting lethal playing cards, and curled jester boots.
    - **Jimina Seinen (`JiminaAttireModel`)**: Overhanging shaggy dark bangs, messy rear hair, shabby shoulder mantle, plain worn left-hip scabbard (`saya`), tattered apprentice cloak, and cloth-wrapped boots.
    - **Aurora, Yukime (9×4-segment golden kitsune tails), Ragnarok, Fenrir & Nelson**: Complete dedicated 3D models & textures wired via `EminenceShadowClient` and `KagemasuHeroRenderer`.
- **100%-Fidelity Performance Optimization**:
  - Added precomputed dome-vein, meridian rib, latitude ring, and magic-circle LUTs, double-precision helix angle-addition recurrence, zero-allocation camera-relative math, and hoisted integer RGBA colors in `AtomicBlastRenderer`, `AtomicClientEffects`, and projectile renderers.
  - Eliminated per-frame heap allocations across coat skirt ripple and Yukime 9-tail kinematics (`PanelRippleScratch`, `KitsuneTailScratch`), cached HUD string/component widths in `ManaHudOverlay`, and cached `ForgeConfigSpec` reads in `Config` via `ModConfigEvent`.
  - Added lock-free volatile idle fast-paths on active server/client tracking sets (`SlimeArmorEvents`, `AtomicBlastEntity`, `ShadowEntity`, `JohnSmithEntity`, `KagemasuHeroEntity`, `CombatMarkHelper`), cached synced entity metadata and projectile velocity rotations, merged barrier containment entity scans, and tightened chunk/section/Y-bounds loops in `SphereDestroyer` and `DirectionalDestroyer` while preserving 100% visual, numerical, and claim/permission fidelity.

### 日本語
- **新MODアイコンの刷新**:
  - 新アイコン画像を `400×400` RGBA PNG へ変換し、`logo.png` およびドキュメント／リリース用アイコン一式へ反映しました。
- **シャドウの3Dロングコート全面改修＆多関節揺らめき物理演出 (`ShadowCoatModel`, `SlimeArmorModel`)**:
  - シャドウの3Dコート造形および表裏塗り分け `256×256` テクスチャ（`shadow_coat.png`）・3Dコート発光レイヤー（`shadow_coat_glow.png`）・スライムスーツ防具アイコン4種（`slime_suit_*.png`）を全面的に作り込みました：
    - **目深フード＆3関節金金具リボン**: 45°回転立体ダイヤ紋章（`♦`）、紫裏地付き傾斜ブラウアーチ、首元ドレープ、2段テーパー後頭部フード、先端に金の飾り金具（アグレット）を備えた3関節リボン。
    - **3段巨大立ち襟・紫宝玉ブローチ・V字リブ胸甲・金ノッチ付きラペル**: 喉元からの連続襟スイープ、段差付きロイヤルパープル内張り、鋭角な襟先端、45°金枠アメジスト宝玉ブローチ（暗所発光）、V字シェブロン構造の3Dスライム胸部装甲、金ノッチピーク付きラペル、脇腹サイドパネル、背骨ダイヤコア、表裏交差Xベルト。
    - **袖・3関節9パネル裂け裾・2関節滑空翼・V字ウィング長靴**: 二の腕金バックル、前腕2連金リング、2段フレアのロイヤルパープル×金ベルカフス、前身頃からのフロントスイープを加えた **3関節×9パネル構成の裂けたロングコート裾**（先端アルファ抜きダメージ加工）、2関節スライム滑空翼、太ももダイヤ紋様プレート、立体V字ウィング付きニーブーツ。
  - 各コート裾パネルに左右位相差の伝播波と突風エンベロープを与える `CoatPhysics.computePanelRipple` を実装し、待機時の微風・ダッシュ・Atomic詠唱・滑空に応じて上段→中段→裂けた裾先端へと立体的に波打つよう強化しました。
- **アニメ第20話 事前展開・超巨大ドーム＆天蓋昇華ピラー完全再現**:
  - `CAST_MODE_ZENITH` の演出・物理をアニメ1期第20話（王都決戦 vs ベアトリクス＆アイリス）通りに全面刷新：**爆発前の溜め・詠唱段階から**、王都全域を包み込む **超巨大な3層青紫半球魔力ドーム（`computeZenithPreDomeRadius`：詠唱『I』の時点で最大半径 `maxRadius` に到達）** を事前展開します。ドーム表面の測地線回路リブ（経線16本＋緯線5段）、外周16本の垂直魔力パイロン、全域へ走る直角魔力回路網、ドーム壁面を頂点へ駆け上がる天頂収束リング、ドーム頂上の天蓋魔法陣、およびドーム外周の逃走阻止結界を実装しました。
  - 発射（`releaseTick`）の瞬間、地上のブロックを一切破壊せず、事前展開された超巨大ドームの全魔力を垂直真上（天頂）へ偏向・昇華させ、二重螺旋を伴う極大の3層 **天蓋昇華ピラー**（`computeZenithPillarRadius`）と4層の雲割りスカイリングで雨雲・雷雲を一撃で吹き飛ばし快晴の星空へと変えます（シャドウボスも雨天・雷雨時に自動発動）。
- **アウロラ・伝説の金毛九尾 ユキメ・敵ボス専用の精細スキン＆3Dモデル**:
  - **アウロラ (`AuroraAttireModel`)**: スキン（紅玉の瞳、チョーカー、深紅編み上げゴシックコルセット、ニーハイ）を刷新し、薔薇髪飾り・2段姫カット・3段ロング紫髪・6枚2関節ドレス・血魔力触手・ベル袖・ゴシックブーツを備えた専用3Dモデルを構築しました。
  - **伝説の金毛九尾 ユキメ (`YukimeAttireModel`)**: 空色の瞳＆帯宝石の発光レイヤーを追加し、2段狐耳・花魁簪＆日本髪・白金狐毛皮ストール・紺金錦帯＆垂れ帯・5枚着物・**金色珠輪付きの9×4関節「金毛九尾」**・振袖垂れ・白足袋＆黒金高下駄の専用3Dモデル（256×256）を構築しました。
  - **全17体 Kagemasu／アニメ原作キャラクター専用スキン・発光レイヤー＆3Dモデル完全刷新**:
    - **559番 ウィクトーリア (`VictoriaAttireModel`)**: 左目を隠す藤色前髪、青宝玉＆角装飾付き黒ベール、金縁七陰立ち襟、桃色裏地の5枚ボロマント。
    - **11番 鬼教官 ラムダ (`LambdaAttireModel`)**: 褐色ダークエルフ肌＆右目黒眼帯、灰髪スイープ、教官用エポレット＆紅金飾緒、腰ポーチ、3枚軍服ロングコート。
    - **13番 ニュー (`NuAttireModel`)**: 3段波打ち栗毛を維持したまま、シャドウガーデン暗殺装備とミツゴシ店員変装（リボンタイ＆ベスト襟）をリアルタイム切替。
    - **紅き血の女王 エリザベート (`ElisabethAttireModel`, `256×256`超強化)**: ルビー鎖付きブラッドムーン・ティアラ、真紅裏地の吸血鬼翼襟、3段雪白髪＋横髪翼、浮遊血月輪、二重始祖蝙蝠翼、うねる血のリボン、5枚ベルベット・ボールガウン。
    - **始まりの聖騎士 オリヴィエ (`OlivierAttireModel`, `256×256`)**: エルフ耳、青宝玉付き聖騎士サークレット、白金胸甲＆大肩甲、3関節光の天使翼、浮遊聖域ヘイロー、水色裏地マント＆腰鎧スカート。
    - **不可逆の英雄 フレイヤ (`FreyaAttireModel`)**: 黄金戴冠、白銀三つ編み横髪、獅子肩甲、3関節金紅英雄翼、真紅裏地王マント＆タセット鎧。
    - **救世の聖女 リリ (`LiliAttireModel`)**: 2関節黄金豹耳、聖女サークレット＆ベール、白金ショール、3関節聖女翼、3関節黄金豹尾、4枚聖女ローブ＆前帯。
    - **白銀の剣聖 ベアトリクス (`BeatrixAttireModel`)**: エルフ耳、白金ブロンド髪、フード襟＆肩マント、5枚旅装ロングクローク、金籠手＆乗馬長靴。
    - **クレア・カゲノー (`ClaireAttireModel`)**: 黒髪＆真紅後髪リボン、ミドガル学園襟＆胸リボン、プリーツスカート、左腕アウロラ聖痕バンド、覚醒時ベールリボン＆封印輪。
    - **アンネローゼ (`AnneroseAttireModel`)**: 蒼髪ボブ＆銀金カチューシャ、銀蒼胸甲＆非対称肩甲、片側マント＆プリーツ戦衣。
    - **切り裂きジャック (`JackRipperAttireModel`)**: ひび割れ道化師仮面、2関節ベル帽尾、真紅フリル襟、4枚道化師燕尾コート、周回トランプ3枚、先端カール長靴。
    - **ジミナ・セーネン (`JiminaAttireModel`)**: 目元を覆うボサ髪前髪＆後ろ髪、薄汚れた肩マント、安物木鞘、ボロ修行マント＆布巻きブーツ。
    - **アウロラ・ユキメ・ラグナロク・フェンリル・ネルソン** を含む全17 `KagemasuArchetype` が専用3Dモデルで描画されます。
- **再現度100%維持・徹底パフォーマンス最適化**:
  - `AtomicBlastRenderer`・`AtomicClientEffects`・飛び道具レンダラーに事前計算LUT（ドーム脈動位相・測地線リブ・緯線リング・魔法陣）、倍精度角度漸化式による二重螺旋、ゼロアロケーション視点相対座標、およびRGBA整数色事前変換を実装しました。
  - シャドウのコート波打ちとユキメ九尾モーションの毎フレームレコード生成をゼロ化（`PanelRippleScratch` / `KitsuneTailScratch`）し、`ManaHudOverlay` の文字列幅キャッシュおよび `Config` の `ModConfigEvent` キャッシュを導入しました。
  - アイドル時のロック取得を完全排除する `volatile` 高速パス（`SlimeArmorEvents` / `AtomicBlastEntity` / `ShadowEntity` / `JohnSmithEntity` / `KagemasuHeroEntity` / `CombatMarkHelper`）、同期データ＆速度回転角キャッシュ、結界エンティティ走査の統合、さらに `SphereDestroyer` / `DirectionalDestroyer` のチャンクセクション・Y範囲絞り込みを実施し、描画・数値・保護判定・仕様の再現度100%を維持したまま大幅な軽量化を達成しました。

---

## [1.0.5] - Spec Consistency, Combat Bugfixes & Polish (Forge 1.20.1)

### English
- **Combat Marks & Boss Penetration**:
  - Added dedicated `eminence_shadow:combat_mark` DamageType (in `minecraft:bypasses_armor` tag) so Hellfire (*Gouka*) and Bleed DoTs properly damage Fire/Magic-immune bosses (Shadow, Seven Shadows, Ragnarok, etc.), while staying safely non-lethal (`health > dmg + 1.0`).
  - Changed armor-piercing damage floors (`ShadowCombatHelper`, `ManaBoltEntity`) from `DamageTypes.MAGIC` to `indirectMagic` attributed to the attacker so Shadow's raw magic immunity no longer negates them.
  - Cleared Combat Mark trackers cleanly on player logout.
- **Bosses & Companions**:
  - Fixed `ShadowAtomicGoal` so Shadow correctly switches into Recovery Atomic when eligible and no longer gets stuck re-triggering Atomic.
  - Restored Shadow's Phase 0 Crowbar spawn on `ShadowResonatorItem` usage.
  - Fixed Shadow's Phase 2 single-hit damage cap (honoring `bossSingleHitDamageCapRatio` config and expanding cap cleanly to `1.4x` during Posture Break) and added safe barrier-dome return position probing.
  - Fixed `EpsilonEntity` canceling Feather Glide immediately upon Posture Break.
  - Fixed `KagemasuHeroEntity` (Ragnarok Atomic immunity & exact `2.0x` Posture-Break multiplier; Nelson 99% Nine-Shadow conductivity respect, stopping MP drain after Sanctuary shatter, and `687.0` HP cap for Olivier Clones; Yukime Speed I + Strength I aura near John Smith).
  - Fixed `SevenShadowEntity` sparring HP baseline preservation (`baseUnscaledMaxHealth`) upon recruitment and added persistent tactical `Hold Position` anchor (`12m`/`14m` leash).
- **Atomic Engine, Mana Shield & Weapons**:
  - Wired `Config.BLAST_DAMAGE` into `AtomicBlastEntity`, fixed `a <= getExpandEnd()` final expansion frame, delayed `"i_am_atomic"` advancement grant until release after MP check, added partial mana drain (`PlayerMana.drainUpTo`), extended All-Range lifetime cleanly for large radii, fixed `isFast` client swirl/magic-circle speedup, and updated Recovery Atomic (ally hunger restore + Resistance II + ally-safe `180` boss damage).
  - Fixed `SlimeArmorEvents` (`isActiveAtomicRunning()`, `applySlimeBarrierMitigation` in full-suit absorption, excluding Atomic blasts from Combat Mark multiplier double-dip, reachable shield-flash FX, projectile Posture Break within `24m`, offhand Beta Bow parry AoE, `root` advancement on any Slime piece, `OwnableEntity` kill credit, and Shadow rank-up chat notification).
  - Prevented post-parry friendly bleed-through on `ManaArrowEntity`, `ManaBoltEntity`, and `ManaSlashEntity`.
  - Fixed missing `+3.0` sword base damage in `AbstractSevenShadowWeapon` (all 20 subclass weapons match exact spec values), unconditional `Zekka` application on `ArchetypeBladeItem` Skill 1, full-suit check for `V` morph and server crouch check for Shadow Mastery sword materialization, Mithril HUD label, and added all 11 missing items/weapons to `CreativeModeTabs.COMBAT`.
- **Recipe Advancements, Localization & Documentation**:
  - Added 5 data-driven recipe unlock advancements covering all 51 recipes.
  - Added missing `en_us.json` / `ja_jp.json` keys (`combat_mark` death messages, Mithril HUD, Alpha Sword passive tooltip, Shadow Mastery chat fix, gender-neutral companion error).
  - Synchronized `WIKI_SPECIFICATION.md`, `README.md`, and `wiki/01`–`08` (completely rewriting corrupted `wiki/03`–`08` files).

### 日本語
- **戦闘印（火傷・業火・出血）とボス貫通修正**:
  - 専用ダメージ種別 `eminence_shadow:combat_mark`（`bypasses_armor` タグ所属）を新設し、炎・通常魔法耐性を持つシャドウやラグナロク等のボスにも業火・出血DoTが非致死ガード付きで正常に通るよう修正。
  - `ShadowCombatHelper` / `ManaBoltEntity` の貫通保証ダメージを攻撃者帰属の `indirectMagic` に変更し、シャドウの魔法無効化に遮断されないよう修正。
- **ボス＆仲間の挙動修正**:
  - シャドウの「リカバリー・アトミック」判定タイミングを修正し、発動可能時の即時遷移および通常アトミックの無限ループを解消。
  - `ShadowResonatorItem` 召喚時に第0形態のバールが消失する不具合を修正、第2形態の単発上限設定連動＋体勢崩壊時の `1.4倍` 緩和、結界ドーム引き戻しの安全着地探索を実装。
  - イプシロンの体勢崩壊時にフェザーグライドを即解除するよう修正。
  - ラグナロク（アトミック完全無効＋体勢崩壊倍率を正確に合算 `2.00倍` へ修正）、ネルソン（味方七陰の99%伝導率適用、聖域崩壊後のMP吸収停止、オリヴィエ・クローンHP上限 `687.0`）、ユキメ（ジョン・スミス近接時の移動速度I付与）を修正。
  - 七陰の模擬戦スケーリング前の基礎HP保持と、追従モード「待機（Hold Position）」アンカー（半径12m/14m・NBT永続化）を実装。
- **アトミック・魔力シールド・武器の修正**:
  - `Config.BLAST_DAMAGE` をアトミック威力の計算に接続し、最大膨張フレーム（`a <= getExpandEnd()`）、解放成功後の実績付与、不足時の部分消費（`drainUpTo`）、極大半径時の寿命延長、`isFast` 魔法陣高速化、リカバリー・アトミックの満腹度回復＋耐性II＋ボス180ダメージを追加。
  - `SlimeArmorEvents` でチャージ中のみの無敵化・通常バリア軽減併用・パリィ時ボス体勢崩壊（24m以内）・オフハンドベータ弓対応・ペット/ドローン撃破クレジット帰属を修正し、反射後の弾体味方貫通バグを修正。
  - 七陰武器共通基底（`AbstractSevenShadowWeapon`）に欠落していた剣基礎ダメージ `+3.0` を復元し全20種を仕様値へ統一。クリエタブ未登録11種追加、ミスリルSword専用HUD表記、フルスーツ必須の `V` 変身、サーバー側スニーク検証を実装。
- **レシピブック解放・翻訳・ドキュメント全面改訂**:
  - 全51レシピを素材入手で段階解放する5つのレシピ進捗（Advancement）を追加し、翻訳漏れ（`650` キー完全一致）と破損していた `wiki/03`〜`08` を全面修正。

## [1.0.0] - Initial Release (Forge 1.20.1)

### English
- **Initial Official Release (`v1.0.0`) for Minecraft Forge 1.20.1 (`47.4.28` / `[47,)`).**
- **Core Mana & Slime Bodysuit System**:
  - Added 99% Mana Conductivity Slime Bodysuit (4 armor pieces), Mana Shield damage-to-MP conversion, full 3D Shadow transformation with dynamic coat physics, civilian disguise toggle, and empty-hand Jet-Black Sword materialization.
- **Four Canonical Stances of *"I am Atomic."***:
  - Implemented Standard Sphere, Directional Piercing Beam (Ep. 5), Skyward Pillar (Ep. 20), *All-Range Atomic*, *Recovery Atomic*, *Archetype Atomic*, and *Catastrophe Atomic* with cinematic chant typography, pre-blast silence contrast, and procedural audio synthesis.
- **Combat Mechanics**:
  - Added Slime Guard, Just-Guard Parry Counter (+25 MP & Posture Break), Shadow Garden Mastery Rank progression (Rank 0–8), and high-speed aerial/ground dashes (`Space × 2`).
- **25+ Custom 3D Weapons & Consumables**:
  - Added signature 3D weapons and multi-skill kits (`Z` key cycling) for Shadow, John Smith, Jimina Seinen, Cid (48 Mob-Fu Secret Arts), all Seven Shadows (Alpha, Beta, Gamma, Delta, Epsilon, Zeta, Eta), the Three Heroes (Olivier, Freya, Lili), Aurora, Elisabeth, Yukime, Beatrix, Annerose, Jack the Ripper, Fenrir, Nelson, and Numbers.
  - Added Mitsugoshi Fine Chocolate, Mitsugoshi Blended Coffee, Shadow's Encrypted Memo, and 26 Boss Resonators & Spawn Eggs.
- **26 Multi-Phase Bosses & Companion System**:
  - Added 4-phase Lord Shadow boss encounter, 7 awakened Seven Shadows bosses, John Smith, and 17 Kagemasu/canon hero & Diabolos Cult bosses with allied recruitment pacts, AI mode switching, sparring duels, and character banter.
- **Performance & Release Hardening**:
  - Optimized spherical/directional block excavation with async slice precomputation and 16×16 chunk-section locality, batched S2C particle networking (`ParticleFxPayload`), and eliminated per-frame HUD/renderer allocations.

---

### 日本語
- **Minecraft Forge 1.20.1 向け初回正式リリース（`v1.0.0`）。**
- **魔力システム＆スライムスーツ**:
  - 魔力伝導率99%のスライムスーツ4部位、被ダメージ魔力変換シールド、3D物理演算コート付きシャドウ変身＆日常服偽装切替、素手スニークによる『漆黒の剣』具現化を実装。
- **究極奥義『I am Atomic.』全形態**:
  - 通常球体・指向性貫通ビーム（第5話）・天蓋昇華ピラー（第20話）・All-Range Atomic・Recovery Atomic・Archetype Atomic・Catastrophe Atomic を実装（詠唱タイポグラフィ・静寂演出・プロシージャル合成音響対応）。
- **アクション戦闘システム**:
  - スライムガード、ジャストガード・パリィ反撃（+25 MP＆ボスの体勢崩し）、シャドウガーデン格付けランク（Rank 0〜8）、2段ジャンプ高速移動（瞬駆／連閃）を実装。
- **全25種以上の専用3D武器・魔道具・アイテム**:
  - シャドウ、ジョン・スミス、ジミナ・セーネン、モブ式奥義四十八手、七陰全7名（アルファ〜イータ）、三英雄（オリヴィエ・フレイヤ・リリ）、アウロラ、エリザベート、ユキメ、ベアトリクス、アンネローゼ、切り裂きジャック、フェンリル、ネルソン、ナンバーズらの専用3D武器・共鳴核・スポーンエッグ・ミツゴシ商会アイテムを追加。
- **全26体の多段階覚醒ボス＆仲間化システム**:
  - 4段階覚醒の「シャドウ」、七陰7名、ジョン・スミス、英雄・ディアボロス教団幹部ら全26体のボス戦、および撃破後の盟約（仲間化・AIモード切替・模擬戦・掛け合いセリフ・アトミック連動）を実装。
- **最適化＆リリースビルド整備**:
  - 非同期スライス計算とチャンク局所化による低負荷クレーター生成、パーティクル通信の単一パケットバッチ化（`ParticleFxPayload`）、HUD・3D描画のフレーム毎アロケーション削減を実施。
