<div align="center">

<img src="snippets/assets/snippet-dark.svg" alt="Animated profile banner" width="100%"/>

</div>

<h1 align="center">Profile README Templates</h1>

<p align="center"><strong>Copy a template. Replace the placeholders. Publish a profile that looks like you.</strong></p>

<p align="center">
<img src="https://img.shields.io/badge/Templates-6-2A9D8F?style=for-the-badge" alt="6 templates"/>
<img src="https://img.shields.io/badge/Hero%20snippets-6-E9C46A?style=for-the-badge" alt="6 hero snippets"/>
<img src="https://img.shields.io/badge/Made%20for-Students-2A5298?style=for-the-badge" alt="Made for students"/>
</p>

<p align="center">
<a href="SETUP.md">Setup guide</a> ·
<a href="#choose-a-template">Choose a template</a> ·
<a href="snippets/README.md">Hero snippets</a> ·
<a href="docs/customization.md">Docs</a>
</p>

<br>

## Why this repo exists

Many students know they should set up a GitHub profile, but they are not sure what to put on it or how to make it look good.

This collection gives you:

- **6 complete profile README templates** in different styles.
- **6 drop-in animated hero banners** if you only want a small upgrade.
- **Animated SVG artwork** that works inside GitHub README images.
- **Beginner-friendly setup steps** for creating the special profile repository.
- **Clear placeholders** so you can personalize everything without guessing.

No design tools, JavaScript, or build step required.

<br>

## Choose a template

<table>
<tr>
<td width="50%" valign="top">
<a href="templates/01-github-dark-minimal/"><img src="templates/01-github-dark-minimal/assets/hero.svg" alt="GitHub Dark Minimal preview" width="100%"/></a>
<b>GitHub Dark Minimal</b><br/>
Clean, professional, and subtle. Best for a first serious profile.<br/>
<b>Difficulty:</b> Beginner
</td>
<td width="50%" valign="top">
<a href="templates/02-neon-cyberpunk/"><img src="templates/02-neon-cyberpunk/assets/hero.svg" alt="Neon Cyberpunk preview" width="100%"/></a>
<b>Neon Cyberpunk</b><br/>
Bold colors, glow, and motion. Best if you want to stand out.<br/>
<b>Difficulty:</b> Intermediate
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="templates/03-terminal-retro/"><img src="templates/03-terminal-retro/assets/hero.svg" alt="Terminal Retro preview" width="100%"/></a>
<b>Terminal Retro</b><br/>
Typewriter text and a developer-terminal vibe.<br/>
<b>Difficulty:</b> Beginner
</td>
<td width="50%" valign="top">
<a href="templates/04-gradient-glass/"><img src="templates/04-gradient-glass/assets/hero.svg" alt="Gradient Glass preview" width="100%"/></a>
<b>Gradient Glass</b><br/>
Colorful gradients, glass panels, and a design-forward feel.<br/>
<b>Difficulty:</b> Intermediate
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="templates/05-clean-student-starter/"><img src="templates/05-clean-student-starter/assets/hero.svg" alt="Clean Student Starter preview" width="100%"/></a>
<b>Clean Student Starter</b><br/>
Friendly, simple, and guided. Best if this is your first profile README.<br/>
<b>Difficulty:</b> Beginner
</td>
<td width="50%" valign="top">
<a href="templates/06-creative-portfolio/"><img src="templates/06-creative-portfolio/assets/hero.svg" alt="Creative Portfolio preview" width="100%"/></a>
<b>Creative Portfolio</b><br/>
Bold hero, project table, and room to show your personality.<br/>
<b>Difficulty:</b> Advanced
</td>
</tr>
</table>

<br>

## Which one should I choose?

- **This is my first profile:** Clean Student Starter.
- **I want clean and professional:** GitHub Dark Minimal.
- **I want something bold:** Neon Cyberpunk.
- **I like terminals and code:** Terminal Retro.
- **I care about design:** Gradient Glass.
- **I want to show projects:** Creative Portfolio.
- **I only want a banner:** use a [hero snippet](snippets/README.md).

<br>

## Quick start

1. Create a **public** repository named exactly your GitHub username: `YOUR_USERNAME/YOUR_USERNAME`.
2. Open a template folder and copy its `README.md` and `assets/` folder into your profile repo.
3. Replace the placeholders listed in the template's `SETUP.md`, including the demo stats username `octocat`.
4. Commit and push.
5. Open `https://github.com/YOUR_USERNAME`.

Read the full [setup guide](SETUP.md) for screenshots-free, step-by-step instructions and common mistakes.

> Important: do **not** fork this collection as your profile repository. GitHub only shows a profile README from a public repo whose name matches your username.

<br>

## What is inside each template

```text
templates/01-github-dark-minimal/
├── README.md          # the profile content you copy
├── SETUP.md           # placeholders and customization notes
└── assets/
    ├── hero.svg       # animated banner
    └── footer.svg     # animated footer
```

Each template includes a hero, about section, tech stack, GitHub activity, contact links, and a footer. Sections you do not need can simply be deleted.

Stats previews use the real demo account `octocat` so they never show an error. Replace `octocat` with your GitHub username when you copy a template.

<br>

## Hero-only snippets

Want to keep your current README and only upgrade the banner? The [snippets library](snippets/README.md) has six animated banners you can copy or hotlink.

<br>

## How the animations work

- Animations are written inside each SVG using CSS `@keyframes` and, in a few cases, SVG SMIL.
- GitHub renders SVG images in READMEs but blocks JavaScript, external fonts, and external image requests inside them.
- Every SVG is self-contained and includes a `prefers-reduced-motion` rule, so visitors who disable motion see a clean static frame.
- External badges and stats are optional; the templates still look good if you remove them.

More details: [compatibility notes](docs/compatibility.md).

<br>

## Customization

- Change names, roles, links, and sections in `README.md`.
- Change banner text by editing the SVG in a text editor.
- Change colors inside the SVG `<style>` block and gradient definitions.
- Add a contribution snake, more stats, or a project table with the [customization guide](docs/customization.md).

<br>

## Credits

These templates use optional public services that many GitHub profiles rely on:

- [Shields.io](https://shields.io/) for badges
- [Readme Typing SVG](https://github.com/DenverCoder1/readme-typing-svg) for typing text
- [GitHub Profile Summary Cards](https://github.com/vn7n24fzkq/github-profile-summary-cards) for summary and language cards
- [Streak Stats](https://github.com/DenverCoder1/github-readme-streak-stats) for streak cards
- [Platane/snk](https://github.com/Platane/snk) for the optional contribution snake

The custom SVG banners, footers, and snippets in this repository are original assets made for this collection.

<br>

## License

MIT. Use, edit, and share the templates freely. Attribution is appreciated but not required.
