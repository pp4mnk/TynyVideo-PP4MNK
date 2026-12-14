# TynyVideo-PP4MNK

🎬 TinyVideo 1.1 PP4MNK (217 KiB) — A wee video player for xfce_fusilli

Two playback engines. One tiny window. / Dos motores de reproducción. Una sola ventana.

English · Español
English
Overview

TinyVideo brings local video playback, a collapsible playlist and playback controls together in one Python/GTK3 window. Designed for F96CE_XFCE_FUSILLI, Puppy Linux and EasyOS, it comes with realgraybox’s TinyVid 1.0.0 and can use mpv if installed.

The 1.1 PET weighs about 217 KiB (221,740 bytes), including the interface, TinyVid binaries and documentation. System dependencies and mpv are separate. Local playback works offline.
Features and controls

    Open videos adds the selected files and starts the first one. Dropping
    a single video also starts it. Drop multiple videos or a folder to queue
    them. Use Playlist to hide or show the sidebar.
    Click the picture to pause or resume. Double-click or press F
    for fullscreen, and press Esc to leave fullscreen. Move the pointer
    in fullscreen to reveal the controls.
    Hover over the seek bar for a time preview. Click or drag to seek.
    Left/Right skip ten seconds, period steps one frame, and M
    toggles mute. Press H in the TinyVid picture for engine shortcuts.
    Reopen a partially watched video to continue where you stopped or start
    from the beginning. TinyVideo saves the queue and preferences on exit.
    Use Options for local M3U/M3U8 playlists, shuffle, repeat, engine
    selection, and pinning the downloads folder if it exists. Otherwise the
    file picker remembers the last directory.

Supported formats and playback engines
Engine	Formats
TinyVid / aviplay	AVI with Xvid, DivX 4/5 (MPEG-4 ASP) or Motion-JPEG. MP3, MP2 and PCM audio.
TinyVid / mpegplay	MPEG-1/2 program streams such as MPG, VOB and VCD DAT. MPEG audio, AC3 and LPCM.
Optional mpv	MP4/H.264, MKV, WebM and other formats supported by the installed version of mpv.

The TinyVid engine uses PulseAudio/PipeWire, OSS or TinyALSA, loads matching
external SRT subtitles and deinterlaces pictures marked as interlaced.
Auto uses TinyVid for the legacy formats, prefers mpv for common modern
containers and tries mpv when TinyVid rejects a file, if mpv is installed.
Installation and requirements

Use a 64-bit x86 Linux system with Python 3, PyGObject, GTK3, X11 and glibc.

    Puppy Linux / EasyOS — Click TinyVideo-1.1-PP4MNK.pet to install it.
    Debian / Ubuntu / Vitalinux — Run sudo apt install ./TinyVideo-1.1-PP4MNK-amd64.deb in the download folder.
    Portable — Extract the archive and run ./RUN-TinyVideo.

Quick start and troubleshooting

Launch tinyvideo, leave the engine on Auto and drop a video into the window. For subtitles, put Film.srt next to Film.avi. To queue the rest of a series, drop its folder onto the playlist.

If an AVI file fails to play, check its codecs against the table above. The extension alone does not tell you how the video was encoded. Try mpv from Options if installed. If the window fails to open, run tinyvideo in a terminal to see the error.
Why choose TinyVideo?

You can watch an old VCD clip with the bundled engine, switch to a modern MKV with mpv and pick up a film where you left off, all from the same window.
Limitations

This build targets X11. Modern format support depends on your installed mpv. Saved playlists and preferences are stored in ~/.config/tinyvideo/state.json by default.
License and credits

The GTK3 interface by PP4MNK is licensed under GPL-3.0-only. The compiled TinyVid engine by M. Glargaard (realgraybox) is distributed under GPL-2.0-or-later. This build adds pipe controls and embedded playback. See NOTICE, upstream-LICENSE, licenses/ and TinyVideo-1.1-PP4MNK-source.tar.gz.

Original TinyVid project
Español
Presentación

TinyVideo reúne el vídeo, la lista de reproducción y los controles en una sola ventana de Python y GTK3. Está pensado para F96CE_XFCE_FUSILLI, Puppy Linux y EasyOS. Incluye TinyVid 1.0.0 de realgraybox y puede utilizar mpv si está instalado.

El PET de la versión 1.1 ocupa unos 217 KiB (221.740 bytes), incluida la interfaz, los ejecutables de TinyVid y la documentación. Las dependencias del sistema y mpv se instalan por separado. Puedes reproducir vídeos locales sin conexión.
Características y controles

    Abrir vídeos añade los archivos elegidos y reproduce el primero.
    También puedes arrastrar un vídeo a la ventana. Si arrastras varios vídeos
    o una carpeta, se añaden a la lista. Lista pliega el panel lateral.
    Un clic en la imagen pausa o reanuda. Doble clic o F activa la
    pantalla completa. Esc sale. En pantalla completa, mueve el ratón para
    mostrar los controles.
    Barra de tiempo. Pasa el ratón para consultar el tiempo de destino.
    Pulsa o arrastra para ir a ese punto. ← / → saltan diez segundos.
    Punto avanza un fotograma y M silencia. H, sobre la imagen
    del motor TinyVid, abre los atajos propios del motor.
    Continuar. Al volver a abrir un vídeo que dejaste a medias, puedes
    continuar desde el punto guardado o empezar de nuevo. TinyVideo guarda
    la lista y las preferencias al salir.
    Opciones. Importa o guarda listas locales M3U/M3U8, configura repetición
    y aleatorio, cambia de motor o fija /mnt/sda5/1_internet_downloads como
    carpeta de apertura si existe. De lo contrario, se recuerda la última
    carpeta seleccionada.

Formatos compatibles y motores de reproducción
Motor	Vídeo	Audio
TinyVid / aviplay	AVI con Xvid, DivX 4/5 (MPEG-4 ASP) o Motion-JPEG	MP3, MP2 y PCM
TinyVid / mpegplay	Flujos de programa MPEG-1/2 como MPG, VOB y DAT de VCD	Audio MPEG, AC3 y LPCM
mpv opcional	MP4/H.264, MKV, WebM y otros formatos	Según la versión instalada

En modo Auto, TinyVideo utiliza TinyVid para los formatos clásicos y da preferencia a mpv para los modernos. Si TinyVid rechaza un archivo, prueba con mpv cuando está disponible.

TinyVid admite PulseAudio/PipeWire, OSS y TinyALSA. También carga subtítulos SRT externos y desentrelaza los fotogramas marcados como entrelazados.
Instalación y requisitos

Se necesita Linux x86 de 64 bits con Python 3, PyGObject, GTK3, X11 y glibc.

    Puppy Linux / EasyOS — Haz clic en TinyVideo-1.1-PP4MNK.pet para instalarlo.
    Debian / Ubuntu / Vitalinux — Ejecuta sudo apt install ./TinyVideo-1.1-PP4MNK-amd64.deb en la carpeta de descarga.
    Versión portable — Descomprime el archivo y ejecuta ./RUN-TinyVideo.

Inicio rápido y solución de problemas

Ejecuta tinyvideo, deja el motor en Auto y arrastra un vídeo a la ventana. Para ver los subtítulos, coloca Pelicula.srt junto a Pelicula.avi. Si quieres añadir el resto de una serie a la lista, arrastra la carpeta completa.

Si un AVI no se reproduce, comprueba los códecs en la tabla anterior. La extensión por sí sola no indica cómo se codificó el vídeo. Prueba a seleccionar mpv en Opciones si lo tienes instalado. Si la ventana no se abre, ejecuta tinyvideo desde una terminal para ver el error.
¿Por qué elegir TinyVideo?

Puedes ver un vídeo de un antiguo VCD con el motor integrado, pasar a un MKV moderno con mpv y retomar una película donde la dejaste sin cambiar de ventana.
Limitaciones

Esta versión está diseñada para X11. La compatibilidad con los formatos modernos depende de la versión de mpv instalada. Por defecto, la lista y las preferencias se guardan en ~/.config/tinyvideo/state.json.
Licencia y agradecimientos

La interfaz GTK3 de PP4MNK se distribuye bajo GPL-3.0-only. El motor compilado TinyVid de M. Glargaard (realgraybox) se distribuye bajo GPL-2.0-or-later. Esta adaptación incorpora controles mediante tuberías y reproducción integrada en la ventana. Consulta NOTICE, upstream-LICENSE, licenses/ y TinyVideo-1.1-PP4MNK-source.tar.gz.

Proyecto original TinyVid

Copyright & Author Attribution
Copyright © 2026 PP4MNK.

This software includes original work by PP4MNK.

In accordance with Sections 7(b) and 7(c) of the GNU GPLv3, all redistributions of PP4MNK's original contributions, whether modified or unmodified, must:
- Preserve the original copyright notice.
- Clearly acknowledge PP4MNK as the original author of those contributions.
- Retain this attribution in the source code or appropriate legal notices.
- Clearly identify modified versions and their respective changes.
- Avoid any misrepresentation of the original authorship.
All third-party components remain subject to their respective licenses and copyrights.

Original author: PP4MNK
GitHub: https://github.com/pp4mnk
🇪🇸 Derechos de autor y reconocimiento de autoría
Copyright © 2026 PP4MNK.

Este software incorpora trabajo original de PP4MNK.

De conformidad con los apartados 7(b) y 7(c) de la licencia GNU GPLv3, toda redistribución de las aportaciones originales de PP4MNK, modificadas o sin modificar, deberá:
- Conservar el aviso original de copyright.
- Reconocer claramente a PP4MNK como autor original de dichas aportaciones.
- Mantener este reconocimiento en el código fuente o en los avisos legales correspondientes.
- Identificar claramente las versiones modificadas y sus respectivos cambios.
- Evitar cualquier atribución falsa o engañosa de la autoría original.
Todos los componentes de terceros conservarán sus respectivas licencias y derechos de autor.

Autor original: PP4MNK
GitHub: https://github.com/pp4mnk
