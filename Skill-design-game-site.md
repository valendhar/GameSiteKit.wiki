# Skill: design-game-site

**Turns your game design document and first images into a complete website with its own look and texts.**

## Use it when
The site is set up and you want it to be about your game.
- `/game-site-kit:design-game-site docs/GDD.pdf art/`
- "Design the website from my game design doc and these images."
- "Give the site its own look."

## What you give it
- Your **game design document** in any format (PDF, Word, Markdown, Google Doc export). It's copied to `_private/`.
- Your **first images**: key art, characters, places, sheets. Any you have; the rest become placeholders.

## What it does
1. **Reads everything** and writes what matters into [the canon](The-Canon): world, factions, names in every
   language, symbols, colours, characters' looks, the player's role, the core loop, and what stays private.
   Anything the site would state that your document doesn't settle, it asks you.
2. **Proposes a site map** and waits for your OK. Typical pages:
   | Page | Content |
   |---|---|
   | Home | Key art with the title, a one-line hook, short pitch, key facts |
   | The Game | Design pillars, core loop, classes or jobs, combat, progression |
   | World | Regions and places, each with a picture |
   | Characters | The people the player meets; creatures and enemies |
   | Journey | The story or a vertical slice, act by act |
   | Art / Concept Art | Galleries; concept sheets by group (automatic) |
   | DevLog / Media | Development videos; logo, key art, contact |
3. **Designs the look** with the design plugin's skills when installed: a small token system (4–6 named colours
   from your key art and factions, type roles, spacing), clear copy, and an accessibility check.
4. **Writes the pages** in every language, with alt texts and consistent names.
5. **Checks** every page in a browser at desktop and phone width, in every language.

## Tips
- The more your document says about tone, the better the copy. One paragraph on "how the game should feel" helps.
- Tell it what must stay off the public site (budgets, funding plans, internal tools, unannounced features).
- It never pushes by itself: say "push it" when you're happy ([publish-site](Skill-publish-site)).

## Next
[plan-image-prompts](Skill-plan-image-prompts) for the missing pictures; [key-art-assets](Skill-key-art-assets)
once you have key art and a logo.
