# Media

- `shots/` – in-game screenshots for the top gallery (1600×900 JPG + `-th` thumbnails). Order is set in the `MEDIA` list in `index.html`.
- GIFs for the About section go here too: `gif-shelves-v2.gif` (filling the shelves), `gif-ore-tools.gif` (ore and tools), `gif-cart.gif` (mine cart) and `gif-spider.gif` (spider jump). In `index.html`, search `GIF:` and replace the placeholder `<div class="gifslot">…</div>` with `<img src="media/gif-shelves.gif" alt="…">`.

The About clips play as small MP4 videos (`*.mp4`, with a `*-poster.jpg` first frame) so they load fast on phones; the GIFs stay as a fallback for phones that block autoplay. To make an MP4 from a new GIF:
`ffmpeg -i gif-NAME.gif -movflags +faststart -pix_fmt yuv420p -vf "scale=852:480" -c:v libx264 -crf 22 -an NAME.mp4`
