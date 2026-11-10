# How a site is organised

```
my-game-site/
├─ site.json                  title, tagline, languages, navigation, image folders, dev port
├─ _builder/
│  ├─ build.py                builds the whole site into the repository root
│  ├─ dev.py                  builds, then serves it at http://127.0.0.1:<dev_port>
│  ├─ pages/                  one Python file per page or group of pages
│  └─ images/
│     ├─ originals/           key art, scenes, action shots, transparent cut-outs
│     ├─ characters/          portraits and full bodies on plain backgrounds
│     ├─ sheets/<group>/      concept sheets, one folder per Concept Art group
│     ├─ inbox/               new versions waiting for review      (not published)
│     └─ archive/             replaced versions                     (not published)
├─ assets/                    built images (WebP) and CSS          (published)
├─ index.html, game/, de/…    built pages                          (published)
└─ _private/                  design doc, canon.md, prompts.md     (not published)
```

## site.json
```json
{
  "title": "Emberfall",
  "tagline": "A lantern-lit city that keeps burning down.",
  "languages": ["en", "de"],
  "language_names": {"en": "English", "de": "Deutsch"},
  "base_url": "https://you.github.io/emberfall/",
  "nav": [
    {"path": "index.html", "title": {"en": "Home", "de": "Start"}},
    {"path": "game/index.html", "title": {"en": "The Game", "de": "Das Spiel"}, "pages": [
      {"path": "game/index.html", "title": {"en": "Overview", "de": "Überblick"}},
      {"path": "game/combat.html", "title": {"en": "Combat", "de": "Kampf"}},
      {"path": "game/classes.html", "title": {"en": "Classes and Abilities", "de": "Klassen und Fähigkeiten"},
       "short": {"en": "Classes", "de": "Klassen"}}
    ]}
  ],
  "image_folders": ["characters", "sheets", "originals"],
  "cutout_folder": "characters",
  "dev_port": 8766
}
```
- The **first language** is built at the root, every other one under `/<lang>/`, with a language switch.
- **image_folders**: where images come from; when two share a name, the later folder wins (that's how a
  transparent cut-out in `originals` replaces the white-background portrait in `characters`).
- **cutout_folder**: images filed into this folder automatically get a transparent copy.
- **pages** (optional, on a menu entry): the pages of a section. Every one of them shows a **tab strip** under its
  title with all the section's pages and "Page 2 of 3", which stays in view while scrolling, plus Previous / Next
  links at the bottom, so visitors notice the section has more than one page. **short** is a shorter tab name
  when the full titles don't fit in one row. On a phone the strip scrolls sideways, with the current page in the
  middle and a fade on each side that has more tabs.

## Pages
Each file in `_builder/pages/` defines `PAGES`:
```python
def world(ctx):
    t = ctx.t
    return f"""<section class="wrap section">
      {ctx.figure("MAP-01", t("The valley", "Das Tal"))}
      <p>{t("Rivers, ruins and one road.", "Flüsse, Ruinen und eine Straße.")}</p>
    </section>"""

PAGES = {"world/index.html": dict(title=("World", "Welt"), lede=("Where it happens.", "Wo es spielt."), body=world)}
```
- `ctx.t(...)` takes one text per language, in the order of `languages`.
- `ctx.figure(ID, caption)` shows an image by ID, with a link to the full size; a missing image becomes a labelled
  placeholder.
- `ctx.gallery([(ID, caption), …])` shows a grid. Pictures that aren't made yet are left out (unless none is),
  so a finished page never shows an empty box among the art. `ctx.gallery(items, "gallery square")` makes square
  tiles that fill, for materials and textures.
- `ctx.url("path.html")`, `ctx.has(ID)` and `ctx.site` (site.json) help too.
- Add a page to `nav` in site.json if it belongs in the menu.

## Image IDs
The file name without its extension, upper-case: `KEYART`, `HERO-KNIGHT-F`, `BL-02`. The same ID is used in the
prompt list, as the file name, and in the pages. Stray spaces or commas in a saved file name are ignored.

## Building
```
python _builder/build.py      # build
python _builder/dev.py        # build and preview locally
```
Only changed images are converted again, so builds stay fast.
