# RiverFlow

Drop-in vanilla JS browser widgets — no build step, no bundler, no framework. Grab a file, drop it in a `<script>` tag, and it wires itself up.

## Contents

- [Widgets overview](#widgets-overview)
- [Installation](#installation)
- [bar.js — Loading Bar](#barjs--loading-bar)
- [editor.js — Code Editor](#editorjs--code-editor)
- [terminal.js — Terminal / Console](#terminaljs--terminal--console)
- [typing.js — Typing Effect](#typingjs--typing-effect)
- [underwater.js — Atmosphere Effect](#underwaterjs--atmosphere-effect)
- [scroll.js — Smooth Scroll](#scrolljs--smooth-scroll)
- [FAQ](#faq)
- [Changelog](#changelog)
- [Links](#links)

---

## Widgets overview

| Widget | File | What it does |
|---|---|---|
| Loading bar | `bar/bar.js` | Slim progress bar across the top on every page load |
| Code editor | `editor/editor.js` | Syntax-highlighted, editable code block |
| Terminal | `editor/terminal.js` | Read-only log output or an interactive fake shell |
| Typing effect | `effects/typing.js` | Typewriter animation for any element |
| Underwater effect | `effects/underwater.js` | Full-page atmosphere overlay |
| Smooth scroll | `scroll/scroll.js` | Inertia-based smooth scrolling |

For a live example of every module running on one page, open `demo.html` at the project root ([source](https://github.com/RiverFlowPkg/RiverFlow/blob/main/demo.html)).

---

## Installation

No build step, no bundler, no framework — every module works as a plain `<script>` tag. Pick whichever way of getting the files fits your project.

### Option 1 — npm

```
npm install @riverflowpkg/riverflow
```

Files land in `node_modules/@riverflowpkg/riverflow/`. Copy what you need into your public folder, or point a script tag straight at `node_modules` during local dev.

### Option 2 — CDN (unpkg)

```html
<script src="https://unpkg.com/@riverflowpkg/riverflow@1.0.1/bar/bar.js"></script>
```

### Option 3 — CDN (jsDelivr)

```html
<script src="https://cdn.jsdelivr.net/npm/@riverflowpkg/riverflow@1.0.1/bar/bar.js"></script>
```

> **Tip:** Pin a version (`@1.0.1`) in production so a future release can't change behavior under you. Drop the version for "always latest" during prototyping. Check the [npm version history](https://www.npmjs.com/package/@riverflowpkg/riverflow?activeTab=versions) for what's actually live before pinning — see [Changelog](#changelog) below.

### Option 4 — download directly

No installer needed — every module is a single self-contained file. Grab the ones you want straight from the [GitHub repo](https://github.com/RiverFlowPkg/RiverFlow) and drop them in your project.

### Which file goes with which module

| Module | Path | Also needs |
|---|---|---|
| Loading bar | `bar/bar.js` | — |
| Code editor | `editor/editor.js` | `editor/highlight.min.js` (same folder) |
| Terminal | `editor/terminal.js` | — |
| Typing effect | `effects/typing.js` | — |
| Underwater effect | `effects/underwater.js` | — |
| Smooth scroll | `scroll/scroll.js` | `scroll/scroll.css` |

---

## bar.js — Loading Bar

A slim progress bar across the top of the page on every load. Trickles forward during loading, snaps to 100% when ready, then fades out.

### Basic

```html
<script src="bar/bar.js"></script>
<!-- default: solid blue, 3px -->
```

### Custom color

```html
<script>
  window.BarConfig = { color: '#f43f5e' }
</script>
<script src="bar/bar.js"></script>
```

### Gradient

```html
<script>
  window.BarConfig = {
    gradient: 'linear-gradient(to right, #f093fb, #f5576c, #4facfe)'
  }
</script>
<script src="bar/bar.js"></script>
```

> **Order matters.** The `window.BarConfig` script must come *before* `bar.js`.

### Options

| Option | Default | What it does |
|---|---|---|
| `color` | `'#3b82f6'` | Solid bar color |
| `gradient` | `null` | CSS gradient string — overrides `color` |
| `height` | `3` | Bar thickness in px |
| `duration` | `600` | Finish + fade-out speed in ms |

---

## editor.js — Code Editor

Turns any element with `class="editor"` into a code editor with syntax highlighting. Powered by highlight.js — 190+ languages, auto-detected.

> **Requires `highlight.min.js`** in the same `editor/` folder. The script loads it automatically.

### Basic

```html
<div class="editor editor-dark editor-number">
  const hello = () => "world";
</div>
<script src="editor/editor.js"></script>
```

### Force a language

```html
<div class="editor editor-dark" data-lang="python">
def greet(name):
    return f"Hello, {name}"
</div>
```

### Classes

| Class | Default | What it does |
|---|---|---|
| `editor` | — | Required. Activates the editor |
| `editor-dark` | — | Dark theme |
| `editor-light` | — | Light theme |
| `editor-glow` | off | Syntax tokens glow with their own color |
| `editor-write` | on | Editable (default, no need to add) |
| `editor-read` | off | Read-only, shows a badge |
| `editor-number` | off | Line numbers on the left |
| `editor-motion` | off | Animated cursor + typed chars fade in |

### Languages (examples)

`javascript` · `typescript` · `python` · `rust` · `go` · `cpp` · `html` · `css` · `sql` · `php` · `bash` · `json` · +180 more

---

## terminal.js — Terminal / Console

A terminal emulator component. Two modes: plain display for read-only output, and `terminal-interactive` for a real shell where users type commands.

### Log mode (read-only)

```html
<div class="terminal" data-title="output">
  $ npm install
  + Installing packages...
  + Done in 3.2s
  ! 2 vulnerabilities found
  ? Run npm audit fix to resolve
</div>
<script src="editor/terminal.js"></script>
```

### Interactive mode

```html
<div class="terminal terminal-interactive" data-prompt="user@host:~$">
  # Welcome! Type help to see commands.
</div>
<script src="editor/terminal.js"></script>
```

### Options

| Attribute | Default | What it does |
|---|---|---|
| `data-title` | `"bash"` | Title shown in log mode |
| `data-prompt` | `"~$"` | Prompt prefix shown before commands |

### Custom commands

```html
<script>
  window.TerminalCommands = {
    greet(args, print) {
      print(`+ Hello, ${args[0] || 'stranger'}!`);
    },
    date(args, print) {
      print(`> ${new Date().toLocaleString()}`);
    }
  }
</script>
<script src="editor/terminal.js"></script>
```

> **Built-in commands:** `clear` clears the output. `help` lists commands. Arrow Up/Down cycles command history.

---

## typing.js — Typing Effect

Typewriter animation for any element — headings, paragraphs, code, spans.

### Plain

```html
<h1 class="typing">Hello, World.</h1>
<script src="effects/typing.js"></script>
```

### Smooth

```html
<h1 class="typing typing-smooth" data-delay="500">
  Building the future.
</h1>
```

### Classes

| Class | What it does |
|---|---|
| `typing` | Required. Types text with a hard blinking cursor |
| `typing-smooth` | Each character fades in, cursor pulses smoothly |

### Data attributes

| Attribute | Default | What it does |
|---|---|---|
| `data-speed` | `50` | ms between characters. Lower = faster |
| `data-delay` | `0` | ms to wait before starting |

---

## underwater.js — Atmosphere Effect

A deep underwater atmosphere over the whole page — blue tint, drifting caustic light blobs, backdrop blur, and an animated wave distortion.

### Usage

```html
<body class="effect-underwater">
  ...
  <script src="effects/underwater.js"></script>
</body>
```

> **Tip:** Works best on dark backgrounds. All layers are `pointer-events: none` — never blocks clicks.
>
> **No built-in toggle.** The script only checks for `.effect-underwater` once, at load — it doesn't support turning the effect on/off afterward. To make it toggleable (like in `demo.html`), pre-create a hidden anchor element with that class so the script builds its overlay layers once, then show/hide those layers (`#effect-underwater`, `#effect-underwater-blur`, `#effect-underwater-caustics`) yourself.

### What it does

| Layer | Description |
|---|---|
| color tint | Deep blue gradient over the full page |
| caustics | Animated light blobs drifting on canvas, like light through water |
| blur | Subtle `backdrop-filter` blur + saturation boost |
| wave distortion | SVG fractal noise making the tint ripple slowly |
| scroll shift | Caustic blobs shift as you scroll |

---

## scroll.js — Smooth Scroll

Replaces native scroll with smooth inertia-based scrolling. Content glides to a stop instead of snapping instantly.

> **Compatibility note:** `scroll.js` wraps all of `<body>`'s children into a transformed content div. If you're also using `underwater.js` on the same page, load `scroll.js` *first* — otherwise underwater's fixed-position overlay gets trapped inside that transformed wrapper and starts scrolling with the page instead of staying fixed over the viewport. See `demo.html` for a working example of both together.

### Auto-initialize

```html
<body scroll scroll-speed="0.5">
  ...
  <script src="scroll/scroll.js"></script>
</body>
```

### Required CSS

```html
<link rel="stylesheet" href="scroll/scroll.css">
```

### Manual initialize

```html
<script src="scroll/scroll.js"></script>
<script>
  const s = new SimpleScroll({ speed: 0.6, lerp: 0.08 });
</script>
```

### Options

| Option | Default | What it does |
|---|---|---|
| `speed` | `0.5` | How much each wheel tick scrolls. Higher = faster |
| `lerp` | `0.1` | Smoothing. Lower = more glide, higher = snappier |

### Methods

| Method | Description |
|---|---|
| `scrollTo(target, duration)` | Scroll to a Y number or an element. Duration in ms (default 1000) |
| `destroy()` | Removes all listeners and restores normal scrolling |

```js
// scroll to position
window.simpleScroll.scrollTo(800);

// scroll to element
window.simpleScroll.scrollTo(document.querySelector('#about'));

// destroy
window.simpleScroll.destroy();
```

---

## FAQ

**Do I need a build step?**
No. Every module is a plain, self-executing script. Drop it in a `<script>` tag and it wires itself up on load — no bundler, no transpiler, no framework required.

**Can I use more than one module at once?**
Yes — they're independent and don't share state. Include as many `<script>` tags as you need. The one thing to watch is `scroll.js` + `underwater.js` together — see the compatibility note under [scroll.js](#scrolljs--smooth-scroll).

**Does this work with React / Vue / a bundler?**
Not natively — these modules assume a plain HTML page and attach directly to `window` and the DOM. They'll generally still run inside a framework app if loaded the same way (e.g. a `<script>` tag in `index.html`, or appended dynamically in a `useEffect`), but there are no framework-specific bindings.

**Browser support?**
Modern evergreen browsers (Chrome, Firefox, Safari, Edge). No transpilation target is provided, so very old browsers (IE11 and earlier) aren't supported.

**Is there a minified / bundled version?**
Not currently — each file ships as-is. Since these are meant to be dropped in individually rather than bundled together, minification savings are small; run them through your own minifier if you need it.

---

## Changelog

| Version | Notes |
|---|---|
| 1.0.1 | Published to npm as a scoped package (`@riverflowpkg/riverflow`). **Confirmed live on the registry.** |
| 1.0.0 | Initial release — bar, editor, terminal, typing, underwater, scroll modules. |

> A fix for `editor.js` loading `highlight.min.js` from an incorrect relative path (which silently broke syntax highlighting when used from a project's root folder) has been made locally and version-bumped, but **has not yet been confirmed published** to the registry. This section will be updated once a new version is confirmed live via `npm view @riverflowpkg/riverflow versions`.

---

## Links

- [npm package](https://www.npmjs.com/package/@riverflowpkg/riverflow)
- [Repository](https://github.com/RiverFlowPkg/RiverFlow)
- [Docs site](https://RiverFlowPkg.github.io/RiverFlow/)
- [Issues](https://github.com/RiverFlowPkg/RiverFlow/issues)

## License

MIT
