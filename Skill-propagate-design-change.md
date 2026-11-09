# Skill: propagate-design-change

**Applies a story or design decision everywhere at once: the canon, every page in every language, the prompt list,
and edits for finished images that show the old version.**

## Use it when
- "Rename the river Ashwater to the Morrow."
- "The knights wear blue now, not red."
- "The innkeeper is now called Hermann."
- "Our town has no wolf symbols any more."

## What it does
1. **Settles the open parts with you.** It recommends one option with reasons and names the knock-on effects:
   two groups ending up with the same colour, a symbol that now means two things, names in other languages
   (translate, a native name, or keep it?), and real-world sensitivities such as protected coats of arms or brand
   look-alikes. The result goes into [the canon](The-Canon) with the date.
2. **Finds every occurrence** of the old name or look: page sources, `site.json`, translation tables, the prompt
   list and handoff documents, in every language and spelling (plurals, possessives, compound words).
3. **Changes it**: every language on the site; every prompt not made yet; new edit entries for finished images
   that show the old version, placed after the references they need; the game engine handoff's name map.
   IDs, file names and URLs stay the same unless you want them changed.
4. **Verifies**: builds and searches every built page and the prompt list for the old terms; none may be left.

## You get
A list of what changed and where, and which published images still need a new version. Nothing is pushed until you
say so.

## Tip
Small decisions add up. When you decide something in passing ("the chapel should have a cross"), say it, and the
canon and every later prompt follow.
