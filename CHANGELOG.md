<p align="right">
  <b>Español</b> | <a href="CHANGELOG.en.md">English</a>
</p>

# Historial de versiones — PNRRAndroid

Registro de versiones del port Android de *NieR Replicant ver.1.22474487139...* (`CUSA18742`) (para la información general y guía de instalación, consulta **[README.md](README.md)**).

---

* **`v0.4.2` (Actual):**
  * **Gráficos y rendimiento:**
    * Corregidas las paredes blancas/sin textura en el cañón del Santuario Perdido (la caché de shaders se renueva automáticamente en el primer arranque).
    * Reducidos los parpadeos en pasto, objetos y sombras.
    * Añadida una opción adicional de escalado de imagen y mejoras de rendimiento en dispositivos Adreno recientes.
  * **Carga, Caché y Trofeos:**
    * Nueva pantalla de carga con progreso real al preparar shaders y desvanecimiento suave al entrar al juego.
    * Tiempos de lectura más fluidos durante el juego y nuevo gestor **Archivos → Caché** para limpiar la caché por categorías o por completo.
    * Corregido el desbloqueo y visualización de trofeos PS4 (`47/47`).
  * **Mods, Emotes, Controles y Distribución:**
    * Nuevo gestor de **Mods y Emotes** en **Archivos** (packs externos en `.zip`, activar/desactivar, orden de prioridad, importación desde el móvil y borrado; el APK no incluye emotes).
    * Al jugar con mando físico se ocultan **todos** los botones en pantalla (configurable en **Menú Rápido → HUD → Botones en mando**).
    * En modo táctil, el botón **EMOTE** ahora se puede mover y cambiar de tamaño tanto en **EDIT** como en el **Editor táctil**.
    * **`Update 01.03`** pasa a ser obligatorio junto a **`Base 01.00`** (solo el DLC `4 YoRHa` es opcional), con enlace y badge oficial de **Recompa.app**.
    * **Mejoras térmicas y de eficiencia:** esta versión ya reduce la carga y mejora el comportamiento térmico respecto a versiones anteriores; seguimos trabajando en bajarla aún más, por lo que se sigue recomendando usar un cooler externo en sesiones largas.

* **`v0.4.0` (Primera versión):**
  * **Núcleo nativo ARM64 y motor Vulkan:**
    * Ejecución **100% recompilada** a ARM64 con alineación de página **`16 KB`** (`Android 11+ / API 30+`).
    * **Resolución Dinámica en vivo** desde el Menú Rápido con bajada térmica automática a **`540p`**, escalado LOD, control de cascadas/resolución de sombras, tasa **Enlighten** (`1/1`–`1/8`) y toggles de post-procesado (SSAO, SSR, DoF, niebla volumétrica, light shafts, TAA, blur/distorsión).
    * Perfiles térmicos y de VRAM, **Modo Juego del sistema / ADPF** opcional, **Mesa Turnip integrado** y biblioteca multidriver (`driver/installed/<slug>/`) con catálogo curado de **23 repositorios GitHub** (Adreno Turnip / Gen8, Mali PanVK, Exynos RADV).
  * **`Direct fPKG`, Audio y Trofeos:**
    * Preparación automática en 1 toque dentro del teléfono para **`Base 01.00`**, **`Update 01.03`** y DLC **`4 YoRHa`**, con lectura directa de `.pkg` sin descomprimir.
    * Mezclador **`AAudio` estéreo 48 kHz** con decodificador **`LibAtrac9`** y extracción automática de arte oficial (`sce_sys`) y paquete de trofeos.
    * Visor de **Trofeos PS4 (`TROPHY.TRP`)** en el launcher y notificaciones *toast* de desbloqueo en partida.
  * **Launcher, Controles, Menú Rápido y Trucos:**
    * Launcher horizontal de **6 pestañas** (`JUGAR`, `AJUSTES`, `LOGROS`, `MANDO`, `ARCHIVOS`, `INFO`) con 3 temas (`GRIMOIRE`, `LUNAR`, `MONO`), inicio `DIVIDIDO` o `PANORÁMICO`, **Guía de instalación interactiva de 4 pasos**, **detector SoC** con perfiles estables, glosario gráfico integrado y modales de bienvenida/ajustes rápidos.
    * Mini-reproductor BGM integrado (***Ashes of Dreams - New (ver.1.22474487139...)*** — *Ryuichi Takada · Monaca*) con fade-in suave, control de volumen `0–100%` y pausa automática al jugar.
    * 4 estilos de botones táctiles (`Grimoire`, `Zero`, `Nier`, `Vector`), 7 atlas de botones dentro del juego (`Auto`, `PS4`, `PS5`, `Xbox`, `Switch`, `Zero`, `Nier`), **Editor táctil fullscreen** con guías seguras del HUD de NieR, opacidad en vivo (`25–100%`), **remapeo de mando físico** y modo táctil libre para cámara o movimiento sin joystick fijo.
    * **Menú Rápido en vivo de 6 pestañas** y **16 controles de trucos en vivo (`v1`)** (combate, economía/botín y movimiento/cámara) con botón de desactivado rápido y avisos de *softlock*.
  * **Saves, Diagnóstico, OTA y Seguridad:**
    * Importador de partidas (`data.dat` / `.zip`) con respaldo automático previo y escritura atómica, lista de restauración `.zip` (`backups/`), logs persistentes (`nierreplicant.log` / `nierreplicant.prev.log`) y extractor `.zip` de diagnóstico con copia externa SAF.
    * **`CrashReporter`** con informe automático tras cierres anormales de `:game` (copiar o exportar `.zip`).
    * Actualizador **OTA in-app** con barra de progreso y verificación **SHA-256** (`GitHub Releases`) y avisos opcionales en segundo plano cada 6 horas.
    * Endurecimiento de lanzamiento en APK y librerías nativas (firma **RSA-4096 v2**, **R8 + shrinkResources**, base SoC cifrada `PNS1`, ocultación de símbolos dinámicos en `.so`, strings XOR y verificaciones anti-tamper/anti-debug/firma en tiempo de ejecución).
