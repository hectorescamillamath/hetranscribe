<p align="center"><img src="imagenes/logo.png" width="160" alt="Logo de HE Transcribe"></p>

<h1 align="center">HE Transcribe — Manual de uso</h1>

<p align="center">Transcripción de audio y video a texto y subtítulos, sin internet · Windows · versión 0.1</p>

---

<p align="center"><a href="https://github.com/hectorescamillamath/hetranscribe/raw/main/descargas/HE-Transcribe-0.1.zip"><b>⬇ Descargar HE Transcribe 0.1 para Windows (.zip)</b></a></p>

<p align="center">Gratis · Windows 10 u 11 · requiere Python 3.10 o superior · ver <a href="#1-instalación">instalación</a></p>

---

HE Transcribe convierte **audio y video en texto y subtítulos**, en español y en muchos otros idiomas. Usa el modelo de reconocimiento de voz **Whisper** y **funciona sin internet** después de descargar el modelo una sola vez: tus grabaciones nunca salen de tu computador. Exporta **TXT, SRT, VTT, Markdown y CSV**. Es una alternativa libre a servicios de pago como Otter, Descript o Happy Scribe.

![Interfaz de HE Transcribe](imagenes/interfaz.png)

## Contenido

1. [Instalación](#1-instalación)
2. [Transcribir en 3 pasos](#2-transcribir-en-3-pasos)
3. [Opciones: idioma, calidad y cortes](#3-opciones-idioma-calidad-y-cortes)
4. [Revisar y corregir el texto](#4-revisar-y-corregir-el-texto)
5. [Hablantes](#5-hablantes)
6. [Exportar](#6-exportar)
7. [Guardado automático](#7-guardado-automático)
8. [Atajos de teclado](#8-atajos-de-teclado)
9. [Solución de problemas](#9-solución-de-problemas)
10. [Historial de versiones](#10-historial-de-versiones)

---

## 1. Instalación

Estos pasos sirven para cualquier persona que quiera instalar HE Transcribe en su propio computador.

**Requisitos**
- Windows 10 u 11.
- **Python 3.10 o superior**: descárgalo de <https://www.python.org/downloads/> y, en el instalador, marca la casilla **«Add python.exe to PATH»**.
- **FFmpeg** (lo instala `instalar.bat` automáticamente; también sirve si ya existe en `C:\ffmpeg`).
- Conexión a internet durante la instalación.

**Pasos**
1. **Descarga** el archivo [HE-Transcribe-0.1.zip](https://github.com/hectorescamillamath/hetranscribe/raw/main/descargas/HE-Transcribe-0.1.zip).
2. **Desbloquéalo** antes de descomprimirlo: clic derecho sobre el archivo → *Propiedades* → marca **«Desbloquear»** → *Aceptar*.
3. **Descomprímelo** en una carpeta fija, por ejemplo `C:\Programas` (no lo dejes dentro del .zip). Queda la carpeta **`HETranscribe`**.
4. Entra en esa carpeta y haz doble clic en **`instalar.bat`**. Instala lo que necesita el programa, revisa FFmpeg y crea el acceso directo **HE Transcribe** en el escritorio y en el menú Inicio. Si Windows muestra «Windows protegió su PC», pulsa *Más información* → *Ejecutar de todas formas*.
5. Abre el programa desde el ícono del escritorio.

**Actualizar a una versión nueva:** descarga el .zip nuevo, descomprímelo **encima** de la carpeta anterior reemplazando los archivos y vuelve a ejecutar `instalar.bat`. Tus datos no se pierden.

> Si borras el acceso directo, vuelve a crearlo con `crear_acceso_directo.bat`. Si el programa no abre, ejecuta `iniciar.bat` para ver el mensaje de error.


> **La primera vez** que transcribas, HE Transcribe te pedirá permiso para **descargar el modelo de voz** (entre 200 MB y 650 MB según la calidad). Viene del proyecto público **sherpa-onnx** (k2-fsa) en GitHub. Se descarga una sola vez y queda en la carpeta `modelos` del programa.

## 2. Transcribir en 3 pasos

1. **Agrega los archivos**: arrástralos a la ventana o usa *Agregar archivos*. Sirve casi cualquier audio o video: MP3, WAV, M4A, OGG, MP4, MKV, MOV, WEBM… Puedes poner **varios en cola**.
2. Elige el **idioma** y la **calidad**.
3. Pulsa **Transcribir**. Cada archivo pasa de *pendiente* a *trabajando* y a *listo*. Puedes **detener** cuando quieras.

## 3. Opciones: idioma, calidad y cortes

- **Idioma:** español por defecto. *Detectar automáticamente* sirve si no sabes el idioma, pero indicar el idioma da mejores resultados.
- **Calidad:**

| Calidad | Modelo | Descarga | Velocidad aproximada |
|---|---|---|---|
| Rápido | Whisper base | 208 MB | muy rápida, con más errores |
| Equilibrado | Whisper small | 640 MB | más o menos el tiempo real del audio |
| **Preciso (recomendado)** | Whisper large-v3 turbo | 564 MB | la mejor calidad; alrededor de la mitad del tiempo real en un PC de 4 núcleos |

  La velocidad depende de tu procesador; no se necesita tarjeta gráfica.
- **Cortes:** cómo separar las frases según las pausas al hablar: *frases cortas* (ideal para subtítulos), *normal* o *párrafos largos* (ideal para leer).

## 4. Revisar y corregir el texto

El resultado aparece en una tabla con **Inicio, Fin, Hablante y Texto**:

- **Doble clic** en un texto para corregirlo.
- El **reproductor** de abajo reproduce el archivo y **resalta la frase que suena**. Clic en una fila para saltar a ese momento. Puedes cambiar la **velocidad** de reproducción para revisar más rápido.
- **Buscar** filtra las filas que contienen una palabra; **Reemplazar todo** corrige una palabra en toda la transcripción (por ejemplo, un nombre propio mal escrito).
- **Clic derecho** en las filas: **unir** varias frases, **dividir** una frase en dos, **eliminar**, asignar **hablante**.

## 5. Hablantes

Selecciona las filas que dijo una persona → clic derecho → **Asignar hablante** (por ejemplo «Profesor», «Estudiante 1»). Con *Renombrar hablante* cambias el nombre en todas sus filas a la vez. Los hablantes aparecen en los archivos exportados.

## 6. Exportar

Menú **Exportar** (el archivo actual) o **Exportar todos los archivos de la cola**:

| Formato | Para qué |
|---|---|
| **TXT** | Texto corrido, con o sin tiempos y hablantes. |
| **SRT** | Subtítulos para YouTube, VLC o HE Video. Las líneas se ajustan solas a 2 renglones de máximo 42 letras. |
| **VTT** | Subtítulos para la web y Moodle. |
| **Markdown (.md)** | Para Obsidian o documentos, con título y marcas de tiempo. |
| **CSV** | Para abrir en Excel. |

También puedes **📋 Copiar todo el texto** al portapapeles para pegarlo en Word.

## 7. Guardado automático

Cada transcripción se guarda sola en la carpeta `transcripciones` del programa (archivos `.hetr`), con tus correcciones. Si vuelves a agregar el mismo archivo de audio o video, HE Transcribe **recupera la transcripción** sin volver a procesarlo.

## 8. Atajos de teclado

| Tecla | Acción |
|---|---|
| Ctrl+Espacio | Reproducir / pausar |
| Ctrl+O | Agregar archivos |
| Ctrl+Shift+O | Abrir una transcripción guardada |
| Ctrl+S | Guardar la transcripción |
| Ctrl+Shift+C | Copiar todo el texto |
| F1 | Este manual |

## 9. Solución de problemas

- **«No se encontró FFmpeg»:** ejecuta `instalar.bat` otra vez.
- **La descarga del modelo falla:** revisa la conexión y vuelve a intentarlo; la descarga se puede repetir sin problema.
- **Va muy lento:** usa la calidad *Rápido* o *Equilibrado*, y cierra otros programas pesados.
- **Se repiten frases o aparecen frases inventadas en silencios largos:** es una limitación conocida de Whisper; HE Transcribe filtra la mayoría. Corrígelas o elimínalas en la tabla.
- **Nombres propios mal escritos:** usa *Reemplazar todo*.

## 10. Historial de versiones

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1 | 11/12/2026 | Primera versión: transcripción sin internet con Whisper (base, small, turbo) y detección de voz; cola de archivos; editor con reproductor sincronizado, búsqueda, reemplazo, unir y dividir frases y hablantes; exportación a TXT, SRT, VTT, Markdown y CSV; guardado automático. |

---

Parte de la familia de herramientas HE: [HE Video](https://github.com/hectorescamillamath/hevideo) · [HE Imagen](https://github.com/hectorescamillamath/heimagen) · [HE Animate](https://github.com/hectorescamillamath/heanimate) · [HE Rec](https://github.com/hectorescamillamath/herec) · [HE Transcribe](https://github.com/hectorescamillamath/hetranscribe) · [HE Convertir](https://github.com/hectorescamillamath/heconvertir) · [HE Biblio](https://github.com/hectorescamillamath/hebiblio)
