# Coursera Prototype Toolbar

A drop-in dev toolbar for HTML prototypes. Adds a fixed bottom-left strip with:

- **Home** — back link to your prototype's home page
- **Experiment switcher** — toggles variants (sets a body class + persists in `sessionStorage`)
- **Features list** — overlay listing per-experiment features, with click-to-highlight and click-to-open-modal
- **Trigger events** — flyout of buttons that fire arbitrary callbacks (e.g. "open module complete dialog")

It's vanilla JS + CSS — no build step, no dependencies. Designed for HTML prototypes (the kind you'd serve with `npx serve`).

![Toolbar screenshot — dark pill at the bottom-left of the page with Home, Experiment dropdown, checklist icon, and bolt icon](docs/toolbar.png)

---

## For designers using Claude / AI coding tools

Paste this into your AI tool of choice:

> Add the prototype toolbar from https://github.com/nella-droid/coursera-prototype-toolbar to my project.
> Read the README and `demo/index.html` for the API and example usage.
> I want experiments named **A and B**, a features list for each one based on the design changes,
> and a trigger event called **"\<event name\>"** that calls `<your function>`.

The AI will copy the two files, link them in your HTML, and write the `init({...})` config for you.

---

## Manual install

1. Copy `prototype-toolbar.js` and `prototype-toolbar.css` into your project.
2. Add the fonts (Material Symbols for icons, Source Sans 3 for type) and the toolbar files to your HTML `<head>`:

   ```html
   <link href="https://fonts.googleapis.com/css2?family=Source+Sans+3:wght@400;600&display=swap" rel="stylesheet">
   <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@20..48,400,0,0&display=swap" rel="stylesheet">
   <link rel="stylesheet" href="prototype-toolbar.css">
   ```

3. Before `</body>`:

   ```html
   <script src="prototype-toolbar.js"></script>
   <script>
     PrototypeToolbar.init({
       home: { href: 'index.html', label: 'Home' },
       experiments: [
         { id: 'a', label: 'Experiment A' },
         { id: 'b', label: 'Experiment B' }
       ],
       features: {
         a: {
           sections: [
             { title: 'New stuff', items: [
               { text: 'New banner', hl: '#new-banner' },
               { text: 'Open intro modal', action: 'openIntro' }
             ]}
           ]
         }
       },
       actions: {
         openIntro: function() { /* open your modal */ }
       },
       triggers: [
         { label: 'Module complete', icon: 'school', onClick: function() {} }
       ]
     });
   </script>
   ```

That's it.

---

## Configuration reference

| Key | Type | Description |
|---|---|---|
| `home` | `{ href, label? }` or `null` | Optional Home button. Omit to hide. |
| `experiments` | `[{ id, label }]` | Variants. The first is the default. The toolbar adds `proto-experiment-<id>` to `<body>` so you can scope CSS to a variant. |
| `features` | `{ [expId]: { sections, notice? } }` | Per-experiment feature inventory shown in the checklist overlay. See "Features schema" below. |
| `actions` | `{ [name]: () => boolean? }` | Named callbacks that feature items can call via `action: 'name'`. Return `false` to fall through to highlighting. |
| `triggers` | `[{ label, icon?, onClick, disabled? }]` | Buttons in the bolt flyout. `icon` is a Material Symbols name. |
| `storageKey` | `string` | sessionStorage key for the selected experiment. Default `'proto-experiment'`. |
| `reloadOnExperimentChange` | `boolean` | Whether to `location.reload()` after switching. Default `true`. Set to `false` if your prototype updates reactively from the body class. |
| `onExperimentChange` | `(id) => void` | Optional callback when the user changes experiment. |

### Features schema

```js
features: {
  a: {
    notice: 'Optional yellow banner shown at the top of the overlay',
    sections: [
      {
        title: 'Section heading',
        items: [
          // A simple item that highlights an element on click
          { text: 'New banner', hl: '#new-banner' },

          // Highlight multiple things (comma-separated)
          { text: 'New tab + panel', hl: '.tab[data-id="x"], #panel-x' },

          // Run a callback registered in `actions`
          { text: 'Open intro modal', action: 'openIntro' },

          // Navigate to another page if the element isn't on the current one
          { text: 'Skills tab', hl: '.skills-tab', nav: 'my-learning.html#skills' },

          // Nested children — rendered indented
          {
            text: 'Parent feature',
            hl: '#parent',
            children: [
              { text: 'Sub-feature 1', hl: '#sub1' },
              { text: 'Sub-feature 2 (display only)' }
            ]
          }
        ]
      }
    ]
  }
}
```

---

## API

```js
PrototypeToolbar.init(config);          // mounts the toolbar
PrototypeToolbar.getExperiment();       // returns the current experiment id
PrototypeToolbar.setExperiment(id);     // programmatically switch (reloads by default)
```

The toolbar also dispatches a global event when the experiment changes:

```js
window.addEventListener('experiment-changed', function(e) {
  console.log(e.detail.id); // the new experiment id
});
```

---

## Theming

Override CSS variables on `.proto-toolbar`:

```css
.proto-toolbar {
  --pt-bg: #111;            /* button background */
  --pt-accent: #ff5722;     /* active/selected color */
  --pt-radius-md: 12px;     /* button corners */
  /* …see prototype-toolbar.css for the full list */
}
```

To reposition (e.g. bottom-right):

```css
.proto-toolbar { left: auto; right: 16px; }
.proto-toolbar__features-overlay { left: auto; right: 16px; }
```

---

## Demo

Run the demo locally:

```bash
npx serve .
# open http://localhost:3000/demo/
```

Or just open `demo/index.html` in a browser.

---

## License

MIT
