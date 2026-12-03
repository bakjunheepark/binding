# Binding

Binding brings together three essays on the typographic grid. Each essay is set on its own variation of one shared grid system, built from HTML and CSS only.

- **01 · [Typography is a Grid](typo.is.grid/)**: Anthony Froshaug, 1967. The title is set as metal sorts, one letter per block.
- **02 · [The Modernist Grid](modernist.grid/)**: Richard Hollis, 2004. Small grid studies drawn with coloured cells.
- **03 · [Unbuilding](unbuilding/)**: Rob Giampietro, 2012. The grid comes apart into dashed, empty boxes.


## System

- **Lines:** the page background is ink, and the gaps between boxes show through as the grid lines.
- **Type and space:** set in `:root` in `common.css`: three text sizes (`--text-s/m/l`), one padding (`--pad`) and one line (`--line`). Other sizes are mostly steps of these.
- **HTML holds only the text:** quotation marks, + boxes and square symbols come from CSS. One image (the *unbuilt* GIF) and one inline SVG (the logo).


## Accessibility

- **Hover and focus:** links respond the same way to a mouse and a keyboard. Each boxes fill red, and TOP top button turns black. Any other link is framed by a red line inside its box.
- **Contrast:** grey text turns dark with `prefers-contrast`.
- **Motion:** the GIF is replaced by a still word with `prefers-reduced-motion`.

## Credits

Designed and coded by Jun Park for [Typography & Interaction](https://typography-interaction-2627.github.io/), Parsons School of Design, 2026. 

Typefaces: Anton, Bebas Neue, Archivo, Noto Sans Symbols 2 and Erode.

Code was written with help from Claude Code for help understand CSS concepts, debug layout issues and review code with the course lessons.
 
