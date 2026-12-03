# Compatibility Notes

## What GitHub allows in a README

GitHub renders README files with a restricted Markdown and HTML pipeline. It is not a full web page.

### Works

- Markdown text, headings, lists, tables, and links
- A limited HTML subset: `<div>`, `<a>`, `<img>`, `<p>`, `<br>`, `<picture>`, `<source>`, `<details>`, `<summary>`, tables, and alignment attributes
- Images loaded from HTTPS URLs
- SVG images loaded through `<img>` or `<picture>`
- CSS animations and SVG SMIL inside those SVG files
- `@media (prefers-reduced-motion: reduce)` inside the SVG

### Does not work

- JavaScript
- `<script>` tags
- External CSS files
- External fonts inside an SVG loaded as an image
- External images or network requests inside an SVG
- Hover or click interactions inside an SVG
- Forms, iframes, and most scripts

## How the animated SVGs work

The SVGs in this repository are self-contained image files. GitHub loads them through an image tag, so the browser runs the SVG's internal CSS animations but does not run scripts or load remote assets.

That is why:

- Text uses system fonts or SVG shapes only.
- All artwork is inline SVG.
- No animation depends on JavaScript.
- Every SVG includes a static final frame for reduced-motion users.

## Dark and light themes

Most templates are dark-first. They are designed to look best on GitHub dark mode.

A few templates are light-first: Light Minimal, Sakura Soft, Rainbow Playful, and Editorial Mono. They use light banner backgrounds and look best on GitHub light mode. Like all SVGs, they still render as images on either theme.

On GitHub light mode, the dark banners still render as dark images, but the surrounding Markdown text uses GitHub's theme colors. That is normal.

If you want true light and dark variants, create two SVG files and use:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img src="./assets/hero-light.svg" alt="Profile banner" width="100%">
</picture>
```

This collection ships mostly dark-first assets to keep setup simple, plus a small set of light-first templates.

## Relative paths versus raw URLs

Inside this collection, previews use relative paths:

```html
<img src="./assets/hero.svg" alt="Profile banner" width="100%"/>
```

After you copy a template into your own profile repository, the same relative path works because the `assets/` folder lives next to the `README.md`.

If you hotlink an asset from another repository, use a raw URL:

```text
https://raw.githubusercontent.com/USERNAME/REPO/main/path/to/file.svg
```

## Caching

GitHub caches images. If you update an SVG and do not see the change:

1. Wait a minute.
2. Hard refresh the page.
3. Open the image URL directly in a new tab.
4. Rename the file or add a query string such as `?v=2` to the image URL.

## Third-party services

Some templates use optional services:

- Shields.io badges
- Readme Typing SVG
- GitHub Profile Summary Cards
- Streak Stats
- Platane/snk for the snake

These services are not required. If one is unavailable, remove that section or replace it with a static badge or a custom SVG.

## Accessibility

- Every custom SVG includes a `<title>` and `<desc>`.
- The README images include `alt` text.
- Animations respect `prefers-reduced-motion`.
- Avoid relying on color alone to communicate meaning.
