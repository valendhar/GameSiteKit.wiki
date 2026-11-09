# Skill: publish-site

**Builds the site, checks it, and pushes it live to GitHub Pages.**

## Use it when
- "Push it." "Publish." "Commit and push." "Update the site."

Claude publishes **only when you say so**.

## What it does
1. **Builds** with `python _builder/build.py`.
2. **Checks what will go out** with `git status`: every newer image goes out too; nothing from `_private/`, the
   inbox or the archive may be included (if something is, it stops and fixes `.gitignore`).
3. **Checks locally** when pages or layout changed: serves the site, opens the changed pages at desktop and phone
   width in every language, looks for placeholders, overflow, broken images and old names.
4. **Commits and pushes** on a short branch, fast-forwards the main branch, pushes, and deletes the branch, with a
   commit message that says what visitors will notice.
5. **Reports** the commit and what's live. GitHub Pages updates within a minute or two; a hard reload (Ctrl+F5)
   clears your browser's cache.

## Tips
- You don't need to wait for a whole batch: approved images can go out one at a time.
- If you'd rather hold some images back, say so before "push it".
