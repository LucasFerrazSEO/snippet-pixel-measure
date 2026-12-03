[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# snippet-pixel-measure

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`snippet-pixel-measure` es una herramienta de línea de comandos gratuita y
de código abierto que estima el ancho en píxeles de un título y de una meta
description, porque Google corta los snippets por píxeles renderizados, no
por cantidad de caracteres. Un título lleno de "W" mayúsculas se desborda
mucho antes de los 60 caracteres; un título de letras estrechas cabe mucho
más allá. Se ejecuta localmente y usa solo la biblioteca estándar de
Python.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Herramienta de línea de comandos que estima el ancho en píxeles del título y de la meta description |
| Para quién es | Profesionales de SEO y editores de contenido que escriben títulos y meta descriptions |
| Problema que resuelve | Google corta los snippets por píxeles renderizados, así que un título dentro del límite de caracteres ya puede cortarse |
| Qué verifica | Ancho del título (Arial 20px), ancho de la meta description (Arial 14px), proporción del límite de escritorio o móvil, riesgo de corte |
| Entrada | Texto del título (`--titulo`) y de la meta description (`--meta`), con `--mobile` opcional |
| Salida | Informe en la terminal con caracteres, píxeles estimados, porcentaje del límite y veredicto |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente, sin dependencias externas |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | Snippets de los resultados de búsqueda de Google |
| Limitaciones | Una estimación con métricas de Arial y fuente y tamaño supuestos, no el píxel exacto en que Google corta |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Versión en línea | [Simulador de snippet do Google](https://lucasferrazseo.com/ferramentas/simulador-de-snippet-do-google/) |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

La regla del "título de 55 a 60 caracteres como máximo" es una aproximación
burda. Dos frases con la misma cantidad de caracteres pueden ocupar anchos
muy distintos en pantalla, según las letras que usen.
`snippet-pixel-measure` estima el espacio real que ocuparía el texto, para
que sepas si un título que está "técnicamente dentro del límite de
caracteres" en la práctica ya se está cortando.

La estimación suma el ancho de avance de cada carácter en Arial y lo escala
según el tamaño de fuente de cada elemento del snippet: 20px para el título
y 14px para la meta description. Los anchos vienen de las métricas públicas
de Helvetica (Adobe Core 14 AFM, en unidades de 1/1000 em), con las que
Arial coincide carácter por carácter.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar, sin dependencias externas.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/snippet-pixel-measure.git
cd snippet-pixel-measure
```

## Uso

La herramienta imprime su informe en portugués de Brasil.

**1. Mide un título.**

```bash
python snippet_pixel_measure.py --titulo "Consultoria de SEO em Belo Horizonte com Especialista em GEO e IA"
```

**2. Mide una meta description.**

```bash
python snippet_pixel_measure.py --meta "Agência de SEO em BH com mais de 19 anos de experiência ajudando empresas a aparecerem no Google e nas IAs."
```

**3. Mide ambos a la vez.**

```bash
python snippet_pixel_measure.py --titulo "Consultoria de SEO em Belo Horizonte com Especialista em GEO e IA" --meta "Agência de SEO em BH com mais de 19 anos de experiência ajudando empresas a aparecerem no Google e nas IAs."
```

Salida real de ejemplo:

```
=== snippet-pixel-measure (desktop) ===

Título: 65 caracteres | ~627px em Arial 20px de ~600px (104%) | PROVAVELMENTE CORTA
Meta description: 107 caracteres | ~734px em Arial 14px de ~920px (80%) | dentro do limite

(Estimativa por métricas do Arial; ver Limitações no README antes de tratar como valor exato.)
```

**4. Usa los límites de celular**, que suelen ser más estrechos que los de
escritorio:

```bash
python snippet_pixel_measure.py --titulo "..." --meta "..." --mobile
```

## Preguntas frecuentes

**¿snippet-pixel-measure es realmente gratuito?**
Sí. Es de código abierto bajo la licencia MIT.

**¿Es la medición exacta que usa Google?**
No, y ninguna herramienta pública tiene acceso a ella (ver Limitaciones más
abajo). Usa las métricas de Arial en los tamaños de fuente que Google suele
renderizar, así que queda cerca del ancho del navegador, pero no predice el
corte exacto píxel a píxel.

**¿Dónde puedo confirmar visualmente el corte real?**
En el resultado de búsqueda real renderizado. La herramienta es un punto de
control rápido antes de publicar y no reemplaza mirar la SERP real.

## Limitaciones

Lee esto antes de usar la herramienta.

- **La fuente y el tamaño son una suposición.** La herramienta supone que
  Google renderiza el título en Arial 20px y la meta description en Arial
  14px. Google puede cambiar la fuente, el tamaño y el diseño sin aviso, y
  el renderizado varía según el dispositivo, el idioma y el navegador.
- **Métricas, no renderizado.** Los anchos vienen de la tabla AFM pública
  de Helvetica, con la que Arial coincide. La herramienta ignora el kerning
  y el redondeo de subpíxeles del navegador. Las letras acentuadas del
  portugués de Brasil se miden como su letra base, excepto la "i"
  acentuada, que es más ancha en Arial.
- **Los caracteres fuera de la tabla** (flechas, emoji, alfabetos no
  latinos) reciben un ancho de respaldo (1 em para símbolos, 0.556 em para
  el resto), porque el navegador los dibuja con otra fuente. Los resultados
  para ellos son más aproximados.
- **Comprobado con mediciones reales.** El 2026-10-05 se midieron cuatro
  títulos y meta descriptions en portugués de Brasil con `measureText` de
  canvas en Arial. La herramienta quedó dentro del 3% en los cuatro (el
  archivo de pruebas usa esa tolerancia). Es una muestra pequeña, no una
  garantía para cualquier texto.
- **Los límites son aproximaciones.** ~600px para títulos en escritorio y
  ~920px para meta descriptions en escritorio (680px en celular) son
  valores muy citados por las herramientas de simulación de SERP, no
  valores documentados por Google.

Trata el resultado como una estimación cercana al ancho del navegador, útil
para decidir si un título o una descripción corre el riesgo de cortarse, no
como el píxel exacto donde cae el corte. Ejecuta las pruebas con
`python -m unittest test_snippet_pixel_measure`.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é title tag?](https://lucasferrazseo.com/glossario/title-tag/) (entrada del glosario de Lucas Ferraz SEO): qué es la title tag, su límite en píxeles y en qué se diferencia del H1.
- [O que é meta description?](https://lucasferrazseo.com/glossario/meta-description/) (entrada del glosario de Lucas Ferraz SEO): qué es la meta description y cuánto texto cabe antes del corte.
- [Simulador de snippet do Google](https://lucasferrazseo.com/ferramentas/simulador-de-snippet-do-google/) (herramienta en línea gratuita de Lucas Ferraz SEO): muestra el título y la meta description en computadora y en celular, en el navegador, con el título medido en píxeles.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [serp-dominant-type](https://github.com/LucasFerrazSEO/serp-dominant-type): CLI que propone el tipo de página dominante en el top 10 de una búsqueda.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que revisa la jerarquía de encabezados: H1 único, sin niveles saltados, sin encabezados vacíos.
- [og-image-check](https://github.com/LucasFerrazSEO/og-image-check): CLI que comprueba si la og:image de una URL existe e informa sus dimensiones reales.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI de densidad de palabras clave y n-gramas más frecuentes, ajustada al portugués de Brasil.
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI que convierte una URL en el markdown limpio que un crawler de IA lee sin JavaScript.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/snippet-pixel-measure/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Ver [LICENSE](LICENSE).
