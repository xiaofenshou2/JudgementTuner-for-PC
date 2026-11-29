<div align="center">

# Judgement Tuner

**A 12-tier judgement window tuner for A Dance of Fire and Ice (ADOFAI)**

[English](README.md) · [简体中文](README_zh-CN.md) · [繁體中文](README_zh-TW.md)

</div>

---

## Overview

**Judgement Tuner** is a community mod for **A Dance of Fire and Ice** that lets you fine-tune the game's judgement window across **12 selectable tiers** — from an extremely strict window (×0.01) to a very generous one (×8.00). All tiers are usable on **any level**, with no need for the chart creator to enable lenient judgement.

- **Version:** V1.0.0
- **Author:** CSfeikan
- **Tested on:** ADOFAI 3.4.0 / Unity 6 / UnityModManager 0.33.x
- **License:** Free to use and share. Please keep this notice and the author credit.

> This project was developed and refined **with the participation of WorkBuddy**, which assisted across code compatibility fixes, judgement-window design, UI/HUD implementation, the automatic update-check mechanism, and the creation of this documentation.

---

## Features

- **12 judgement tiers** — from "Super Cosmic Ultra Strict" (×0.01) to "Super Cosmic Generous" (×8.00), with the official standard judgement as ×1.00.
- **Official icons**, built into the DLL — strict / standard / generous judgement icons are embedded, no extra files required.
- **Always-on HUD** in the bottom-right corner showing the current tier, group, and multiplier; automatically hidden while the game is paused.
- **Instant switching** with the `←` / `→` arrow keys or the on-screen `◀` `▶` buttons — usable on every level.
- **True strict judgement** — the official 25 ms minimum window is removed, so even the strictest tiers really work at very high BPM.
- **Correct XPerfect handling** — in competitive mode, XPerfect scales with the selected tier too.
- **Decoupled judgement and display** — the hit-error meter bar and pointer keep moving normally even on the strictest tiers (no more frozen meter).
- **Automatic update check** — quietly checks GitHub for a newer version on load; built-in acceleration mirrors make it work even without a proxy.

---

## Installation

1. Make sure **UnityModManager (UMM) 0.33.x** is installed for ADOFAI.
2. Download the latest package from the [Releases page](https://github.com/xiaofenshou2/JudgementTuner-for-PC/releases/).
3. Open UMM → **Install** → select the downloaded ZIP.
4. Launch the game. The HUD will appear in the bottom-right corner.

Manual install: extract the `JudgementTuner` folder into `ADOFAI/Mods/` so that `Info.json` and `JudgementTuner.dll` sit together.

---

## Usage

- Press `←` / `→` or click the `◀` `▶` buttons on the HUD to cycle tiers.
- Some extreme tiers show a confirmation dialog before activating; the sealed tier cannot be enabled.
- Your last selected tier is saved and restored next time.
- The settings panel shows the current version, author, and active tier.

### Judgement tiers

| # | Tier | Group | Window |
|---|------|-------|--------|
| 1 | Super Cosmic Ultra Strict (sealed) | Strict | ×0.01 |
| 2 | Ultimate Strict | Strict | ×0.08 |
| 3 | Unbeatable Strict | Strict | ×0.18 |
| 4 | Super Strict | Strict | ×0.35 |
| 5 | Strict | Strict | ×0.65 |
| 6 | Standard (default) | Standard | ×1.00 |
| 7 | Lenient | Lenient | ×1.30 |
| 8 | Mobile Lenient | Lenient | ×1.80 |
| 9 | Super Lenient | Lenient | ×2.50 |
| 10 | Unbeatable Lenient | Lenient | ×3.50 |
| 11 | Ultimate Lenient | Lenient | ×5.00 |
| 12 | Super Cosmic Lenient | Lenient | ×8.00 |

---

## Automatic update check

On load, the mod checks the [Releases page](https://github.com/xiaofenshou2/JudgementTuner-for-PC/releases/) in the background for a newer version.

- If a **newer version** is found, a full-screen notice asks whether to open the download page. **Yes** opens the browser; **No** simply closes the notice and the mod keeps working.
- **Offline / no network:** nothing is shown — the mod runs silently and normally.
- Direct connection plus several **built-in acceleration mirrors** are tried in order, so players who cannot reach GitHub directly can still check for updates without a proxy.

---

## Feedback & Support

Found a bug or have a suggestion? Feel free to reach out:

- **QQ:** 3753177930
- **Email:** newxiaofenshou2@outlook.com

Bug reports with a screenshot and a short description are the most helpful.

---

## Acknowledgements

Special thanks to **WorkBuddy** for its participation throughout this project — from diagnosing runtime compatibility issues (UMM/Harmony references, Unity 6 input, `FontStyle`/`TextAnchor` assembly ownership) to designing the judgement tiers and multipliers, implementing the HUD and dialogs, adding the update-check mechanism, and writing this documentation in three languages.

Thanks also to the ADOFAI community and everyone who tested and gave feedback.

---

<div align="center">

[English](README.md) · [简体中文](README_zh-CN.md) · [繁體中文](README_zh-TW.md)

Made with the participation of **WorkBuddy**.

</div>
