# 🎵 Escucha Era

*Escanea la tarjeta o entra sin cartas. Escucha la canción. Construye tu línea de tiempo.*

**Escucha Era** es un **juego de mesa musical gratis en español (1960–2026)** estilo *adivina el año de la canción*, con **948 éxitos únicos** de **MÉXICO**, **MUNDIAL**, **USA** y **LATINOAMÉRICA**. Juega directo desde tu celular en **tres modos**: **Multiplayer sin cartas**, **Modo Solitario (Reto de Rachas)** o **Con cartas** (escáner QR imprimible).

&lt;p align=&quot;center&quot;&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Estado-Activo-10b981?style=for-the-badge&quot; alt=&quot;Estado: Activo&quot; /&gt;&amp;nbsp;
  &lt;img src=&quot;https://img.shields.io/badge/Canciones-948-f59e0b?style=for-the-badge&quot; alt=&quot;Canciones: 948&quot; /&gt;&amp;nbsp;
  &lt;img src=&quot;https://img.shields.io/badge/Eras-1960--2026-6366f1?style=for-the-badge&quot; alt=&quot;Eras: 1960-2026&quot; /&gt;
  &lt;br /&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Jugadores-1--8-0ea5e9?style=for-the-badge&quot; alt=&quot;Jugadores: 1-8&quot; /&gt;&amp;nbsp;
  &lt;img src=&quot;https://img.shields.io/badge/PWA-Soportada-8b5cf6?style=for-the-badge&quot; alt=&quot;PWA: Soportada&quot; /&gt;&amp;nbsp;
  &lt;img src=&quot;https://img.shields.io/badge/Idioma-Espanol-eab308?style=for-the-badge&quot; alt=&quot;Idioma: Español&quot; /&gt;
&lt;/p&gt;

[🌐 App Principal](https://antonsimal.github.io/Escucha-Era/) | [🎲 Multiplayer](https://antonsimal.github.io/Escucha-Era/digital.html) | [🎧 Solitario](https://www.google.com/search?q=https%3A%2F%2Fantonsimal.github.io%2FEscucha-Era%2Fsolitario.html) | [💻 Repositorio GitHub](https://github.com/AntonSiMal/Escucha-Era)

---

## 🔗 Accesos directos

- **📱 App principal (Selector de modo y escáner QR):** [https://antonsimal.github.io/Escucha-Era/](https://antonsimal.github.io/Escucha-Era/)
- **🎲 Multiplayer digital (Sin cartas · recomendado):** [https://antonsimal.github.io/Escucha-Era/digital.html](https://antonsimal.github.io/Escucha-Era/digital.html)
- **🎧 Modo Solitario (Reto de rachas y ranking):** [https://antonsimal.github.io/Escucha-Era/solitario.html](https://www.google.com/search?q=https%3A%2F%2Fantonsimal.github.io%2FEscucha-Era%2Fsolitario.html)
- **🔎 Auditoría de videos del catálogo:** [https://antonsimal.github.io/Escucha-Era/auditoria\_videos.html](https://www.google.com/search?q=https%3A%2F%2Fantonsimal.github.io%2FEscucha-Era%2Fauditoria_videos.html)
- **📂 Repositorio en GitHub:** [https://github.com/AntonSiMal/Escucha-Era](https://github.com/AntonSiMal/Escucha-Era)
- **🤖 Brave para Android:** [Descargar en Google Play](https://play.google.com/store/apps/details?id=com.brave.browser&hl=es_MX)
- **🍎 Brave para iOS:** [Descargar en App Store](https://apps.apple.com/us/app/brave-navegador-web-privado/id1052879175?l=es-MX)

---

## 🎯 Formas de jugar

Al abrir la app (`index.html`), primero recomienda usar **Brave** (para evitar anuncios de YouTube) y prioriza el modo **Sin cartas** para empezar al instante sin imprimir nada.

| Característica | 🎲 Sin cartas (`digital.html`) | 🎧 Solitario (`solitario.html`) | 🃏 Con cartas (`index.html`) |
| :--- | :--- | :--- | :--- |
| **¿Necesitas imprimir?** | **No** (1 jugador por celular) | **No** (1 jugador) | Sí (tarjetas QR de `5 × 5 cm`) |
| **Canciones disponibles** | **948 canciones** en `cards.js` | **948 canciones** en `cards.js` | Según las cartas impresas |
| **Regiones** | `MÉXICO`, `MUNDIAL`, `USA`, `LATINOAMÉRICA` | `MÉXICO`, `MUNDIAL`, `USA`, `LATINOAMÉRICA` | Según el mazo físico |
| **Salas y marcador** | Código de sala de **5 caracteres** + marcador en vivo | Récord personal, racha diaria y **Ranking Top 100** | Dinámica física en mesa |
| **Meta / objetivo** | `5`, `7` o `10` cartas | Supervivencia con discos de vinilo y récords | 10 cartas (regla clásica) |
| **¿Usa cámara o flash?** | **No** | **No** | Solo cámara para leer QR |
| **Ideal para** | Reuniones y fiestas al instante | Practicar, competir y compartir récords | Juego físico de mesa |

---

## 🕹️ Cómo se juega

```mermaid
flowchart LR
    A["1. Carta inicial"] --> B["2. Revela el año"]
    B --> C["3. Siguiente canción sin ver"]
    C --> D["4. Escucha el audio"]
    D --> E["5. Antes, después o entre"]
    E --> F["6. Meta o supervivencia"]
```

1. **Preparación:** Elige **Multiplayer** (`digital.html`), **Solitario** (`solitario.html`) o escanea tus cartas físicas (`index.html`).
2. **Carta inicial:** Arrancas con **1 canción** con su año visible para iniciar tu línea de tiempo.
3. **Tu turno:** Escucha la siguiente canción **sin ver el video ni el año**.
4. **Adivina la época:** Elige si salió **antes**, **después** o **entre** las cartas que ya tienes.
5. **Revela el año:**
   - ✅ **Acierto o empate de año:** se suma a tu línea de tiempo.
   - ❌ **Falla:** en Multiplayer pasa el turno; en Solitario apaga uno de tus discos de vinilo.
6. **Final:** En Multiplayer gana quien llegue primero a la meta (`5`, `7` o `10` cartas) mientras los demás pueden seguir por el podio; en Solitario buscas superar tu mejor racha, desbloquear discos y escalar el **Ranking de jugadores**. 🏆

---

## 📱 Características destacadas

### Modo Multiplayer sin cartas (`digital.html`)
- **Pestaña predeterminada `Unirse a sala`:** entra directo con un código de **5 caracteres** o mediante enlace `?sala=XXXXX`.
- **Código de sala autocontenido:** usa alfabeto Base32 sin caracteres confusos (`0/O/1/I`) y suma de verificación para rechazar errores de dedo. Codifica regiones, eras, número de jugadores (`2–8`), meta (`5`, `7` o `10`) y semilla de mezcla para evitar canciones repetidas entre celulares.
- **Unirse en un toque:** al validar la sala, bloquea los filtros del anfitrión y muestra botones directos por turno (`Turno 1`…`Turno N`) con anuncio de voz (`es-MX`).
- **Marcador compartido en vivo:** sincronizado con **Google Sheets + Apps Script** mediante UUID anónimo; muestra aviso cuando alguien gana y permite a los demás continuar por el 2.º y 3.º lugar.
- **Filtros por región (`2×2`) y era:** `MÉXICO` y `MUNDIAL` activos por defecto; `USA` y `LATINOAMÉRICA` activables con un toque.
- **Audio y recuperación:** `AudioContext` compartido compatible con iPhone/Safari, botón **Reproducir sonido**, **Adelantar +10 s**, pausa inmediata al elegir posición, sin spoiler de la siguiente canción en buffer y guardado automático de partida.

### Modo Solitario — Reto de Rachas (`solitario.html`)
- **Supervivencia por discos de vinilo:** arrancas con **3 discos** (o **4** con racha diaria de `🔥 7+ días`) y puedes recuperarlos al encadenar aciertos.
- **Racha diaria:** conserva tu racha entre días; con `🔥 3+ días` añade un sello especial en tu tarjeta descargable.
- **Colección de 10 discos y títulos:** desde *Disco de Bronce* hasta *Disco de Leyenda*, con barra de progreso **“Casi lo logras”** al final de cada partida.
- **Ranking global Top 100:** conectado a **Google Sheets + Apps Script** con deduplicación por UUID (`playerId`), sincronización automática del mejor récord local previo, vista compacta del **Top 3 + tu lugar** (expandible al Top 100) y respaldo motivacional **#109** (*dentro de los mejores 110*) cuando aún estás fuera del Top 100.
- **Tarjetas PNG compartibles (`1080×1350`):** genera imagen de tu certificado, colección o ranking con mensaje retador adaptado a tu posición.

### Modo Con cartas (`index.html`)
- **Selector de modo integrado:** destaca **Sin cartas** como opción recomendada y mantiene acceso completo al escáner **Con cartas**.
- **Escáner QR solo cámara:** enfoque continuo y linterna en equipos compatibles, con apagado automático al escanear para ahorrar batería.
- **Control en mesa:** botón **Detener canción y siguiente turno**, aviso de tarjeta repetida, reglas rápidas (`?`), soporte de audio directo (`.mp3`, `.m4a`, `.wav`, `.ogg`) y Wake Lock.

### Común en toda la app
- **Catálogo centralizado (`cards.js`):** todos los modos y la auditoría leen el mismo archivo, así que las nuevas canciones se propagan automáticamente sin editar el HTML.
- **Instalable como app (PWA):** `sw.js` usa estrategia *network-first* para archivos propios, garantizando actualizaciones rápidas y aviso automático sin conexión (`offline`).
- **Métricas con respaldo:** Google Analytics 4 con respaldo automático a contador discreto si el navegador bloquea el script.
- **Pie de página unificado:** apoyo en Mercado Pago, botón de instalación PWA, contador de respaldo y enlace a la auditoría de videos (desde `index.html`).

---

## 🎶 Catálogo actual (`cards.js`)

El mazo digital reúne **948 canciones únicas** (`1960–2026`), sin duplicados por ID de YouTube ni por canción/artista:

### Por región

| Región | Canciones |
| :--- | :---: |
| **MÉXICO** | 318 |
| **USA** | 244 |
| **LATINOAMÉRICA** | 207 |
| **MUNDIAL** | 179 |
| **Total** | **948** |

### Por era

| Era | Canciones |
| :--- | :---: |
| **1960s** | 139 |
| **1970s** | 123 |
| **1980s** | 153 |
| **1990s** | 160 |
| **2000s** | 186 |
| **2010s** | 102 |
| **2020–2026** | 85 |
| **Total** | **948** |

> Las tarjetas imprimibles con QR se encuentran en la carpeta `Tarjetas de Canciones/` del repositorio.

---

## 🛠️ Soluciones rápidas

- **No se escucha la canción:** verifica que el celular no esté en silencio y toca **Reproducir sonido** para destrabar el autoplay del navegador (especialmente en iOS).
- **Aparecen comerciales de YouTube:** abre el juego en **Brave** con los enlaces de arriba.
- **No carga un video:** revisa tu conexión; si YouTube restringió la inserción del video, el modo digital intentará avanzar o puedes continuar con el siguiente turno.
- **En Multiplayer no coinciden las canciones:** asegúrate de entrar con el mismo código de sala de 5 caracteres y elegir un turno distinto al de los demás jugadores.
- **Tu ranking en Solitario no refleja tu mejor puntaje:** recarga `solitario.html` con conexión a internet; la app sincroniza automáticamente tu mejor récord local con Google Sheets.

---

## 📂 Estructura del proyecto

```text
Escucha-Era/
├── index.html              # Selector de modo y escáner QR
├── digital.html            # Multiplayer sin cartas y salas de 5 caracteres
├── solitario.html          # Modo Solitario, rachas, discos y Ranking Top 100
├── cards.js                # Catálogo único centralizado (948 canciones)
├── auditoria_videos.html   # Herramienta para auditar enlaces de YouTube
├── sw.js                   # Service Worker PWA (network-first)
├── manifest.json           # Manifiesto PWA
├── icon-192.png            # Ícono PWA 192×192
├── icon-512.png            # Ícono PWA 512×512
├── Tarjetas de Canciones/  # PDFs imprimibles por era
└── readme.md               # Documentación del proyecto
```

---

## ❓ Preguntas frecuentes

- **¿Necesito instalar algo o registrarme?** No; funciona gratis directo en el navegador, sin cuentas ni registro, y puede instalarse como app (PWA).
- **¿Cuántas personas pueden jugar?** Desde **1 jugador** en Solitario hasta **8 jugadores** en Multiplayer.
- **¿Qué música incluye?** Éxitos de **MÉXICO**, **MUNDIAL**, **USA** y **LATINOAMÉRICA** entre **1960 y 2026**.

---

## ☕ ¿Te divertiste? Invítame un café

**Escucha Era** es **gratis y sin registro**. Si animó tu reunión, tu apoyo directo lo mantiene activo **sin anuncios propios** y financia **nuevas canciones, arreglos de videos caídos y más ediciones**:

- **[☕ Apoyar en Mercado Pago](https://link.mercadopago.com.mx/invitameuncafe)**

---

## 🤝 Sugerir canciones o mejoras

¿Tienes un éxito que falta en el mazo o encontraste un video caído? Abre un *Issue* o *Pull Request* en el [repositorio de GitHub](https://github.com/AntonSiMal/Escucha-Era) indicando año, artista, canción y enlace de YouTube.

*Hecho para disfrutar buena música, buena memoria y grandes revanchas en la mesa.* 🎶
