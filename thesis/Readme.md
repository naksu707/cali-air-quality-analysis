# Plantilla de trabajo de grado — Maestría en Tecnologías de la Información para la Analítica de Datos

Universidad de San Buenaventura, Cali. Plantilla en LaTeX pensada para usarse en [Overleaf](https://www.overleaf.com).

## Uso en Overleaf

1. Comprima la carpeta de la plantilla en un archivo `.zip`.
2. En Overleaf: **New Project → Upload Project** y suba el `.zip`.
3. Abra **Menú → Settings → Compiler** y elija **XeLaTeX**. Este paso es obligatorio: con pdfLaTeX (el compilador por defecto) aparece el error `The fontspec package requires either XeTeX or LuaTeX`.
4. Verifique que **Main document** sea `main.tex`.

Overleaf ejecuta Biber automáticamente para las referencias.

## Qué debe editar

| Archivo o carpeta | Contenido |
|---|---|
| `parametros.tex` | Título, autores, asesor, programa, año. Escriba cada valor en una sola línea. |
| `sections/*.tex` | El texto de cada capítulo (un archivo por sección). |
| `bibs/sample.bib` | Las referencias en formato BibLaTeX. Borre los tres ejemplos y sus citas en `sections/introduction.tex`. |
| `images/` | Las figuras. Se incluyen con `\includegraphics{nombre}`, sin escribir `images/`. |
| `templatepages/paginadedicatoria.tex` | Dedicatoria y agradecimientos. |

Secciones del documento y su archivo:

| Sección | Archivo |
|---|---|
| Resumen / Abstract | `resumen.tex`, `abstract.tex` |
| I. Introducción | `introduction.tex` |
| II. Planteamiento del problema | `plante.tex` |
| III. Justificación | `justificacion.tex` |
| IV. Objetivos | `objetivos.tex`, `objetivo_general.tex`, `objetivos_especificos.tex` |
| V. Hipótesis | `hipotesis.tex`, `hipotesis_trabajo.tex`, `hipotesis_nula.tex`, `hipotesis_alterna.tex` |
| VI. Marco teórico | `marco_teorico.tex` |
| VII. Metodología | `metodologia.tex` |
| VIII. Resultados | `resultados.tex` |
| IX. Discusión | `discusion.tex` |
| X. Conclusiones | `conclusiones.tex` |
| XI. Trabajos futuros | `trabajos_futuros.tex` |
| Recomendaciones (opcional) | `recomendaciones.tex`. Descomente la sección en `main.tex`. |

No es necesario modificar `main.tex` ni las carpetas `template/`, `templatepages/`, `templatetables/` y `templatefigures/`.

## Código fuente con minted (opcional)

Para incluir código con resaltado de sintaxis, descomente `\usepackage{minted}` en `template/packages.tex`. En Overleaf funciona sin más cambios. Para compilar en su computador necesita Python, Pygments (`pip install Pygments`) y agregar `-shell-escape` al comando de compilación.

## Compilación en su computador (opcional)

Requiere una distribución de LaTeX con XeLaTeX y Biber: [MiKTeX](https://miktex.org/download) o [TeX Live](https://tug.org/texlive/) en Windows, [MacTeX](https://tug.org/mactex/) en macOS, TeX Live en Linux.

Con latexmk (requiere Perl en Windows):

    latexmk -xelatex -synctex=1 main.tex     # compilar
    latexmk -c                               # borrar archivos auxiliares

Con make:

    make            # compila y borra los archivos auxiliares
    make clean      # borra los archivos auxiliares, conserva el PDF
    make distclean  # borra también el PDF

Sin herramientas adicionales:

    xelatex main.tex
    biber main
    xelatex main.tex
    xelatex main.tex

En TeXstudio: **Opciones → Configurar TeXstudio → Compilar**, compilador por defecto **Latexmk** y herramienta bibliográfica **Biber**; en **Órdenes**, Latexmk: `latexmk -xelatex -silent -synctex=1 %`.

## Problemas frecuentes

- **`The fontspec package requires either XeTeX or LuaTeX`**: el compilador no es XeLaTeX (ver paso 3 de Overleaf).
- **Error de fontspec relacionado con matemáticas**: en `main.tex` cambie `\usepackage[no-math]{fontspec}` por `\usepackage{fontspec}`.
- **Las citas aparecen como `[?]` o las referencias no salen**: compile de nuevo. En Overleaf use **Recompile → Recompile from scratch**.
- **Fuente**: se usa Times New Roman si está instalada; si no, TeX Gyre Termes, que es equivalente.
