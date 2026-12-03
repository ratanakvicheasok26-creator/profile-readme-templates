# FAQ

## Why is my README not showing on my profile?

Check these first:

1. The repository is **public**.
2. The repository name is **exactly your username**.
3. The file is named `README.md` and is in the repository root.
4. You pushed the file to the default branch.

Example for username `alex`:

```text
alex/alex
└── README.md
```

## Do I need to fork this repository?

No. Do not fork it as your profile repository. Forks keep the original repository name, so GitHub will not treat your fork as your profile README.

Create a new public repository named after your username, then copy a template into it.

## Can I use a template without copying the assets?

If you only want a banner, copy the SVG into your own `assets/` folder. That gives you full control and avoids depending on another repository.

Hotlinking is possible:

```html
<img src="https://raw.githubusercontent.com/ratanakvicheasok26-creator/profile-readme-templates/main/snippets/assets/snippet-dark.svg" width="100%"/>
```

But copied files are more reliable and easier to customize.

## Why are the images broken?

Common causes:

- The `assets/` folder was not copied.
- The file was renamed.
- The path is wrong, for example `assets/hero.svg` instead of `./assets/hero.svg`.
- The SVG file has invalid XML after editing.

Open the SVG directly in a browser to check that it is valid.

## Why is the animation not moving?

- GitHub may be serving a cached image.
- Hard refresh the page.
- Open the raw SVG URL directly.
- Check that the `<style>` block inside the SVG was not removed.
- Some browsers or system settings disable motion.

If `prefers-reduced-motion` is enabled on your device, the SVG intentionally shows a static frame.

## Can I change the text inside the banner?

Yes. Open the SVG in a text editor and edit the text between the `<text>` tags. Keep the `class` attributes and the `<style>` block.

## Can I use these templates on an organization profile?

Organization profiles have a special `.github` repository with a `profile/README.md` file. The same SVG techniques work, but the repository setup is different from a personal profile.

## Can I remove the stats section?

Yes. Delete the section from `README.md`. The templates are designed to still look good without third-party services.

## Can I add my own sections?

Yes. Add normal Markdown headings, lists, tables, and links. Keep the profile short and easy to scan.

## Can I use my own colors?

Yes. Change the colors in the SVG gradients and CSS classes, and update the badge hex values in `README.md`. See the [customization guide](customization.md).

## Do I need a build step?

No. These are static Markdown and SVG files. You can edit everything on GitHub or in any text editor.

## Is the contribution snake required?

No. It is an optional extra. It requires a GitHub Actions workflow and is explained in the [customization guide](customization.md).

## Can I use this for a non-student profile?

Yes. Replace the student-oriented text with your own role, experience, and projects.
