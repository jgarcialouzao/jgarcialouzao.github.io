# Jose Garcia-Louzao academic website

A Quarto website designed for GitHub Pages.

## 1. Complete these items

1. Save the portrait from the current Google Site as `images/profile.jpg`.
2. Replace `YOUR-USERNAME` in `_quarto.yml` with your GitHub username.
3. Replace the generic LinkedIn URL in `_quarto.yml` with your profile URL.
4. Review the current-project placeholders in `projects.qmd`.
5. Check the policy-paper links. The titles and content are populated, but publisher page URLs can change.

## 2. Install the tools

- Git: https://git-scm.com/downloads
- Quarto: https://quarto.org/docs/get-started/
- Optional but recommended editor: https://code.visualstudio.com/

Verify in Terminal:

```bash
git --version
quarto --version
```

## 3. Preview locally

From this folder:

```bash
quarto preview
```

The browser updates while you edit the `.qmd` files.

## 4. Create the GitHub repository

For the clean address `https://YOUR-USERNAME.github.io`, create a public repository named exactly:

```text
YOUR-USERNAME.github.io
```

Do not add a README or license on GitHub because this folder already contains a README.

## 5. Upload with Git

Run from this folder, replacing the username:

```bash
git init
git branch -M main
git add .
git commit -m "Create academic website"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git push -u origin main
```

## 6. Render and enable GitHub Pages

Render the site:

```bash
quarto render
```

Commit the generated `docs` folder:

```bash
git add .
git commit -m "Publish website"
git push
```

On GitHub:

1. Open the repository.
2. Select **Settings**.
3. Select **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/docs**.
6. Select **Save**.

The first deployment normally takes a few minutes.

## 7. Routine updates

```bash
git pull
quarto preview
quarto render
git add .
git commit -m "Update publications"
git push
```

## File map

- `index.qmd`: biography and homepage
- `publications.qmd`: publications
- `projects.qmd`: current research
- `policy.qmd`: policy work
- `teaching.qmd`: present but hidden from navigation
- `_quarto.yml`: menus, profile links, and site settings
- `styles/site.css`: visual design
- `docs/`: generated after running `quarto render`
