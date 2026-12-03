# Samir Sen — Portfolio

The personal site of Samir Sen, R&D AI roboticist and automation engineer. It is a static, build-free site: semantic HTML, CSS custom properties, and plain ES modules. Live 3D robots (Three.js, loaded lazily) sit on top of static posters, so the page still works without WebGL.

## Design: "Bauhaus Kinematics" (v4)

The page treats a robot as a set of Bauhaus primitives. Each skill gets one shape and one colour, and that pairing never changes:

| Skill | Shape | Colour |
|---|---|---|
| Perception | circle ● | red |
| Edge compute | square ■ | blue |
| Actuation | triangle ▲ | yellow |
| Data | half-disc ◖ | ink |

Before you touch the UI, read:

- `design/TASTE.md`: the rules. Reading it is required.
- `design/tokens.css`: every colour, size and duration. Don't hard-code values.
- `docs/superpowers/`: the specs and plans for each version.
- Figma: https://www.figma.com/design/1H3FimcUCNMbv5AZWmbG47 (still shows v3; until it is synced, the repo is the source of truth).

## Structure

```
index.html, styles.css, script.js   Page, styles, theme toggle / details / reveals
lib/                                Small helpers (clock, servo motion)
robots/                             Live robots: lazy lifecycle, stage, cast, models, materials
assets/models/                      .glb robot models
assets/posters/                     .webp fallbacks shown before/without WebGL
design/                             Taste rules, tokens, references, screenshots
tools/                              Poster rendering tools
tests/unit/                         node:test suites
tests/browser/                      In-browser test pages
```

### How the robots work

Each `[data-robot]` element gets its own WebGL stage when it comes close to the viewport, and the stage is freed when the element moves far away. Only one robot is live at a time. A robot falls back to its poster (and gets the `is-failed` class) when:

- reduced motion or Save-Data is on
- WebGL2 is not available
- the model can't load or the context is lost

## Running locally

The site has no build step. Serve the repo root with any static server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Tests

Unit tests (Node 18+):

```bash
node --test tests/unit/
```

Browser tests: serve the repo, then open any `tests/browser/*.test.html`. The page title changes to `PASS n/n` or `FAIL k/n`, and the details for each test are printed on the page.

## Regenerating posters

```bash
python3 tools/poster-server.py . 8001
```

Then open http://127.0.0.1:8001/tools/posters.html. This server runs on your machine only and saves rendered posters into `assets/posters/`.

## Deployment

Each push to `main` deploys the repo root to GitHub Pages through `.github/workflows/deploy-pages.yml`.

## License

See [LICENSE](LICENSE).
