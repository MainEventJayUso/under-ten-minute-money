# Under 10 Minute Money — Website

The website for the **Under 10 Minute Money** YouTube channel
([youtube.com/@Under10MinuteMoney](https://youtube.com/@Under10MinuteMoney)).

## Structure

This is a plain static site — no build step, no server, no dependencies to install:

- `index.html` — the entire page (HTML, CSS, and JS in one file)
- `assets/pig-hero.webp` — channel mascot art
- `assets/kit-spread.webp` — Systems Kit illustration
- `assets/10-minute-money-reset.pdf` — the free lead magnet, linked as a download

All paths are relative, so the site works from any folder or subpath.

## Publish with GitHub Pages

1. Create a GitHub repository and push this folder's contents to it
   (`index.html` and `assets/` must sit at the repository root).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*,
   pick your main branch and the `/ (root)` folder, and save.
4. GitHub Pages will build and publish the site as-is — there is nothing to
   compile. The live URL appears on the same Pages settings screen.

To update the site, edit `index.html` (or replace a file in `assets/`),
commit, and push — Pages republishes automatically.
