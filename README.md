# KEEP CALM CASADOS — web del juego de cartas

Sitio estático, mobile-first y open-source para **KEEP CALM CASADOS**, una colección fan de 110 cartas paródicas inspirada en el universo de **Warhammer 40K**. Es un proyecto no oficial y no está afiliado al juego original.

Incluye reglas para jugar, un índice de cartas por categorías, una ficha individual por carta y un **Modo risa**: un slideshow que se maneja con gestos en móvil, clics en escritorio o las flechas del teclado.

## Muestras del mazo

Estas cartas tienen más excusas que invitados y menos tiempo libre que una suegra con llaves:

<div align="center">

| El futuro que nunca llega | El héroe de un solo plato | El invierno en voz baja |
|:---:|:---:|:---:|
| <img src="src/assets/cards/thumb/025-el-ya-voy.webp" alt="El Ya Voy" width="220"> | <img src="src/assets/cards/thumb/031-el-hombre-que-ayuda.webp" alt="El Hombre que Ayuda" width="220"> | <img src="src/assets/cards/thumb/036-el-no-estoy-enojada.webp" alt="El No Estoy Enojada" width="220"> |
| **El "Ya Voy"** | **El Hombre que "Ayuda"** | **El "No Estoy Enojada"** |
| Puede significar "en cinco minutos" o "cuando se acabe la serie". | Supervisa, calienta y pide una medalla por ayudar. | Tiene una memoria perfecta y una cara que no perdona. |

</div>

## Qué incluye

- **110 cartas** en `src/data/cards.json`, con imágenes WebP optimizadas.
- **Índice por categorías**: Bestias, Herramientas, Terrenos, Full Art, Holográficas y Raras/Épicas. Una carta puede aparecer en más de una categoría.
- **110 fichas individuales** generadas en `dist/cartas/<slug>.html`.
- **Reglas completas**: preparación, turnos, tipos de carta, modos de juego y preguntas frecuentes.
- **Modo risa**: empieza con 42 cartas seleccionadas y continúa con el resto del mazo.
- **Ilustraciones** para el sitio y una galería de cartas.
- Licencias declaradas: **MIT** para el código y **CC BY-NC-SA 4.0** para las cartas y el contenido.


## Añadir o modificar cartas

1. Añade o modifica la carta en `src/data/cards.json`, siguiendo la estructura de las cartas existentes.
2. Coloca la imagen completa en `src/assets/cards/full/<slug>.webp` (675 × 900) y la miniatura en `src/assets/cards/thumb/<slug>.webp` (300 × 400).
3. Si quieres que la carta aparezca en la selección inicial del slideshow, añade su `slug` a `src/data/risa-curated.json`. Las demás cartas se añaden automáticamente después.
4. Ejecuta `npm run build` para comprobar y generar el sitio.

El índice calcula las categorías a partir de los datos de las cartas, como `type`, `rarity`, `holo`, `fullArt` y `rare`.

## Configuración

Edita `src/site.json`:

- `repoUrl`: URL del repositorio en GitHub.
- `siteUrl`: URL pública del sitio. Se usa, entre otros lugares, para las imágenes Open Graph.
- `originalGameUrl` y `originalGameLabel`: enlace y nombre del juego original para los créditos.
- `codeLicense` y `contentLicense`: licencias que muestra el sitio.

La URL configurada actualmente es `https://lluisagusti.github.io/keep-calm-casados`.

## Créditos y licencias

- **Juego original**: [Warhammer 40K](https://warhammer40000.com/). Proyecto fan no oficial y sin afiliación.
- **Cartas y contenido**: KEEP CALM CASADOS, bajo **CC BY-NC-SA 4.0**.
- **Código del sitio**: **MIT**.
- **Ilustraciones**: creadas para esta colección con herramientas de generación de imágenes; las versiones Full Art reutilizan ilustraciones de sus cartas base.
- **Tipografías**: Cinzel y Spectral, de Google Fonts, bajo SIL Open Font License.
- **Herramientas**: Node.js y `gh-pages`.

El sitio no usa cookies, rastreadores ni formularios.
