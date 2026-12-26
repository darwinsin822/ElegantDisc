# Elegant Disc para Android

[Descargar la última versión](https://github.com/darwinsin822/ElegantDisc/releases/latest) · Android 7 o posterior · ARM64 y ARMv7

Elegant Disc es una aplicación independiente basada en [Elegant v14.0.7](https://github.com/darwinsin822/Elegant/releases/tag/v14.0.7). Su paquete `com.elegant.disc` permite instalarla junto a Elegant. Tiene biblioteca y datos propios.

## Personalizar Discman

Toca la paleta de la esquina superior derecha para elegir entre diez colores sobre fondo negro. El icono de disco del panel inferior abre el selector de estilos. Si cambias al estilo clásico, puedes volver desde el menú de tres puntos del reproductor. El botón de barras abre Audio Studio.

## Escuchar sin conexión

Usa **Descargar** en una canción, álbum o lista. La pestaña **Descargas** reúne las canciones disponibles sin conexión y permite abrir la cola para revisar transferencias y reintentar errores. Por defecto, las descargas requieren Wi-Fi. Puedes cambiarlo en los ajustes de almacenamiento.

La aplicación cifra las descargas por bloques con AES-256-GCM. La clave reside en Android Keystore. Si borras los datos o desinstalas la aplicación, tendrás que descargar el contenido otra vez. La biblioteca, las carátulas y la caché de reproducción opcional están fuera de este cifrado. No hay explorador de música del dispositivo ni opción de exportar canciones.

## Compilar

Clona con `git clone --recurse-submodules https://github.com/darwinsin822/ElegantDisc.git`. Configura Temurin 25, Android SDK 37.1 y la versión de NDK especificada en `gradle/libs.versions.toml`. Ejecuta `./gradlew :androidApp:assembleDebug` para obtener el APK de desarrollo. Para firmar `:androidApp:assembleRelease`, define `KEYSTORE_PATH`, `KEY_ALIAS`, `KEYSTORE_PASSWORD` y `KEY_PASSWORD` en el entorno.

Consulta los [cambios](CHANGELOG.md), el [formato de almacenamiento](docs/audio-cache.md), los [avisos](NOTICE) y la [licencia GPL-3.0](LICENSE). Las actualizaciones automáticas requieren que GitHub permita consultar las releases sin autenticación.

## Créditos y atribución

Elegant es un trabajo derivado que integra y adapta componentes de los siguientes proyectos de código abierto bajo licencia **GNU GPL-3.0** (véase [NOTICE](NOTICE) para el detalle completo):

| Proyecto | Autor / Titular | URL | Licencia | Qué se reutilizó | Qué se modificó |
| --- | --- | --- | --- | --- | --- |
| **MetroSpot** | DarwinSin (Darwin Pinargote Franco) | [github.com/darwinsin822/MetroSpot](https://github.com/darwinsin822/MetroSpot) | GPL-3.0 | Base de streaming InnerTubeX, descargas offline multi-motor, radio en vivo (Radio-Browser), música local, letras sincronizadas y arquitectura KMP | Rebrand completo a `com.elegant.music`, paleta Negro Obsidiana & Dorado Champán, integración de `ElegantPlayerHost` y optimización ARM64/WebP |
| **Metrolist** | Metrolist Project y colaboradores | [github.com/MetrolistGroup/Metrolist](https://github.com/MetrolistGroup/Metrolist) | GPL-3.0 | Arquitectura Kotlin Multiplatform / Compose, base de datos, cola de reproducción y cliente YouTube Music (base de MetroSpot) | Integración de skins alternativos en `PlayerScreen.kt` y tema visual propio de Elegant |
| **InnerTune** | Zion Huang (`@z-huang`) y colaboradores | [github.com/z-huang/InnerTune](https://github.com/z-huang/InnerTune) | GPL-3.0 | Antecesor directo en la cadena de derivación de Metrolist (estructura de cliente YouTube Music y núcleo InnerTube) | Heredado a través de Metrolist / MetroSpot con nueva capa de presentación y estudio de audio |
| **ReChord** | Marlon (`@dabestakoh`) y colaboradores | [github.com/dabestakoh/ReChord](https://github.com/dabestakoh/ReChord) | GPL-3.0 | Concepto visual e interfaz de reproductor Vinyl, Picture Disc, Poster, Audio Path Banner, Audio Pipeline y funciones audiófilas | Reimplementado en Compose Multiplatform dentro del árbol de MetroSpot + integración en `ReChordAudioStudioDialog` |
| **BitChord** | Kushagra Singh (`@kushagrasinghx`) y colaboradores | [github.com/kushagrasinghx/BitChord](https://github.com/kushagrasinghx/BitChord) | GPL-3.0 | Fundación técnica upstream de ReChord para arquitectura de reproducción y flujos base | Referenciado en la cadena de derivación de los módulos visuales y de audio de ReChord |
| **Mochy Music** | `@realidkroo` | [github.com/realidkroo/Mochy-Music](https://github.com/realidkroo/Mochy-Music) | GPL-3.0 | Concepto visual original de los skins *Vinyl* y *Poster* curvo con letras expresivas | Adaptado a la paleta dinámica por carátula y Dorado Champán de Elegant |
| **Auris** | `@OreoMuncher45` | [github.com/OreoMuncher45/Auris](https://github.com/OreoMuncher45/Auris) | GPL-3.0 | Concepto e interfaz de *Audio Fidelity UI* y medidor *Fidelity Score* (0–100) | Integrado en `AudioPipelineDialog.kt` con pulso luminoso en tiempo real y detección de origen (Local / InnerTubeX / Radio) |
