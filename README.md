## Hallazgos: Arquitectura Total con Flexbox

### 1. Comportamiento de `min-height: 100vh` y `flex-direction: column` en `.app-layout`
Al asignar `display: flex` y `flex-direction: column` junto con `min-height: 100vh` al contenedor global `.app-layout`, toda la estructura de la página pasa a comportarse como una columna flexible que ocupa como mínimo el 100% de la altura visible de la pantalla. Al combinar esto con la propiedad `flex: 1` en el contenedor central (`.main-wrapper`), dicho bloque absorbe todo el espacio vertical sobrante y empuja automáticamente el `<footer>` hasta el borde inferior de la ventana (patrón *Sticky Footer*), evitando que quede flotando a mitad de pantalla cuando hay poco contenido.

### 2. Ventajas de usar `gap` con Variables CSS frente a márgenes tradicionales (`margin`)
La propiedad `gap` aplica separación exclusivamente **entre** los elementos hijos de un contenedor flexible sin agregar espacios adicionales en los bordes exteriores (primero y último elemento), lo que elimina la necesidad de usar selectores extra como `:last-child` para limpiar márgenes sobrantes. Además, al vincular `gap` con Custom Properties (como `var(--espaciado-medio)` y `var(--espaciado-grande)`), se garantiza un ritmo visual consistente en toda la aplicación y se facilita el mantenimiento desde un único lugar en el `:root`.

### 3. Sinergia entre BEM, Variables CSS y Flexbox en las tarjetas (`.card`)
Estas tres herramientas se complementan para lograr componentes modulares y visualmente uniformes:
* **Metodología BEM:** Define una jerarquía clara e independiente (`.card`, `.card__title`, `.card__description`, `.card__price`) que evita colisiones de estilos con otros bloques de la página.
* **Variables CSS:** Estandarizan los colores, bordes y espaciados internos para mantener coherencia visual entre las tarjetas base y sus modificadores (`.card--destacada`).
* **Flexbox:** Al configurar `.card` con `display: flex`, `flex-direction: column` y `height: 100%`, junto con `flex-grow: 1` en `.card__description`, la descripción actúa como un resorte que absorbe la diferencia de altura del texto, logrando que todos los botones de acción (`.btn--comprar`) queden perfectamente alineados en la base inferior de cada tarjeta.
