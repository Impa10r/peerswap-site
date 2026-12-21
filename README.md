# peerswap-site

Published at <https://impa10r.github.io/peerswap-site>.

Source for the PeerSwap information site published with GitHub Pages.

The content is reproduced from the original project site at <https://www.peerswap.dev>, which is a
published Google Doc. The end-of-life section has been removed; everything else is kept, with two
diagrams that were flat images rebuilt as real HTML tables so they can be read by screen readers,
searched and translated.

## Layout

```
index.html        the whole site, one page
assets/style.css  styles
assets/img/       diagrams, PNG (the originals were served with a .jpg extension),
                  and the favicons, which are the ones peerswap-web serves
.nojekyll         serve the files as they are, without Jekyll
```

## Local preview

No build step. Open `index.html`, or serve the folder:

```sh
python3 -m http.server 8000
```

## Publishing

GitHub Pages, from the default branch `master`, folder `/` (root).
Every push to `master` republishes the site.

## Attribution

PeerSwap is MIT licensed. Original project: <https://github.com/ElementsProject/peerswap>.
Maintained fork: <https://github.com/Impa10r/peerswap>.
