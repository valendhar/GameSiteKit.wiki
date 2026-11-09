# Skill: plan-image-prompts

**Writes an ordered list of prompts for your image generator, so every picture matches the canon and builds on
approved references.**

## Use it when
- "Write the prompts for the missing pictures."
- "What should I generate next?"
- "I need character sheets for the four classes."
- After a design change, to add edits for pictures that show the old version.

## Where the list lives
`_private/prompts.md`, the one list you work from, top to bottom. Finished entries move to a "Done" section.
Numbers never shift: new entries are added after the existing ones.

## The order
1. **Symbols**: coats of arms, faction signs, logo.
2. **Landmarks**: buildings and places that appear in many pictures.
3. **People**: for each character or class, the portrait, then the full body (which copies the portrait).
4. **Website pictures**, page by page from the home page, each right after the references it uses.
5. **Other sheets**: asset sheets and turnarounds the website doesn't need yet.

If your priority is fixing what the website already shows, it runs [audit-site-images](Skill-audit-site-images)
and puts those first.

## What an entry looks like
```
#### 12 · HERO-KNIGHT-F · Knight, female, full body
**Edit**, save as `_builder/images/characters/HERO-KNIGHT-F.png`.
**Attach:** HERO-KNIGHT-F, HERO-KNIGHT-F-PT, ARMS-CITY
> Review stop: every later picture of the knight copies this one; check the tabard and shield closely.
  Edit the first attached image. Keep everything else exactly as it is… Change only these things:
  1. …
```
- **New picture** prompts describe the subject, every person exactly as in the canon, the place, light and time,
  the composition, the shared style block, the number of people, and "No text anywhere."
- **Edit** prompts keep everything and list one to three numbered changes, each saying where it is.
- **Sheets** use a plain background and true scale; turnarounds only for characters and their gear, one
  three-quarter view per item for prop sets.

## Tips
See [Image prompt tips](Image-Prompt-Tips).
