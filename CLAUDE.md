# Compra y recetas — reglas del proyecto

App personal (un solo usuario) de lista de la compra, despensa y recetas. Todo en español.

## Regla principal
Solo se proponen recetas en las que el usuario tiene **todos** los ingredientes en casa,
**sin contar los básicos** (sal, aceites, agua, vinagre, azúcar y especias secas; editables en Ajustes).
Los ingredientes marcados con `?` en el recetario son opcionales (decoración) y no bloquean la receta.

## Estructura
- `index.html`: toda la app (HTML, CSS y JS sin frameworks). Datos en `localStorage` (clave `compraRecetas`).
- Recetario: constante `R` dentro de `index.html`, una receta por línea:
  `Nombre|Tipo|Minutos|ingrediente1,ingrediente2?,...|paso1;paso2;...`
- Catálogo de ingredientes por sección: constante `CAT`. Todo ingrediente de una receta debe existir en `CAT`.
- `sw.js` + `manifest.webmanifest`: PWA instalable y uso sin conexión. Al cambiar ficheros, subir la versión de la caché en `sw.js`.

## Convenciones
- Móvil primero, botones de al menos 44 px, modo claro y oscuro.
- Cualquier texto que venga del usuario se escapa (`esc()`) o se pone con `textContent`.
- Ingredientes en minúscula, singular/plural normalizado con `norm()` y `canon()`.
- Comprobar antes de entregar: todos los ingredientes del recetario existen en `CAT`, y el JS pasa `node --check`.
