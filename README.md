<p align="right">
  <b>Español</b> | <a href="README.en.md">English</a>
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
  <a href="https://ko-fi.com/xGowther2102"><img src="https://img.shields.io/badge/Ko--fi-apoyar-FF5E5B?logo=ko-fi&logoColor=white" alt="Ko-fi" /></a>
  <a href="https://paypal.me/xGowther2102"><img src="https://img.shields.io/badge/PayPal-donar-00457C?logo=paypal&logoColor=white" alt="PayPal" /></a>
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
  <a href="https://recompa.app/port/pnrrandroid/"><img src="https://recompa.app/badge.svg" alt="Disponible en Recompa" /></a>
</p>

> **Versión actual:** `v0.4.2` · **Creador del port Android:** `xGowther2102`  
> Recompilación estática nativa ARM64 para Android con preparación automática `Direct fPKG` en el dispositivo.

**PNRRAndroid** es un port nativo de **NieR Replicant ver.1.22474487139... (`CUSA18742`)** para Android mediante **recompilación estática a ARM64** en lugar de emulación tradicional. El código de PlayStation 4 (`Base 01.00`, `Update 01.03` y DLC `4 YoRHa`) se ejecuta sobre una capa de sistema HLE propia en C puro, **renderizador Vulkan nativo**, audio **`LibAtrac9` + `AAudio` estéreo 48 kHz** y lectura directa de archivos `.pkg` sin descomprimir.

---

## Aviso Legal

**PNRRAndroid** es un proyecto independiente y sin fines de lucro desarrollado con fines técnicos y de preservación. No tiene afiliación, respaldo ni relación alguna con **Square Enix**, **Toylogic**, **Cavia** ni **Sony Interactive Entertainment**. Todas las marcas registradas, nombres y derechos de autor pertenecen a sus respectivos propietarios.

* Este repositorio y los APK publicados **no contienen material protegido por derechos de autor**: no incluyen archivos `.pkg`, ejecutables originales de consola (`EBOOT`), claves, texturas, audio ni cinemáticas del juego.
* Para usar el port necesitas aportar tu propia **copia de respaldo legítima** de *NieR Replicant ver.1.22474487139...* (`CUSA18742`), junto con su actualización oficial `01.03` y el DLC opcional `4 YoRHa`.
* No se ofrece soporte ni enlaces para descargar archivos con derechos de autor o copias no autorizadas.

---

## Estado del proyecto

**Versión actual:** `v0.4.0` — **Alpha pública (Jugable)**

| Área | Estado | Notas |
| :--- | :--- | :--- |
| Núcleo nativo ARM64 y motor Vulkan | Funcional (térmica en progreso) | Ejecución 100% recompilada (`16 KB page alignment`), **Resolución Dinámica en vivo**, control de sombras/post-FX/Enlighten, perfiles térmicos/VRAM y Turnip integrado. *La optimización térmica sigue en desarrollo.* |
| Audio (`LibAtrac9` + `AAudio`) y `Direct fPKG` | Funcional | Audio estéreo 48 kHz con baja latencia, lectura directa de `.pkg` sin extraer y preparación automática en 1 toque dentro del teléfono (`Base 01.00`, `Update 01.03`, `DLC 4 YoRHa`). |
| Launcher, Controles, Menú Rápido y Trofeos | Funcional | 6 pestañas (3 temas), **Editor táctil fullscreen** con guías del HUD de NieR, 4 estilos táctiles, 7 atlas de botones in-game, remapeo físico, cámara/movimiento táctil libre, Menú Rápido de 6 pestañas y trofeos PS4 (`TROPHY.TRP`). |
| Drivers GPU personalizados (`libadrenotools`) | Experimental | Biblioteca multidriver + **23 repositorios de GitHub** curados (Adreno Turnip / Gen8, Mali PanVK, Exynos RADV) con descarga e importación `.zip`. |
| Detector SoC y Trucos en vivo (`v1`) | Experimental | Perfiles estables automáticos según SoC/RAM y **16 controles de trucos en vivo** desde el launcher y el Menú Rápido (con avisos de softlock). |

> [!IMPORTANT]
> **Recomendaciones clave para `v0.4.0`:**
> * **Perfil recomendado por SoC:** usa **`Ajustes Rápidos`** (en el primer inicio o desde *Ajustes → Sistema*) para aplicar un perfil estable adaptado a tu chip y RAM.
> * **Estabilidad y temperatura:** la **optimización térmica sigue en progreso**. Mientras se trabaja en una solución definitiva, se recomienda usar un **cooler / disipador externo**, mantener **`30 FPS`**, **Resolución Dinámica** activa y perfil **`Equilibrado`** o **`Batería`** (el guard térmico baja automáticamente a `540p`).
> * **Drivers Vulkan:** usa el **Turnip integrado** por defecto en Snapdragon; si importas un driver personalizado, asegúrate de que coincida con la familia exacta de tu GPU (Adreno 6xx vs. 7xx/8xx).

---

## Capturas de muestra

| Inicio (`v0.4.0`) | Ajustes → Sistema |
| :---: | :---: |
| ![Launcher PNRRAndroid](docs/screenshots/launcher_home_v040.jpg) | ![Ajustes de sistema](docs/screenshots/settings_v040.jpg) |

| Mando y vista previa de layout | Editor táctil fullscreen |
| :---: | :---: |
| ![Pestaña Mando](docs/screenshots/pad_layout_v040.jpg) | ![Editor táctil con guías HUD](docs/screenshots/pad_editor_v040.jpg) |

| Pantalla de título | En juego — Aldea | En juego — Fuente (Devola) |
| :---: | :---: | :---: |
| ![Pantalla de título](docs/screenshots/ingame_title.jpg) | ![En juego Aldea](docs/screenshots/ingame_village.jpg) | ![En juego Fuente Devola](docs/screenshots/ingame_fountain.jpg) |

---

## Requisitos

* **Android 11 o superior** (`API 30+`, **`arm64-v8a`**, alineación `16 KB`), GPU **Vulkan 1.1+** y **8 GB de RAM** mínimo (**12 GB** recomendados).
* **Mínimo verificado (`540p / 30 FPS`):** **Snapdragon 865 / 870** (Adreno 650).
* **Recomendado actual (`720p / 30 FPS`):** **Snapdragon 8 Gen 2+ / 8 Elite**.
* **Equivalentes experimentales:** **MediaTek Dimensity 9000–9500** · **Exynos 2200–2500** · **Google Tensor G3–G5**.
* **Almacenamiento:** ~**25 GB libres** (streaming directo `.pkg` sin descomprimir archivos masivos).

### Dispositivos probados
* **POCO F3** *(Snapdragon 870 · Adreno 650 · 8 GB)* — Probado y verificado.
* **POCO F8 Pro** *(Snapdragon 8 Elite · Adreno 830 · 12 GB)* — Probado y verificado.

---

## Instalación

1. Descarga e instala `PNRRAndroid-v0.4.2-release.apk` desde **[Releases](https://github.com/xGowther2102/PNRRAndroid/releases/latest)**.
2. Abre **PNRRAndroid** y sigue la **Guía de instalación interactiva de 4 pasos** para conceder *Acceso a todos los archivos*.
3. Coloca tus copias legítimas `.pkg` en **`/sdcard/NierReplicant/`** (`Base 01.00` + `Update 01.03` obligatorios) y el DLC opcional (`4 YoRHa`) en **`/sdcard/NierReplicant/dlcs/`** — o impórtalos directamente desde la pestaña *Archivos*.
4. Pulsa **`Preparar archivos`** (1 toque en el dispositivo), aplica el perfil recomendado para tu SoC y pulsa **`▶ Jugar`**.

---

## Características principales

### Motor nativo ARM64 y renderizado Vulkan
* **Ejecución recompilada y control gráfico:** gameplay 100% recompilado a ARM64, **Resolución Dinámica en vivo** (con reducción térmica automática a `540p`), escalado LOD, control de cascadas/resolución de sombras, tasa **Enlighten**, toggles de post-procesado (SSAO, SSR, DoF, niebla volumétrica, light shafts, TAA, blur/distorsión) y perfiles térmicos y de VRAM.
* **Drivers GPU y estabilidad:** driver **Mesa Turnip** integrado, biblioteca multidriver (`driver/installed/<slug>/`), catálogo de **23 repositorios de GitHub** (Adreno Turnip / Gen8, Mali PanVK, Exynos RADV), `Modo Juego` del sistema / ADPF opcional y guardado de diagnóstico persistente (`nierreplicant.log` / `nierreplicant.prev.log`).

### Direct fPKG, Saves y Diagnóstico
* **Gestión integral en el móvil:** streaming directo `.pkg` sin extraer gigabytes, extracción automática del arte oficial (`sce_sys`) y `TROPHY.TRP`, importador de partidas (`data.dat` / `.zip`) con respaldo automático previo y escritura atómica, respaldos `.zip` en `backups/` y exportador de diagnóstico `.zip` (con selector externo SAF).
* **Recuperación, OTA y protección:** **`CrashReporter`** con informe automático ante cierres inesperados de `:game` (copiar o exportar `.zip`), actualizador OTA in-app con progreso y verificación **SHA-256**, avisos opcionales en segundo plano cada 6 h (`GitHub Releases`) y endurecimiento de lanzamiento en APK y librerías nativas.

### Launcher, Controles, Menú Rápido, Trofeos y Trucos
* **Launcher horizontal de 6 pestañas:** temas **`GRIMOIRE` / `LUNAR` / `MONO`**, inicio **`DIVIDIDO`** o **`PANORÁMICO`**, guía de instalación de 4 pasos, detector SoC, glosario gráfico integrado y mini-reproductor BGM (***Ashes of Dreams - New (ver.1.22474487139...)***) con control de volumen en vivo y pausa automática al jugar.
* **Controles táctiles y físicos:** 4 estilos táctiles (**`Grimoire`**, **`Zero`**, **`Nier`**, **`Vector`**), 7 atlas de botones dentro del juego (**`Auto`**, **`PS4`**, **`PS5`**, **`Xbox`**, **`Switch`**, **`Zero`**, **`Nier`**), **Editor táctil fullscreen** con guías seguras del HUD de NieR, opacidad en vivo (`25–100%`), **remapeo de botones de mando físico** y modo táctil libre (arrastre sin joystick fijo para cámara o movimiento).
* **Menú Rápido en vivo (6 pestañas), Trofeos y Trucos (`v1`):** ajustes gráficos/térmicos/DRS/HUD en tiempo real, visor y *toasts* de **Trofeos PS4 (`TROPHY.TRP`)**, y **16 controles de trucos en vivo** (combate, economía/botín, movimiento/cámara) con botón de desactivado rápido y avisos de precaución.

> [!WARNING]
> **Drivers GPU personalizados y Trucos (`v1`):** los drivers de terceros dependen del SoC y versión de Android; si un driver personalizado no corresponde a tu familia de GPU puede cerrar el juego al iniciar Vulkan (vuelve a **Turnip APK** o **Automático**). Algunos trucos (como multiplicador de daño elevado o ítems infinitos) pueden provocar *softlocks* en jefes multifase o misiones clave.

---

<details>
<summary><b>Preguntas frecuentes (FAQ) — Rutas `.pkg`, Drivers, Botones, Saves y Trucos</b></summary>

* **¿Dónde coloco mis archivos `.pkg`?** Copia `Base 01.00` y `Update 01.03` (obligatorios) en `/sdcard/NierReplicant/`, y los DLCs opcionales (`4 YoRHa`) en `/sdcard/NierReplicant/dlcs/`. También puedes importarlos desde *Archivos* sin mover carpetas manualmente.
* **¿El port cierra al iniciar con un driver personalizado?** Asegúrate de que el driver coincida con tu GPU (por ejemplo, Turnip Adreno 6xx en Snapdragon 865/870). Si falla, cambia a **Turnip APK** o **Automático** en *Archivos → Driver Vulkan*.
* **¿Cómo funciona en Mali / Dimensity / Exynos / Tensor?** El soporte para estas GPUs es experimental y se incluye en el detector SoC y catálogo de repositorios (PanVK / RADV).
* **¿Cómo cambio los iconos de botones o edito el HUD táctil?** Desde la pestaña *Mando* puedes elegir el estilo táctil, el atlas de iconos dentro del juego (`PS4/PS5/Xbox/Switch/Zero/Nier`), remapear tu mando físico o abrir **`Editar layout táctil`** sin iniciar el juego.
* **¿Cómo respaldo mis partidas o envío logs?** En *Archivos → Saves y Logs* puedes respaldar/importar `data.dat` o `.zip` (con backup automático previo) y exportar un `.zip` de diagnóstico con `device_info.txt`, logs e `.ini`.
* **¿Por qué hay un aviso en la pestaña de Trucos?** En jefes multifase o eventos de historia, un daño excesivo o no consumir ítems puede bloquear la progresión. Úsalos con respaldo previo de tu partida.

</details>

<details>
<summary><b>Componentes y librerías integradas</b></summary>

* **[LibAtrac9](https://github.com/Thealexbarney/LibAtrac9):** decodificador ATRAC9 (MIT License · Alex Barney) + mezclador `AAudio` estéreo 48 kHz.
* **[Mesa Turnip / Freedreno](https://gitlab.freedesktop.org/mesa/mesa)** & **[PurpleVK (MrPurple)](https://github.com/mrpurple666/purple-turnip):** drivers Vulkan open-source y compilaciones personalizadas para GPUs Adreno.
* **[libadrenotools](https://github.com/bylaws/libadrenotools):** cargador de drivers Vulkan personalizados (bylaws).
* **[Vulkan-Headers & Khronos Group](https://github.com/KhronosGroup/Vulkan-Headers)** & **[Vulkan Memory Allocator (VMA)](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator):** especificación Vulkan y asignador de memoria GPU (MIT).
* **[Boost C++ Libraries](https://www.boost.org/)**, **[tsl::robin-map](https://github.com/Tessil/robin-map)**, **[fmt](https://github.com/fmtlib/fmt)**, **[xxHash](https://github.com/Cyan4973/xxHash)** y **[zlib](https://zlib.net/):** utilidades de sistema, contenedores rápidos, formateo, hashing y compresión.
* **[Android NDK & LLVM / Clang](https://developer.android.com/ndk)** y **[Google Sans Flex / ITC Benguiat](https://github.com/google/fonts):** toolchain ARM64 nativo y tipografías de interfaz.
* **Música del menú:** *Ashes of Dreams - New (ver.1.22474487139...)* — Artista: `Ryuichi Takada` · Compositor: `Monaca` · Álbum: *NieR Replicant ver.1.22474487139... Original Soundtrack*.

</details>

---

## Errores conocidos

* **Mejoras térmicas y de eficiencia (en progreso):** esta versión ya reduce la carga y mejora el comportamiento térmico respecto a versiones anteriores; seguimos trabajando en bajarla aún más, por lo que **se sigue recomendando usar un cooler / disipador externo** en sesiones largas (junto a **`30 FPS`**, **Resolución Dinámica** y perfil `Equilibrado` o `Batería`).
* Los drivers Vulkan personalizados de otra familia de GPU (por ejemplo, un driver Adreno 8xx en Adreno 650) provocan cierre al inicializar Vulkan.
* En la pestaña de **Trucos (`v1`)**, un multiplicador de daño muy alto en jefes multifase o el uso de ítems infinitos en misiones específicas puede causar *softlocks* de progreso.

---

## Historial de versiones

* **`v0.4.2` (Actual):**
  * Corregidas las paredes blancas/sin textura del cañón en el Santuario Perdido (la caché de shaders se renueva sola en el primer arranque) y reducidos los parpadeos en pasto, objetos y sombras.
  * Nueva pantalla de carga con progreso real al preparar shaders, mejoras térmicas y de fluidez (cooler recomendado en sesiones largas), opción adicional de escalado de imagen, corrección de trofeos y gestor **Archivos → Caché**.
  * Nuevo gestor de **Mods y Emotes** en **Archivos** (packs externos `.zip`, prioridad, activar/desactivar e importar desde el móvil; el APK no incluye emotes).
  * Al usar mando físico se ocultan todos los botones en pantalla (configurable en **Menú Rápido → HUD**), en táctil el botón **EMOTE** se puede mover y redimensionar, **Update `01.03`** pasa a ser obligatorio junto a **Base `01.00`** y se añade la ficha oficial en **Recompa.app**.
* **`v0.4.0` (Primera versión):**
  * Port nativo ARM64 de *NieR Replicant ver.1.22474487139...* (`CUSA18742`) con preparación automática `Direct fPKG` en el dispositivo, audio `LibAtrac9` + `AAudio`, resolución dinámica en vivo, perfiles SoC y biblioteca multidriver con 23 repositorios.
  * Launcher horizontal de 6 pestañas (3 temas, guía de 4 pasos, mini-player BGM *Ashes of Dreams - New*, glosario), editor táctil fullscreen, 7 atlas de botones, remapeo físico, Menú Rápido de 6 pestañas, trofeos PS4 y 16 trucos en vivo.
  * Respaldo/importación `.zip` de partidas, extractor de logs `.zip`, `CrashReporter`, actualizador OTA con SHA-256 + avisos en segundo plano, y endurecimiento de seguridad en APK y librerías nativas.

*Para el desglose completo, revisa **[CHANGELOG.md](CHANGELOG.md)** y **[Releases](https://github.com/xGowther2102/PNRRAndroid/releases)**.*

---

## Apoyar el proyecto

**PNRRAndroid** es y seguirá siendo completamente gratuito. Si te gusta el proyecto y quieres apoyar el desarrollo y las pruebas en dispositivos Android de forma opcional, una ⭐ en el repositorio o un aporte voluntario ayudan muchísimo:

<p align="center">
  <a href="https://ko-fi.com/xGowther2102"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Apoyar en Ko-fi" /></a>
  &nbsp;
  <a href="https://paypal.me/xGowther2102"><img src="https://img.shields.io/badge/PayPal-Donaci%C3%B3n%20directa-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="PayPal" height="36" /></a>
</p>

[![Disponible en Recompa](https://recompa.app/badge.svg)](https://recompa.app/port/pnrrandroid/)
