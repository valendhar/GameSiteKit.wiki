# Skill: audit-site-images

**Lists every image the website shows, page by page from the home page, and finds the ones that still show an old
design.**

## Use it when
- After a design change: "Which images on the site need fixing now?"
- "Put the prompt list in the order of the website."
- "What's left to update?"

## What it does
1. Builds the site and lists its images:
   ```
   python <kit>/scripts/image_audit.py <site> --since=2027-02-05
   ```
   Each image appears once, under the first page that shows it. `old` means its source hasn't changed since the
   date you give; `no source` means only the published web copy exists.
2. Looks at every `old` image (contact sheets, zooms) and checks it against the canon, noting exactly what's wrong.
3. Puts the edits into the prompt list page by page, with the references a picture copies (portrait → full body →
   scene) right before it. Images the site doesn't show come after.

## Output
```
index.html
   ok        KEYART                 _builder/images/originals/KEYART.png
   old       HERO-KNIGHT-M          _builder/images/characters/HERO-KNIGHT-M.png
game/index.html
   old       TOWN-SQUARE            _builder/images/originals/TOWN-SQUARE.png
```
Plus a report per page: what needs an edit and why, and what is fine as it is.
