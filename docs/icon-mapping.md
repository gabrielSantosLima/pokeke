# Application icon mapping

Status: implemented. Application controls use Material Symbols Outlined; game
content keeps its emoji. The font is bundled in `assets/fonts/`.

Scope: application chrome (controls, navigation and settings). Game content keeps
its emoji. The icon set is **Material Symbols Outlined**, used through
ligatures:

```html
<span class="material-symbols-outlined" aria-hidden="true">close</span>
```

The visible icon must be decorative; the button keeps its `title` and
`aria-label`.

## 1. Top bar controls

| Control | Current | Location | Material Symbol | Notes |
| --- | --- | --- | --- | --- |
| Table pace | 🐢 / ⏱ / ⚡ | `index.html` speed button; `src/main.js` `refreshSpeedButton()`; `src/speed.js` | `hourglass_bottom` / `schedule` / `bolt` | Icon comes from the speed preset; keep label text. |
| Sound on | 🔊 | `index.html`; `src/main.js` `refreshSoundButton()` | `volume_up` | |
| Sound muted | 🔇 | `src/main.js` `refreshSoundButton()` | `volume_off` | |
| Updates | ⬆️ | `index.html` | `system_update_alt` | Alternative: `update`. |
| Fullscreen enter | ⛶ | `index.html`; `src/main.js` `updateFullscreenButton()` | `fullscreen` | |
| Fullscreen exit | 🗗 | `src/main.js` `updateFullscreenButton()` | `fullscreen_exit` | |
| Theme | 🎨 | `index.html` | `palette` | |
| How to play | ? | `index.html` | `help_outline` | Text glyph before the change, not emoji. |
| New game | ↻ | `index.html` | `restart_alt` | Text glyph before the change, not emoji. |

## 2. Navigation and modal controls

| Control | Current | Location | Material Symbol |
| --- | --- | --- | --- |
| Close start menu | ✕ | `index.html` `#start-close` | `close` |
| Close lobby | ✕ | `index.html` `#lobby-close` | `close` |
| Close reconnect | ✕ | `index.html` `#reconnect-close` | `close` |
| Close tutorial | ✕ | `index.html` `#tutorial-close` | `close` |
| Close end screen | ✕ | `index.html` `#end-close` | `close` |
| Close error | ✕ | `index.html` `#error-close` | `close` |
| Close updates | ✕ | `index.html` `#update-close` | `close` |
| Close theme picker | ✕ | `index.html` `#theme-close` | `close` |
| Close power draft | ✕ | `index.html` `#power-draft-close` | `close` |
| Close power card | ✕ | `index.html` `#power-use-close` | `close` |
| Close market | ✕ | `index.html` `#market-close` | `close` |
| Close reactions | ✕ | `src/ui.js` `buildReactionPicker()` | `close` |
| Previous variant | ‹ | `index.html` `#variant-prev` | `chevron_left` |
| Next variant | › | `index.html` `#variant-next` | `chevron_right` |

## 3. Feature entry points and settings

| Control | Current | Location | Material Symbol | Notes |
| --- | --- | --- | --- | --- |
| Open reactions | 😀 | `index.html` `#reaction-btn` | `add_reaction` | The reaction contents stay emoji. |
| Market | 🛒 | `index.html` `#market-btn`; `src/ui.js` render | `storefront` | Market item icons stay as game content. |
| Variant tutorial | 📖 | `index.html` `#variant-tutorial-link` | `menu_book` | |
| Pace: Calm | 🐢 | `index.html` speed settings (solo and host) | `hourglass_bottom` | Keep the "Calma" label. |
| Pace: Normal | ⏱ | `index.html` speed settings (solo and host) | `schedule` | Keep the "Normal" label. |
| Pace: Fast | ⚡ | `index.html` speed settings (solo and host) | `bolt` | Keep the "Rápida" label. |

## 4. Text that references an application icon

`src/tutorial.js` said "Use o botão 😀 na barra de ações...". The copy now
refers to the reaction button without quoting the emoji.

## 5. Explicitly out of scope (game content, keep emoji)

- Card suits and ranks: `♠ ♥ ♦ ♣`, joker `★` (`src/cards.js`, `src/ui.js`,
  `styles/main.css` card back).
- Player avatars: `🦊 🐻 🦉 ...`, human `🧑`, bot `🤖` (`src/ai.js`,
  `src/main.js`, `src/ui.js`).
- Reaction emojis and reaction phrases (`src/reactions.js`, tutorial preview).
- Power cards and market items: `👁️ 🔮 🪞 🧠 👻 🤝 🃏 🔄 🛒`
  (`src/variants.js`, `src/variant-tutorials.js`, draft, power and market
  rendering in `src/main.js` and `src/ui.js`).
- Brand marks: `♠` logo, felt logo and modal brands; favicon; native app icon
  (`build/icon.png` / `build/icon.ico`). These are brand assets, not UI icons.

## 6. Decisions

1. **Variant icons** (`src/variants.js`: `♠ 🔮 🛒 🃏 👁️ 🔄 🪞 🧠 👻 🤝`) stay as
   emoji. They identify game modes and are game content.

2. **Market entry icon**: the button uses `storefront`; market item icons stay
   as `🛒`.
3. **Speed icons**: use `hourglass_bottom` / `schedule` / `bolt`.
4. **Font delivery**: bundle `Material Symbols Outlined` with the app instead of
   loading it from the network, so icons work offline.
5. **Icon sizing**: calibrate each context visually during implementation
   instead of keeping the current glyph-oriented font sizes
   (`icon-btn` 16px, `modal-close` 12px, `reaction-btn` 15px, `reaction-close`
   11px, carousel 18px, `speed-icon` 13px).
