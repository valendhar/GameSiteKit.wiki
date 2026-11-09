# Scripts

The skills run these for you; you can also run them yourself. They live in the plugin's `scripts/` folder and need
Python with Pillow (and numpy for `cutout.py`).

| Script | What it does |
|---|---|
| `file_image.py <site> <ID> [source] [--folder=…] [--cutout]` | Archives the current image of that ID and puts the new one in its place as `<ID>.png`. Without a source, it takes the newest file in the inbox. A new ID needs `--folder`. |
| `cutout.py <source> <dest.png> [--tol=13] [--band=4] [--shadow]` | Makes a transparent copy of a character on a plain background, keeping hair and soft edges without a halo. `--shadow` also removes a soft ground shadow (full bodies). |
| `compare_images.py <new> [old] --out=<file.jpg> [--zoom=x0,y0,x1,y1]` | Side-by-side of the current and the new version, plus a zoom of one region (given as shares of the image). |
| `make_key_art.py <key art> <logo> <out> [--name=…] [--focus=x,y] [--logo-top=…] [--logo-width=…]` | Splash screens, thumbnails and a share image. |
| `video_info.py <link>` | Provider, ID, title, length and aspect ratio of a Loom, YouTube or Vimeo video. |
| `image_audit.py <site> [--since=YYYY-MM-DD] [--json]` | Every image each page shows, page by page, marked `old` if unchanged since the date. |

The starter site's own tools:
| Script | What it does |
|---|---|
| `_builder/build.py` | Builds every page in every language and converts changed images to WebP. |
| `_builder/dev.py` | Builds, then serves the site at `http://127.0.0.1:<dev_port>`. |
