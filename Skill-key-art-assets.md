# Skill: key-art-assets

**Makes splash screens, square thumbnails and a social share image from your key art and your logo.**

## Use it when
- You have new key art or a new logo.
- "Make a new splash screen and thumbnail."
- "I need a share image for social media."

## What you need
- The key art **without** a logo on it (usually `_builder/images/originals/KEYART.*`).
- The logo as a **transparent** PNG or WebP.

## What it makes
| File | Size | For |
|---|---|---|
| `Splash_<Game>_1440x740.png` | 1440 × 740 | Engine splash screen, large |
| `Splash_<Game>_720x370.png` | 720 × 370 | Unreal's game and editor splash |
| `Thumbnail_<Game>_512.png` | 512 × 512 | Project thumbnail, store tiles |
| `Thumbnail_<Game>_192.png` | 192 × 192 | Unreal launcher thumbnail |
| `Share_<Game>_1200x630.png` | 1200 × 630 | Social media and link previews |

Older files of the same name move to `Old/` with the date.

## What it does
1. Looks at the key art: where is calm space for the logo, and which part makes a good square close-up?
2. Runs `scripts/make_key_art.py` with those settings (`--focus`, `--logo-top`, `--logo-width`).
3. Checks every result: the logo on calm space, not over a face, and still readable at 192 px. It adjusts and
   runs again if needed.
4. After asking, puts them in place:
   - **Unreal**: `Content/Splash/Splash.png` and `EdSplash.png`, and `<Project>.png` next to the `.uproject`.
     Restart the editor to see them.
   - **Website**: the share image as the home page's link preview.
   - Other engines: it tells you the sizes and where they go.
