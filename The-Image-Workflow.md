# The image workflow

Most of the work on a game website is pictures. This is the loop the kit is built around.

```
 plan the prompt ──► generate ──► save to inbox ──► review ──┬─► approved: filed, site rebuilt ──► push
        ▲                                                    │
        └────────── fix the source prompt ◄── exact edit ◄───┘   not yet
```

## 1. Plan
[plan-image-prompts](Skill-plan-image-prompts) writes `_private/prompts.md`. The order is what keeps things
consistent:
1. **Symbols** (coats of arms, faction signs): everything later copies them.
2. **Landmarks**: the buildings that appear in many pictures.
3. **People**: portrait first, then the full body, which copies the portrait.
4. **Website pictures**, page by page from the home page, each right after the references it needs.
5. **Other sheets** (asset sheets, turnarounds) last.

Each entry says whether it is a **new picture** or an **edit**, where to save it, and what to **attach** in which
order: the image being edited, then the people, then buildings or sheets, then the symbols.

## 2. Generate and save
Make the image in your generator (ChatGPT, Midjourney, …). Download the full-quality file into
`_builder/images/inbox/`, any file name. Pasting it into the chat works too, but the chat copy is compressed;
the inbox file is better as the master for later edits.

## 3. Review
> "I put CASTLE-GATE in the inbox."

[review-inbox-image](Skill-review-inbox-image):
- puts the current and the new version side by side and zooms into what was meant to change,
- checks the change happened everywhere, that nothing else moved, that it matches the canon, and that it makes
  physical sense (hands, walls that connect, roads that lead somewhere, sizes against people),
- writes a short critique with ✅ / 🟡 / 🔴 per point.

## 4a. Approved
Claude files it for you:
```
python <kit>/scripts/file_image.py <site> CASTLE-GATE
```
The old version moves to `_builder/images/archive/` (with a date if the name is taken), the new one goes where the
old one was as `CASTLE-GATE.png`, portraits get a transparent cut-out, the inbox is cleared and the site rebuilt.
It goes live with the next push.

## 4b. Not yet
You get **one** edit prompt to paste into the generator ("Keep everything exactly the same and change only…"),
with what to attach. Claude also fixes the cause in the prompt list or the canon, so the next prompts don't repeat
the mistake. The image stays in the inbox until the fixed version arrives.

## 5. After a design change
When the story changes, [propagate-design-change](Skill-propagate-design-change) updates the canon, the pages and
the prompts, and [audit-site-images](Skill-audit-site-images) finds every published image that still shows the
old version, so the prompt list can put them first, page by page.

See [Image prompt tips](Image-Prompt-Tips) for wording that works.
