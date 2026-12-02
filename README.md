# Field notes

Practical guides from building software, mostly with coding agents.

Live at **https://paullanza.github.io/field-notes/**

## Layout

Each note is a self-contained page in its own folder, served at `/field-notes/<folder>/`.

```text
field-notes/
├── index.html        # landing page: the list of notes
├── <note>/
│   └── index.html    # one note
└── .nojekyll         # serve files as-is, no Jekyll build
```

## Adding a note

1. Create `<note>/index.html` as a complete HTML page (doctype, charset and viewport metas, its own styles).
2. Add an entry for it to the list in `index.html`.
3. Commit and push to `main`. GitHub Pages deploys it within a minute or two.
