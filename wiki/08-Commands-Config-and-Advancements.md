# 08. 進捗・コマンド・コンフィグ＆技術仕様（Advancements, Commands & Config）

🌐 **言語切替 / Language**: **🇯🇵 日本語 (現在)** ｜ **[🇺🇸 Read in English](08-Commands-Config-and-Advancements-EN.md)**

[⬅ 前章：07. 全66種 クラフトレシピ一覧](07-Crafting-Recipes.md) ｜ [🏠 日本語 Wiki ホーム](Home-JA.md)

---

## 1. 進捗（Advancements）一覧（ゲームプレイ19種 ＋ レシピ解放6種）

### 1.1 メイン進捗ツリー（19種）

```mermaid
flowchart LR
    Root["陰の実力者になりたくて！<br/>(root)"] --> OriginAwakened["陰の始まりを継ぐ者<br/>(origin_awakened)"]
    Root --> Rescue["シャドウガーデン最初の仲間<br/>(possessed_rescue)"]
    Rescue --> Rare["希少ナンバーズの救出<br/>(rare_member_rescued)"]
    Rescue --> Sanctuary["聖域の攻略者<br/>(sanctuary_conquered)"]
    Rescue --> Bounce["スーパースライム跳躍台<br/>(super_slime_bounce)"]
    Rescue --> MemberSuit["漆黒スライムの見習い隊員<br/>(member_slime_suit)"]
    MemberSuit --> Suit["魔力伝導率 99%<br/>(slime_suit)"]
    Suit --> Parry["見切った……そこが隙だ<br/>(posture_break)"]
    MemberSuit --> Eta["第七席の解析突破<br/>(eta_defeat)"]
    Eta --> Gamma["ミツゴシの暴走を鎮めて<br/>(gamma_defeat)"]
    Gamma --> Beta["精密魔導狙撃の打破<br/>(beta_defeat)"]
    Beta --> Epsilon["蒼月の旋律を断ち切る<br/>(epsilon_defeat)"]
    Epsilon --> Zeta["影猫の闇を見破る者<br/>(zeta_defeat)"]
    Zeta --> Delta["狂乱の紅狼を制す力<br/>(delta_defeat)"]
    Delta --> Alpha["七陰第一席を超えし者<br/>(alpha_defeat)"]
    Alpha --> Complete["七陰全席制覇<br/>(seven_shadows_complete)"]
    Complete --> Shadow["陰の頂き――さらなる深淵へ<br/>(shadow_defeat)"]
    Shadow --> Atomic["I am Atomic.<br/>(i_am_atomic)"]
```

| 進捗ID | タイトル（日 / 英） | 達成条件 | フレーム種別 |
| :--- | :--- | :--- | :---: |
| `root` | **陰の実力者になりたくて！** / *The Eminence in Shadow* | スライム系装束を装着して陰の世界へ足を踏み入れる | Task |
| `origin_awakened` | **陰の始まりを継ぐ者** / *A Shadow's New Path* | 開始キャラクター起源を選択し、専用スライム装束を受け取る（`originGrantsStarterWeapons=true` 時は代表武器も取得） | Goal |
| `possessed_rescue` | **シャドウガーデン最初の仲間** / *The First Member of Shadow Garden* | 悪魔憑きを右クリック長押し（5秒）または *Recovery Atomic* で治療して救出 | Goal |
| `rare_member_rescued` | **希少ナンバーズの救出** / *A Legendary Number Joins the Ranks* | 悪魔憑き治療でオメガ・カイ・パイのいずれかを仲間に迎える | Challenge |
| `sanctuary_conquered` | **聖域の攻略者** / *Conqueror of the Sanctuary* | 聖域大聖堂のネルソンまたはオリヴィエ複製体を撃破する | Challenge |
| `super_slime_bounce` | **スーパースライム跳躍台** / *Super Slime Launchpad* | `スーパースライムブロック` で落下ダメージなしに大きく跳躍する | Task |
| `member_slime_suit` | **漆黒スライムの見習い隊員** / *Operative in Dark Slime* | 一般隊員用スライムスーツ一式（伝導率85%）を装備する | Task |
| `slime_suit` | **魔力伝導率 99%** / *99% Mana Conductivity* | 正規スライムスーツ4部位をフル装備する | Goal |
| `posture_break` | **見切った……そこが隙だ** / *Read Like an Open Book* | ジャストガード・パリィでボスの体勢を崩す | Goal |
| `eta_defeat` | **第七席の解析突破** / *Deconstruction Denied* | 第七席「イータ」を撃破する | Task |
| `gamma_defeat` | **ミツゴシの暴走を鎮めて** / *Mitsugoshi Implosion* | 第三席「ガンマ」を撃破する | Task |
| `beta_defeat` | **精密魔導狙撃の打破** / *Counter-Snipe Mastery* | 第二席「ベータ」を撃破する | Task |
| `epsilon_defeat` | **蒼月の旋律を断ち切る** / *Silencing the Moonlight* | 第五席「イプシロン」を撃破する | Task |
| `zeta_defeat` | **影猫の闇を見破る者** / *Catching the Phantom* | 第六席「ゼータ」を撃破する | Task |
| `delta_defeat` | **狂乱の紅狼を制す力** / *Taming the Red Wolf* | 第四席「デルタ」を撃破する | Task |
| `alpha_defeat` | **七陰第一席を超えし者** / *Surpassing the First Seat* | 第一席「アルファ」を撃破する | Challenge |
| `seven_shadows_complete` | **七陰全席制覇** / *Conqueror of the Seven Shadows* | 七陰7名全員をすべて撃破する | Challenge |
| `shadow_defeat` | **陰の頂き――さらなる深淵へ** / *The Pinnacle of Shadow* | 陰の実力者「シャドウ」を撃破する | Challenge |
| `i_am_atomic` | **I am Atomic.** / *I am Atomic.* | 自らの手で究極奥義『I am Atomic.』系を発動・解放する | Challenge |

### 1.2 レシピブック自動解放進捗（6種 / 全66レシピ網羅）
`data/eminence_shadow/advancements/recipes/` に格納され、対応素材の入手時にバニラのレシピブックへ自動解放されます：
- `possessed_rescue_recipes`: `魔力を込めたスライム` 入手で一般隊員スーツ4部位・正規スーツ4部位・漆黒のスライム球・転生選択の魔導書・スライムギア（計14種）を解放
- `slime_core_recipes`: スライムボール入手で教団反応の共鳴札・影召喚の印章・手合わせ訓練バトン・正典8ボス共鳴核（計11種）を解放
- `starter_weapons`: 鉄インゴット入手で序盤武器・道具・シャドウガーデン攻略録（計8種）を解放
- `amethyst_and_kagemasu_resonators`: アメジストの欠片入手でミスリルの剣＆カゲマス・教団共鳴核18種（計19種）を解放
- `netherite_relic_weapons`: ネザライトインゴット入手で開闢の漆黒剣・三英雄・教団幹部・ラムダの黒鞭等の上位武器（12種）を解放
- `mitsugoshi_treats`: カカオ豆入手でミツゴシ特製チョコレート＆ブレンド珈琲（2種）を解放

---

## 2. `/mana` ＆ `/shadowbuild` コマンド一覧

| コマンド構文 | 必要OP権限 | 機能・出力内容 |
| :--- | :---: | :--- |
| `/mana get` | レベル `0`（全員可） | 現在のMP / 最大MP、魔力伝導率（`%`）、実効自然回復速度（`MP/s`）、魔力圧縮率（`%`・Tier）を表示します。 |
| `/mana fill` | レベル `2`（OP） | 実行プレイヤーの現在MPを最大値まで即座に100%全回復します。 |
| `/mana set <amount>` | レベル `2`（OP） | 実行プレイヤーの現在MPを指定値（`0.0 〜 MaxMP`）に設定します。 |
| `/mana max <amount>` | レベル `2`（OP） | 実行プレイヤーの基礎最大MPを指定値（`>= 10.0`）に変更します（その上にスーツ・武器・Rankボーナスが加算されます）。 |
| `/mana regen <rate>` | レベル `2`（OP） | 実行プレイヤーの基礎MP自然回復速度（`MP/秒`、`>= 0.0`）を変更します。 |
| `/mana compression <percent>` | レベル `2`（OP） | 実行プレイヤーの魔力圧縮率を指定値（`0.0 〜 100.0%`）に設定します。 |
| `/mana origin reset [<targets>]` / `set <origin> [<targets>]` / `grant_weapons [<targets>]` | レベル `2`（OP） | 選択中キャラ起源のリセット、指定起源への切替・装束更新、または起源の専用武器（`originStarterWeaponsClaimed`）の明示配布を行います。 |
| `/shadowbuild list` | レベル `0`（全員可） | 配置可能な全12種の原作建築テンプレート（アレクサンドリア・ミツゴシ・学園・武心祭・紅の塔・白の塔・黒の塔・聖域・オリアナ宮殿・教団地下・運河屋敷・カゲノー邸）を一覧表示します。 |
| `/shadowbuild info <building>` | レベル `0`（全員可） | 指定建築物のサイズ・推奨設置位置・特徴の詳細情報を表示します。 |
| `/shadowbuild <building> [<pos> [<rot> [<anchor>]]]` | レベル `2`（OP） | 指定建築物を配置します（座標省略時は現在の向き・足元へ自動配置。`rot`: `auto/none/cw_90/180/ccw_90`、`anchor`: `front/center/corner`）。 |
| `/shadowbuild undo` | レベル `2`（OP） | 直前に設置した `/shadowbuild` 建築物を安全に元へ戻します。 |

---

## 3. コンフィグ設定（`common` 全59項目 ＋ `client` 6項目）

サーバーおよびシングルプレイの `config/eminence_shadow-common.toml`（**全59項目**）と `config/eminence_shadow-client.toml`（**6項目**）をチューニングできます。MODパック制作・KubeJS / FTB Quests / データパック連携で全ID・全計算式を一括検索したい場合は、**[統合版マスター仕様書 (`WIKI_SPECIFICATION.md`)](../WIKI_SPECIFICATION.md)** *（※Ctrl+F・AI読み込み対応の単一ファイルリファレンス）* も併せてご活用ください。
なお、サーバー運用時は **`SyncServerRulesPayload` により主要11ルール（`simpleWeaponSkillsOnly`, `disabledSkills`, `originGrantsStarterWeapons`, `originGrantsStarterAttire`, `enableShadowDash`, `skillManaCostMultiplier`, `enableManaCompression`, `maxManaMultiplier`, `universalShadowDash`, `combatTimingPreset`, `combatRecoveryScale`）がログイン時と設定リロード時に全クライアントへ自動同期** されます。

### 3.0 サーバープリセット比較表 ＆ 荒らし防止（Anti-Grief）の要点

リポジトリ内の [`docs/server-presets/`](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/tree/main/docs/server-presets) には用途別の **5プリセット** が同梱されており、`config/eminence_shadow-common.toml` へ上書きコピーするだけで即座に運用できます（手順チェックリストは [SERVER_TESTING_GUIDE.md](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/blob/main/docs/SERVER_TESTING_GUIDE.md) 参照）。

| プリセット名 (`docs/server-presets/`) | 向いている環境・サーバー規模 | Atomic 威力 / 半径 | 地形破壊 / 初期スポーン保護 | スーツ吸収 / 初期武器配布 | 技制限 / PvP制限 | ボス・仲間・影格納上限 |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`default`** | シングル・少人数協力（バニラ進行準拠の標準） | `200.0` / `48m` | 破壊 `ON` / 保護 `0m` | `55%` / 武器 `OFF` | 全技解放 / Atomic PvP `ON` (`0.5×`, `TACTICAL`, 減衰`ON`) | 同時ボス無制限 / 仲間 `3` / 格納 `12`・展開 `5` |
| **`multiplayer-safe`** | **公開SMP・建築保護重視サーバー**（荒らし防止） | `200.0` / `48m` | **破壊 `OFF`** / Atomic保護 `256m`・召喚保護 `128m` | `55%` / 武器 `OFF` | 全技解放 / **Atomic PvP `OFF`** (`0.35×`, `TACTICAL`) | 同時ボス `2` / 仲間 `2` / 格納 `8`・展開 `3` |
| **`multiplayer-simple`** | **初心者混合・ライト層向け協力サーバー** | `200.0` / `40m` | **破壊 `OFF`** / Atomic保護 `192m`・召喚保護 `96m` | `55%` / 武器 `OFF` | **3+1簡易化 (`true`)・All-Range禁止** / Atomic PvP `OFF` | ボスHP・火力 `0.85×` / 同時ボス `2` / 仲間 `2` / 格納 `12`・展開 `5` |
| **`lore-overpowered`** | **身内無双・原作準拠ハイパワー環境**（旧v1.1.0級） | **`1000.0` / `96m`** | 破壊 `ON` / 保護 `0m` | **`100%`** / **武器配布 `ON`** | 全技解放・球All-Range無条件 / Atomic PvP `ON` | ボスHP `2.5×`・火力 `2.0×` / 仲間無制限 / 格納 `20`・展開 `8` |
| **`pvp-competitive`** | **対人PvP・競技決闘サーバー**（`v1.1.6`） | `150.0` / `40m` | **破壊 `OFF`** / Atomic保護 `256m`・召喚保護 `128m` | `50%` / 武器 `ON` *(初回限定)* | PvP `0.45×` / 最大MP `0.75×` / 戦時回復 `0.30×` / 消費 `1.25×` / 貫通 `0.30×` | 同時ボス `2` / 仲間 `2` / 格納 `8`・展開 `3` |

> [!IMPORTANT]
> **荒らし防止・マルチ安全設定の5大ポイント**:
> 1. **地形破壊の制御**: `destroyBlocks = false` で *I am Atomic.* の地形消滅を全面無効化、または `atomicSpawnProtectionRadius = 256` でオーバーワールド初期スポーン周辺のみ保護できます。
> 2. **ディメンション制限**: `atomicAllowedDimensions`（例: `["minecraft:the_end"]`）で専用資源ワールドやジ・エンド以外での使用を制限できます。
> 3. **ボス召喚・負荷制限**: `bossSummonSpawnProtectionRadius`（拠点周辺の召喚禁止）、`maxActiveBossesPerWorld`、`maxConcurrentAtomics = 1` で過剰負荷を防止できます。
> 4. **PvP 安全管理**: `allowAtomicPvp = false`（Atomic 爆風の対人無効）および `pvpSkillDamageMultiplier`（既定 `0.5`）でPvPバランスを調整できます。
> 5. **特定スキルの個別封印**: `disabledSkills`（例: `["all_range", "catastrophe_atomic"]`）にスキルIDまたは翻訳キーを入れるとサーバー全体で禁止（クライアント側も自動非表示）できます。

### 3.1 基本・Atomic・ワールド＆ボス挙動（22項目）

| 設定キー | 型 | 既定値 (`v1.1.6`) | 許容範囲 | 詳細説明 |
| :--- | :---: | :---: | :---: | :--- |
| `blastRadius` | Int | **`48`** | `8 〜 100` | 通常『I am Atomic.』の爆発・消滅半径（ブロック数）。*All-Range Atomic* はこの値の125%（既定 `60`、最大 `125`、ハードキャップ `127`）。 |
| `expandSpeed` | Double | `1.0` | `0.1 〜 4.0` | 『I am Atomic.』の球体ドームが1 tickあたりに膨張するブロック数（`1.0` = 1 tickに1層ずつ消去）。 |
| `blastDamage` | Double | **`200.0`** | `0.0 〜 1000000.0` | Atomicダメージ基準値（`config / 200.0` 倍が Normal=`200` / All-Range=`300` / Catastrophe=`250` / Archetype=`150` に掛かる。原作級の超火力にしたい場合は `1000.0` を指定）。天頂形態は常に0。 |
| `destroyBlocks` | Boolean | `true` | `true / false` | 『I am Atomic.』でブロックを消去するかどうか（`false` またはゲームルール `mobGriefing = false` 時は破壊されません）。 |
| `blocksPerTick` | Int | `40000` | `100 〜 500000` | クレーター生成時に **1 tickあたりに消去する最大ブロック数**。 |
| `cooldownTicks` | Int | **`1200`** | `0 〜 72000` | 『I am Atomic.』発動後のクールダウン時間（既定 `1200 ticks = 60.0秒`、実効下限 `40 ticks`）。 |
| `casterImmune` | Boolean | `true` | `true / false` | 術者自身が自分の放った『I am Atomic.』のダメージを受けないかどうか。 |
| `crossModNonPlayerScale` | Double | **`1.5`** | `1.0 〜 20.0` | シャドウ、七陰、スライムドローンが **非プレイヤー（他MODボス等）** を攻撃する際のダメージ倍率。 |
| `bossPowerMultiplier` | Double | `1.0` | `0.25 〜 10.0` | 敵対時のシャドウ・七陰・各ボスの攻撃力およびスキル威力に掛かるグローバル倍率。 |
| `bossSingleHitDamageCapRatio` | Double | `0.20` | `0.0 〜 1.0` | 『I am Atomic.』以外の単発攻撃のボス最大HP割合上限（`0.20 = 20%`、体勢崩し時1.4倍、`0.0` で解除）。 |
| `challengeModdedBosses` | Boolean | **`false`** | `true / false` | 敵対ボスが周囲の他MODボス・強敵へ自ら挑むかどうか（探索とマルチの安全性重視で既定 `false`）。 |
| `clientAuraDensity` | Double | `1.0` | `0.0 〜 2.0` | クライアント側のボス常時オーラパーティクル密度倍率（`0.0` で無効）。 |
| `fastCraterMode` | Boolean | `true` | `true / false` | `true` 時は内部ブロック隣接通知を抑制してMSPT負荷を抑えます。 |
| `maxConcurrentAtomics` | Int | **`1`** | `0 〜 16` | 同時発動可能な『I am Atomic.』の上限数（`0` = 無制限、既定 `1`）。 |
| `simpleWeaponSkillsOnly` | Boolean | `false` | `true / false` | `true` 時は多スキル武器を「通常3技＋奥義1技（計4枠）」へ簡略化（クライアント同期）。 |
| `possessedNaturalSpawn` | Boolean | `true` | `true / false` | 悪魔憑き（無害な肉塊）が暗所・廃村・バニラ村教会で自然出現するかどうか。 |
| `superSlimeBounceMultiplier` | Double | `2.2` | `1.0 〜 4.0` | スーパースライムブロックの上方バウンス速度倍率。 |
| `disabledSkills` | List | `[]` | 文字列リスト | 無効化するスキルIDまたは翻訳キーのブラックリスト（例: `"all_range"`、クライアント同期）。 |
| `spawnBuildingNpcs` | Boolean | `true` | `true / false` | `/shadowbuild` で建築物設置時に専用NPCを自動配置するかどうか。 |
| `starterOriginSelector` | Boolean | `true` | `true / false` | 初回ワールド参加時に『転生選択の魔導書』を自動配布するかどうか。 |
| `starterGuideBook` | Boolean | `true` | `true / false` | 初回ワールド参加時に『シャドウガーデン攻略録』を自動配布するかどうか。 |
| `commonEnemiesNaturalSpawn` | Boolean | `true` | `true / false` | 山賊・山賊弓兵・教団員がオーバーワールドへ自然湧きするかどうか。 |

### 3.2 サーバー戦闘・PvP・防衛・進行・ボス＆仲間上限管理（24項目）

| 設定キー | 型 | 既定値 | 許容範囲 | 詳細説明 |
| :--- | :---: | :---: | :---: | :--- |
| `playerSkillDamageMultiplier` | Double | `1.0` | `0.1 〜 5.0` | プレイヤーのMOD武器スキル・魔力弾ダメージ全体倍率。 |
| `pvpSkillDamageMultiplier` | Double | `0.5` | `0.0 〜 2.0` | 対プレイヤー（PvP）時のMODスキル／Atomic追加ダメージ倍率（`0.0` でPvPスキルダメージ無効）。 |
| `skillManaCostMultiplier` | Double | `1.0` | `0.0 〜 5.0` | 武器スキルの消費MP倍率（クライアントHUDの消費表記にも自動同期）。 |
| `skillCooldownMultiplier` | Double | `1.0` | `0.25 〜 5.0` | 武器スキルのクールダウン倍率。 |
| `allowAtomicPvp` | Boolean | `true` | `true / false` | プレイヤーが放った Atomic 爆発で他プレイヤーにダメージを与えるかどうか。 |
| `atomicAllowedDimensions` | List | `[]` | 次元IDリスト | Atomic 発動を許可するディメンションID一覧（空配列なら全ディメンション許可）。 |
| `atomicSpawnProtectionRadius` | Int | `0` | `0 〜 10000` | Overworld スポーン地点周辺の Atomic 地形破壊禁止半径（ブロック単位、`0` で無効）。 |
| `slimeSuitMaxAbsorption` | Double | `0.55` | `0.0 〜 1.0` | フル Tier-2 スライムスーツの被ダメMP変換上限（Tier-1/装束も同率でスケール）。 |
| `manaRegenMultiplier` | Double | `1.0` | `0.1 〜 5.0` | プレイヤーの自然MP回復速度のグローバル倍率。 |
| `enableShadowDash` | Boolean | `true` | `true / false` | 2段ジャンプ瞬駆／連閃ダッシュを許可するかどうか（クライアント同期）。 |
| `enableJustGuardParry` | Boolean | `true` | `true / false` | スライムガード（`X`キー）＆ジャストガード・パリィを許可するかどうか。 |
| `enableShadowRankBonuses` | Boolean | `true` | `true / false` | ボス初撃破による Shadow Rank 恒久パッシブボーナスを適用するかどうか。 |
| `originGrantsStarterWeapons` | Boolean | **`false`** | `true / false` | Origin 初回選択時に代表武器まで配布するか（既定 `false` でバニラ進行を尊重、クライアント同期）。 |
| `originGrantsStarterAttire` | Boolean | `true` | `true / false` | Origin 初回選択時に専用装束4部位を配布するかどうか（クライアント同期）。 |
| `requireShadowMasteryForOrbAtomic` | Boolean | `true` | `true / false` | 『漆黒のスライム球』の *All-Range Atomic* 発動にシャドウ初撃破（マスタリー）を必須とするか。 |
| `enableManaCompression` | Boolean | `true` | `true / false` | 魔力圧縮（Tier 1/2 Overdrive）・溜め近接魔力吸収・段階瞑想・魔力焼損を有効にするかどうか（クライアント同期）。 |
| `bossHealthMultiplier` | Double | `1.0` | `0.25 〜 10.0` | スポーン時の敵対ボス最大HP倍率。 |
| `bossPassiveRegenEnabled` | Boolean | `true` | `true / false` | 敵対ボスが戦闘中にわずかな自然回復を行うかどうか。 |
| `maxActiveBossesPerWorld` | Int | `0` | `0 〜 64` | 共鳴核による1ディメンション内の同時敵対ボス上限数（`0` = 無制限）。 |
| `allowCompanionRecruitment` | Boolean | `true` | `true / false` | 撃破済みキャラの仲間化（盟約）を許可するかどうか。 |
| `maxCompanionsPerPlayer` | Int | `3` | `0 〜 16` | プレイヤー1人あたりの1ディメンション内での仲間同時所有上限（`0` = 無制限）。 |
| `companionDamageMultiplier` | Double | `0.75` | `0.1 〜 5.0` | 味方仲間の攻撃・スキルダメージ倍率。 |
| `allowPossessedChurchSpawns` | Boolean | `true` | `true / false` | バニラ村の教会内に悪魔憑きを出現させるかどうか。 |
| `bossSummonSpawnProtectionRadius` | Int | `0` | `0 〜 10000` | Overworld スポーン地点周辺での共鳴核によるボス召喚禁止半径（ブロック単位、`0` で無効）。 |

### 3.3 影格納・模擬戦サーバー管理設定（`v1.1.2` 追加4項目）

| 設定キー | 型 | 既定値 | 許容範囲 | 詳細説明 |
| :--- | :---: | :---: | :---: | :--- |
| `maxShadowStoredNpcs` | Int | `12` | `1 〜 32` | プレイヤー1人あたり影格納リストに保存できるナンバーズ／仲間の最大数。 |
| `maxSimultaneousSummonedNpcs` | Int | `5` | `1 〜 16` | 影格納からフィールドへ同時に召喚・展開できる最大人数。 |
| `shadowSummonReviveCooldownTicks` | Int | `2400` | `0 〜 24000` | 影格納メンバーが戦闘不能で撤退してから再召喚できるまでの回復クールダウン（`2400 ticks = 2分`）。 |
| `sparringDefaultNonLethal` | Boolean | `true` | `true / false` | 模擬戦設定GUIにおける「非致死安全保護」トグルの初期状態。 |

### 3.4 PvP・魔力経済・汎用ダッシュ＆起源制限（`v1.1.6` 追加9項目 → 計59項目）

| 設定キー | 型 | 既定値 | 許容範囲 | 詳細説明 |
| :--- | :---: | :---: | :---: | :--- |
| `maxManaMultiplier` | Double | `1.0` | `0.25 〜 3.0` | 全ビルドの最大MPに掛かるグローバル倍率（クライアント同期対象）。 |
| `combatManaRegenMultiplier` | Double | **`0.40`** | `0.10 〜 1.00` | 戦闘被弾またはスキル消費後の戦闘状態（`120 ticks / 6.0秒`）中に適用されるMP自然回復倍率。 |
| `pvpMultiHitDecayEnabled` | Boolean | `true` | `true / false` | 対人戦において `15 ticks` 以内の多段ヒットによるHPダメージ＆シールド消耗を減衰させるかどうか（`1.00 → 0.65 → 0.45 → 0.30`）。 |
| `pvpArmorPierceScale` | Double | `0.35` | `0.00 〜 1.00` | 対プレイヤー時の防御貫通追撃保証に掛かるスケール倍率。 |
| `pvpDebuffDurationMultiplier` | Double | `0.50` | `0.10 〜 1.00` | 対人戦で付与する一般的な有害ポーション効果の効果時間倍率（暗闇/鈍足には別途免疫ウィンドウあり）。 |
| `universalShadowDash` | Boolean | `true` | `true / false` | クライアント同期用の互換フラグ。現在は全プレイヤー統一の3回チャージ制シャドウダッシュへ統合済み（`enableShadowDash` で一括切替）。 |
| `combatTimingPreset` | Enum | `TACTICAL` | `TACTICAL`, `CLASSIC` | `TACTICAL` 時はダッシュ短無敵（`5t`）と柔らかい硬直・後隙ウィンドウを適用、`CLASSIC` は旧仕様タイミング（クライアント同期）。 |
| `combatRecoveryScale` | Double | `1.0` | `0.00 〜 2.00` | タクティカルな後隙・硬直ウィンドウの長さ倍率（クライアント同期）。 |
| `originGrimoireAlwaysGrantsStarterKit` | Boolean | `false` | `true / false` | `false`（既定）時、起源の専用武器は初回選択時1回のみ付与され（`originStarterWeaponsClaimed` 記録）、起源切替時の武器複製を防ぎます。 |

### 3.5 クライアント操作・HUD＆演出設定（`eminence_shadow-client.toml` 6項目）

| 設定キー | 型 | 既定値 | 選択可能値 | 詳細説明 |
| :--- | :---: | :---: | :--- | :--- |
| `controlMode` | Enum | `CLASSIC` | `CLASSIC`, `COMBAT_HOTBAR` | `CLASSIC`（`Z`＋右クリック）または `COMBAT_HOTBAR`（`R` キーで即時切替、ホットバー1〜9をスキルバー化）。 |
| `hudPlacement` | Enum | `BOTTOM_LEFT` | `BOTTOM_LEFT`, `TOP_LEFT`, `TOP_RIGHT`, `BOTTOM_RIGHT`, `HOTBAR_ABOVE` | 魔力HUDの画面表示位置（攻略録「06 設定」からもリアルタイムプレビュー付きで変更可能）。 |
| `guardUseShiftFallback` | Boolean | `false` | `true / false` | `true` にすると専用ガードキー（既定 `X`）に加えてスニーク（`Shift`）でもスライムガード・ジャストガードが発動します。 |
| `enableCustomWeaponAnimations` | Boolean | `true` | `true / false` | 一人称手首軸・三人称全身同期のアニメ準拠戦闘モーション（14系統コンボ・ガード構え・ダッシュ・詠唱姿勢・体勢崩し）を有効にします。 |
| `enableCombatVfxTrails` | Boolean | `true` | `true / false` | 3D空間斬撃リボン（幾何学回路帯）・パリィ黄金閃光・衝撃波・鋼糸格子・ダッシュ速度線・刀身発光エッジ（`CombatVfxRenderer`）を有効にします。 |
| `enableCombatCameraTilt` | Boolean | **`false`** | `true / false` | 重斬撃時の控えめな視点カメラ傾き演出（ダッシュ時は常に無効・既定 `false`）。 |

---

## 4. マルチプレイ最適化＆技術アーキテクチャ

1. **非同期スライス事前計算＆ロックフリー高速パス（`SphereDestroyer` & `DirectionalDestroyer`）**:
   - 詠唱開始時に `CompletableFuture` バックグラウンドスレッドで座標オフセット配列を事前計算・キャッシュし、消去実行時は空気セクション（`LevelChunkSection`）を即スキップしてTPS低下を防止します。
   - クレーター完了後の `volatile` ロックフリー高速パス（`allDone` / `finished`）により、余波フェーズ中のサーバースレッドにおける `synchronized` ロック競合をゼロにしました。
2. **100%描画精度維持の三角関数LUT＆ゼロアロケーション3D物理演算**:
   - `AtomicBlastRenderer`: `32×48` 単位球頂点テーブル、`16×40` 測地線ドーム子午線リブテーブル、`48` 分割リングテーブル、`16` パイロン座標を静的LUT化し、フレームあたり約10,000回以上の `Math.sin` / `Math.cos` 呼び出しを削減。
   - `ShadowCoatModel` (`PanelRippleScratch`) & `YukimeAttireModel` (`KitsuneTailScratch`): 3段×9パネルのコート裾および36パーツ（9尾×4関節）の九尾アニメーション計算を再利用スクラッチ構造体で処理し、フレームごとのヒープ割り当てとGCスパイクを完全排除。
3. **マルチプレイS2Cバッチパケット通信（`ParticleFxPayload` & `SyncEntityMarksPayload`）**:
   - 円環・爆風・レーザーラインを数十バイトの軽量ペイロードへ集約してクライアント展開し、7大戦闘刻印も `int` ビットマスクへパッキングして変化時のみ同期します。
4. **プロシージャル合成音響＆著作権クリーン設計**:
   - 抽出音声を一切含まず、バニラ効果音のピッチ・位相制御による波形合成のみで構成されています。
5. **統一レスポンシブUI・個別CTトラッカー＆アニメ剣戟/3D VFX エンジン (`v1.1.6`)**:
   - 全5画面＋2 HUDを Scale 4 の狭小画面でも崩れないクランプ配置へ統一し、`AtomicRenderTypes.GLOW` の Iris/Oculus 半透明互換調整に加え、ゼロアロケーションの技別CT管理（`SkillCooldownTracker` ＋ `SyncSkillCooldownsPayload`）を実装しています。
   - **戦闘モーション＆空間VFX**: 純粋補間曲線と14武器スタイルを定義する `CombatAnimMath`、スーツ未変身プレイヤーおよび全26体以上のNPCへ全身動作を同期する `AnimatedCombatPlayerModel`、ならびに固定リングバッファ（48/24/24）で三日月斬撃リボン・衝撃リング・速度線を描画する `CombatVfxRenderer` を備え、毎フレームのヒープ割り当てを発生させません。

---

## 5. MODパック／アドオン連携用 Public API（`EminenceShadowApi`, `v1.1.6`）

Epic Fight のアニメーション連携や KubeJS サーバー側スクリプト等から安全にスキル・ダッシュ・スライムガードを呼び出せるよう、`com.khang.eminenceshadow.api.EminenceShadowApi` を Forge `1.20.1` / NeoForge `1.21.1` 完全共通シグネチャで公開しています（追加前提MOD不要）。

| 分類 | 公開メソッド | 仕様・挙動 |
| :--- | :--- | :--- |
| **スキル照会** | `getWeaponSkills(stack, player)`, `getActiveSkillIds(stack, player)`, `getSelectedSkillId(stack, player)`, `selectSkill(serverPlayer, hand, skillId)` | `ISkillWeapon` の全技情報・有効スキルID配列の取得や、発動なしでの技選択変更を行います。 |
| **スキル発動** | `canCastSkill(serverPlayer, hand, skillId[, instantReleaseCharge])`, `castSkill(serverPlayer, hand, skillId[, options])`, `castSelectedSkill(serverPlayer, hand[, options])` | 副作用なしの事前判定とサーバー検証付き発動を実行し、`CastResult`（`SUCCESS` / `CHARGE_STARTED` / `ON_COOLDOWN` / `NOT_ENOUGH_MANA` / `SKILL_LOCKED` 等）を返します。`CastOptions`（`EXTERNAL_ANIM` / `EXTERNAL_ANIM_INSTANT` 定数あり）で選択スキル維持・Atomic等のチャージ技即時解放・本MOD側アニメパケット抑制を制御できます。 |
| **ダッシュ** | `triggerDash(serverPlayer[, broadcastModAnim])` | 統一3回チャージ制シャドウダッシュをサーバー側から発動します（`ANIM_DASH_SURGE` 抑制指定可）。 |
| **ガード／ジャストガード** | `setBlocking(serverPlayer, blocking)`, `startBlockingForTicks(serverPlayer, durationTicks, openJustGuardWindow)`, `openJustGuardWindow(serverPlayer, windowTicks[, respectParryCooldown])`, `isBlocking(player)`, `isInJustGuardWindow(player)` | クライアントのキー入力パケットに上書きされない独立した外部ガード状態（最大 `200t`、ジャストガード窓最大 `20t`、死亡・ログアウト時自動解除）を制御します。 |

---

[⬅ 前章：07. 全66種 クラフトレシピ一覧](07-Crafting-Recipes.md) ｜ [🏠 日本語 Wiki ホーム](Home-JA.md) ｜ [🇺🇸 Read in English](08-Commands-Config-and-Advancements-EN.md)
