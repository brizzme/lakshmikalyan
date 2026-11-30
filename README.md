# Portfolio site

Static site for GitHub Pages. No build step.

## Publish

1. Create a public repository on GitHub (for example `portfolio`).
2. Upload everything in this folder to the repository root, including the `fonts` folder and the `.nojekyll` file.
3. In the repository: Settings -> Pages -> Source "Deploy from a branch" -> branch `main`, folder `/ (root)` -> Save.
4. After a minute or two the site is live at `https://<username>.github.io/<repository>/`.

## Files

- `index.html`: the portfolio
- `impressum.html`, `datenschutz.html`: legal pages linked from the footer
- `fonts/`: self-hosted Newsreader and Space Grotesk (SIL Open Font License)
- `.nojekyll`: tells GitHub Pages to serve the files as they are
