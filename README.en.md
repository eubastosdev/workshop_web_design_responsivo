[Português](README.md) · **English**

# Responsive Web Design Workshop

The home page of a fictional news site, used to practice responsive design: the menu and text size change with the screen width. The page is in Portuguese.

The base project is by **Sérgio Lopes** (Caelum). The adaptations for different screens are my part of the exercise and live in `css/exercicios.css` and `js/menu.js`.

## What was implemented

| Width | Behavior |
| --- | --- |
| Up to 600 px | Side menu that slides in when you tap **Abre Menu** (Open Menu) |
| Above 600 px | Menu in the top bar |
| From 600 px | Larger text (18 px base) |
| From 1000 px | Even larger text (20 px base) |

While the side menu is open, the rest of the page is dimmed.

The CSS also plans for one, two or three columns depending on the width, but a `.secao` rule at the end of `css/exercicios.css` overrides it, so the page currently always shows three columns.

## Tech stack

HTML5 · CSS3 (media queries, relative units and transitions) · JavaScript

## Getting started

There is nothing to install. Clone the repository, open `index.html` in your browser and resize the window:

```bash
git clone https://github.com/eubastosdev/workshop_web_design_responsivo.git
```

The news links are placeholders and do not lead to real pages.

## Project structure

```text
index.html             News site page
css/estilo.css         Workshop base styles
css/exercicios.css     Responsive rules (exercises)
js/menu.js             Opens and closes the side menu
img/                   Photos, logo and icons
```

## What I practiced

- Breakpoints with `min-width` and `max-width`
- Widths in percentages and sizes in `em`
- A side menu with `position: fixed` and `transition`
- Changing state with a class on the `<html>` element

## Next steps

- [ ] Remove the fixed width from the last `.secao` rule so the columns adapt again
- [ ] Add the `viewport` meta tag; without it, real phones show a shrunken desktop version
- [ ] Load `js/menu.js` only once (the call in the `<head>` raises a console error)
- [ ] Replace the floats with CSS Grid

## Credits

Base project by **Sérgio Lopes**, from Caelum.

## Exercises by

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
