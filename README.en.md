<p align="right">
  <a href="README.md">Español</a> | <b>English</b>
</p>

# PNRRAndroid — Project NieR Replicant Android (PS4 → Android ARM64)

<p align="center">
  <img src="assets/pnrrandroid_logo_white_rounded.png" alt="PNRRAndroid Logo" width="520" />
</p>

<p align="center">
  <a href="https://github.com/xGowther2102/PNRRAndroid/releases/latest"><img src="https://img.shields.io/github/v/release/xGowther2102/PNRRAndroid?include_prereleases&label=release&color=c8b88a" alt="Release" /></a>
  <a href="https://github.com/xGowther2102/PNRRAndroid/releases"><img src="https://img.shields.io/github/downloads/xGowther2102/PNRRAndroid/total?label=downloads&color=4c1" alt="Downloads" /></a>
  <a href="https://github.com/xGowther2102/PNRRAndroid/stargazers"><img src="https://img.shields.io/github/stars/xGowther2102/PNRRAndroid?label=stars&color=007ec6&style=flat" alt="Stars" /></a>
  <a href="https://github.com/xGowther2102/PNRRAndroid/commits"><img src="https://img.shields.io/github/last-commit/xGowther2102/PNRRAndroid?label=last%20commit&color=4c1" alt="Last Commit" /></a>
  <a href="https://github.com/xGowther2102/PNRRAndroid/issues"><img src="https://img.shields.io/github/issues/xGowther2102/PNRRAndroid?label=issues&color=dfb317" alt="Issues" /></a>
  <a href="https://ko-fi.com/xGowther2102"><img src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white" alt="Ko-fi" /></a>
  <a href="https://paypal.me/xGowther2102"><img src="https://img.shields.io/badge/PayPal-donate-00457C?logo=paypal&logoColor=white" alt="PayPal" /></a>
  <br />
  <img src="https://img.shields.io/badge/Android-11%2B%20(arm64--v8a)-3DDC84?logo=android&logoColor=white" alt="Android 11+ arm64-v8a" />
  <img src="https://img.shields.io/badge/PS4-CUSA18742%20(01.00%20%2F%2001.03)-003791?logo=playstation&logoColor=white" alt="PS4 CUSA18742 01.00 / 01.03" />
  <img src="https://img.shields.io/badge/GPUs-Adreno%20%C2%B7%20Mali%20%C2%B7%20Xclipse-555555" alt="Adreno Mali Xclipse" />
  <br />
  <img src="https://img.shields.io/badge/Vulkan-1.1%2B-AC162C?logo=vulkan&logoColor=white" alt="Vulkan 1.1+" />
  <img src="https://img.shields.io/badge/Direct%20fPKG-Streaming-8D7B5E" alt="Direct fPKG" />
  <img src="https://img.shields.io/badge/AAudio-LibAtrac9-2B5B84" alt="AAudio LibAtrac9" />
  <img src="https://img.shields.io/badge/C%20%2F%20C%2B%2B%20NDK-ARM64-00599C?logo=cplusplus&logoColor=white" alt="C / C++ NDK ARM64" />
  <br />
  <a href="https://recompa.app/port/pnrrandroid/"><img src="https://recompa.app/badge.svg" alt="Available on Recompa" /></a>
</p>

> **Current Version:** `v0.4.2` · **Android Port Creator:** `xGowther2102`  
> Native ARM64 static recompilation for Android with automatic on-device `Direct fPKG` preparation.

**PNRRAndroid** is a native Android port of **NieR Replicant ver.1.22474487139... (`CUSA18742`)** powered by **static recompilation to ARM64** rather than traditional emulation. Original PlayStation 4 code (`Base 01.00`, `Update 01.03`, and optional `4 YoRHa` DLC) runs on a custom pure-C HLE system layer, **native Vulkan renderer**, **`LibAtrac9` + 48 kHz stereo `AAudio`** audio mixer, and direct `.pkg` streaming without unpacking.

---

## Legal Disclaimer

**PNRRAndroid** is an independent, non-profit project created for technical and preservation purposes. It is not affiliated with, endorsed by, or associated with **Square Enix**, **Toylogic**, **Cavia**, or **Sony Interactive Entertainment**. All trademarks, names, and copyrights belong to their respective owners.

* This repository and its published APKs **contain no copyrighted material**: no `.pkg` files, original console binaries (`EBOOT`), keys, textures, audio, or video files from the game are included.
* Running this port requires supplying your own **legally obtained backup copy** of *NieR Replicant ver.1.22474487139...* (`CUSA18742`), along with its official `01.03` update and optional `4 YoRHa` DLC.
* No support or links are provided for obtaining copyrighted files or unauthorized copies.

---

## Project Status

**Current Version:** `v0.4.0` — **Public Alpha (Playable)**

| Component | Status | Notes |
| :--- | :--- | :--- |
| ARM64 Native Core & Vulkan Renderer | Working (thermals WIP) | 100% recompiled gameplay (`16 KB page alignment`), **live Dynamic Resolution**, shadow/post-FX/Enlighten pass controls, thermal/VRAM profiles, and bundled Turnip. *Thermal optimization is still in progress.* |
| Audio (`LibAtrac9` + `AAudio`) & `Direct fPKG` | Working | Low-latency 48 kHz stereo audio, direct `.pkg` streaming without unpacking, and 1-tap on-device preparation (`Base 01.00`, `Update 01.03`, `4 YoRHa` DLC). |
| Launcher, Controls, Quick Menu & Trophies | Working | 6 tabs (3 themes), **fullscreen Touch Layout Editor** with NieR HUD guides, 4 touch styles, 7 in-game button prompt sets, physical remapper, free-drag touch camera/movement, 6-tab Quick Menu, and PS4 trophies (`TROPHY.TRP`). |
| Custom GPU Drivers (`libadrenotools`) | Experimental | Multi-driver library + **23 curated GitHub repos** (Adreno Turnip / Gen8, Mali PanVK, Exynos RADV) with `.zip` download and import. |
| SoC Detector & Live Cheats (`v1`) | Experimental | Stability-first automatic profiles by SoC/RAM and **16 live cheat controls** in the launcher and Quick Menu (with softlock warnings). |

> [!IMPORTANT]
> **Key recommendations for `v0.4.0`:**
> * **SoC-matched profile:** run **`Quick Setup`** (first launch or *Settings → System*) to apply a stable preset matched to your chipset and RAM.
> * **Stability & thermals:** **thermal optimization is still actively in progress**. While a deeper fix is being worked on, using an **external phone cooler** is strongly recommended, along with **`30 FPS`**, **Dynamic Resolution** enabled, and **`Balanced`** or **`Battery`** profile (thermal guard automatically drops to `540p`).
> * **Vulkan drivers:** use the **bundled Turnip** driver by default on Snapdragon; if importing a custom driver, ensure it matches your exact GPU family (Adreno 6xx vs. 7xx/8xx).

---

## Sample Screenshots

| Home (`v0.4.0`) | Settings → System |
| :---: | :---: |
| ![PNRRAndroid Launcher](docs/screenshots/launcher_home_v040.jpg) | ![System Settings](docs/screenshots/settings_v040.jpg) |

| Controller & layout preview | Fullscreen Touch Layout Editor |
| :---: | :---: |
| ![Controller Tab](docs/screenshots/pad_layout_v040.jpg) | ![Touch Editor with HUD guides](docs/screenshots/pad_editor_v040.jpg) |

| Title screen | In-game — Village | In-game — Fountain (Devola) |
| :---: | :---: | :---: |
| ![Title screen](docs/screenshots/ingame_title.jpg) | ![In-game Village](docs/screenshots/ingame_village.jpg) | ![In-game Fountain Devola](docs/screenshots/ingame_fountain.jpg) |

---

## Requirements

* **Android 11 or higher** (`API 30+`, **`arm64-v8a`**, `16 KB` page alignment), **Vulkan 1.1+** GPU, and **8 GB RAM** minimum (**12 GB** recommended).
* **Verified minimum (`540p / 30 FPS`):** **Snapdragon 865 / 870** (Adreno 650).
* **Current recommended (`720p / 30 FPS`):** **Snapdragon 8 Gen 2+ / 8 Elite**.
* **Experimental equivalents:** **MediaTek Dimensity 9000–9500** · **Exynos 2200–2500** · **Google Tensor G3–G5**.
* **Storage:** ~**25 GB free** (direct `.pkg` streaming without unpacking large archives).

### Tested Devices
* **POCO F3** *(Snapdragon 870 · Adreno 650 · 8 GB)* — Tested and verified.
* **POCO F8 Pro** *(Snapdragon 8 Elite · Adreno 830 · 12 GB)* — Tested and verified.

---

## Installation

1. Download and install `PNRRAndroid-v0.4.2-release.apk` from **[Releases](https://github.com/xGowther2102/PNRRAndroid/releases/latest)**.
2. Open **PNRRAndroid** and follow the interactive **4-step Install Guide** to grant *All files access*.
3. Copy your legitimate `.pkg` dumps into **`/sdcard/NierReplicant/`** (`Base 01.00` + `Update 01.03` required) and optional DLC (`4 YoRHa`) into **`/sdcard/NierReplicant/dlcs/`** — or import them directly from the *Files* tab.
4. Tap **`Prepare files`** (1 tap on-device), apply the recommended profile for your SoC, and tap **`▶ Play`**.

---

## Key Features

### ARM64 Native Core & Vulkan Renderer
* **Recompiled execution & graphics controls:** 100% recompiled ARM64 gameplay, **live Dynamic Resolution** (with automatic thermal drop to `540p`), LOD scaling, shadow cascade/resolution controls, **Enlighten** update rate, post-FX toggles (SSAO, SSR, DoF, volumetric fog, light shafts, TAA, blur/distortion), and thermal/VRAM profiles.
* **GPU drivers & stability:** bundled **Mesa Turnip** driver, multi-driver library (`driver/installed/<slug>/`), curated catalog of **23 GitHub repositories** (Adreno Turnip / Gen8, Mali PanVK, Exynos RADV), optional system Game Mode / ADPF, and persistent diagnostic logs (`nierreplicant.log` / `nierreplicant.prev.log`).

### Direct fPKG, Saves & Diagnostics
* **All-on-device management:** direct `.pkg` streaming without unpacking gigabytes, automatic extraction of official `sce_sys` artwork and `TROPHY.TRP`, save importer (`data.dat` / `.zip`) with automatic pre-backup and atomic writes, `.zip` backups under `backups/`, and 1-click `.zip` diagnostic log exporter (with external SAF save).
* **Recovery, OTA & release hardening:** **`CrashReporter`** with automatic modal on abnormal `:game` exits (copy or export `.zip`), in-app OTA updater with progress bar and **SHA-256** verification, optional 6-hour background alerts (`GitHub Releases`), and APK/native library release hardening.

### Launcher, Controls, Quick Menu, Trophies & Cheats
* **6-tab horizontal launcher:** **`GRIMOIRE` / `LUNAR` / `MONO`** themes, **`SPLIT`** or **`HERO`** home layout, 4-step Install Guide, SoC detector, built-in graphics glossary, and BGM mini-player (***Ashes of Dreams - New (ver.1.22474487139...)***) with live volume slider and auto-pause while playing.
* **Touch & physical controls:** 4 touch button styles (**`Grimoire`**, **`Zero`**, **`Nier`**, **`Vector`**), 7 in-game button prompt atlases (**`Auto`**, **`PS4`**, **`PS5`**, **`Xbox`**, **`Switch`**, **`Zero`**, **`Nier`**), **fullscreen Touch Layout Editor** with NieR HUD safe-zone guides, live opacity (`25–100%`), **physical gamepad remapper**, and free-drag touch camera/movement mode.
* **6-tab live Quick Menu, Trophies & Cheats (`v1`):** real-time graphics/thermal/DRS/HUD toggles, **PS4 Trophy viewer & in-game unlock toasts (`TROPHY.TRP`)**, and **16 live cheat controls** (combat, economy/loot, movement/camera) with quick reset and softlock warnings.

> [!WARNING]
> **Custom GPU drivers & Cheats (`v1`):** third-party drivers depend on your SoC and Android version; using a driver built for a different GPU family may exit during Vulkan startup (switch back to **Turnip APK** or **Auto**). Some cheats (such as high damage multipliers or infinite items) can trigger softlocks on multi-phase bosses or key quests.

---

<details>
<summary><b>Quick FAQ — `.pkg` Paths, Drivers, Prompts, Saves &amp; Cheats</b></summary>

* **Where do I place my `.pkg` files?** Place `Base 01.00` and `Update 01.03` (required) in `/sdcard/NierReplicant/`, and optional DLC (`4 YoRHa`) in `/sdcard/NierReplicant/dlcs/`. You can also import them straight from *Files*.
* **The game closes immediately with a custom driver?** Make sure the driver matches your GPU family (e.g., Turnip Adreno 6xx on Snapdragon 865/870). Otherwise switch back to **Turnip APK** or **Auto** under *Files → Vulkan Driver*.
* **How about Mali / Dimensity / Exynos / Tensor?** Support for these GPUs is experimental and covered by the SoC detector and repository browser (PanVK / RADV).
* **How do I change button prompts or edit the touch HUD?** Open *Controller* to pick the touch skin, in-game button prompt atlas (`PS4/PS5/Xbox/Switch/Zero/Nier`), remap a physical gamepad, or open **`Edit touch layout`** without launching the game.
* **How do I back up saves or share logs?** Under *Files → Saves & Logs*, you can import/back up `data.dat` or `.zip` (automatic pre-backup) and export a diagnostic `.zip` containing `device_info.txt`, logs, and `.ini`.
* **Why is there a warning in Cheats?** High damage multipliers or infinite items can break multi-phase boss scripts or quest triggers. Keep a save backup before enabling cheats.

</details>

<details>
<summary><b>Integrated Components &amp; Libraries</b></summary>

* **[LibAtrac9](https://github.com/Thealexbarney/LibAtrac9):** ATRAC9 decoder (MIT License · Alex Barney) + 48 kHz stereo `AAudio` mixer.
* **[Mesa Turnip / Freedreno](https://gitlab.freedesktop.org/mesa/mesa)** & **[PurpleVK (MrPurple)](https://github.com/mrpurple666/purple-turnip):** open-source Vulkan drivers and custom Adreno builds.
* **[libadrenotools](https://github.com/bylaws/libadrenotools):** custom Vulkan driver loader (bylaws).
* **[Vulkan-Headers & Khronos Group](https://github.com/KhronosGroup/Vulkan-Headers)** & **[Vulkan Memory Allocator (VMA)](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator):** Vulkan specification and GPU memory allocator (MIT).
* **[Boost C++ Libraries](https://www.boost.org/)**, **[tsl::robin-map](https://github.com/Tessil/robin-map)**, **[fmt](https://github.com/fmtlib/fmt)**, **[xxHash](https://github.com/Cyan4973/xxHash)**, and **[zlib](https://zlib.net/):** system utilities, fast hash maps, formatting, hashing, and compression.
* **[Android NDK & LLVM / Clang](https://developer.android.com/ndk)** and **[Google Sans Flex / ITC Benguiat](https://github.com/google/fonts):** native ARM64 toolchain and UI typography.
* **Launcher BGM:** *Ashes of Dreams - New (ver.1.22474487139...)* — Artist: `Ryuichi Takada` · Composer: `Monaca` · Album: *NieR Replicant ver.1.22474487139... Original Soundtrack*.

</details>

---

## Known Issues

* **Thermal & efficiency progress (ongoing):** this release already reduces load and improves thermal behavior compared to earlier builds; further optimization is ongoing, so **an external phone cooler is still recommended** for long sessions (alongside **`30 FPS`**, **Dynamic Resolution**, and `Balanced`/`Battery` profile).
* Custom Vulkan drivers targeting a different GPU family (for example, an Adreno 8xx driver on Adreno 650) will exit during Vulkan initialization.
* Under **Cheats (`v1`)**, high damage multipliers on multi-phase bosses or infinite items on specific quests may cause progression softlocks.

---

## Version History

* **`v0.4.2` (Current):**
  * Fixed white/untextured canyon walls in the Lost Shrine (shader cache refreshes automatically on first launch) and reduced flickering on grass, objects, and shadows.
  * New boot loading screen showing shader preparation progress, thermal and smoothness improvements (external cooler still recommended for long sessions), an extra image upscaling option, trophy unlock fix, and **Files → Cache** manager.
  * New **Mods & Emotes** manager under **Files** (external `.zip` packs, priority ordering, enable/disable, and in-app import; no emotes are bundled inside the APK).
  * All on-screen buttons now hide automatically when using a physical gamepad (toggle under **Quick Menu → HUD**), the **EMOTE** touch button can be moved and resized, **`Update 01.03`** is now required alongside **`Base 01.00`**, and **Recompa.app** listing is integrated.
* **`v0.4.0` (First Release):**
  * Native ARM64 port of *NieR Replicant ver.1.22474487139...* (`CUSA18742`) with on-device `Direct fPKG` setup, `LibAtrac9` + `AAudio`, live dynamic resolution, SoC profiles, and multi-driver library with 23 curated repositories.
  * 6-tab horizontal launcher (3 themes, 4-step Install Guide, *Ashes of Dreams - New* BGM mini-player, glossary), fullscreen touch layout editor, 7 button prompt atlases, physical gamepad remapper, 6-tab live Quick Menu, PS4 trophies, and 16 live cheats.
  * `.zip` save backup/import, `.zip` log extractor, `CrashReporter`, SHA-256 OTA updater with background alerts, and release hardening for APK and native libraries.

*For full release notes, see **[CHANGELOG.en.md](CHANGELOG.en.md)** and **[Releases](https://github.com/xGowther2102/PNRRAndroid/releases)**.*

---

## Support the Project

**PNRRAndroid** is and will remain completely free. If you enjoy the project and wish to optionally support ongoing Android development and testing, a ⭐ on GitHub or a voluntary tip helps a lot:

<p align="center">
  <a href="https://ko-fi.com/xGowther2102"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support on Ko-fi" /></a>
  &nbsp;
  <a href="https://paypal.me/xGowther2102"><img src="https://img.shields.io/badge/PayPal-Direct%20Donation-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="PayPal" height="36" /></a>
</p>

[![Disponible en Recompa](https://recompa.app/badge.svg)](https://recompa.app/port/pnrrandroid/)
