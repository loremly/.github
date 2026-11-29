<p align="center">
  <a href="https://www.loremly.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/loremly/.github/main/profile/logo-dark.svg">
      <img src="https://raw.githubusercontent.com/loremly/.github/main/profile/logo.svg" alt="Loremly" width="260">
    </picture>
  </a>
</p>

<p align="center"><b>Free Lorem Ipsum generator for text, photos and placeholder images.</b><br>Exact word and character counts, HTML, Markdown, JSON and JSX output, seeds for repeatable text, and a free API with no key.</p>

<p align="center">
  <a href="https://www.loremly.com"><b>Open the generator</b></a> ·
  <a href="https://www.loremly.com/placeholder-images">Placeholder images</a> ·
  <a href="https://www.loremly.com/docs">API docs</a> ·
  <a href="https://www.npmjs.com/package/loremly">npm</a>
</p>

## Use it anywhere

**In the browser:** [loremly.com](https://www.loremly.com). No sign-up. Copy as text, HTML, Markdown, JSON or JSX, or share a link to the exact text.

**In your code:**

```bash
npm install loremly
```

```js
import { paragraphs, placeholder } from "loremly";

paragraphs(3);                     // 3 paragraphs of Lorem Ipsum
placeholder({ size: "600x400" });  // an SVG placeholder image
```

**In your terminal:**

```bash
npx loremly 50 words
npx loremly image 600x400 -o hero.svg
```

**Over HTTP:** the [free REST API](https://www.loremly.com/docs) needs no key.

The package, the website and the API share one engine, so the same options and seed give the same text everywhere.

## Repositories

| Repo | What it is |
|---|---|
| [loremly](https://github.com/loremly/loremly) | The `loremly` npm package and CLI: zero dependencies, ESM and CommonJS, TypeScript types |

## Get involved

Found a bug or want a feature? [Open an issue](https://github.com/loremly/loremly/issues/new/choose). Found a security problem? See the [security policy](https://github.com/loremly/.github/blob/main/SECURITY.md).

<sub>Open source, MIT licensed. Built by <a href="https://github.com/ckgiri">CK Giri</a>.</sub>
