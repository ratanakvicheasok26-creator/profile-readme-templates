# Customization Guide

## Change the README text

Open the template's `README.md` and edit the text directly. Every template uses uppercase placeholders so they are easy to find:

```text
YOUR_NAME
YOUR_USERNAME
YOUR_ROLE
YOUR_LOCATION
YOUR_UNIVERSITY
```

Use your editor's find-and-replace feature to change them all at once.

## Change the banner text

Open `assets/hero.svg` in a text editor. The visible text is inside `<text>` elements near the bottom of the file.

Example:

```xml
<text x="600" y="150" class="name">Your Name</text>
```

Change only the text between the tags:

```xml
<text x="600" y="150" class="name">Alex Chen</text>
```

Keep the `class` attribute and the `<style>` block so the animation keeps working.

## Change the colors

Each SVG uses gradients and CSS classes at the top of the file.

Common places to edit:

```xml
<linearGradient id="accent" x1="0" y1="0" x2="1" y2="0">
  <stop offset="0" stop-color="#2A9D8F"/>
  <stop offset="1" stop-color="#E9C46A"/>
</linearGradient>
```

and:

```css
.name { fill:#F0F6FC; }
.tagline { fill:#C9D1D9; }
```

You can also update the badge colors in `README.md` by changing the hex values in the shields.io URLs.

## Palette reference

| Purpose | Color |
|---|---|
| Background | `#0D1117` |
| Teal accent | `#2A9D8F` |
| Gold accent | `#E9C46A` |
| Blue accent | `#2A5298` |
| Main text | `#F0F6FC` |
| Secondary text | `#C9D1D9` |
| Muted text | `#8B949E` |
| Neon cyan | `#22D3EE` |
| Neon purple | `#A78BFA` |
| Neon pink | `#F472B6` |
| Terminal green | `#3FB950` |
| Sunset orange | `#FB923C` |
| Sunset yellow | `#FACC15` |
| Ocean mint | `#5EEAD4` |
| Sakura rose | `#DB2777` |
| Galaxy lavender | `#C4B5FD` |
| Rainbow red | `#EF4444` |
| Editorial ink | `#111111` |
| Editorial paper | `#F5F3EE` |
| Forest emerald | `#34D399` |
| Arcade yellow | `#FDE047` |

## Add or remove sections

Templates are just Markdown. To remove a section, delete its heading and content.

To add a section, copy the pattern:

```markdown
## Section Title

Short introduction.

- Point one
- Point two
```

Keep sections short. A profile README is a summary, not a full resume.

## Change the tech stack badges

Find the badge block:

```markdown
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
```

Replace the label, color, and logo name. The badge generator is [shields.io](https://shields.io/).

## Add a contribution snake

The snake is optional and requires GitHub Actions.

1. Copy [`optional-snake-workflow.yml`](optional-snake-workflow.yml) to `.github/workflows/snake.yml` in your profile repository.
2. Commit and push.
3. Run the **Generate Snake** workflow from the Actions tab once.
4. Add the snake image to your README.

## Change the typing text

The typing line is a URL. Edit the `lines=` parameter:

```text
https://readme-typing-svg.demolab.com?font=Fira+Code&lines=Hello%2C+I%27m+YOUR+NAME;YOUR+ROLE
```

Each line is separated by `;`. Spaces can be written as `+` or `%20`.

## Use a hero snippet

The [snippets library](../snippets/README.md) contains standalone banners. Copy one into your `assets/` folder and reference it:

```html
<div align="center">
  <img src="./assets/snippet-neon.svg" alt="Profile banner" width="100%"/>
</div>
```

## Preview locally

Open any SVG file in a browser to preview the animation. It runs the same way GitHub loads it: as an image with no scripts.

If you have Python installed, you can also serve the folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` and click through the templates.
