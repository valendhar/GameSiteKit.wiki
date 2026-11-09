# FAQ

**Do I need to know Python?**
No. Claude writes and changes the pages. If you want to edit texts yourself, each page is a small file in
`_builder/pages/` with the texts in quotes, one per language.

**Which image generator does it work with?**
Any: ChatGPT, Midjourney, Stable Diffusion, your own artists. The prompts are plain text; the review works on any
image file. Edits work best with generators that can edit an attached image.

**Can I use my own domain?**
Yes. Add the domain in GitHub under **Settings → Pages → Custom domain**, and set `base_url` in `site.json` to it.

**Can the site be in one language only?**
Yes, that's the default. Add a language later by adding its code to `languages` in `site.json`; Claude then fills
in the texts.

**What is never published?**
`_private/` (design doc, canon, prompts, research), the image inbox and the archive. `.gitignore` keeps them out,
and the publish skill checks before every push.

**Will Claude push without asking?**
No. It builds and checks, and commits and pushes only when you say so.

**A file in the inbox has a strange name (spaces, commas).**
That's fine; the scripts ignore stray spaces and commas. The filed image always gets its clean ID.

**I replaced an image by hand. Does the site notice?**
Yes. The build converts any source image that is newer than its web copy.

**Can several people work on one site?**
Yes, through git as usual. Keep `_private/` in a separate private repository or shared drive if others need the
canon and prompt list.

**Can I change the skills?**
Yes, it's MIT-licensed. Fork the repository, edit `plugins/game-site-kit/skills/<name>/SKILL.md`, raise the version
in `plugin.json`, and install from your fork.
