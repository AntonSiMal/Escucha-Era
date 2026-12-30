# 🎵 Escucha Era

*Escanea la tarjeta. Escucha la canción. Construye tu línea de tiempo.*

**Escucha Era** es un **juego de mesa musical gratis en español (1960 – 2026)** estilo *adivina el año de la canción*, con **498 éxitos únicos** de **música mexicana y mundial**. Juega directo desde tu celular en dos modos: **Con cartas** (escáner QR imprimible) o **Sin cartas** (modo digital sin imprimir).

[[https://img.shields.io/badge/Abrir_App-Escucha_Era-f59e0b?style=for-the-badge]](https://antonsimal.github.io/Escucha-Era/)
[[https://img.shields.io/badge/Modo_Digital-Sin_cartas-10b981?style=for-the-badge]](https://antonsimal.github.io/Escucha-Era/digital.html)
[[https://img.shields.io/badge/Canciones-498_unicas-18181b?style=for-the-badge]](https://github.com/AntonSiMal/Escucha-Era)
[[https://img.shields.io/badge/Epocas-1960_a_2026-0ea5e9?style=for-the-badge]](https://github.com/AntonSiMal/Escucha-Era)

[https://img.shields.io/badge/Categorias-Mexico_y_Mundial-6366f1?style=flat-square]
[https://img.shields.io/badge/Jugadores-2_a_8-f59e0b?style=flat-square]
[https://img.shields.io/badge/PWA-Android_y_iOS-0284c7?style=flat-square]
[https://img.shields.io/badge/Acceso-GitHub_Pages-16a34a?style=flat-square]
[https://img.shields.io/badge/Escaner-QR_en_vivo-ea580c?style=flat-square]
[https://img.shields.io/badge/Cuenta-Sin_registro-52525b?style=flat-square]
[https://img.shields.io/badge/Estado-Activo-16a34a?style=flat-square]
[https://img.shields.io/badge/Idioma-Espanol-eab308?style=flat-square]

[🌐 App Principal](https://antonsimal.github.io/Escucha-Era/) | [🎲 Modo Digital](https://antonsimal.github.io/Escucha-Era/digital.html) | [💻 Repositorio GitHub](https://github.com/AntonSiMal/Escucha-Era)

---

## 🔗 Accesos directos

- **📱 App principal (Con cartas / Selector de modo):** [https://antonsimal.github.io/Escucha-Era/](https://antonsimal.github.io/Escucha-Era/)
- **🎲 Modo digital (Sin cartas):** [https://antonsimal.github.io/Escucha-Era/digital.html](https://antonsimal.github.io/Escucha-Era/digital.html)
- **📂 Repositorio en GitHub:** [https://github.com/AntonSiMal/Escucha-Era](https://github.com/AntonSiMal/Escucha-Era)
- **🤖 Brave para Android:** [Descargar en Google Play](https://play.google.com/store/apps/details?id=com.brave.browser&hl=es_MX)
- **🍎 Brave para iOS:** [Descargar en App Store](https://apps.apple.com/us/app/brave-navegador-web-privado/id1052879175?l=es-MX)

> **Catálogo completo:** `catalogo_musica_498_canciones_QR.pdf` (disponible en el repositorio).

---

## 🎯 Dos formas de jugar

Al abrir la app (`index.html`), primero recomienda usar **Brave** (para evitar comerciales de YouTube) y enseguida te permite elegir tu modo:

| Característica | 🃏 Con cartas (`index.html`) | 📱 Sin cartas (`digital.html`) |
| :--- | :--- | :--- |
| **¿Necesitas imprimir?** | Sí (tarjetas QR de `5 × 5 cm`) | **No** (1 jugador por celular) |
| **Canciones disponibles** | Según las cartas impresas | **498 canciones** ya integradas |
| **Video oculto con vinilo** | Sí, cubierta opaca animada | Sí, cubierta opaca animada |
| **¿Usa cámara o flash?** | Solo cámara para leer QR | **No** (sin cámara ni flash) |
| **Filtros por época / región** | Según el mazo físico que saques | Sí (`MÉXICO`, `MUNDIAL`, `1960s–2020–2026`) |
| **Meta para ganar** | 10 cartas (regla clásica) | Configurable (`5`, `7` o `10` cartas) |
| **Ideal para** | Juego físico de mesa | Jugar al instante en cualquier lugar |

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

1. **Preparación:** Baraja el mazo con los códigos QR hacia arriba o inicia el modo **Sin cartas** (1 jugador por celular).
2. **Carta inicial:** Cada jugador recibe **1 canción** con su año visible para iniciar su línea de tiempo.
3. **Tu turno:** Escucha la siguiente canción **sin ver el video ni el año**.
4. **Adivina la época:** Elige si salió **antes**, **después** o **entre** las cartas que ya tienes.
5. **Revela el año:**
   - ✅ **Acierto o empate de año:** se suma a tu línea de tiempo.
   - ❌ **Falla:** se descarta y pasa el turno.
6. **Victoria:** Gana quien alcance primero la meta (**10 cartas por defecto**, configurable a `5`, `7` o `10` en modo digital). 🏆

---

## 📱 Características destacadas

### Modo Con cartas (`index.html`)
- **Selector de modo integrado:** después del aviso de Brave (o de inmediato si ya lo usas), eliges **Con cartas** o **Sin cartas**.
- **Escáner QR solo cámara:** fijo en la parte superior (`1280×1280`, enfoque continuo y linterna en equipos compatibles), con apagado automático al escanear para ahorrar batería.
- **Control en mesa:** botón **Detener canción y siguiente turno**, aviso de tarjeta repetida, reglas rápidas (`?`), volumen forzado al 100%, soporte de audio directo (`.mp3`, `.m4a`, `.wav`, `.ogg`) y Wake Lock.
- **Video oculto con vinilo animado:** halo dorado mientras suena, anillo de carga en buffer y botón **Reproducir sonido** para reiniciar o destrabar el audio.

### Modo Sin cartas (`digital.html`)
- **Configuración organizada:** bloques claros de **Mesa y jugadores** (**Tu nombre**, **Sala sin canciones repetidas** con `2–8` jugadores y selección dinámica de turnos `1..N`) y **Música y filtros** (**Cartas para ganar**, **Categoría** y **Eras incluidas**).
- **No repetición entre celulares:** funciona cuando todos comparten los **mismos filtros**, el **mismo número de jugadores** y eligen **turnos distintos**. Si alguien agota su bloque, se rellena aleatoriamente en silencio con canciones no vistas.
- **Marcador y seguimiento:** contador de **Intentos / Fallos / Meta** y **micro-barra fija** en scroll largo (`5+` cartas) para no perder tu progreso.
- **Audio ágil y limpio:** botón **Reproducir sonido** unificado (reinicia en `0:00`), **Adelantar +10 s**, **pausa inmediata** al elegir posición y **cero música de fondo** fuera de turno, al minimizar o al cambiar de pestaña.
- **Efectos y diseño pulido:** entrada de carta acertada con **barrido horizontal y brillo dorado**, halo de color según la década al revelar el año, fanfarria y confeti en acierto, alarma de falla **sin voz ni flash**, aviso de cambio de configuración con voz (`es-MX`), respuesta táctil uniforme en botones y **Queen — *We Are The Champions*** (`0:37`) al ganar.
- **Guardado automático:** recupera la partida en curso si se recarga o cierra el navegador.

### Común en ambos modos
- **Instalable como app (PWA):** botón azul **Instalar en este dispositivo** arriba del contador de visitas; **se oculta automáticamente** una vez instalada.
  - **Android (Chrome / Brave):** instalación directa mediante diálogo nativo.
  - **iOS (Safari / Brave):** guía rápida de 3 pasos (*Compartir → Agregar a pantalla de inicio*).
- **Aviso automático sin conexión (`offline`):** franja discreta cuando se pierde el internet para avisar que las canciones requieren señal.
- **Reproducción optimizada de YouTube:** watchdog de auto-reintento, `preconnect`, `origin` seguro y recuperación ante errores temporales.
- **Optimización para buscadores y redes:** metadatos SEO, Open Graph, Twitter Cards y datos estructurados (`JSON-LD`).

---

## 🃏 El Mazo (1960 – 2026)

El catálogo reúne **498 canciones únicas** (`318` de **MÉXICO** y `180` de **MUNDIAL**), organizadas en **7 eras** con reverso a color:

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

## 🛠️ Soluciones rápidas

- **No se escucha la canción:** verifica que el celular no esté en silencio y toca **Reproducir sonido** para destrabar el autoplay del navegador.
- **Aparece aviso de comerciales:** abre el juego en **Brave** con los enlaces de arriba.
- **No carga un video:** revisa tu conexión (la franja amarilla superior avisará si estás sin internet). Si el video restringió inserción, continúa con el siguiente turno.
- **Se repite una carta en grupo:** confirma que todos eligieron el mismo número de jugadores, los mismos filtros y un turno distinto en **Mi turno**.
- **Los botones físicos de volumen:** la app evita silenciar desde pantalla, pero el volumen físico siempre depende del teléfono.

---

## 📂 Estructura del proyecto

```text
Escucha-Era/
├── index.html                           # Escáner QR y selector de modo
├── digital.html                         # Modo digital sin cartas (498 canciones)
├── catalogo_musica_498_canciones_QR.pdf # Catálogo imprimible con QR
├── manifest.json                        # Manifiesto PWA
├── sw.js                                # Service Worker para caché local
├── icon-192.png                         # Ícono PWA 192×192
├── icon-512.png                         # Ícono PWA 512×512
└── README.md                            # Documentación del proyecto
```

*(Antes de enlazarlos, confirma en el repositorio los nombres exactos de los 7 PDFs imprimibles por era y del archivo de licencia.)*

---

## ❓ Preguntas frecuentes

- **¿Necesito instalar algo?** No; funciona directo en el navegador y también puede instalarse como app (PWA).
- **¿Puedo jugar gratis sin imprimir?** Sí, usando el modo **Sin cartas** (`digital.html`).
- **¿Cuántas personas pueden jugar?** De **2 a 8 jugadores**.
- **¿Qué música incluye?** Éxitos de **MÉXICO** y **MUNDIAL** entre **1960 y 2026**.

---

## 🤝 Sugerir canciones o mejoras

¿Tienes un éxito que falta en el mazo o encontraste un video caído? Abre un *Issue* o *Pull Request* en el [repositorio de GitHub](https://github.com/AntonSiMal/Escucha-Era) indicando año, artista, canción y enlace de YouTube.

*Hecho para disfrutar buena música, buena memoria y grandes revanchas en la mesa.* 🎶
