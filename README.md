# Propuesta ARGOS en LaTeX

Proyecto LaTeX independiente que reproduce
`Propuesta_ARGOS_scanCONTROL_Sentea_Kria_2026_6FBG_32FBG.pdf`.

## Estructura

- `main.tex`: documento principal editable.
- `assets/`: figuras utilizadas por la propuesta.
- `.vscode/settings.json`: compilación y previsualización mediante LaTeX Workshop.
- `.gitignore`: exclusión de archivos auxiliares y del PDF generado.

## Compilación

```powershell
latexmk -pdf -synctex=1 main.tex
```

Al abrir la carpeta con `code .`, LaTeX Workshop compila al guardar. Desde
`main.tex`, `Ctrl+Alt+V` abre la previsualización del PDF para disponer el código
y el documento lado a lado.
