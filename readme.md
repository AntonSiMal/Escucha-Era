# 🎵 Escucha Era

*Escanea la tarjeta. Escucha la canción. Construye tu línea de tiempo.*

**Juego de mesa musical (1960 – 2026)** con **498 canciones únicas** de **México** y el **Mundo**, disponible en dos modos desde tu celular: **Con cartas** (escáner QR) y **Sin cartas** (versión digital integrada).

[](https://antonsimal.github.io/Escucha-Era/)
[](https://github.com/AntonSiMal/Escucha-Era)
[](https://github.com/AntonSiMal/Escucha-Era)
[](https://github.com/AntonSiMal/Escucha-Era)

- **[📱 Abrir Escucha Era (Con cartas / Selector de modo)](https://antonsimal.github.io/Escucha-Era/)**
- **[🎲 Abrir Modo Digital (Sin cartas)](https://www.google.com/search?q=https%3A%2F%2Fantonsimal.github.io%2FEscucha-Era%2Fdigital.html)**

---

## 🎯 ¿Qué es Escucha Era?

**Escucha Era** es un juego de mesa social para reuniones, fiestas y noches en familia. Cada tarjeta física tiene un **código QR al frente** y el **año en el que la canción fue éxito al reverso** (junto con su categoría: **MÉXICO** o **MUNDIAL**).

Al abrir la app (`index.html`), primero recomienda usar **Brave** (para evitar comerciales) y después muestra un selector compacto para elegir cómo jugar:
- **Con cartas** (*Escanea los QR impresos*) → abre el escáner móvil `index.html`.
- **Sin cartas** (*Juega solo con el celular*) → abre el modo digital `digital.html` con las **498 canciones** ya integradas.

---

## 🕹️ Cómo se juega

```mermaid
flowchart LR
    A["1. Carta inicial"] --> B["2. Voltea y revela el año"]
    B --> C["3. Saca una carta SIN voltear"]
    C --> D["4. Escucha la canción"]
    D --> E["5. Antes o después"]
    E --> F["6. Llega primero a 10 cartas"]
```

1. **Preparación:** Baraja el mazo de tarjetas boca arriba (lado del código QR visible para que nadie vea los años) o inicia el modo digital **Sin cartas** (1 jugador por celular).
2. **Carta inicial:** Cada jugador saca **1 tarjeta**. Cuando todos tengan la suya, se revela el año para iniciar su línea de tiempo.
3. **Tu turno:** Escucha la siguiente canción **sin ver el año ni el video**.
4. **Adivina la época:** Decide si salió **antes** o **después** de tus cartas actuales y colócala en la posición exacta de tu línea de tiempo.
5. **Revela el año:**
   - ✅ **Si aciertas** (o empatas en año): la carta se queda en tu línea de tiempo.
   - ❌ **Si fallas:** la carta se descarta y pasa el turno al siguiente jugador.
6. **Victoria:** Gana el primer jugador que reúna **10 cartas correctas** en su línea de tiempo. 🏆

---

## 🃏 El Mazo (1960 – 2026)

El catálogo completo contiene **498 canciones únicas** (`318` de **MÉXICO** y `180` de **MUNDIAL**). El mazo impreso es **modular**, dividido en **7 PDFs independientes por era** (`90` páginas en total: `45` hojas de frentes QR + `45` hojas de reversos en espejo), con diseño universal anti-desfase (`5 × 5 cm`, **`+3.5 mm` de sangrado** en el reverso, QR sin marco y guía **`↑ ARRIBA`**).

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
| **Total de canciones / tarjetas** | **498 únicas** (`318` MÉXICO, `180` MUNDIAL) |
| **Rango de años** | **1960 – 2026** |
| **Formato de tarjeta impresa** | **5 × 5 cm** (impresión al 100%, sin ajustar al área) |
| **Formato QR** | Enlaces directos de YouTube (`watch?v=...&autoplay=1`) |

---

## 📱 App Web — Modo Con cartas (`index.html`)

- **Selector de modo tras aviso de Brave:** al cerrar el aviso (o directo si ya estás en Brave), pregunta si quieres jugar **Con cartas** o **Sin cartas**.
- **Video oculto con vinilo animado:** igual que en `digital.html`, una cubierta opaca con disco giratorio y ecualizador oculta el video de YouTube mientras suena. Incluye el botón **Reproducir sonido** para reiniciar o destrabar el audio al instante.
- **Lector QR fijo en la parte superior:** solo cámara en vivo (`1280×1280`, enfoque continuo y linterna compatible), sin subida de imágenes ni entradas manuales, y con apagado automático al detectar un QR para ahorrar batería.
- **Reproducción optimizada de YouTube:** carga con `origin` seguro, `preconnect`, watchdog de auto-reintento (`1.2 s` y `2.8 s`), recreación automática ante errores temporales (`2`/`5`) y **corte total de audio** al minimizar o cambiar de pestaña.
- **Botón “Detener canción y siguiente turno”**, aviso de tarjeta repetida, reglas rápidas (`?`), volumen forzado al 100%, soporte de audio directo (`.mp3`, `.m4a`, `.wav`, `.ogg`), Wake Lock, acceso directo instalable (PWA) y contador de visitas.

---

## 🎲 App Web — Modo Sin cartas (`digital.html`)

- **1 jugador por celular** con las **498 canciones** embebidas (`ALL_CARDS`): sin imprimir ni escanear QR.
- **Reparto sin traslape entre celulares:** código de sala interno fijo (`ESCUCHA_ERA_2026`), selector de **Núm. jugadores** (`2–8`) y **Mi turno** (`Libre` / `Turno 1..N`), semilla diaria + mezcla criptográfica (`crypto.getRandomValues`) e historial entre partidas en `localStorage`. Si un jugador agota su bloque, se rellena aleatoriamente en silencio hasta completar las **498 canciones**.
- **Guardado automático de partida activa:** si se cierra o recarga el navegador, recupera la partida donde iba.
- **Control limpio de reproducción:** video oculto con disco de vinilo, botón **Reproducir sonido** unificado (siempre visible durante el turno; reinicia desde `0:00`, fuerza volumen `100%` y reactiva el watchdog) y **Adelantar +10 s** a ancho completo (con watchdog).
- **Pausa inmediata y cero música de fondo:** en cuanto el jugador elige *Antes* o *Después* se detiene el video al instante (`pauseVideo()` + `stopVideo()` y bloqueo de eventos tardíos). Tampoco suena nada si estás en configuración, en la pantalla de ganador (salvo *We Are The Champions* al ganar), al minimizar o al cambiar de pestaña.
- **Alertas y victoria:**
  - **Acierto / Empate de año:** fanfarria con `DynamicsCompressorNode`, confeti, banner y vibración.
  - **Falla:** alarma fuerte con triple sirena, vibración y sacudida de pantalla (**sin voz ni flash**).
  - **Cambio de configuración durante partida:** sirena + voz (`es-MX`) + flash + insignia de aviso.
  - **10 cartas correctas:** reproduce automáticamente **Queen — *We Are The Champions*** desde `0:37`.
- **Extras:** Wake Lock, enlace para Brave, Service Worker registrado (`sw.js`) y contador de visitas.

---

### Archivos del proyecto

- `index.html` — Escáner QR y selector de modo (`Con cartas` / `Sin cartas`).
- `digital.html` — Versión digital autónoma sin tarjetas (`498` canciones).
- `manifest.json` — Configuración de app instalable (PWA).
- `sw.js` — Service Worker que cachea `index.html`, `digital.html`, `manifest.json` e íconos.
- `icon-192.png` e `icon-512.png` — Íconos de vinilo dorado para el celular.
- `README.md` — Reglas, funciones, colores por década y guía de impresión.

> **Nota sobre volumen en móvil:** la app evita silenciar la canción desde la pantalla, aunque los botones físicos de volumen del teléfono siguen bajo el control del sistema operativo.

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
