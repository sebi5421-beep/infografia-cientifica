```markdown
# Infografía Interactiva — Manejo y Producción de Truchas

Infografía estadística interactiva sobre indicadores clave del ciclo productivo de truchas en acuicultura. Los datos se ocultan en el estado inicial y se revelan progresivamente al interactuar con cada tarjeta (hover en escritorio, toque en móvil).

---

## Vista previa

| Estado inicial (limpio) | Estado revelado (interacción) |
|:---:|:---:|
| Tarjetas con ícono, título y resumen | Porcentaje, gauge circular, gráfico de barras y descripción |

---

## Tecnologías utilizadas

| Tecnología | Uso |
|:---|:---|
| **HTML5 semántico** | Estructura con `<header>`, `<main>`, `<article>`, `<footer>`. Cada tarjeta es un `<article>` con atributos ARIA. |
| **CSS puro (Vanilla CSS)** | Variables CSS custom properties, Grid responsive (Mobile First), transiciones fluidas, sombras internas (inset box-shadow). Sin frameworks. |
| **JavaScript (Vanilla ES5)** | Detección de dispositivo táctil, comportamiento acordeón en móvil, animación de gauges SVG con IntersectionObserver, soporte de teclado. |
| **SVG inline** | Los 10 íconos temáticos (gota, trucha, virus, libreta, advertencia, prohibido, frasco, red, gráfica, termómetro) y los gráficos de barras/gauges están embebidos directamente en el HTML. |
| **Google Fonts** | DM Serif Display (encabezados) e Inter (cuerpo), cargadas vía CDN con `preconnect`. |

### Lo que **NO** se utiliza

- No Bootstrap, ni Tailwind, ni ningún framework CSS.
- No jQuery, ni React, ni Vue, ni ninguna librería JS.
- No dependencias de npm ni bundlers.

---

## Estructura del proyecto

```
proyecto-infografia/
│
├── index.html              ← Archivo principal. Contiene todo el HTML,
│                            los estilos (<style>) y el script (<script>).
│                            Funciona abriéndolo directamente en el navegador.
│
├── css/
│   └── styles.css          ← [Opcional] Versión separada de los estilos.
│                            Extraer el bloque <style> de index.html hacia aquí.
│                            Enlazar en index.html con:
│                            <link rel="stylesheet" href="css/styles.css" defer>
│
├── js/
│   └── app.js              ← [Opcional] Versión separada del script.
│                            Extraer el bloque <script> de index.html hacia aquí.
│                            Enlazar en index.html con:
│                            <script src="js/app.js" defer></script>
│
├── data/
│   └── datos.json          ← [Opcional] Datos estadísticos externos.
│                            El archivo contiene una función fetchDatos()
│                            preparada y comentada que consume este JSON.
│
└── svg/                    ← [Opcional] Íconos SVG individuales.
    ├── gota.svg               No requerido si se usan los SVG inline.
    ├── trucha.svg             Útil solo si se prefieren enlazar externamente
    ├── virus.svg              con <img src="svg/..."> en lugar de inline.
    ├── libreta.svg
    ├── advertencia.svg
    ├── prohibido.svg
    ├── frasco.svg
    ├── red.svg
    ├── grafica.svg
    └── termometro.svg
```

---

## Cómo visualizar la infografía localmente

### Opción 1 — La más rápida (sin servidor)

El archivo `index.html` es completamente autocontenible. No requiere compilación, build ni servidor:

1. Descargar o copiar `index.html` en cualquier carpeta.
2. Hacer doble clic sobre el archivo.
3. Se abre en el navegador predeterminado y funciona inmediatamente.

> **Nota:** La fuente Google Fonts requiere conexión a internet. Sin conexión, el navegador usará las fuentes de respaldo (`Georgia, serif` y `system-ui, sans-serif`).

### Opción 2 — Con servidor local (recomendado)

Usar un servidor local permite probar la carga de archivos externos (`datos.json`, `css/styles.css`, `js/app.js`) sin errores de CORS:

```bash
# Con Python 3 (viene instalado en macOS y Linux)
cd proyecto-infografia
python3 -m http.server 8080

# Con Python 2
python -m SimpleHTTPServer 8080

# Con Node.js (si está instalado)
npx serve .

# Con PHP
php -S localhost:8080
```

Luego abrir en el navegador:

```
http://localhost:8080
```

### Opción 3 — Con Live Server (VS Code)

1. Instalar la extensión **Live Server** en Visual Studio Code.
2. Abrir la carpeta del proyecto.
3. Clic derecho en `index.html` → **Open with Live Server**.
4. Se abre en el navegador con recarga automática al guardar cambios.

---

## Cómo usar los archivos externos (CSS y JS separados)

El proyecto funciona en modo monolítico (todo en `index.html`), pero está preparado para modularizarse:

### Paso 1 — Extraer los estilos

1. Cortar todo el contenido dentro de `<style>...</style>` en `index.html`.
2. Pegarlo en `css/styles.css` (sin las etiquetas `<style>`).
3. En `index.html`, descomentar la línea:
   ```html
   <link rel="stylesheet" href="css/styles.css" defer>
   ```
4. Comentar o eliminar el bloque `<style>` original.

### Paso 2 — Extraer el script

1. Cortar todo el contenido dentro de `<script>...</script>` en `index.html`.
2. Pegarlo en `js/app.js` (sin las etiquetas `<script>`).
3. En `index.html`, descomentar la línea:
   ```html
   <script src="js/app.js" defer></script>
   ```
4. Comentar o eliminar el bloque `<script>` original.

### Paso 3 — Cargar datos desde JSON

1. Crear `data/datos.json` con esta estructura:
   ```json
   {
     "calidadAgua": {
       "valor": 82,
       "unidad": "%",
       "descripcion": "Oxígeno disuelto > 6 mg/L, pH 6.5–8.5..."
     },
     "poblacion": {
       "valor": 1200,
       "unidad": "ejempl.",
       "descripcion": "Muestra de 120 truchas (10%)..."
     }
   }
   ```
2. En `js/app.js`, descomentar la función `fetchDatos()` y la llamada al final del archivo.
3. Los valores del DOM se actualizarán dinámicamente con los datos del JSON.

> **Importante:** La carga de JSON mediante `fetch()` siempre requiere un servidor local (Opción 2 o 3). No funciona con `file://`.

---

## Paleta de colores

| Rol | HEX | Uso |
|:---|:---|:---|
| Color principal | `#005F73` | Encabezados, íconos activos, valores numéricos |
| Color secundario | `#0A9396` | Fondos de interacción, etiquetas, indicadores |
| Color de acento | `#94D2BD` | Bordes destacados, barras de gráficos, gauge de fondo |
| Fondo | `#F0F7F4` | Fondo de página con gradientes radiales sutiles |
| Tarjeta | `#FFFFFF` | Fondo de cada tarjeta |
| Texto | `#1A2E2A` | Color principal de texto |
| Texto secundario | `#4A6B63` | Resúmenes y descripciones |

---

## Efectos interactivos implementados

| Efecto | Descripción |
|:---|:---|
| **#15 Tarjetas de la misma altura** | Todas las tarjetas crecen uniformemente al hacer hover (`translateY(-6px) scale(1.02)`). |
| **#39 Sombra interior** | Los datos ocultos se revelan en una capa con `box-shadow: inset` que crea profundidad, como si el contenido estuviera "sumergido" en la tarjeta. |
| **Gauges circulares SVG** | Animación progresiva de `stroke-dashoffset` activada por IntersectionObserver al entrar en el viewport. |
| **Gráficos de barras SVG** | Barras con esquinas redondeadas (`rx="2"`) y dos niveles de opacidad para diferenciar valores altos. |
| **Acordeón táctil** | En dispositivos móviles, al tocar una tarjeta se cierra cualquier otra abierta antes de abrir la nueva. |
| **Línea decorativa animada** | Barra superior en cada tarjeta que se expande de izquierda a derecha con `scaleX` al hacer hover. |

---

## Accesibilidad

- Cada tarjeta tiene `role="button"`, `tabindex="0"` y `aria-label` descriptivo.
- Navegación completa con teclado (Tab para moverse, Enter o Espacio para activar).
- Respeta `prefers-reduced-motion`: desactiva todas las animaciones y transiciones si el usuario lo configura en su sistema operativo.
- Textos con suficiente contraste sobre fondos claros (ratio WCAG AA).
- Elementos decorativos marcados con `aria-hidden="true"`.

---

## Compatibilidad de navegadores

| Navegador | Mínimo compatible |
|:---|:---|
| Chrome | 60+ |
| Firefox | 55+ |
| Safari | 12+ |
| Edge | 79+ (Chromium) |
| iOS Safari | 12+ |
| Android Chrome | 60+ |

> IntersectionObserver no está disponible en Internet Explorer. El script incluye un fallback que anima todos los gauges inmediatamente si el Observer no existe.

---

## Créditos

- **Fuente bibliográfica:** CECASEM. (2013). *Manejo y producción de truchas: Manual básico*.
- **Diseño y desarrollo:** Jose Jimenez Vera.
- **Íconos SVG:** Generados con Adobe Illustrator 29.3.1 (SVG Version 2.1.0 Build 151).

---

## Licencia

Este proyecto es de uso educativo y académico. Los íconos SVG y los datos estadísticos son propiedad de sus respectivos autores. El código HTML, CSS y JS puede ser reutilizado y adaptado libremente con atribución.
```