# D2 Survivors：地獄派對 · D2 Survivors: Hell Party

**[中文](#中文) ｜ [English](#english)**

---

## 中文

**非官方衍生版，改自 [framara](https://github.com/framara) 的 [D2 Survivors](https://github.com/d2-survivors-community/d2-survivors)。不是原作者製作、經營或認可的版本。**

用《暗黑破壞神 II》的世界玩割草生存：怪物一波波湧上來，你負責走位、升級和撿寶。

> **開發中，目前還沒有可下載的版本。** 完成後會放在本頁的 [Releases](../../releases)。

### 第一次公開預計有的內容

整個遊戲正在用 Rust 重寫成 Windows 桌面程式，支援多核心與 GPU 加速。以下都還在製作或測試中，公開前可能調整。

| 內容 | 說明 |
|---|---|
| **單人遊戲** | 存檔在自己的電腦，可帶 AI 隊友，可匯入原版的存檔 |
| **頭目連戰** | 打倒地獄巴爾後開放；在世界之石大殿，每波同時上場 10 隻頭目 |
| **無盡模式** | 打倒地獄巴爾後開放；每 60 秒一波，怪物越來越強，直到陣亡或離開 |
| **每日任務** | 打倒地獄巴爾後開放；每天三題，完成後回營地找阿卡拉領獎 |
| **巔峰等級** | 打倒地獄巴爾後，滿 99 級繼續成長，全角色共用 |
| **衣櫃** | 更換裝備外觀，不影響數值 |
| **拔除珠寶** | 在鐵匠把鑲好的珠寶拿回來（符文之語除外） |
| **自動喝水與死因分析** | 自動使用藥水，陣亡後說明原因 |
| **更換營地** | 五個章節的城鎮都能當營地 |
| **介面調整** | 文字大小、技能冷卻、FPS、裝備總計等 |
| **咒符頁放大** | 咒符頁的長寬各兩倍 |
| **新的平衡規則** | 技能最高 99 級、恐懼天梯 100 層、抗性可到 100%（強敵有破免） |
| **語言** | 繁體中文、英文、日文、韓文 |

區網與 IP 直連（和朋友一起玩，附聊天與交易）、線上伺服器與高畫質畫面不在第一次公開的範圍，之後再做。

### 為什麼改寫成 Rust

- **快**：遊戲分成多個執行緒同時運作，畫面交給 GPU 繪製，大量怪物同時上場也能保持順暢。
- **穩**：Rust 在編譯時就擋掉許多常見的記憶體錯誤，當機與漏洞比較少。
- **可驗證**：遊戲的核心規則（升級、過關、抗性等）用 Lean 寫成可以證明正確的模型，而不是只靠測試。

### 防作弊

- **單機版不做反作弊**：存檔與設定放在你自己的電腦上，你可以自由玩。存檔只檢查格式與範圍，不會因為改過就拒絕讀取。
- **不提供外掛介面**：遊戲沒有開放給第三方注入程式碼或自動操作的入口。
- **線上版會從嚴**：上線時，戰鬥與掉落由伺服器計算，交易前雙方都要驗證裝備，改過的裝備不能交易。線上功能不在第一次公開的範圍，之後再做。

### 需要什麼

- Windows 電腦
- 你自己的《暗黑破壞神 II：獄火重生》（Diablo II: Resurrected），不支援傳統版。這裡**不含任何暴雪的檔案**，遊戲會讀取你電腦上的那一份

免費、不營利、不收贊助、沒有廣告。

---

## English

**An unofficial version based on [D2 Survivors](https://github.com/d2-survivors-community/d2-survivors) by [framara](https://github.com/framara). It is not made, run or approved by the original author.**

A survivors-style game set in the world of Diablo II: monsters come at you in waves while you move, level up and collect loot.

> **In development: there is nothing to download yet.** Builds will appear under [Releases](../../releases).

### Planned for the first release

The whole game is being rewritten in Rust as a Windows desktop program, with multi-core and GPU support. Everything below is still being built or tested and may change before release.

| Feature | What it is |
|---|---|
| **Single player** | Saves stay on your own computer; AI companions can join you, and saves from the original game can be imported |
| **Boss Rush** | Opens after Hell Baal; ten bosses at once in every wave, in the Worldstone Chamber |
| **Endless Mode** | Opens after Hell Baal; a new wave every 60 seconds, stronger each time, until you die or leave |
| **Daily Quests** | Opens after Hell Baal; three a day, collect the reward from Akara in camp |
| **Paragon Levels** | After Hell Baal, keep growing past level 99, shared by all your heroes |
| **Wardrobe** | Change how your gear looks without changing its stats |
| **Jewel removal** | Get socketed jewels back at the smith (not from runewords) |
| **Auto potions and death report** | Potions used for you, and an explanation when you die |
| **Choice of camp** | Use the town of any of the five acts as your camp |
| **Interface options** | Text size, skill cooldowns, FPS, gear totals and more |
| **Bigger charm page** | Twice as wide and twice as tall |
| **New balance rules** | Skills go up to level 99, the terror ladder has 100 tiers, and resistances can reach 100% (strong enemies can break immunity) |
| **Languages** | Traditional Chinese, English, Japanese and Korean |

LAN and direct IP play (with friends, including chat and trading), online servers and high-definition graphics are not part of the first release; they come later.

### Why it is rewritten in Rust

- **Fast**: the game runs on several threads at once and draws with the GPU, so large waves stay smooth.
- **Solid**: Rust rejects many common memory bugs at compile time, so there are fewer crashes and exploits.
- **Verifiable**: core rules (leveling, clearing, resistances) are modeled in Lean, a language for proving things correct, not only tested.

### Anti-cheating

- **Single player has no anti-cheat**: saves and settings stay on your own computer, and you can play freely. Saves are only checked for format and range, so an edited save is not refused.
- **No plugin interface**: the game does not open any entry point for third-party code injection or automation.
- **Online will be strict**: when it arrives, combat and drops are calculated on the server, both sides verify gear before a trade, and modified gear cannot be traded. Online is not part of the first release and comes later.

### What you need

- A Windows PC
- Your own copy of Diablo II: Resurrected (classic Diablo II is not supported). **No Blizzard files are included**; the game reads the copy on your computer

Free and non-commercial, with no donations and no ads.

---

## 授權與聲明 Licence and notices

Required Notice: D2 Survivors, copyright (c) 2026 framara, its original author. https://github.com/framara

本版本依 [D2 Survivors Community Licence 1.0](LICENSE.txt) 製作，不得用來營利。 Licensed under the [D2 Survivors Community Licence 1.0](LICENSE.txt); nobody may make money from it.

Unofficial fan project. Not affiliated with, endorsed, sponsored or approved by Blizzard Entertainment, Inc. Diablo®, Diablo II®, Lord of Destruction® and Blizzard Entertainment® are trademarks or registered trademarks of Blizzard Entertainment, Inc. in the U.S. and/or other countries.
