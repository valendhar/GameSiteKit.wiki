# Getting started: your first site in an afternoon

This walks through the whole path once. Each step names the skill it uses; you can type the skill or just say it
in your own words.

## 1. Set up the site and the repository
> "Set up a website for my game *Emberfall*, in English and German."

[setup-site-repo](Skill-setup-site-repo) asks for anything it can't guess (folder, GitHub account, repository
name), copies the starter site, creates the image folders and the private folder, builds the site once, and, after
you confirm, creates the GitHub repository and turns on GitHub Pages. You get the live address, usually
`https://<account>.github.io/<repository>/`.

## 2. Give it your game
> "Design the site from my game design doc `docs/GDD.pdf` and the images in `art/`."

[design-game-site](Skill-design-game-site) reads the document and looks at every image, writes what it learns into
[the canon](The-Canon), proposes a site map (Home, The Game, World, Characters, Journey, Art, Concept Art,
DevLog…) and waits for your OK. Then it gives the site its own colours and type, writes the pages in every
language, and checks them in a browser at desktop and phone width.

Pages show labelled placeholders for pictures that don't exist yet, so the site is complete before the art is.

## 3. Publish
> "Push it."

[publish-site](Skill-publish-site) builds, checks what will go out (nothing private), commits and pushes. Pages is
live a minute or two later.

## 4. Fill in the pictures
> "Write the prompts for the missing pictures."

[plan-image-prompts](Skill-plan-image-prompts) writes `_private/prompts.md`: references first (symbols, landmarks,
characters), then the pictures that use them, in the order of the website. Make each image in your image
generator and save it into `_builder/images/inbox/`.

> "I put HERO-KNIGHT-F in the inbox."

[review-inbox-image](Skill-review-inbox-image) compares it with the current version, zooms into the details, checks
it against the canon, and either files it (old version archived, new one in place, site rebuilt) or gives you one
exact edit prompt to fix it. See [the image workflow](The-Image-Workflow).

## 5. Keep it alive
- Story changed? "Rename the river Ashwater to the Morrow." → [propagate-design-change](Skill-propagate-design-change)
- New video? "Add this to the DevLog: https://www.loom.com/share/…" → [add-devlog-video](Skill-add-devlog-video)
- New key art? "Make the splash screen and thumbnails." → [key-art-assets](Skill-key-art-assets)
- Engine project behind? "Write a handoff for my Unreal project." → [engine-handoff](Skill-engine-handoff)

## Rules Claude keeps
- It **commits and pushes only when you say so**.
- `_private/` (design doc, canon, prompts) and the image inbox and archive **never go online**.
- Every image of the same character or class keeps **one look**.
- Original designs only, never a copy of an existing game.
