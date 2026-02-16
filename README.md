# Shinnosuke Kagami (嘉神慎之介) — M.U.G.E.N Character

> **"Everything Ends... And Then Begins...!"**

---

## Table of Contents

1. [Introduction](#introduction)
2. [Character Storyline](#character-storyline)
3. [Credits & Original Creator](#credits--original-creator)
4. [Documentation Index](#documentation-index)
5. [System Architecture](#system-architecture)
6. [License](#license)

---

## Introduction

**Shinnosuke Kagami** (嘉神慎之介, *Kagami Shinnosuke*) is a M.U.G.E.N character port based on the original character from **The Last Blade 2** (*Bakumatsu Roman: Gekka no Kenshi*), a 2D fighting game by SNK.

This character implementation features:

- **Two Sword Types**: Power and Technique
- **Gauge system** with Rage Mode and Guard Crush mechanics
- **Victory demos** with opponent-specific reactions
- **Configurable options** via `A_Kagami_Config.cns`

---

## Character Storyline

Shinnosuke Kagami is an original character created by HAL within the world of *The Last Blade 2*. In the creator's storyline:

- The character exists in the same universe as other Gekka characters
- HAL has created multiple characters from this series, with Kagami being one of his original creations
- The title *"Everything Ends... And Then Begins...!"* reflects the character's thematic arc
- The character uses sword techniques inspired by the game's Power and Technique styles

---

## Credits & Original Creator

| Field | Value |
|-------|-------|
| **Character Name** | Shinnosuke Kagami (嘉神慎之介) |
| **Display Name** | Kagami-S.Hyp |
| **M.U.G.E.N Author** | HAL |
| **Original Game** | The Last Blade 2 (Bakumatsu Roman: Gekka no Kenshi) |
| **Version** | 1.07 |
| **Release Date** | 2014/03/29 |
| **Website** | http://page.freett.com/slowstep/index.html |

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [README.md](README.md) | This file — character overview and specifications |
| [docs/TRANSLATION.md](docs/TRANSLATION.md) | Japanese-to-English translation reference for CNS, CMD, DEF comments |
| [docs/log.md](docs/log.md) | Update history and creator feature journals |
| [Command_Table.txt](Command_Table.txt) | Full move list and command input reference |

---

## System Architecture

### Fight Mode File Structure

The character uses a modular CNS layout via the DEF file (`kagami_a_hal.def`):

| Slot | File | Role |
|------|------|------|
| `cns` | A_Kagami_01.cns | Main states — data, movement, match flow, victory/defeat, intro |
| `st` | A_Kagami_01.cns | State controller (same as main) |
| `st0` | A_Kagami_02.cns | **Normal attacks** (4A, 5A, 5AA, 5B, 6B, B+C, 5C, 6C, 2A, 2B, 3B, JA, JB, JC, etc.) |
| `st1` | A_Kagami_03.cns | **Special moves** (Hellfire, Wings to Netherworld, Guidance, Fool's Lament, Deceptive Mirror, Judgment, Baptism, Azure Raptor) |
| `st2` | A_Kagami_04.cns | **Hit states & get-hit** (232–239, 59100, 59200, 77000–77006, 85950, 88100, 88210, 88510–88523, 88721) |
| `st3` | A_Kagami_05.cns | **Hyper mode moves** (1200–1275) — reduced damage, gauge mechanics |
| `st4` | A_Kagami_06.cns | **Additional states** (guard crush, hit reactions, etc.) |
| `st5` | A_Kagami_-2-3.cns | **Statedef -2/-3** — gauge decay, rage/guard-crush variables |
| `st6` | A_Kagami_Config.cns | Config states (50000) |
| `stcommon` | A_Kagami_Common.cns | Shared states — stand, walk, jump, dash, hit, guard, get-up |

### Skills → States → Animations

| Skill | State(s) | Anim(s) | Notes |
|-------|----------|----------|-------|
| **4A** | 200 | 200, 2500 | Standing light |
| **5A / 5AA** | 201, 202 | 2000–2006, 2006–2017 | Chain normals |
| **5B** | 203 | 2011–2017 | Mid attack |
| **6B** | 204 | 2017–2024 | Command grab / hit |
| **B+C** | 205 | 2024–2035 | Throw / combo |
| **5C / 6C** | 206, 207 | 2030–2035 | C normals |
| **2A / 2B** | 208, 209 | 2039 | Crouching |
| **3B** | 213 | 2513, 2514 | Low special |
| **JA / JB / JC** | 220–222 | 2043, 220 | Air normals |
| **Burning Leg・Descending Flame** | 223–225 | 2049, 10103, 10104 | Aerial special |
| **Hell's劫火** (Hellfire) | 236–246 | 235–242 | Light/Strong versions |
| **Wings to the Netherworld** | 250–265 | 255–262 | Light/Strong, Sublimation cancel |
| **Guidance to the Underworld** | 270–279 | 271–273 | Light/Strong, Geyser pillar |
| **Fool's Lament** | 500–516 | 501, 515, 516 | Command throw |
| **Deceptive Mirror** | 510–525 | 510–526 | Projectile reflection |
| **Judgment of the Negative** | 520–525 | 520–526 | Super (air) |
| **Baptism of the Negative** | 700–715 | 710–712 | Unblockable laser |
| **Azure Raptor** | — | — | Potential (Power, life ≤1/4) |
| **Chain of the Negative** | — | — | Rage mode (Technique) |

### Animations & Counterparties

Victory demos (State 185) branch by opponent name to show different Explod animations (60–77):

| Anim | Opponent(s) | Victory Demo Theme |
|------|--------------|-------------------|
| **60** | Kaede, Maede, D4 Reimu, remilia, Mr_shihan | Kaede variants |
| **61** | Kaede (Technique) | Twin style |
| **62** | Moriya Minakata | Sharp eyes |
| **63** | Yuki, cvsyoko, Melty Blood, CVS, etc. | Similar but different |
| **64** | Genbu no Okina | New one |
| **65** | NewAkari, Ponta, Len, etc. | Named kitten |
| **66** | Kanzaki Juzo, Saimon, Suija | Strong only back then |
| **67** | Washizuka, Kojiroh, Jubei, Ukyo | Name and... hmm |
| **68** | Shikyoh, Mukuro, KUBIKIRI BASARA, dio | Popularity poll reaches here |
| **69** | Hyo Amano, Nanaya, Shiki, Kaixa | Similar strength, no answer |
| **70** | Lee Rekka, Kim, Ky, Kuuga | Formless, shouldn't exist |
| **71** | Zantetsu, Haohmaru, Rasetumaru, Genjuro | Defeated by meeting, that strong |
| **72** | Shigen Naoe | Dream of sleep, will alone |
| **73** | Musashi Akatsuki, Kaguya, Chun-Li, etc. | Scarlet is for another, not for new times |
| **74** | Shinnosuke Kagami (mirror) | Within reach |
| **75** | Default (high life) | Uh... |
| **76** | Default (normal) | Just this much time |
| **77** | Unknown / other | Strength is... |

### Opponent Compatibility (A_Kagami_-2-3.cns)

Statedef -2 contains gauge decay, Rage (var 33), and Guard Crush (var 31) logic. Supported hit states include 77000–77006 (various hit types), 85950 (laser hit), 88100 (normal hit), 88210 (B+C hit), 88510–88523 (special move hits).

---

## License

### Creative Circle License

This character is an **edition from the original author** (HAL) and is released under the **Creative Circle License**.

This MUGEN character is a fan-made adaptation of Shinnosuke Kagami from *The Last Blade 2* (Bakumatsu Roman: Gekka no Kenshi). All original character designs, names, and related intellectual property belong to **SNK Corporation**.

**Terms:**

- **Free to use** in MUGEN and MUGEN-based projects
- **Attribution** — Credit the original creator (HAL) and provide a link to the creator's site when distributing or modifying
- **Non-commercial** — Intended for personal, non-commercial use
- **Respect** — Redistribution and modification should respect the original author's intent

**Original Creator:** HAL  
**Site:** http://page.freett.com/slowstep/index.html

---

*This README documents the Kagami HAL M.U.G.E.N character. All credits belong to HAL and SNK.*
