# pages

The front door to my GitHub Pages sites: https://freesidenomad.github.io/pages/

One static `index.html`, no build step. Each site is an `<a class="block">` with its own colours, a title, a description and a small SVG scene.

To add a site, copy a block into one of the rows, set `--bg` and `--ink`, and change the link, title, description and scene. Scenes animate while their block has the class `live`.

To preview it: `python3 -m http.server` in this folder.

Fonts are Anybody and Schibsted Grotesk, both under the SIL Open Font License. The licence texts are in `fonts/`.
