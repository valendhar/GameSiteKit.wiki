# Skill: engine-handoff

**Writes a handoff document for your game project (Unreal, Unity, Godot) about names and designs that changed,
so another Claude session or a developer can update the game safely.**

## Use it when
- "My Unreal project still uses the old names."
- "Write a handoff about the story changes for the game project."

## What it does
1. **Surveys the game project, read-only**: its instructions and log, and where the old names appear (docs, data
   tables and quest text, generators, asset folders and prefixes, map names), counted per kind.
2. **Writes the handoff** into the project's docs folder, next to similar documents:
   - why and when, and that it wins over older docs
   - a **name map**, old → new, in every language
   - the **design decisions** the game must follow (sizes, materials, symbols, colours, looks, story changes)
   - **what to change, in a safe order**: docs → player-facing text (keeping row names, IDs and map IDs) →
     generators, then regenerate → assets whose design changed
   - **asset and folder renames: ask first.** It lists paths and prefixes with the old name, warns about prefixes
     that mean two things, and recommends leaving them or one planned rename with redirects
   - open points, and where the source of truth is
3. **Adds a dated note** to the project's log pointing to the handoff. It changes nothing else in the game project.

## Tip
Keep one handoff and let Claude add to it as decisions come in, instead of writing a new one each time.
