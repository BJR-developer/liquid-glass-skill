---
name: liquid-glass
description: Build Apple-style "liquid glass" UI on the web with the MIT-licensed Liquid Glass library by millkivey (duskyr.com/glass) - real refraction, a water-like drop on tabs, glass buttons, menus, switches, sliders, video scrubbers and glass letters, all from one data-glass attribute. Use when the user asks for liquid glass, glassmorphism, frosted or refractive glass, an iOS 26 / visionOS style tab bar, glass buttons or menus, or glass over a photo or video in HTML, React or Vue.
---

# Liquid Glass for the web

A skill for the open-source library **Liquid Glass** by **millkivey** (Duskyr).
Demo: https://duskyr.com/glass/ · Code: https://github.com/millkivey/liquid-glass · MIT License.
This skill only explains how to use the library. It contains none of its code.

The library bends the page behind an element with Snell's law (clear middle, refracting rim), instead of a blurred rectangle. Mark an element with `data-glass` and it becomes glass; remove the attribute and it is exactly what it was. No dependencies.

## 1. Install (pick one)

**Plain HTML (CDN script tag)** - puts everything on `window.LiquidGlass` and turns on every `data-glass` element automatically:

```html
<script src="https://cdn.jsdelivr.net/gh/millkivey/liquid-glass@1/dist/liquid-glass.min.js"></script>
```

**npm / bundler** - the package installs from GitHub, the import name is `@millkivey/liquid-glass`:

```bash
npm install millkivey/liquid-glass
```

```js
import { glass, auto } from '@millkivey/liquid-glass';

auto();                                  // everything marked with data-glass, now and later
glass('.card', { blur: 6, depth: 40 });  // or one element at a time
```

**React** - a small wrapper component:

```jsx
import { useEffect, useRef } from 'react';
import { glass } from '@millkivey/liquid-glass';

export function Glass({ as: Tag = 'div', type = 'panel', options, ...rest }) {
  const ref = useRef(null);
  useEffect(() => {
    const el = ref.current;
    glass(el, { type, ...options });
    return () => glass.remove(el);
  }, [type]);
  useEffect(() => { glass(ref.current, options); }, [options]);
  return <Tag ref={ref} {...rest} />;
}

// <Glass as="nav" type="tabs" className="bar">…</Glass>
```

Keep `options` stable (`useMemo` or a constant) so the second effect does not run on every render.

**Vue** - a directive:

```js
import { glass } from '@millkivey/liquid-glass';

app.directive('glass', {
  mounted: (el, { arg = 'panel', value }) => glass(el, { type: arg, ...value }),
  updated: (el, { value }) => glass(el, value),
  unmounted: (el) => glass.remove(el),
});

// <nav v-glass:tabs class="bar">…</nav>
// <div v-glass="{ blur: 8 }">…</div>
```

## 2. ALWAYS set data-glass-source (Safari and Firefox)

Chromium (Chrome, Edge) bends the live page behind the glass. **Safari and Firefox cannot** do that yet. Without a source they only show frosted glass. So, every time you build glass UI, name the background picture once on a parent:

```html
<body data-glass-source="#wallpaper">
  <img id="wallpaper" src="bg.jpg" alt="">
  …
</body>
```

- Point it at an `<img>`, `<video>` or `<canvas>` (CSS selector, or `video` for the video inside the element). Over a photo or video a WebGL shader draws the glass, which is fast even on phones.
- Any other background is copied and the copy is bent, which is slower.
- Cross-site images need CORS **and** the `crossorigin` attribute on the `<img>`, otherwise they are copied too. Glass letters (`text`) need a same-origin or CORS image.
- Chrome on Android also uses the shader for named photos and video, for speed.

## 3. The data-glass types

| `data-glass` | Put it on | Result |
| --- | --- | --- |
| `panel` or empty | any element | A pane of glass behind the content |
| `tabs` | a row or column of links, buttons or radio labels | Glass bar with a drop on the selected item, drag or tap to move it |
| `button` | a button or link | Grows under the finger and lightens; a coloured button keeps its colour |
| `menu` | a box with a button, then the thing it opens | The button melts into a menu and back |
| `clear` | anything floating over photos or video | Colourless glass, only the bent picture |
| `switch` | a `<label>` with a checkbox | Switch with a drop for a knob |
| `slider` | an element with a range input | Glass slider |
| `scrubber` | an element with a range input | Video seek bar, grab anywhere |
| `text` | a heading | Glass letters that burst into drops when touched (needs a source image) |

The real links, checkboxes and range inputs stay underneath, so keyboard, forms and screen readers keep working. Size, corners, colours and links are read from the page's own CSS.

The selected tab is found from `aria-selected`, `aria-current`, `data-state="active"`, a checked radio, or a class like `active`, so routers and headless UI kits work as they are.

## 4. Ready-made patterns

**Tab bar**

```html
<nav class="bar" data-glass="tabs">
  <a href="#home" class="active">Home</a>
  <a href="#chats">Chats</a>
  <a href="#photos">Photos</a>
</nav>
```

**Button that becomes a menu** (button first, then the list)

```html
<div class="more" data-glass="menu">
  <button aria-label="More">⋯</button>
  <div>
    <button>Share</button>
    <button>Copy link</button>
    <a href="/help">Help</a>
  </div>
</div>
```

**Video player controls**

```html
<div class="player" data-glass-source="video">
  <video src="film.mp4"></video>
  <button data-glass="clear" aria-label="Pause">…</button>
  <div data-glass="scrubber"><input type="range" aria-label="Seek"></div>
</div>
```

**Glass headline over a photo**

```html
<img id="photo" src="photo.jpg" alt="">
<h1 data-glass="text" data-glass-source="#photo">Hello</h1>
```

## 5. Styling with CSS variables

Style with normal CSS (`background` becomes the tint, `border-radius` the shape) plus `--glass-*` variables:

```css
.bar {
  background: #fff;          /* tint, thinned to half */
  border-radius: 33px;
  --glass-bezel: 30;         /* wider curved edge */
  --glass-depth: 40;         /* thicker glass bends more */
  --glass-blur: 4;           /* a little frost */
  --glass-drop-zoom: 1.2;    /* drop magnifies more */
  --glass-accent: #2f74e6;   /* selected tab */
}
```

Main variables (pane defaults): `--glass-bezel` 21 · `--glass-depth` 24 · `--glass-gap` 10 · `--glass-ior` 1.5 (1.33 water, 2.4 diamond) · `--glass-profile` `soft` (`round`, `soft`, `drop`, `lip`, `dome`, `bowl`, `ring`) · `--glass-blur` 1 (0 = perfectly clear) · `--glass-saturate` 1.5 · `--glass-contrast` 1 (below 1 helps text stay readable) · `--glass-bright` 1 · `--glass-rainbow` 0 · `--glass-zoom` 1 · `--glass-scale` 1 · `--glass-light` 0 (degrees) · `--glass-shine` 0.2 · `--glass-back` 1 · `--glass-side` 0 · `--glass-rim` 1 · `--glass-glow` 0 · `--glass-shade` 0.08 · `--glass-amount` 1 (0 = no glass, cheap to animate).

The drop (tabs, switches, sliders) has the same under `--glass-drop-…`, plus: `zoom` 1.13, `rainbow` 1.1, `rush` 2.4, `glint` 0, `grow` 0.16, `wide` 1.33, `speed` 16.6 (10 slow, 30 snappy), `stretch` 1 (0 stone, 1 water), `smear` 1, `veil` 1, `frost` 1. `--glass-drop-kind: loupe` gives a lens-style drop (made after Kyant's AndroidLiquidGlass, Apache-2.0).

Colours: `--glass-tint`, `--glass-tone` (`light`/`dark`), `--glass-accent`, `--glass-pill`, `--glass-track`, `--glass-solid` (shown to users who ask for less transparency).

Tip: tune the knobs at https://duskyr.com/glass/#settings and copy the numbers.

## 6. JavaScript API

Options are the variable names without the prefix. With the script tag use `window.LiquidGlass`.

```js
const bar = glass('.bar', { type: 'tabs', blur: 4, drop: { zoom: 1.2 } });
bar.select(2);
bar.set({ depth: 40 });
bar.el.addEventListener('glass:change', (e) => console.log(e.detail.index, e.detail.item));
bar.destroy();                       // back to the original element

glass.get(el);                       // controller of a data-glass element
glass.remove(el);

const menu = glass.get(document.querySelector('.more'));
menu.open(); menu.close(); menu.toggle(); menu.opened;   // events glass:open / glass:close
// preventDefault() on an item's click keeps the menu open

const key = glass.get(document.querySelector('.player button'));
key.hide(); key.show();              // events glass:hidden / glass:shown (panes, buttons, tabs too)

const h1 = glass.get(document.querySelector('h1'));
h1.splash(x, y); h1.gather(); await h1.ahead(img);   // letters: burst, regroup, preload next image

LiquidGlass.config.sound = 0.6;      // water sounds, 0 = off (default). Give users a mute button.
```

## 7. Design rules when using it

- Glass needs something to bend: put it over a photo, gradient, video or busy content, not a flat colour.
- Always add `data-glass-source` pointing at the background image or video, or Safari and Firefox users only get frost.
- Keep text on glass readable: raise `--glass-blur` or lower `--glass-contrast` when there is text behind.
- Use `clear` over photos and video, `panel` for cards, `tabs` for nav bars, `button` for actions.
- Don't stack many large glass panes over a copied (non-image) background on mobile; it is slower.
- Reduced-motion, reduced-transparency and high-contrast settings are handled by the library; don't override them.
- Not affiliated with Apple. Don't use the Duskyr name or logo; they are not part of the license.

## Credit and license

Liquid Glass © 2026 millkivey, MIT License - https://github.com/millkivey/liquid-glass. The loupe part is based on AndroidLiquidGlass by Kyant (Apache-2.0). Keep these notices when you ship the library. See `LICENSE` and `NOTICE` in this skill's repository.
