# Skill: setup-site-repo

**Creates a new game website from the kit's starter site, puts it in a new GitHub repository and turns on GitHub
Pages.**

## Use it when
You're starting a website for a game. Say it any way you like:
- `/game-site-kit:setup-site-repo Emberfall`
- "Set up a website for my game Emberfall in English and German."
- "Create the repo and publish the page on GitHub."

## What it asks you
Only what it can't work out: the game's title and tagline, the site's languages (default English only), where the
folder goes, the GitHub account or organisation and the repository name, and public or private. GitHub Pages on a
free account needs a **public** repository.

## What it does
1. Checks the tools: git, GitHub CLI and its sign-in, Python with Pillow and numpy. Missing ones it offers to install
   or tells you how; it never asks for a token or password.
2. Copies the starter site, fills `site.json`, adds `.gitignore` and `.nojekyll`, creates the image folders
   (`originals`, `characters`, `sheets`, `inbox`, `archive`) and `_private/canon.md`.
3. Builds the site once to prove it works.
4. **After you confirm**, creates the repository, pushes, and turns on GitHub Pages from the main branch.
5. Waits until Pages reports `built`, opens the address, and tells you the live URL.

## You end up with
- A folder with a working site and a first commit
- `https://<account>.github.io/<repository>/` showing the starter pages
- A canon file with the project's details

## Next
[design-game-site](Skill-design-game-site).

## Without GitHub CLI
Create an empty repository on [github.com/new](https://github.com/new) (no README, .gitignore or license, or
Claude merges them), send the URL, and turn on Pages under **Settings → Pages → Deploy from a branch → main / root**.
