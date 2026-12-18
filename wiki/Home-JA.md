# 🌑 The Eminence in Shadow: Shadow Garden & Atomic — 公式Wiki (Japanese Wiki)

<div align="center">
<img src="../docs/images/icon.png" alt="Shadow Garden Icon" width="130" />

**『陰の実力者になりたくて！』Minecraft アクション＆RPG MOD (`v1.1.6` — Forge 1.20.1 / NeoForge 1.21.1) 公式Wikiへようこそ！**

🌐 **Language / 言語切替**: **[🇺🇸 English Wiki (Switch to English)](Home.md)** ｜ **🇯🇵 日本語 Wiki (現在)**
</div>

---

## 📸 ゲーム内イメージ（Visual Highlights）

| 3D造形シャドウコート＆魔力HUD | 『I am the All-Range Atomic.』魔法陣＆収束詠唱 |
| :---: | :---: |
| ![99% Slime Suit & Shadow Morph](../docs/images/screenshot_2_slime_suit.png) | ![Atomic Chant & Magic Circle](../docs/images/screenshot_3_atomic_chant.png) |

---

## ✨ 1.1.6の主な特徴・更新内容

> **対応環境**: Minecraft **Forge 1.20.1** および **NeoForge 1.21.1** の両環境で共通仕様・同一検証済み品質として対応しています。詳細な数値・計算式・コンフィグ一覧は各詳細章および統合マスター仕様書に集約しています。

- **PvPバランス再設計 ＆ `pvp-competitive` プリセット追加**: 15 ticks以内の連続ヒット減衰（`1.00 → 0.65 → 0.45 → 0.30`）、PvP貫通スケール（`pvpArmorPierceScale = 0.35`）、暗闇/盲目・鈍足に対する厳格な上限・逓減・免疫ウィンドウ（`PvpDebuffPolicy`）、出血（対人上限 `1.35×`）＆魔力阻害（対人回復下限 `0.55×`）のPvP調整に加え、第5のサーバープリセット **`pvp-competitive`** を同梱しました。
- **魔力経済再構築（1〜3分対戦ペース・`combatManaRegenMultiplier = 0.40`）**: 基礎回復（`5.0 MP/s`）・伝導補正（最大 `+25%`）・最大MP（素体 `1,000`〜最大 `2,400 MP`）・シールド（`20.0 MP/DMG`）・ガード（`10.0 MP/hit`）を見直し、6秒間（`120t`）の **戦闘時自然回復倍率（`0.40×`）**・`maxManaMultiplier` を導入。1 MP 小技連打を廃止し全武器の消費MP・CTを最適化しました。
- **技別個別クールダウン・全員統一3回チャージダッシュ・直接発動キー（6種）**: 武器全体のロックを廃しゼロアロケーションの **技別個別CT（`SkillCooldownTracker`）＋ 8t GCD** ＆HUDタイマー表示へ刷新。武器/起源固有ダッシュと無制限ダッシュを廃止し、地上/空中共通・全プレイヤー統一の **3回チャージ制シャドウダッシュ**（`60t / 3.0s` で1回復・`22/C` 上限 `36 MP`・HUD `◆◆◆ (3/3)` 表示）と、**専用ダッシュキー＋技1〜4・奥義の直接発動キー（初期未割当・6種）** を追加しました。
- **14系統アニメ戦闘モーション＆3D空間VFX・Public API・修正**: 手首軸一人称＆全身三人称の **14武器系統** 剣戟モーション（`enableCustomWeaponAnimations = true`）、ゼロアロケーション3D空間VFX（`CombatVfxRenderer` / `enableCombatVfxTrails = true`）、2DリソースパックGUI自動バイパス（`EminenceItemRenderer`）、外部MOD/KubeJS連携用 Public API（`EminenceShadowApi`）を搭載し、ダッシュ時カメラ傾き不具合を修正（`enableCombatCameraTilt = false` 既定）。`NoAI:1b` 展示個体のボスバー自動非表示（`ShowBossBarWhenNoAI` NBT）、シャドウコート腕幅（`4px`）＆起源発光目のZファイティング修正、起源初期武器の初回限定化（`originStarterWeaponsClaimed` ＋ `/mana origin grant_weapons`）にも対応しています。

<details>
<summary>継続搭載されているこれまでの特徴（v1.1.5 以前の機能もすべて同梱）</summary>

- **専用ガードキー（`X`）＆ レスポンシブUI/HUD（`EminenceUiTheme` / `ManaHudLayout`）**: パリィ/ガードを `X` キーへ分離し GUI Scale 4 に対応、フルモード9スキル選択・影格納（`N`）2段階確認を実装。
- **カゲマス17体AI差別化・模擬戦UI・溜め発動『I am Atomic.』**: 3系統AI、3分/5分/無制限の模擬戦設定UI（`sparring_baton`）、長押しチャージ Atomic、16起源、共通59項目＋クライアント6項目設定、**5種サーバープリセット**、建築12種を収録。

</details>

---

## 🎯 目的別の最短ルート

- **初見プレイヤー**: ゲーム内『シャドウガーデン攻略録』＋ **[01. 導入・操作・攻略チャート](01-Getting-Started-and-Controls.md)**
- **戦闘・ビルドを詰めたい人**: **[02. 魔力・スーツ](02-Mana-and-Slime-Bodysuit.md)** 〜 **[05. 武器・魔道具図鑑](05-Weapons-and-Artifacts.md)**（魔力伝導・パリィ・奥義・武器図鑑）
- **サーバー管理者・MODパック制作者**: **[08. コマンド・Config・プリセット比較](08-Commands-Config-and-Advancements.md)** ＋ **[統合版マスター仕様書 (`WIKI_SPECIFICATION.md`)](../WIKI_SPECIFICATION.md)** *（※MODパック制作・KubeJS / FTB Quests / データパック連携用の全データ一括検索リファレンス）*

[導入環境](01-Getting-Started-and-Controls.md) ｜ [I am Atomic 形態](04-I-Am-Atomic.md) ｜ [武器図鑑](05-Weapons-and-Artifacts.md) ｜ [ボス＆仲間ガイド](06-Bosses-and-Companions.md)

---

## 🧭 日本語 Wiki 全章インデックス

> 🇺🇸 For the English Wiki chapters, please visit **[English Wiki Home (`Home.md`)](Home.md)**.

| 章 | 日本語ページリンク (Japanese) | English Page Link | 主な内容・体験ガイド |
| :-: | :--- | :--- | :--- |
| **01** | **[導入・操作方法・推奨攻略チャート](01-Getting-Started-and-Controls.md)** | **[EN Chap. 01](01-Getting-Started-and-Controls-EN.md)** | 導入環境、操作方法（クラシック＆戦闘バー）、サバイバル序盤〜終盤の攻略チャート |
| **02** | **[魔力（MP）・魔力伝導率・スライムスーツ](02-Mana-and-Slime-Bodysuit.md)** | **[EN Chap. 02](02-Mana-and-Slime-Bodysuit-EN.md)** | スライム装備による魔力伝導、魔力変換シールド、魔力圧縮、3Dシャドウ変身＆日常服偽装（`V`） |
| **03** | **[アクション戦闘・パリィ・体勢崩し・7大刻印](03-Combat-Parry-and-Status-Marks.md)** | **[EN Chap. 03](03-Combat-Parry-and-Status-Marks-EN.md)** | ジャストガードで受け流して反撃できるパリィ、体勢崩し、瞬駆/連閃、7大戦闘刻印の詳細 |
| **04** | **[究極奥義『I am Atomic.』全形態ガイド](04-I-Am-Atomic.md)** | **[EN Chap. 04](04-I-Am-Atomic-EN.md)** | チャージ仕様、姿勢（立ち・スニーク・上向き）による3形態変化、全5種Atomicの特徴と比較 |
| **05** | **[武器・魔道具・アイテム図鑑](05-Weapons-and-Artifacts.md)** | **[EN Chap. 05](05-Weapons-and-Artifacts-EN.md)** | シャドウ系・七陰武器・英雄/教団武器・各種スライムギアの性能＆全スキル数値データ |
| **06** | **[ボス攻略・村・悪魔憑き・盟約（※ネタバレ注意）](06-Bosses-and-Companions.md)** | **[EN Chap. 06](06-Bosses-and-Companions-EN.md)** | 全ボスのパラメータ・攻略法・格付けランク成長・悪魔憑き治療・種族村・影格納・模擬戦仕様 |
| **07** | **[クラフトレシピ完全一覧](07-Crafting-Recipes.md)** | **[EN Chap. 07](07-Crafting-Recipes-EN.md)** | スライムスーツ・各種武器・攻略録・影召喚の印章・訓練バトン・共鳴核の全レシピ配置 |
| **08** | **[進捗・コマンド・サーバープリセット・Config](08-Commands-Config-and-Advancements.md)** | **[EN Chap. 08](08-Commands-Config-and-Advancements-EN.md)** | 進捗一覧、`/mana`・`/shadowbuild`、**5種サーバープリセット比較表**・荒らし防止＆全Config詳細 |
| **📄** | **[1ファイル統合版マスター仕様書 (`WIKI_SPECIFICATION.md`)](../WIKI_SPECIFICATION.md)** | — | ※MODパック制作・KubeJS / FTB Quests / データパック連携用の全データ一括検索リファレンス |

---

## 🔄 基本ゲームサイクル（Progression Loop）

```mermaid
flowchart LR
    Origin["1. 起源選択<br/>＆スライム素材確保"] --> Mana["2. 魔力伝導・<br/>スライムスーツ強化"]
    Mana --> Combat["3. 戦闘・パリィ<br/>＆刻印連携"]
    Combat --> Bosses["4. ボス討伐・<br/>盟約＆影格納部隊"]
    Bosses --> Atomic["5. 奥義『I am Atomic.』<br/>解放・使い分け"]
    Atomic --> Bosses
```

---

## 📊 コンテンツ概要

| 分野 | 主な要素 | 詳細ページ |
| :--- | :--- | :--- |
| **起源＆3D変身** | 16キャラクターの転生起源、専用装束・3Dシャドウコート変身、日常服偽装（`V`） | [第01章](01-Getting-Started-and-Controls.md) ・ [第02章](02-Mana-and-Slime-Bodysuit.md) |
| **武器・魔道具** | 固有スキル付きの3D武器・黒スライム球・影召喚の印章・手合わせ訓練バトン | [第05章](05-Weapons-and-Artifacts.md) ・ [第07章](07-Crafting-Recipes.md) |
| **アクション戦闘** | ジャストガード・パリィ反撃、体勢崩し、戦闘バー（`R`）、チャージ式3形態奥義 | [第03章](03-Combat-Parry-and-Status-Marks.md) ・ [第04章](04-I-Am-Atomic.md) |
| **強敵・世界・仲間** | 固有3Dモデル持ちの多段階ボス群、種族村＆悪魔憑き、盟約・影格納部隊・模擬戦 | [第06章](06-Bosses-and-Companions.md) |
| **マルチ・管理支援** | 前提MOD不要、5種サーバープリセット同梱、荒らし防止・権限・建築コマンド | [第08章](08-Commands-Config-and-Advancements.md) ・ [統合仕様書](../WIKI_SPECIFICATION.md) |
