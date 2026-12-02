# Ruleta

Ruleta personalizable de Guillermo García. HTML, CSS y JavaScript sin dependencias.

- Opciones editables, ordenación y mezcla aleatoria.
- Giro animado con selección uniforme mediante Web Crypto.
- Historial, tema claro/oscuro y guardado local.
- Eliminación opcional del ganador y duración configurable.
- Diseño adaptable y respeto a la preferencia de movimiento reducido.

Para usarla en local: `python3 -m http.server 8000` y abrir http://localhost:8000.

GitHub Pages publica la raíz de la rama `main`. No requiere compilación.

## Diseño

Interfaz basada en GGP BD: navegación horizontal, Space Grotesk con fallback, controles compactos, rueda sin marco decorativo, historial en filas y pie de enlaces. Se mantienen los modos claro/oscuro propios y la lógica de selección aleatoria y almacenamiento local.

La cabecera y el favicon utilizan el emblema compartido con GGP BD, basado en el recurso de Icons8 [icons8-rebel-480.png](https://guillermogarcia137.github.io/img/icons8-rebel-480.png). La cabecera adopta el acento del tema; la copia local conserva los bytes de la imagen original.
