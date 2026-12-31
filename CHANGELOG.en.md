<p align="right">
  <a href="CHANGELOG.md">Español</a> | <b>English</b>
</p>

# Version History — PNRRAndroid

Release log for the Android port of *NieR Replicant ver.1.22474487139...* (`CUSA18742`) (for project overview and setup instructions, see **[README.en.md](README.en.md)**).

---

* **`v0.4.0` (First Public Release):**
  * **ARM64 Native Core & Vulkan Renderer:**
    * **100% recompiled** ARM64 execution with **`16 KB`** page alignment (`Android 11+ / API 30+`).
    * **Live Dynamic Resolution** in the Quick Menu with automatic thermal drop to **`540p`**, LOD scaling, shadow cascade/resolution controls, **Enlighten** update rate (`1/1`–`1/8`), and post-FX toggles (SSAO, SSR, DoF, volumetric fog, light shafts, TAA, blur/distortion).
    * Thermal and VRAM profiles, optional system **Game Mode / ADPF**, **bundled Mesa Turnip**, and multi-driver library (`driver/installed/<slug>/`) with a curated catalog of **23 GitHub repositories** (Adreno Turnip / Gen8, Mali PanVK, Exynos RADV).
  * **`Direct fPKG`, Audio & Trophies:**
    * 1-tap automatic on-device preparation for **`Base 01.00`**, **`Update 01.03`**, and **`4 YoRHa` DLC**, streaming `.pkg` archives directly without unpacking.
    * **48 kHz stereo `AAudio`** mixer with **`LibAtrac9`** decoder and automatic extraction of official `sce_sys` artwork and trophy pack.
    * Built-in **PS4 Trophy viewer (`TROPHY.TRP`)** and in-game unlock toast notifications.
  * **Launcher, Controls, Quick Menu & Cheats:**
    * **6-tab horizontal launcher** (`PLAY`, `SETTINGS`, `TROPHIES`, `CONTROLLER`, `FILES`, `INFO`) featuring 3 themes (`GRIMOIRE`, `LUNAR`, `MONO`), `SPLIT` or `HERO` home layout, interactive **4-step Install Guide**, **SoC detector** with stability-first profiles, graphics glossary, and welcome/quick-setup modals.
    * Built-in BGM mini-player (***Ashes of Dreams - New (ver.1.22474487139...)*** — *Ryuichi Takada · Monaca*) with smooth fade-in, `0–100%` live volume slider, and auto-pause during gameplay.
    * 4 touch button styles (`Grimoire`, `Zero`, `Nier`, `Vector`), 7 in-game button prompt atlases (`Auto`, `PS4`, `PS5`, `Xbox`, `Switch`, `Zero`, `Nier`), **fullscreen Touch Layout Editor** with NieR HUD safe-zone guides, live opacity (`25–100%`), **physical gamepad remapper**, and free-drag touch camera/movement mode.
    * **6-tab live Quick Menu** and **16 live cheat controls (`v1`)** (combat, economy/loot, movement/camera) with one-tap reset and softlock warnings.
  * **Saves, Diagnostics, OTA & Release Hardening:**
    * Save importer (`data.dat` / `.zip`) with automatic pre-backup and atomic writes, `.zip` restore list (`backups/`), persistent logs (`nierreplicant.log` / `nierreplicant.prev.log`), and `.zip` diagnostic bundle exporter with external SAF copy.
    * **`CrashReporter`** with automatic modal after abnormal `:game` exits (copy or export `.zip`).
    * **In-app OTA updater** with progress bar and **SHA-256** verification (public `GitHub Releases` channel) plus optional 6-hour background update notifications.
    * APK and native library release hardening (**RSA-4096 v2** signing, **R8 + shrinkResources**, encrypted `PNS1` SoC database, minimized `.so` dynamic symbol exports, XOR-obfuscated strings, and runtime anti-tamper/anti-debug/signature checks).
