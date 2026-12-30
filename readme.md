
# 🎵 Escucha Era

![Estado](https://img.shields.io/badge/Estado-Activo-success)
![Versión](https://img.shields.io/badge/Versión-1.0.0-blue)
![Canciones](https://img.shields.io/badge/Canciones-498-orange)
![Eras](https://img.shields.io/badge/Eras-1960--2026-purple)
![PWA](https://img.shields.io/badge/PWA-Soportada-5A0FC8)
![Idioma](https://img.shields.io/badge/Idioma-Español-yellow)
![Licencia](https://img.shields.io/badge/Licencia-Open%20Source-green)

*Escanea la tarjeta. Escucha la canción. Construye tu línea de tiempo.*

**Escucha Era** es un **juego de mesa musical gratis en español (1960 – 2026)** estilo *adivina el año de la canción* (tipo línea de tiempo musical), con **498 canciones únicas** de **música mexicana y mundial**. Funciona directo desde tu celular en dos modos: **Con cartas imprimibles** (escáner QR para YouTube) y **Sin cartas** (modo digital sin imprimir).

[🌐 App Principal](https://antonsimal.github.io/Escucha-Era/) | [🎲 Modo Digital](https://antonsimal.github.io/Escucha-Era/digital.html) | [💻 Repositorio GitHub](https://github.com/AntonSiMal/Escucha-Era)

---

## 🔗 Accesos directos

- **📱 App principal (Con cartas / Selector de modo):** [https://antonsimal.github.io/Escucha-Era/](https://antonsimal.github.io/Escucha-Era/)
- **🎲 Modo digital (Sin cartas):** [https://antonsimal.github.io/Escucha-Era/digital.html](https://antonsimal.github.io/Escucha-Era/digital.html)
- **📂 Repositorio en GitHub:** [https://github.com/AntonSiMal/Escucha-Era](https://github.com/AntonSiMal/Escucha-Era)
- **🤖 Brave para Android:** [Google Play](https://play.google.com/store/apps/details?id=com.brave.browser&hl=es_MX)
- **🍎 Brave para iOS:** [App Store](https://apps.apple.com/us/app/brave-navegador-web-privado/id1052879175?l=es-MX)

> **Catálogo imprimible:** `catalogo_musica_498_canciones_QR.pdf` (disponible en el repositorio).

---

## 🎯 ¿Qué es Escucha Era?

**Escucha Era** es un juego de mesa social para reuniones, fiestas y noches en familia. Cada tarjeta física trae un **código QR al frente** y el **año del éxito al reverso** (junto con su categoría: **MÉXICO** o **MUNDIAL**).

Al abrir la app (`index.html`), primero recomienda usar **Brave** (para evitar comerciales de YouTube) y después te deja elegir cómo jugar:
- **Con cartas** (*Escanea los QR impresos*) → usa el escáner móvil.
- **Sin cartas** (*Juega solo con el celular*) → abre `digital.html` con las **498 canciones** integradas.

---

## 🕹️ Cómo se juega

```mermaid
flowchart LR
    A["1. Carta inicial"] --> B["2. Revela el año"]
    B --> C["3. Siguiente canción sin ver"]
    C --> D["4. Escucha el audio"]
    D --> E["5. Antes o después"]
    E --> F["6. Meta: 10 cartas (configurable en digital)"]
```

1. **Preparación:** Baraja las tarjetas boca arriba (lado QR visible) o abre el modo digital **Sin cartas** (1 jugador por celular).
2. **Carta inicial:** Cada jugador recibe **1 canción** con su año revelado como punto de partida.
3. **Tu turno:** Escucha la siguiente canción **sin ver el video ni el año**.
4. **Adivina la época:** Elige si salió **antes**, **después** o **entre** las cartas de tu línea de tiempo.
5. **Revela el año:**
   - ✅ **Acierto o empate de año:** se queda en tu línea de tiempo.
   - ❌ **Falla:** se descarta y pasa el turno.
6. **Victoria:** Gana el primero en llegar a la meta (**10 cartas por defecto**, configurable a `5`, `7` o `10` en modo digital). 🏆

---

## 📱 Modo Con cartas (`index.html`)

- **Selector de modo tras aviso de Brave:** permite elegir entre **Con cartas** y **Sin cartas** al entrar.
- **Video oculto con vinilo animado:** cubierta opaca con disco giratorio, halo de reproducción, anillo de carga y botón **Reproducir sonido**.
- **Solo cámara en vivo:** escáner QR fijo arriba (`1280×1280`, enfoque continuo y linterna compatible) con apagado automático al detectar la carta.
- **Controles de partida:** botón **Detener canción y siguiente turno**, aviso de tarjeta repetida, reglas rápidas (`?`), volumen forzado al 100%, soporte de audio directo (`.mp3`, `.m4a`, `.wav`, `.ogg`), aviso automático sin internet (`offline`), botón de **Instalar en este dispositivo** (se oculta al instalarse) y Wake Lock.
- **Reproducción limpia:** watchdog de auto-reintento ante bloqueos de autoplay y corte inmediato de audio al minimizar o cambiar de pestaña.

---

## 🎲 Modo Sin cartas (`digital.html`)

Pensado para **1 jugador por celular**, sin imprimir ni escanear tarjetas:

- **Configuración clara:**
  - **Mesa y jugadores:** campo **Tu nombre** y opción **Sala sin canciones repetidas** (*Núm. jugadores* `2–8` y *Mi turno*, con actualización dinámica de turnos `1..N` según el número elegido).
  - **Música y filtros:** **Cartas para ganar** (`5`, `7` o `10`), **Categoría** (`Todas`, `MÉXICO`, `MUNDIAL`) y **Eras incluidas** (`1960s` a `2020–2026`).
  - **Nota sobre no repetición:** para evitar coincidencias entre celulares, todos deben usar los **mismos filtros**, el **mismo número de jugadores** y elegir **turnos diferentes**. Si un jugador agota su bloque, se rellena aleatoriamente en silencio con canciones no vistas.
- **Marcador en vivo:** muestra **Intentos**, **Fallos** y **Meta** junto con una micro-barra fija de progreso al bajar por líneas de tiempo largas.
- **Audio y respuesta al turno:** video oculto con disco de vinilo, botón **Reproducir sonido** unificado (reinicia en `0:00`), **Adelantar +10 s**, **pausa inmediata** al elegir posición y cero música de fondo fuera de turno o al minimizar la app.
- **Retroalimentación:** fanfarria y confeti en acierto/empate, entrada de carta con deslizamiento suave y brillo dorado, alarma de falla **sin voz ni flash**, aviso de cambio de configuración con voz (`es-MX`) y **Queen — *We Are The Champions*** (`0:37`) al completar la meta.
- **Comodidades:** guardado automático de partida en curso, aviso sin conexión (`offline`), botón azul de **Instalar en este dispositivo** (se oculta al instalarse), Service Worker y Wake Lock.

---

## 🃏 El Mazo (1960 – 2026)

El catálogo reúne **498 canciones únicas** (`318` de **MÉXICO** y `180` de **MUNDIAL**), organizadas en **7 eras** con colores propios en el reverso:

| Era | Cartas | Pasada 1 — Frente (QR) | Pasada 2 — Reverso (Año) | Págs. | Color del reverso |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1960s** | 77 | `1–7` | `8–14` | 14 | Verde petróleo y dorado |
| **1970s** | 73 | `1–7` | `8–14` | 14 | Terracota y dorado |
| **1980s** | 71 | `1–6` | `7–12` | 12 | Púrpura eléctrico |
| **1990s** | 75 | `1–7` | `8–14` | 14 | Azul marino y cian |
| **2000s** | 80 | `1–7` | `8–14` | 14 | Verde esmeralda |
| **2010s** | 71 | `1–6` | `7–12` | 12 | Borgoña / vino |
| **2020–2026** | 51 | `1–5` | `6–10` | 10 | Negro y dorado |
| **Total** | **498** | **45 hojas** | **45 hojas** | **90** | — |

### Guía rápida de impresión
- **Escala:** **100% / Tamaño real** (sin *Ajustar al área de impresión*).
- **Doble cara:** voltear por el **borde largo (como libro)** manteniendo **`↑ ARRIBA`** arriba.
- **Corte:** cortar por las líneas punteadas del **frente** (`5 × 5 cm`); el reverso incluye `+3.5 mm` de sangrado.
- **Papel sugerido:** cartulina de 220–300 g/m² o micas opacas.

---

### Archivos del proyecto

- `index.html` — Escáner QR y selector de modo (`Con cartas` / `Sin cartas`).
- `digital.html` — Modo digital autónomo sin tarjetas (`498` canciones).
- `catalogo_musica_498_canciones_QR.pdf` — Catálogo completo de canciones con QR.
- `manifest.json` — Configuración de app instalable (PWA).
- `sw.js` — Service Worker para caché local de la app.
- `icon-192.png` e `icon-512.png` — Íconos de la app.
- `README.md` — Guía del juego e impresión.

*(Nota: verifica en el repositorio los nombres exactos de los 7 PDFs imprimibles por era y el archivo de licencia antes de enlazarlos aquí.)*

---

## ❓ Preguntas frecuentes

- **¿Se necesita instalar algo para jugar?** No. Puedes abrirlo directo en el navegador desde tu celular, o instalarlo como app (PWA) en Android e iOS con el botón **Instalar en este dispositivo**.
- **¿Se puede jugar gratis sin imprimir las cartas?** Sí. Entra al modo **Sin cartas** (`digital.html`) para jugar con las **498 canciones** listas en el teléfono.
- **¿Qué décadas incluye?** Éxitos de **1960 a 2026**: `1960s`, `1970s`, `1980s`, `1990s`, `2000s`, `2010s` y `2020–2026`, con filtros por **MÉXICO**, **MUNDIAL** o ambas.
- **¿Cuántas personas pueden jugar?** Desde **2 hasta 8 jugadores** (ideal para reuniones, fiestas y noches en familia).

---

*Hecho para disfrutar buena música, buena memoria y grandes revanchas en la mesa.* 🎶