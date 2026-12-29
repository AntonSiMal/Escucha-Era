# 🎵 Escucha Era

*Escanea la tarjeta. Escucha la canción. Construye tu línea de tiempo.*

**Juego de mesa musical (1960 – 2026)** con **498 tarjetas únicas** de éxitos de **México** y el **Mundo**, acompañado de una aplicación web móvil para escanear códigos QR y reproducir las canciones al instante.

[](https://antonsimal.github.io/Escucha-Era/)
[](https://github.com/AntonSiMal/Escucha-Era)
[](https://github.com/AntonSiMal/Escucha-Era)
[](https://github.com/AntonSiMal/Escucha-Era)

**[📱 Abrir Escucha Era en tu celular → https://antonsimal.github.io/Escucha-Era/](https://antonsimal.github.io/Escucha-Era/)**

---

## 🎯 ¿Qué es Escucha Era?

**Escucha Era** es un juego de mesa social para reuniones, fiestas y noches en familia. Cada tarjeta física tiene un **código QR al frente** y el **año en el que la canción fue éxito al reverso** (junto con su categoría: **MÉXICO** o **MUNDIAL**).

La aplicación web complementaria (`index.html`) convierte tu celular en el lector oficial del juego: lee las tarjetas **únicamente con la cámara**, reproduce la música **en automático y al 100%**, muestra el **nombre de la canción y el autor debajo del video**, y recomienda abrirla en **Brave** para disfrutar la partida sin comerciales.

---

## 🕹️ Cómo se juega

```mermaid
flowchart LR
    A["1. Carta inicial"] --> B["2. Voltea y revela el año"]
    B --> C["3. Saca una carta SIN voltear"]
    C --> D["4. Escanea el QR y escucha"]
    D --> E["5. Antes o después"]
    E --> F["6. Llega primero a 10 cartas"]
```

1. **Preparación:** Baraja el mazo de tarjetas boca arriba (lado del código QR visible para que nadie vea los años).
2. **Carta inicial:** Cada jugador saca **1 tarjeta** del mazo. Cuando todos tengan la suya, **la voltean al mismo tiempo** para descubrir el año en que esa canción fue top. Ese es el punto de partida de su línea de tiempo.
3. **Tu turno (sin voltear):** Por turnos, cada jugador toma una nueva tarjeta **sin voltearla**.
4. **Escanea y escucha:** Con la app móvil **Escucha Era**, escanea el código QR de la tarjeta para escuchar la canción en automático.
5. **Adivina la época:** Decide si la canción salió **antes** o **después** de tu primera carta y, conforme crece tu línea de tiempo, colócala en la posición exacta entre los años que ya tienes.
6. **Revela el año:** Voltea la tarjeta para comprobar si acertaste.
   - ✅ **Si aciertas:** la tarjeta se queda en tu línea de tiempo.
   - ❌ **Si fallas:** la tarjeta se descarta y pasa el turno al siguiente jugador.
7. **Victoria:** El juego continúa por turnos hasta que el primer jugador reúna **10 cartas en su línea de tiempo**. 🏆

---

## 🃏 El Mazo de Tarjetas (1960 – 2026)

El mazo impreso es **modular**, dividido en **7 PDFs independientes por era** (`90` páginas en total: `45` hojas de frentes QR + `45` hojas de reversos en espejo), con diseño universal anti-desfase (`5 × 5 cm`, **`+3.5 mm` de sangrado** en el reverso, QR sin marco y guía **`↑ ARRIBA`**).

### Colores por década

| Década | Color del reverso | Ambiente |
| :---: | :---: | :--- |
| **1960s** | 🟩 Verde petróleo y dorado | Clásicos dorados |
| **1970s** | 🟧 Terracota y dorado | Disco, rock y baladas |
| **1980s** | 🟪 Púrpura eléctrico | Synth, pop y rock en tu idioma |
| **1990s** | 🟦 Azul marino y cian | Era noventera |
| **2000s** | 🟢 Verde esmeralda | Éxitos del nuevo milenio |
| **2010s** | 🍷 Borgoña / vino | Pop y urbano global |
| **2020s** | ⬛ Negro y dorado | Lo más reciente |

### Especificaciones del mazo

| Dato del mazo | Detalle |
| :--- | :--- |
| **Total de tarjetas** | **498 tarjetas únicas** |
| **Rango de años** | **1960 – 2026** |
| **Categorías** | **MÉXICO** y **MUNDIAL** |
| **Formato de tarjeta** | **5 × 5 cm** (impresión al 100%, sin ajustar al área) |
| **Formato QR** | Enlaces directos de YouTube (`watch?v=...&autoplay=1`) |

---

## 📱 Características de la App Web (`index.html`)

Diseñada especialmente para jugarse desde el celular en una mesa con amigos:

- **Lector QR fijo en la parte superior:** siempre visible al abrir la app y sin desplazamiento automático cuando empieza a sonar una canción.
- **Solo cámara en vivo:** enfocada en agilidad en la mesa (sin subida de imágenes ni entradas manuales).
- **Ahorro de batería automático:** al detectar un QR válido, **cierra y apaga la cámara** mientras suena la canción.
- **Botón “Detener canción y siguiente turno”:** corta el audio o video al instante, limpia el reproductor y vuelve a encender la cámara para el siguiente jugador.
- **Aviso de tarjeta repetida:** si un jugador escanea un QR que ya salió en el historial de la partida, el celular vibra dos veces y muestra una alerta visible para sacar otra carta.
- **Reglas rápidas (`?` en el encabezado):** tarjeta compacta con los 6 pasos del juego y los colores de cada década (`1960–2026`).
- **Título de YouTube, canción y autor:** se muestran tanto debajo del reproductor como en el **historial** de la sesión (limpiando etiquetas como `(Official Video)`, `VEVO` o `- Topic`).
- **Alta precisión para tarjetas de 5×5 cm:** captura en alta resolución (`1280×1280`) con soporte para enfoque automático continuo y linterna en dispositivos compatibles.
- **Audio automático al 100%:** desbloqueo de sonido en el primer toque (**Iniciar cámara**), controles del reproductor ocultos y protección contra silenciado accidental en pantalla.
- **Aviso flotante para usar Brave (sin comerciales):** si la página se abre en otro navegador, aparece una ventana flotante con acceso rápido para descargar Brave en **Android** o **iOS**, copiar el enlace o abrirlo directo en Brave (Android).
- **Compatible con doble formato:** reproduce tanto tarjetas de **YouTube** como enlaces directos de **audio** (`.mp3`, `.m4a`, `.wav`, `.ogg`) sin video.
- **App instalable (PWA):** lista para agregarse a la pantalla de inicio del celular gracias a `manifest.json`, `sw.js` y sus íconos dorados (`icon-192.png` e `icon-512.png`).

> **Nota sobre volumen en móvil:** la app evita silenciar la canción desde la pantalla, aunque los botones físicos de volumen del teléfono siguen bajo el control del sistema operativo.

### Archivos del proyecto

- `index.html` — Aplicación web principal (HTML5, CSS y JavaScript).
- `manifest.json` — Configuración de app instalable (PWA).
- `sw.js` — Service Worker para instalación completa y compatibilidad con PWABuilder.
- `icon-192.png` e `icon-512.png` — Íconos de vinilo dorado para el celular.
- `README.md` — Reglas, colores por década y guía de impresión.

---

## 🛡️ Recomendado: Jugar con Brave (Sin comerciales)

Para evitar interrupciones por anuncios de YouTube durante las rondas, abre **[https://antonsimal.github.io/Escucha-Era/](https://antonsimal.github.io/Escucha-Era/)** en el navegador **Brave**:

- 🤖 **Android:** [Descargar Brave en Google Play](https://play.google.com/store/apps/details?id=com.brave.browser&hl=es_MX)
- 🍎 **iOS (iPhone / iPad):** [Descargar Brave en App Store](https://apps.apple.com/us/app/brave-navegador-web-privado/id1052879175?l=es-MX)

---

## 🖨️ Instrucciones de Impresión (PDFs modulares por era)

Las **7 eras** están en **PDFs independientes** con diseño universal anti-desfase (`5 × 5 cm`, `+3.5 mm` de sangrado en el reverso, QR sin marco, guía **`↑ ARRIBA`** y las **498 ligas directas únicas `&autoplay=1`**):

| Era | Cartas únicas | Pasada 1 — Frente (QR) | Pasada 2 — Reverso (Año) | Páginas totales |
| :--- | :---: | :---: | :---: | :---: |
| **1960s** | 77 | `1–7` | `8–14` | 14 |
| **1970s** | 73 | `1–7` | `8–14` | 14 |
| **1980s** | 71 | `1–6` | `7–12` | 12 |
| **1990s** | 75 | `1–7` | `8–14` | 14 |
| **2000s** | 80 | `1–7` | `8–14` | 14 |
| **2010s** | 71 | `1–6` | `7–12` | 12 |
| **2020–2026** | 51 | `1–5` | `6–10` | 10 |
| **Total** | **498** | **45 hojas** | **45 hojas** | **90** |

Así puedes imprimir únicamente la época que necesites en un solo ponche (o dividir las de 7 hojas en `1–5` y `6–7`), manteniendo siempre **`↑ ARRIBA`** en la parte superior y **escala 100 %**.

### Configuración obligatoria

- **Escala:** **100% escala real / Tamaño real** (*desactiva “Ajustar al área de impresión” / “Fit to page”*).
- **Doble cara:** **Voltear por el borde largo (como libro)** manteniendo **`↑ ARRIBA`** en la parte superior.
- **Papel recomendado:** cartulina gruesa (mínimo 220–300 g/m²) o papel normal con micas protectoras opacas para que no se transparente el color de la década ni el año.

### Flujo rápido por cada PDF

1. Imprime la **Pasada 1 — Frente (QR)** de la era elegida (si es de `7` hojas, puedes dividirla en `1–5` y `6–7`).
2. Verifica que las hojas estén en el mismo orden y voltéalas por el **borde largo (como libro)** manteniendo **`↑ ARRIBA`** arriba antes de recargarlas en la bandeja.
3. Imprime la **Pasada 2 — Reverso (Año)** correspondiente.
4. Revisa una hoja a contraluz para confirmar que cada QR coincide con su año.
5. **Corta siempre por las líneas punteadas del FRENTE** (`5 × 5 cm`): el sangrado de `+3.5 mm` en el reverso absorberá cualquier ligero desfase de la impresora.

---

*Hecho para disfrutar buena música, buena memoria y grandes revanchas en la mesa.* 🎶
