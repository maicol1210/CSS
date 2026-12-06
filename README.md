## Hallazgos: Grid CSS Avanzado

1. **¿Por qué usar `grid-template-areas` hace que el código sea más legible?**
   Porque permite dibujar visualmente la estructura de la página usando nombres semánticos (como `"header"`, `"sidebar"`, `"contenido"` y `"footer"`) en lugar de calcular números de líneas o columnas, facilitando entender cómo se distribuye la interfaz con solo leer el CSS.

2. **¿Qué magia matemática ocurre al combinar `auto-fit` con `minmax()`?**
   `minmax(280px, 1fr)` define que cada columna debe medir mínimo 280px y máximo una fracción igual del espacio sobrante. Al combinarlo con `repeat(auto-fit, ...)`, el navegador calcula automáticamente cuántas columnas de al menos 280px caben en el ancho disponible y estira las tarjetas existentes para llenar todo el espacio sin dejar huecos vacíos ni necesitar Media Queries.

3. **¿Cuál es la regla de oro moderna entre Grid y Flexbox?**
   **Grid** se utiliza para la macro-arquitectura y layouts bidimensionales (controlar filas y columnas al mismo tiempo, como el esqueleto general y la galería), mientras que **Flexbox** se usa para micro-layouts y alineaciones unidimensionales dentro de los componentes (como alinear enlaces en el menú o anclar botones al fondo de una tarjeta).
