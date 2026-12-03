# Setup Guide for Students

This guide walks you from zero to a published GitHub profile README.

## What is a profile README?

GitHub shows a special README on your profile page when you have a **public** repository with the same name as your username.

Example:

- Username: `alex`
- Repository: `alex/alex`
- File: `README.md` in the root of that repository

That README appears at `https://github.com/alex`.

> Do not fork this collection as your profile repository. Forks keep the original repo name. Create a new repository named exactly your username instead.

## Step 1: Create the profile repository

1. Open GitHub and click **New repository**.
2. Set the repository name to **your exact username**.
3. Set visibility to **Public**.
4. Do not add a README from GitHub if you plan to copy a template immediately.
5. Create the repository.

If you already have a profile repository, skip to Step 2.

## Step 2: Choose and copy a template

1. Open the [template gallery](README.md#choose-a-template).
2. Pick a style.
3. Copy the template's `README.md` and its `assets/` folder into your profile repository.

You can do this with Git:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_USERNAME.git
cd YOUR_USERNAME
# copy the template files into this folder
git add .
git commit -m "Add profile README"
git push
```

Or use the GitHub website:

1. Open the template folder.
2. Open each file.
3. Copy the content into a new file in your profile repository.
4. Recreate the `assets/` folder and upload the SVG files there.

Keep the same file paths. The template expects images at `./assets/hero.svg` and `./assets/footer.svg`.

## Step 3: Replace the placeholders

Search your copied `README.md` for these placeholders and replace them:

| Placeholder | Replace with |
|---|---|
| `YOUR_NAME` | Your display name |
| `YOUR_USERNAME` | Your GitHub username |
| `octocat` | Demo username in stats image URLs. Replace it with your GitHub username. |
| `YOUR_ROLE` | Your role or title |
| `YOUR_LOCATION` | Your city and country |
| `YOUR_UNIVERSITY` | Your school or university |
| `YOUR_CURRENT_FOCUS` | What you are learning now |
| `YOUR_TECH_STACK` | Technologies you use |
| `YOUR_INTERESTS` | Topics you enjoy |
| `YOUR_TOPICS` | Topics people can ask you about |
| `YOUR_GOAL` | What you are looking for |
| `YOUR_AVAILABILITY` | e.g. Open to internships |
| `YOUR_NOW_LEARNING` | One sentence about what you are learning |
| `YOUR_NOW_BUILDING` | One sentence about what you are building |
| `YOUR_NOW_EXPLORING` | One sentence about what you are exploring |
| `YOUR_EMAIL` | Your email address |
| `YOUR_TELEGRAM` | Your Telegram username |
| `YOUR_LINKEDIN` | Your LinkedIn username |
| `YOUR_PORTFOLIO` | Your portfolio URL |
| `PROJECT_NAME` | A project name |
| `PROJECT_URL` | A project link |
| `PROJECT_DESCRIPTION` | One sentence about the project |
| `PROJECT_STACK` | Technologies used |

Remove any row or section you do not need.

## Step 4: Personalize the banner

Open `assets/hero.svg` in any text editor. The visible text is near the bottom of the file.

Common text to edit:

- `Your Name`
- `YOUR NAME`
- `Student · Developer · Creator`
- `STUDENT • DEVELOPER • CREATOR`
- `Creative developer & designer`

Do not delete the `<style>` block unless you want to remove the animation.

## Step 5: Optional extras

### Add a contribution snake

1. Copy [`docs/optional-snake-workflow.yml`](docs/optional-snake-workflow.yml) into `.github/workflows/snake.yml` in your profile repository.
2. Commit and push.
3. Open the **Actions** tab and run **Generate Snake** once.
4. Add the snake image to your README:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_USERNAME/output/github-contribution-grid-snake-dark.svg"/>
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_USERNAME/output/github-contribution-grid-snake.svg"/>
</picture>
```

### Use a hero snippet only

If you only want a new banner, open the [snippets library](snippets/README.md), copy one SVG into your `assets/` folder, and add:

```html
<div align="center">
  <img src="./assets/snippet-dark.svg" alt="Profile banner" width="100%"/>
</div>
```

## Step 6: Publish

Commit and push your changes. Then open:

```text
https://github.com/YOUR_USERNAME
```

If the README does not appear immediately:

- Confirm the repository is public.
- Confirm the repository name matches your username exactly.
- Confirm the file is named `README.md` in the repository root.
- Refresh the page. GitHub may cache the profile for a moment.

## Common mistakes

**The repo name is wrong.**  
GitHub only uses a profile README from `<username>/<username>`. A repo called `my-profile` will not appear on your profile.

**The repository is private.**  
Profile READMEs require a public repository.

**The images are broken.**  
Keep the `assets/` folder and keep the same relative paths.

**The animations do not move.**  
GitHub may cache images. Try a hard refresh. Also check that you copied the `<style>` block inside the SVG.

**A third-party badge is broken.**  
External services can be temporarily unavailable. Remove that badge or try again later.

**The layout looks different on mobile.**  
GitHub README layouts are responsive. Prefer simple sections and wide images.

## Need more help?

- [Customization guide](docs/customization.md)
- [Compatibility notes](docs/compatibility.md)
- [FAQ](docs/faq.md)
