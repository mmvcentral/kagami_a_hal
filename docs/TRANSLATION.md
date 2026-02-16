# Translation Reference — Shinnosuke Kagami (嘉神慎之介)

This document provides Japanese-to-English translations for comments found in CNS, CMD, and DEF files, as well as the original Japanese readme and command table files.

---

## Original Japanese Readme (全ては終わり…そして始まる…！.txt)

### Title & Introduction

| Japanese | English |
|----------|---------|
| 嘉神慎之介（覚醒） Ver.1.07 | Shinnosuke Kagami (Awakened) Ver.1.07 |
| どうもー、HALです。 | Hello, I'm HAL. |
| 原作キャラ製作の第三弾ー！ | Third installment of original game character creation! |
| 幕末浪漫 月華の剣士 より、嘉神慎之介（覚醒）を公開っ。 | From *Bakumatsu Roman: Gekka no Kenshi* (The Last Blade), releasing Shinnosuke Kagami (Awakened). |
| 一から作ったように見えて、大垣さんの一幕版通常嘉神をベースに製作しています。 | Although it may look made from scratch, it's based on Mr. Ogaki's Act 1 normal Kagami. |
| 記述を理解できればこっちのほうが楽なんですよ、ええ（ | If you understand the code, this way is easier, yes ( |
| 覚醒版を作ったことにより、これで全ての嘉神が揃ったことになりますねー | By creating the Awakened version, all Kagami variants are now complete — |
| がちょんぱさんのは再現に見えてガチガチのアレンジなので･･･。 | though Gachonpa's looks like a recreation but is a full-on arrangement... |

### Character Specifications (キャラの仕様について)

| Japanese | English |
|----------|---------|
| なるべく原作再現を目指して製作しています。 | Made with the aim of reproducing the original as much as possible. |
| 諸事情により再現できない（していない）箇所があったり、特殊なシステムがあったりしますので、 | Due to various circumstances there are parts that cannot be reproduced (or weren't), and there are special systems, so |
| このキャラの原作とMUGENで違っている箇所や特殊システム等を下に記載しておきます。 | the differences from the original and special systems are documented below. |

### Sword Type Selection (剣質選択について)

| Japanese | English |
|----------|---------|
| 初期剣質は、１Ｐ・２Ｐ・３Ｐが力剣質、４Ｐ・５Ｐ・６Ｐが技剣質になっています。 | Initial sword type: P1/P2/P3 = Power, P4/P5/P6 = Technique. |
| また、イントロ中に方向キーの左右で好きな剣質へ変更することも可能です。 | You can also change sword type during intro with left/right on the D-pad. |

### Deceptive Mirror (欺瞞の鏡について)

| Japanese | English |
|----------|---------|
| 原作では相手の飛び道具を攻撃判定に当てると、そのまま反射が出来るという性能があります。 | In the original, hitting the opponent's projectile with an attack allows reflection. |
| MUGENでは完全な反射が不可能なので再現ができておりません。 | In MUGEN full reflection is impossible, so it's not reproduced. |
| なので、この嘉神では「相手の飛び道具をかき消した後に、燃焼やられ（追撃不可）の飛び道具を出す」 | So in this Kagami: "After canceling the opponent's projectile, output a fire-type projectile (no follow-up)" |
| という具合にアレンジされています。飛び道具のダメージは相手のものとほぼ同じになっています。 | is how it's arranged. Projectile damage is roughly the same as the opponent's. |
| また相手の飛び道具がHelper式なら、相手飛び道具の高度を認識して同高度で反射させることが出来ます。 | If the opponent's projectile is Helper-based, it can detect height and reflect at the same height. |
| なお、相手の処理によっては反射後に飛び道具が出せなくなるなどの不具合が発生する場合があります。 | Note: Depending on opponent logic, bugs may occur (e.g. cannot fire projectile after reflection). |
| この不具合については相手の記述不備によるものなので、どうかご了承ください。 | Please understand these are due to opponent implementation issues. |

### Rage Mode (乱舞奥義について)

| Japanese | English |
|----------|---------|
| 一幕の乱舞奥義は発動すると、ゲージ表示が特殊なものに変化します。 | When Act 1 Rage Mode activates, the gauge display changes to a special form. |
| このゲージがある状態では攻撃動作が著しく早くなり、 | With this gauge active, attack motion becomes significantly faster, |
| 奥義以外の攻撃接触時に全ての行動でキャンセルすることができます。 | and can cancel into any action on contact with non-super attacks. |
| また一部の奥義でも攻撃接触時に全ての奥義技でキャンセルすることができます。 | Some supers can also cancel into any super on contact. |
| 乱舞奥義中は各攻撃のガードクラッシュ値・気絶値が0になり、超奥義や通常投げを行うことができません。 | During Rage Mode, guard crush and stun values are 0, and cannot use super/special throws. |

### Guard Crush (ガードクラッシュについて)

| Japanese | English |
|----------|---------|
| 各攻撃にガードクラッシュ値というものが設定されています。 | Each attack has a guard crush value. |
| これが一定値以上になり、かつ相手が地上にいる時でガードさせた瞬間、 | When it reaches a threshold and the opponent is grounded and guarding, |
| 相手を一定時間無防備状態にすることができます。 | the opponent can be put in a defenseless state for a set time. |
| 原作と違い武器を飛ばすことができない為、代わりとして無防備時間を延長してあります。 | Unlike the original, weapons cannot be knocked away, so defenseless time is extended instead. |
| また相手のみの再現なため、自分のほうはガードし続けてもガードクラッシュ状態にはなりません。 | Because it only affects the opponent, you will not enter guard crush from guarding. |

### Stun (気絶状態について)

| Japanese | English |
|----------|---------|
| 各攻撃には気絶値というものが設定されています。 | Each attack has a stun value. |
| これが一定値以上になった時、4秒以内に気絶値24以上の攻撃をヒットさせると | When it exceeds a threshold, hitting with an attack of stun 24+ within 4 seconds |
| 相手を通常と違うふっとばしでダウンを取り、起き上がり後に気絶を起こします。 | causes a different knockdown and stun on wake-up. |
| この気絶状態のときは、追撃が可能になっています。 | During stun, follow-ups are possible. |
| こちらも相手のみの再現なため、自分のほうは攻撃を食らい続けても気絶状態にはなりません。 | Same as above—only affects opponent; you won't be stunned from taking hits. |

### Config (各種設定について)

| Japanese | English |
|----------|---------|
| A_Kagami_Config.cns で、本体に関する各種設定が出来るようになっています。 | A_Kagami_Config.cns allows various settings for the character. |
| ファイルをテキストなどで開いて、【本体関連設定】から下にある項目を変更してください。 | Open the file in a text editor and change items under [Main Body Settings]. |
| 変更可能項目 | Configurable items |
| 自動復帰ステート(5040)中の無敵有無設定 | Invincibility during auto-recovery state (5040) |
| ダウンバウンド中の無敵有無設定 | Invincibility during down bounce |
| 攻撃判定消失後のMovetype=I有無設定 | Movetype=I after attack hitbox ends |
| 相手気絶の有無設定 | Opponent stun on/off |
| 相手ガードクラッシュの有無設定 | Opponent guard crush on/off |
| 楕円影表示の有無設定 | Ellipse shadow display on/off |

### A.I. Section

| Japanese | English |
|----------|---------|
| 10段階のA.I.が搭載してあります。 | 10-level A.I. is included. |
| A.I.常時起動設定 | A.I. always-on setting |
| A.I.レベル設定（0−10） | A.I. level (0–10) |
| A.I.弾き使用率設定（0−100） | A.I. parry usage rate (0–100) |
| 剣質即決定スイッチ | Sword type instant-select switch |

### Credits

| Japanese | English |
|----------|---------|
| 製作者：HAL | Creator: HAL |
| サイト：http://page.freett.com/slowstep/index.html | Site: http://page.freett.com/slowstep/index.html |
| お世話になった方々 | Thanks / Acknowledgments |
| 大垣さん（製作に関してのアドバイス、改変元となる通常嘉神を使用させていただきました） | Mr. Ogaki (advice for creation, use of normal Kagami as base) |
| xanthさん（一幕の音声、SEを提供してくださいました） | xanth (provided Act 1 voice and SE) |

---

## Original Command Table (コマンド表＆コンボ紹介.txt)

### Button Layout (ボタン配置)

| Japanese | English |
|----------|---------|
| a ･･･ 弱攻撃ボタン | a — Light attack |
| b ･･･ 強攻撃ボタン | b — Strong attack |
| c ･･･ 未使用 | c — Unused |
| x ･･･ 蹴りボタン | x — Kick |
| y ･･･ 弾きボタン | y — Parry |
| z ･･･ 未使用 | z — Unused |

### Move Names

| Japanese | English |
|----------|---------|
| 亡者の足掻き | Struggling of the Dead |
| 焦拳・蒼炎 | Burning Fist・Blue Flame |
| 地の裁き | Judgment of Earth |
| 死者の懺悔 | Confession of the Dead |
| 死者の後悔 | Regret of the Dead |
| 地獄の裁き | Judgment of Hell |
| 偽善への侮蔑 | Contempt for Hypocrisy |
| 罪人の懺悔 | Confession of the Sinner |
| 偽善への嘲笑 | Mockery of Hypocrisy |
| 罪人の後悔 | Regret of the Sinner |
| 空の裁き | Judgment of Sky |
| 天の裁き | Judgment of Heaven |
| 焦脚・熱波 | Burning Leg・Heat Wave |
| 生の終わり | End of Life |
| 死のはじまり | Beginning of Death |
| 創世 | Creation |
| 焦拳・爆炎 | Burning Fist・Explosion |
| 焦拳・災炎 | Burning Fist・Disaster |
| 焦脚・降炎 | Burning Leg・Descending Flame |
| 地獄の劫火 | Hell's劫火 (Hellfire) |
| 黄泉への翼 | Wings to the Netherworld |
| 冥府への導き | Guidance to the Underworld |
| 愚者の嘆き | Fool's Lament |
| 欺瞞の鏡 | Deceptive Mirror |
| 負の裁き | Judgment of the Negative |
| 負の洗礼 | Baptism of the Negative |
| 紺碧の猛禽 | Azure Raptor |
| 負の連鎖 | Chain of the Negative |
| 連殺斬 | Consecutive Slash |

---

## CNS File Comments

### A_Kagami_01.cns

| Japanese | English |
|----------|---------|
| 幕末浪漫 月華の剣士 嘉神慎之介(覚醒) | Bakumatsu Roman: Gekka no Kenshi — Shinnosuke Kagami (Awakened) |
| 使用変数一覧 | Variable list |
| ヒット数 | Hit count |
| 先行入力待機時間 | Buffer input wait time |
| 先行入力 | Buffer input |
| 根性値用状態判定 | Guts value state check |
| 完全勝利 | Perfect victory |
| 判定消失後Iにするか | Whether to set I after hitbox ends |
| ダメージボイス | Damage voice |
| 起き上がり無敵時間付与判定 | Wake-up invincibility grant |
| 被フライング防止無敵 | Anti-flying guard invincibility |
| めくり対策 | Cross-up counter |
| ライフ4分の1 | Life 1/4 |
| 同キャラ判定 | Same character check |
| 空中回避時間算出 | Air evade time calc |
| ダウンバウンド無敵 | Down bounce invincibility |
| ファイナルダウン | Final down |
| 乱舞2択 | Rage mode 2-choice |
| 中段判定 | Mid attack |
| 負の裁き判定 | Judgment of the Negative check |
| 絶命判定 | Fatal check |
| 気絶短縮 | Stun duration |
| 気絶回数 | Stun count |
| ガード不可攻撃エフェクト | Guard crush attack effect |
| ガードクラッシュ | Guard crush |
| ガクラ回数 | Guard crush count |
| 気絶 | Stun |
| 気絶準備 | Stun preparation |
| 気絶有効 | Stun enable |
| ガクラ有効 | Guard crush enable |
| 楕円影表示 | Ellipse shadow display |
| 乱舞奥義判定 | Rage mode check |
| 乱舞奥義時間 | Rage mode duration |
| 乱舞奥義時間表示 | Rage mode display |
| 剣質設定 | Sword type setting |
| 補正 | Correction |
| カウンター補正 | Counter correction |
| A倍値 | A multiplier |
| P倍値 | P multiplier |
| 極剣質P倍値 | Extreme sword type P multiplier |
| 相手状態判定 | Opponent state check |
| タイムアップ | Time up |
| 勝利分岐 | Victory branch |
| 一閃勝利 | Flash victory |
| 勝利デモ | Victory demo |
| イントロ分岐 | Intro branch |
| 剣質設定（力） | Sword type (Power) |
| 剣質設定（力→技） | Sword type (Power→Technique) |
| 剣質設定（技） | Sword type (Technique) |
| 剣質設定（技→力） | Sword type (Technique→Power) |
| 剣質選択（極） | Sword type select (Extreme) |
| 剣質決定 | Sword type confirm |
| 挑発 | Taunt |

### A_Kagami_02.cns (通常技)

| Japanese | English |
|----------|---------|
| 通常技 | Normal attacks |
| B+C（中段） | B+C (mid) |
| 3B（追い討ち） | 3B (pursuit) |
| 焦脚・降炎 | Burning Leg・Descending Flame |
| 着地 | Landing |
| 着地先行入力 | Landing buffer input |
| 投げ | Throw |
| 通常投げ開始 | Normal throw start |
| 通常投げ成功 | Normal throw success |
| 通常立ち弾き | Standing parry |
| 必殺立ち弾き | Standing super parry |
| 通常屈み弾き | Crouching parry |
| 必殺屈み弾き | Crouching super parry |
| 弾き成立 | Parry success |
| 弾き追加攻撃 | Parry follow-up attack |
| 武器攻撃弾かれ | Weapon attack parried |

### A_Kagami_03.cns (奥義技)

| Japanese | English |
|----------|---------|
| 奥義技 | Special attacks |
| 愚者の嘆き | Fool's Lament |
| 愚者の嘆き（投げ実行） | Fool's Lament (throw execution) |
| 地獄の劫火（弱） | Hell's劫火 (light) |
| 地獄の劫火（弱炎） | Hell's劫火 (light flame) |
| 地獄の劫火（強） | Hell's劫火 (strong) |
| 地獄の劫火（強炎） | Hell's劫火 (strong flame) |
| 黄泉への翼（弱） | Wings to the Netherworld (light) |
| 黄泉への翼（強） | Wings to the Netherworld (strong) |
| 冥府への導き（弱） | Guidance to the Underworld (light) |
| 冥府への導き（強） | Guidance to the Underworld (strong) |
| 冥府への導き（火柱ゲイザー） | Guidance to the Underworld (Geyser pillar) |
| 欺瞞の鏡 | Deceptive Mirror |
| 欺瞞の鏡（反射攻撃） | Deceptive Mirror (reflection attack) |
| 欺瞞の鏡（反射飛び道具準備） | Deceptive Mirror (reflection projectile prep) |
| 欺瞞の鏡（反射飛び道具） | Deceptive Mirror (reflection projectile) |
| 欺瞞の鏡（反射飛び道具消滅） | Deceptive Mirror (reflection projectile end) |
| 欺瞞の鏡（相手飛び道具消去） | Deceptive Mirror (opponent projectile cancel) |
| 負の洗礼 | Baptism of the Negative |
| 負の洗礼（レーザー） | Baptism of the Negative (laser) |
| 負の裁き | Judgment of the Negative |
| 負の裁き（未ヒット着地） | Judgment of the Negative (no-hit landing) |
| 負の裁き（ヒット時追撃） | Judgment of the Negative (hit follow-up) |
| 負の裁き（ヒット時追撃待機） | Judgment of the Negative (follow-up wait) |
| 負の裁き（ヒット時追撃降下） | Judgment of the Negative (follow-up descent) |
| 負の裁き（攻撃ヘルパー） | Judgment of the Negative (attack helper) |
| 紺碧の猛禽 | Azure Raptor |
| 紺碧の猛禽（相手ガード） | Azure Raptor (opponent guarding) |

### A_Kagami_04.cns (乱舞奥義通常技)

| Japanese | English |
|----------|---------|
| 乱舞奥義通常技 | Rage mode normals |

### A_Kagami_06.cns (ステート奪取関連)

| Japanese | English |
|----------|---------|
| ステート奪取関連 | State takeover / hit states |
| 投げやられ１ | Throw hit 1 |
| 投げやられ２ | Throw hit 2 |
| 投げやられダウン１ | Throw hit down 1 |
| 投げやられダウン２ | Throw hit down 2 |
| 愚者の嘆き（相手投げやられ） | Fool's Lament (opponent throw hit) |
| 投げ相打ちやられ | Throw mutual hit |
| 弾きくらい１ | Parry hit 1 |
| 弾きくらい２ | Parry hit 2 |
| ガードクラッシュ | Guard crush |
| 気絶やられ | Stun hit |
| 気絶ダウン１ | Stun down 1 |
| 気絶ダウン２ | Stun down 2 |
| 気絶起き上がり | Stun wake-up |
| 気絶中 | During stun |
| 通常吹き飛び（追撃可能） | Normal launch (follow-up possible) |
| 垂直吹き飛び（追撃可能） | Vertical launch (follow-up possible) |
| 通常吹き飛び（追撃不可） | Normal launch (no follow-up) |
| 燃焼吹き飛び（追撃不可） | Burn launch (no follow-up) |
| 燃焼吹き飛び（追撃可能） | Burn launch (follow-up possible) |
| 燃焼吹き飛び（追撃可能・乱舞地獄の劫火専用） | Burn launch (Rage Hell's劫火 only) |
| 通常吹き飛び（追撃可能・乱舞冥府への導き専用） | Normal launch (Rage Guidance only) |
| 崩れ落ちダウン | Collapse down |
| くらい復帰 | Hit recovery |
| 相手中段くらい | Opponent mid hit |
| 負の裁き（相手くらい１） | Judgment of the Negative (opponent hit 1) |
| 負の裁き（相手くらい２） | Judgment of the Negative (opponent hit 2) |
| 紺碧の猛禽（相手くらい１〜４） | Azure Raptor (opponent hit 1–4) |
| 垂直ダウン | Vertical down |

### A_Kagami_05.cns (演出ヘルパー関連)

| Japanese | English |
|----------|---------|
| 演出ヘルパー関連 | Effect helper related |
| K.O.勝利時背景点滅ヘルパー | K.O. victory background flash helper |
| ゲージ表示ヘルパー | Gauge display helper |
| 楕円影表示 | Ellipse shadow display |
| ゲージ減少タイプ設定 | Gauge decrease type |
| 点滅管理 | Flash management |
| 体力ゲージ初期設定 | Life gauge initial |
| 体力差分測定 | Life difference |
| 体力ゲージ減少 | Life gauge decrease |
| 体力ゲージ増加 | Life gauge increase |
| 体力半分以下・１Ｐ側 | Life below half P1 |
| 体力半分以下・２Ｐ側 | Life below half P2 |
| 体力半分以上・１Ｐ側 | Life above half P1 |
| 体力半分以上・２Ｐ側 | Life above half P2 |
| 体力ゲージ枠表示 | Life gauge frame |
| 剣質ゲージ | Sword type gauge |
| 剣質ゲージＭＡＸ | Sword type gauge MAX |
| 乱舞奥義ゲージ処理 | Rage mode gauge |
| 乱舞奥義ゲージ枠 | Rage mode gauge frame |
| A.I.アイコン | A.I. icon |

### A_Kagami_-2-3.cns

| Japanese | English |
|----------|---------|
| 乱舞奥義判定 | Rage mode check |
| 気絶・ガクラ判定 | Stun / Guard crush check |
| システム系変数 | System variables |
| 根性値補正 | Guts correction |
| カウンター判定 | Counter check |
| コンボ補正 | Combo correction |
| フライング対策 | Anti-flying |
| 燃焼エフェクト表示 | Burn effect display |
| 音声管理 | Voice management |
| ゲージ表示変数管理 | Gauge display variable |
| ダウンエフェクト表示 | Down effect display |
| 空中回避時間算出 | Air evade time calc |
| エフェクト点滅 | Effect flash |

### A_Kagami_Config.cns

| Japanese | English |
|----------|---------|
| 各種項目設定 | Various item settings |
| 本体関連設定 | Main body settings |
| 設定方法の説明 | How to set |
| この記述がある場所の【★】を任意の数字に変更してください | Change the value at the marked place to any number |
| ステート5040中を無敵にするかどうか | Whether to make invincible during state 5040 |
| 無敵なし | No invincibility |
| 無敵あり | With invincibility |
| ダウンバウンド中を無敵にするかどうか | Invincibility during down bounce |
| 攻撃判定消失後をMovetype=Iにするかどうか | Movetype=I after attack hitbox ends |
| 相手への気絶を有効にするかどうか | Enable opponent stun |
| 相手へのガードクラッシュを有効にするかどうか | Enable opponent guard crush |
| 楕円影を表示するかどうか | Whether to show ellipse shadow |
| A.I.関連設定 | A.I. settings |
| 常時A.I.を起動するかどうか | Whether to always run A.I. |
| A.I.の強さを変更 | Change A.I. strength |
| 弾きを使用するかどうかの確立 | Parry usage probability |
| 剣質が即座に決定 | Sword type instant select |
| 各種設定ここまで　※下からの記述は一切弄らないこと！！ | End of config — do not modify anything below! |

---

---

## Victory Demo Dialogue (勝利デモ台詞)

Japanese victory demo lines used in State 185, indexed by Explod anim:

| Anim | Japanese | English |
|------|----------|---------|
| 61 | 双 | Twin |
| 62 | 目が鋭い | Sharp eyes |
| 63 | 似て違う | Similar but different |
| 64 | 新しいもの | New one |
| 65 | 子猫と云う名付け | Named kitten |
| 66 | 強かったのは あの時だけ | Strong only back then |
| 67 | 人名と？ …えっと | Name and... hmm |
| 68 | 人気投票 それ、届くのね… | Popularity poll reaches here |
| 69 | 似たような強さ 答え出るものか | Similar strength, no answer |
| 70 | 人に形無い あるはずもない… | Formless, shouldn't exist |
| 71 | 会うことで倒れる… とこまで強いものか | Defeated by meeting, that strong |
| 72 | 眠し夢に志だけとなるか …見届けたわ | Dream of sleep, will alone |
| 73 | 赤色は緋のもの 新しい時には…いけない | Scarlet is for another, not for new times |
| 74 | 手の届き届かせ | Within reach |
| 75 | えっと… | Uh... |
| 76 | これだけ時ね | Just this much time |
| 77 | 強いは… | Strength is... |

---

*This translation reference is maintained for documentation purposes. All original Japanese text belongs to the character creator HAL.*
