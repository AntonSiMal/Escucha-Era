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

El mazo impreso está organizado en **68 páginas** (`34` hojas de frentes QR + `34` hojas de reversos en espejo para impresión a doble cara por el borde largo), con tarjetas de **`5 × 5 cm`**.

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
- **Alta precisión para tarjetas de 5×5 cm:** captura en alta resolución (`1280×1280`) con soporte para enfoque automático continuo y linterna en dispositivos compatibles.
- **Audio automático al 100%:** desbloqueo de sonido en el primer toque (**Iniciar cámara**), controles del reproductor ocultos y protección contra silenciado accidental en pantalla.
- **Canción y autor debajo del video:** al reproducir cada tarjeta, muestra el título de la canción y el autor/canal justo debajo del reproductor (obtenidos automáticamente mediante `noembed` y la API de YouTube), mientras oculta miniaturas en el historial (`Tarjeta #1`).
- **Aviso flotante para usar Brave (sin comerciales):** si la página se abre en otro navegador, aparece una ventana flotante con acceso rápido para descargar Brave en **Android** o **iOS**, copiar el enlace o abrirlo directo en Brave (Android).
- **Compatible con doble formato:** reproduce tanto tarjetas de **YouTube** como enlaces directos de **audio** (`.mp3`, `.m4a`, `.wav`, `.ogg`) sin video.
- **Un solo archivo:** 100% HTML5, CSS y JavaScript (`index.html`), sin backend ni instalación.

> **Nota sobre volumen en móvil:** la app evita silenciar la canción desde la pantalla, aunque los botones físicos de volumen del teléfono siguen bajo el control del sistema operativo.

---

## 🛡️ Recomendado: Jugar con Brave (Sin comerciales)

Para evitar interrupciones por anuncios de YouTube durante las rondas, abre **[https://antonsimal.github.io/Escucha-Era/](https://antonsimal.github.io/Escucha-Era/)** en el navegador **Brave**:

- 🤖 **Android:** [Descargar Brave en Google Play](https://play.google.com/store/apps/details?id=com.brave.browser&hl=es_MX)
- 🍎 **iOS (iPhone / iPad):** [Descargar Brave en App Store](https://apps.apple.com/es/app/brave-navegador-web-privado/id1052879175)

---

## 🖨️ Instrucciones de Impresión

El PDF (`68` páginas) tiene primero **34 hojas de frentes (QR)** (páginas `1–34`) y después **34 hojas de reversos (Año)** en espejo (páginas `35–68`). Para lograr un encaje exacto entre cada QR y su año, sigue estos pasos:

### Configuración obligatoria

- **Escala:** **100% escala real** (*desactiva “Ajustar al área de impresión” / “Fit to page”*).
- **Doble cara:** **Voltear por el borde largo** (*Long-edge binding*), ya que los reversos están preparados en espejo.
- **Papel recomendado:** cartulina gruesa (mínimo 220–300 g/m²) o papel normal con micas protectoras opacas para que no se transparente el color de la década ni el año.

### 💡 Recomendación: imprime en bloques de 5 páginas

Imprimir las 34 hojas de golpe aumenta el riesgo de desalineación o atascos en impresoras caseras. Hazlo por **bloques de 5 hojas** para revisar el encaje en cada tanda y no desperdiciar tinta ni papel:

| Bloque | Frentes (QR) | Reversos (Año) |
| :---: | :---: | :---: |
| **1** | Páginas `1 – 5` | Páginas `35 – 39` |
| **2** | Páginas `6 – 10` | Páginas `40 – 44` |
| **3** | Páginas `11 – 15` | Páginas `45 – 49` |
| **4** | Páginas `16 – 20` | Páginas `50 – 54` |
| **5** | Páginas `21 – 25` | Páginas `55 – 59` |
| **6** | Páginas `26 – 30` | Páginas `60 – 64` |
| **7** | Páginas `31 – 34` | Páginas `65 – 68` |

**Flujo rápido por cada bloque:**

1. Imprime primero las **5 páginas de frentes (QR)** del bloque.
2. Verifica que las hojas estén en el mismo orden y voltéalas por el **borde largo** antes de volverlas a cargar en la bandeja.
3. Imprime las **5 páginas de reversos (Año)** correspondientes.
4. Revisa una hoja a contraluz para confirmar que cada QR coincide con su año y continúa con el siguiente bloque.
5. Recorta las tarjetas siguiendo las guías a tamaño **`5 × 5 cm`**.

---

*Hecho para disfrutar buena música, buena memoria y grandes revanchas en la mesa.* 🎶
