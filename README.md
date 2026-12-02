# artofcode.co

The Art of Code homepage: one static `index.html`, one stylesheet, two images.
Served directly by GitHub Pages from the default branch.

## Stack

* Hand-written HTML — no templating, no Jekyll (`.nojekyll` keeps Pages from touching it).
* [Tailwind CSS](https://tailwindcss.com) v4 via its standalone CLI — the only dependency.
* ~25 lines of inline vanilla JS (footer year, obfuscated contact address).

Everything the browser downloads is committed, so a push is a deploy.

## Working on it

Requires Node 20+ (`.nvmrc` pins 24) and Ruby for the dev server (WEBrick,
bundled with Ruby - no gem install needed).

```sh
npm install
npm run watch   # rebuild assets/style.css on change
npm run serve   # http://localhost:4000
```

Or both at once: `npm start`.

## Before committing

`assets/style.css` is generated from `src/style.css` and is checked in, because
GitHub Pages serves this branch as-is. **Run `npm run build` after changing any
markup or styles**, otherwise newly used Tailwind classes won't exist in the
deployed CSS.

```sh
npm run build   # minified assets/style.css
```

## Layout

```
index.html        the whole page, SVG logos inlined
src/style.css     Tailwind entry: design tokens, base rules, angled section edges
assets/style.css  build output (committed)
assets/img/       portrait + Loco logo (webp)
assets/ext/       static files hotlinked from elsewhere - leave them alone
favicon.ico       32x32; apple-touch-icon.png is 180x180 (iOS scales it down)
CNAME             artofcode.co
```
