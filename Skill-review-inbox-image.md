# Skill: review-inbox-image

**Reviews a new image, compares it with the current one and the canon, then files it or gives you an exact fix.**

## Use it when
You've made a new version of an image.
- "I put HERO-KNIGHT-F in the inbox."
- "Here is the new version of the castle gate" (with the image pasted).
- "Review this. Something looks off with the road."

Say what bothers you, if anything; Claude checks that first and tells you plainly whether you're right.

## Before you ask
Save the full-quality download into `_builder/images/inbox/` (any name; stray spaces and commas are fine).
A pasted image works too, but it's compressed, which matters for images you'll edit again later.

## What it checks
| Check | Example |
|---|---|
| The change happened, everywhere | Every banner recoloured, not just one |
| Nothing else moved | Same face, pose, light and composition |
| The canon | Names, symbols, colours, the character's look; one look per class |
| Physical sense | Hands, arms and weapons; walls that connect; roads that lead somewhere; sizes against people |
| Leftovers | Old symbols or colours anywhere in the picture |

It uses a side-by-side of the current and the new version and zooms into the part that changed. If the design
plugin is installed, the critique follows the **design-critique** structure.

## If it's approved
Claude files it for you: the old file moves to `_builder/images/archive/`, the new one is saved as `<ID>.png`
where the old one was, portraits get a transparent cut-out, the inbox is cleared and the site rebuilt. You're told
which pages now show it and what's next in the prompt list. It goes live with your next "push it".

## If it isn't
You get **one** edit prompt to paste into the generator, with what to attach. Claude also fixes the cause in the
prompt list or the canon (for example, a description that made the generator draw a shield instead of an
embroidery), so later prompts don't repeat it. The image stays in the inbox.

## Script it uses
`scripts/compare_images.py`, `scripts/file_image.py` (and `cutout.py`). See [Scripts](Scripts).
