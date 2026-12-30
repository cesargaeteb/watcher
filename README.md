# Watcher Pokemon

App web para escanear cartas Pokémon TCG con la cámara del iPhone, llevar un inventario y estimar su valor según la condición. Es un único archivo HTML (`index.html`) que funciona en Safari y se puede añadir a la pantalla de inicio.

## Funcionalidades (versión actual)

### Escaneo
- **Cámara en vivo:** botón *Activar cámara* (usa la cámara trasera) y *Capturar y reconocer*.
- **Foto desde galería o cámara nativa:** botón *Usar foto*, útil si la cámara del navegador no abre.
- **Marco de encuadre** y aviso para capturar la carta completa, incluido el borde superior.
- **Reconocimiento de texto (OCR)** en el navegador con Tesseract.js:
  - Lee el **nombre** de la franja superior de la carta.
  - Lee el **número** de la parte inferior (formato `125/165`).
- **Respaldo por número:** si no se lee el nombre pero sí el número, busca por número.
- **Búsqueda manual:** corrige nombre y número y pulsa *Buscar por nombre/número*.
- **Coincidencias múltiples:** si hay varias cartas posibles, se muestran en una grilla para elegir.

### Catálogo y precios
- **Catálogo:** TCGdex (`api.tcgdex.net`), gratuito y sin clave. Muestra imagen, set y número.
- **Precios:** JustTCG, con clave gratuita del usuario. Muestra precio por condición (Near Mint, Lightly Played, etc.) y por impresión (normal, foil, etc.).
- **Respaldo de precio:** si JustTCG no tiene precio para una condición, la app estima a partir de NM con multiplicadores: LP 0.75, MP 0.60, HP 0.40, DMG 0.20.
- Sin clave de JustTCG, la app funciona solo como catálogo y no muestra precios.

### Inventario
- Añadir cartas con **variante**, **condición** y **cantidad**. Si la misma carta, variante y condición ya existen, se suma la cantidad.
- Cambiar la **condición** o la **cantidad** de cada carta, con recálculo automático del valor.
- **Valor total** del inventario y número de cartas.
- **Actualizar precios:** consulta JustTCG una vez por carta (el plan gratis permite 100 consultas al día).
- **Exportar CSV** con nombre, set, número, impresión, condición, cantidad, precio unitario, valor total y fecha.
- **Eliminar** cartas individualmente o **borrar todo** el inventario.
- Foto propia de cada carta guardada como miniatura.

### Configuración y diagnóstico
- **Clave de JustTCG:** se guarda solo en el navegador del dispositivo.
- **Panel de depuración:** muestra el texto que leyó el OCR, las URL consultadas y los códigos HTTP. Incluye el botón *Probar conexión a las APIs*.
- **Versión** visible en el encabezado (ver sección de despliegue).

## Cómo se guardan los datos
- El inventario y la clave viven en `localStorage` del navegador. No hay servidor ni cuentas.
- Los datos son por dispositivo y por navegador. Si borras los datos de Safari para el sitio, se pierde el inventario.
- La clave JustTCG nunca se incluye en el código publicado.

## Requisitos
- iPhone con Safari (iOS reciente).
- Conexión a internet para consultar catálogo y precios. El escaneo y el OCR se hacen en el teléfono.
- La cámara solo funciona en **HTTPS**, por eso la app debe alojarse en un sitio como GitHub Pages.

## Despliegue
1. Sube `index.html` a un repositorio de GitHub.
2. Activa GitHub Pages con la fuente **GitHub Actions**.
3. Añade el workflow `.github/workflows/pages.yml`.
4. Crea un tag (por ejemplo `v3.0.0`). El workflow reemplaza el marcador de versión por el tag y publica el sitio.
5. Abre la dirección de GitHub Pages en Safari y añádela a la pantalla de inicio.

## Limitaciones conocidas
- **OCR:** la precisión baja con poca luz, reflejos o cartas cortadas. Conviene encuadrar la carta completa.
- **Condición:** la evalúa el usuario. La app no detecta el estado de la carta desde la imagen.
- **Solo Pokémon.** Otros juegos de cartas requieren otra fuente de datos.
- **Límites de uso:** JustTCG (plan gratis) permite 100 consultas al día y 10 por minuto. Para uso comercial se necesita un plan de pago.
- **Búsqueda por nombre en JustTCG:** el parámetro de búsqueda debe confirmarse en la documentación del proveedor si no devuelve resultados.
- **Búsqueda por número en TCGdex:** depende del filtro `localId`, que debe verificarse con el panel de depuración.

## Estructura del proyecto
```
pokescan/
├── index.html      # App completa (HTML, CSS y JavaScript)
├── pages.yml       # Workflow de GitHub Actions (se copia a .github/workflows/)
└── README.md       # Este archivo
```

## Licencia y uso
Proyecto personal. Los datos de cartas y precios pertenecen a sus proveedores (TCGdex, JustTCG) y sus condiciones de uso aplican. El plan gratuito de JustTCG no permite uso comercial.
