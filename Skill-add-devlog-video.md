# Skill: add-devlog-video

**Adds a development video to the DevLog page, with a title and a short description in every language.**

## Use it when
- "Add this to the DevLog: https://www.loom.com/share/… It's the first test of the quest system."
- "New DevLog video: https://youtu.be/…"

Loom, YouTube and Vimeo links work.

## What it does
1. Reads the video's title, length and aspect ratio from the provider:
   ```
   python <kit>/scripts/video_info.py <link>
   ```
2. Adds the entry at the top of `VIDEOS` in `_builder/pages/devlog.py`: the embed, the month and year, the length,
   a short title and two or three sentences, in every site language. The text comes from what you say the video
   shows, written for players: what they see and why it matters, without hype or internal tool names.
3. Builds and checks the DevLog page in every language, then shows you the text.

## Tip
One sentence about what's new in the video is enough; Claude writes the rest.
