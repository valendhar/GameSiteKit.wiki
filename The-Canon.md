# The canon

`_private/canon.md` is the single place where the decisions about your game's world are written down: everything
that pictures or texts depend on. Every skill reads it first and adds to it the moment you decide something.

## What goes in it
- **Names** of places, characters and factions, in every site language (with articles and plurals if they matter).
- **Symbols**: coats of arms, faction signs, what they look like and where they appear.
- **Colours** per faction, class or job, and why (so two groups never end up sharing one).
- **Looks**: each character's face, hair, clothes and gear; each class's outfit for every gender.
- **Architecture and materials**: building style, wall heights, roofs, what a gate or tower looks like.
- **Things that must never appear** (old symbols after a redesign, protected real-world arms, look-alikes of brands).
- **Style**: the one style block pasted into every image prompt.
- **Project**: repository, live address, what stays private.

Every entry gets the date it was decided.

## Example
```markdown
## Names
- The city is **Emberfall** (DE: Glutfall). Was "Ashport" until 2027-02-03.
- The lantern-keepers are **the Wick** (DE: die Docht-Gilde).

## Colours
- Knights: deep blue with a silver lantern. Changed from red on 2027-02-05 so they don't merge with the
  fire mages in group shots.

## Looks
- Every portrait and full body of a class shares one outfit; a change to one goes to all four images.
```

## Why it matters
Image generators forget. Without a canon, the knight's tabard is blue in one picture and green in the next, the
river has three names, and old symbols creep back from attached reference images. With it, Claude can check
every new image against the same list and fix the prompt list in one place.

When the canon and an older text disagree, **the canon wins**.
