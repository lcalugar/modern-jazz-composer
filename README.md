# Modern Jazz Composer

A complete static one-page editorial website focused on modern jazz composition, jazz harmony, jazz fusion composition, and arranging for small ensembles.

## Opening Locally
To view the site locally, simply open the `index.html` file in any modern web browser. For the best experience, run a local static server.

## Publishing on GitHub Pages
1. Initialize a Git repository in this folder.
2. Commit all files.
3. Push to a GitHub repository.
4. Go to repository Settings > Pages, and select the `main` branch as the source.
5. Save, and the site will be published.

## Replacing Image Placeholders
The site references several images in the `images/` directory. These are currently placeholders. To add real images, place files with the following exact names into an `images/` folder in the root directory:
- `hero-modern-jazz.jpg`
- `jazz-harmony-concepts.jpg`
- `jazz-fusion-composition.jpg`
- `arranging-small-ensembles.jpg`
- `section-harmony.jpg`
- `section-fusion.jpg`
- `section-arranging.jpg`
- `serban-calugar-portrait.jpg`

## Editing Domain References
The current configured domain is `https://modernjazzcomposer.com`. If you change the domain, update the following files:
- `index.html` (Canonical tag, Open Graph URLs, Schema markup, Footer)
- `privacy.html` (Canonical tag)
- `contact.html` (Canonical tag)
- `robots.txt` (Sitemap URL)
- `sitemap.xml` (All `<loc>` URLs)
