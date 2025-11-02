
# Calculadora de Triángulos

Este paquete contiene dos versiones de la calculadora solicitada:

- `index.html`: versión estándar (HTML + CSS + JS) sin dependencias externas.
- `index-mathjax.html`: versión que usa **MathJax** para renderizar las fórmulas en notación LaTeX.

## Uso
1. Descarga y descomprime el ZIP.
2. Abre el archivo que prefieras en tu navegador (doble clic):
   - **`index.html`** si no tienes conexión a Internet.
   - **`index-mathjax.html`** si deseas las fórmulas con renderizado bonito (requiere Internet para cargar MathJax desde CDN).

## Funcionalidad
- **Áreas**:
  - Equilátero: `A = (l^2 * sqrt(3)) / 4`.
  - Isósceles: combinaciones (h + b), (h + C), (b + C) con confirmación y cálculo intermedio por Pitágoras cuando haga falta.
  - Escaleno: 3 lados (Herón) o base + altura.
- **Alturas**:
  - Rectángulo: `h = sqrt(C^2 - b^2)` a partir de hipotenusa `C` y base `b`.
  - Equilátero: `h = sqrt(l^2 - (l/2)^2) = (sqrt(3)/2) * l`.

## Notas
- La versión con MathJax re-tipografía dinámicamente los resultados llamando a `MathJax.typesetPromise` después de generar el contenido.
- Validaciones incluidas: positividad de entradas, triángulo válido en Herón, condiciones geométricas del isósceles (`C > h`, `C > b/2`) y del rectángulo (`C > b`).

¡Disfruta! 🧮
