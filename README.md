# rob-crain.github.io

Personal homepage of Prof. Robert A. Crain (Liverpool John Moores University), served by GitHub Pages at <https://rob-crain.github.io/>.

Plain HTML and CSS with no build step. Edit `index.html` or `style.css`, commit and push, and the site updates within a minute or two.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page |
| `style.css` | Styles (Palatino font stack, light theme) |
| `ljmu-logo.svg` | LJMU logo (mono black, from the 2025 brand guidelines) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without Jekyll |

## Files to copy in from the old site

These files live in the old site (`~astrcrai/` on hpc.ljmu.ac.uk) and the page links to them by relative path. Copy them into this folder, keeping the same names:

- `favicon.ico`
- `ASTRCRAI_300_300.png` (header portrait)
- `ASTRCRAI_LEC.png` (inaugural lecture image)
- `inaugural_lecture.html` (and any images or files it uses)
- `group_photos/group_May2024.jpg`
- `group_photos/group_Dec2024.jpg`

The PhD thesis link still points to the copy on hpc.ljmu.ac.uk. If you'd like it hosted here too, copy `thesis/rcrain_phd_thesis_2008.pdf.gz` across and change the link in `index.html` to `thesis/rcrain_phd_thesis_2008.pdf.gz`.
