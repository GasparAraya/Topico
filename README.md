# Topico

Repositorio del informe y la presentación de la Evaluación N° 2 de Tópicos Emergentes en Ingeniería de Software.

## Informe

- `main.tex`: fuente del informe.
- `main.pdf`: versión compilada (20 páginas).
- `Fotos/uda.png`: logo institucional usado en la portada.
- `imagenes/plataforma/`: capturas originales de la sesión.
- `imagenes/plataforma/reporte/`: capturas optimizadas para el informe.

Compilación:

```bash
tectonic -X compile main.tex
```

## Presentación

- `slides/`: proyecto Slidev.
- `slides/slides.md`: contenido y notas del presentador.
- `slides/styles/index.css`: estilos del deck.
- `slides/slides-export.pdf`: presentación exportada.
- `slides/slides-export.pptx`: presentación exportada con notas.
- `slides/slides-export-notes.pdf`: notas del presentador.

Para trabajar en el deck:

```bash
cd slides
npm install
npm run dev
```

Exportar:

```bash
npx slidev export --output slides-export.pdf
npx slidev export --format pptx --output slides-export.pptx
npx slidev export-notes --output slides-export-notes.pdf
```

## Fuentes

- `docs/`: enunciado, descripción de tareas, métrica y formulario SUS.
- `material_clases/`: material de clases usado para el marco teórico.
