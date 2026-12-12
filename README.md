# Vena · Biblioteca de patología venosa y cirugía vascular

Vena reúne 18 recursos de consulta, escalas, calculadoras y cuestionarios clínicos en español. La portada permite buscar por nombre o recorrer los módulos por categoría.

## Qué encontrarás

| Categoría | Recursos |
| --- | --- |
| [Temas de consulta](index.html#consulta) | Trombosis venosa profunda, aneurismas venosos, vasculitis, capacidad funcional en MET y número de Reynolds. |
| [Calculadoras y escalas](index.html#escalas) | Caprini, Villalta, VCSS, escalas de fragilidad y riesgo de sangrado en anticoagulación. |
| [Técnicas y dispositivos](index.html#tecnicas) | Trombectomía reolítica con AngioJet y stents venosos en el síndrome de May-Thurner. |
| [Heridas y linfedema](index.html#heridas-linfedema) | Diagnóstico diferencial de úlceras, selección de apósitos y recursos para linfedema en España. |
| [Cuestionarios clínicos](index.html#cuestionarios) | Cuestionarios venosos con interpretación y cuestionario de síntomas de varices VVSymQ. |

## Estructura y uso local

- [`index.html`](index.html) contiene el catálogo. Cada módulo tiene su propio `index.html` y los archivos que necesita.
- [`assets/vena.css`](assets/vena.css) contiene la paleta, la tipografía y los componentes compartidos. [`assets/catalogo.css`](assets/catalogo.css) y [`assets/catalogo.js`](assets/catalogo.js) dan estilo y búsqueda a la portada.
- Los 18 módulos comparten la paleta clara y la barra **Volver a Vena**. La portada y la barra usan el mismo degradado. Las tablas anchas se pueden desplazar dentro de su módulo.
- Para probar el sitio, ejecuta `python3 -m http.server 8000` desde la raíz y abre [localhost:8000](http://localhost:8000/).
- Para incorporar un módulo, añade su carpeta y enlázalo desde la categoría correspondiente de la portada.

Los módulos son herramientas de consulta y apoyo clínico. Su uso requiere criterio clínico profesional.
