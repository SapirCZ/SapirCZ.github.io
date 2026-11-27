# Chanziland website hosting

This repository holds the GitHub Pages deployment workflow and numbered
releases of the static website bundle. The site lives at
https://sapircz.github.io/chanziland-family/.

To publish a prepared update, create a release with a tag in the form
`site-1.4.0-uniqueid`. Attach `chanziland-site.tar.gz` and its
`.sha256` sidecar. The archive must have a single top-level
`chanziland-family` directory containing the website and its verified
Android download. Dispatch **Publish Chanziland** on **main** with that tag.

```bash
gh workflow run deploy.yml -R SapirCZ/SapirCZ.github.io --ref main \
  -f bundle_tag=site-1.4.0-uniqueid
```
