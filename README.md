# michaelyau.com

Michael Yau's portfolio site: three hand-written HTML pages and one stylesheet. There is no build step and no JavaScript.

## Files

- `index.html`: introduction, selected work, experience, about and toolkit.
- `about/index.html`: background, strengths, and how I work with coding agents.
- `404.html`: page shown for missing URLs.
- `assets/site.css`: all styles, including dark mode and small screens.
- `assets/favicon.svg`, `assets/profile.jpg`: icon and profile photo.
- `resume.pdf`: the public copy of the resume (no phone number).
- `CNAME`, `.nojekyll`, `robots.txt`, `sitemap.xml`: hosting files.

The header and footer are repeated in each page, so a change to either goes into all three.

## Preview locally

```sh
python3 -m http.server 4010
```

Then open http://localhost:4010.

## Publishing

GitHub Pages deploys from the root of `master` to the custom domain `michaelyau.com`. `.nojekyll` tells Pages to serve the files as they are. Pushing to `master` publishes the site.
