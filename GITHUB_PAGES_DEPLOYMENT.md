# Publishing Your Portfolio on GitHub Pages

## Recommended setup

Create TWO repositories:

1. `YOUR_USERNAME` — your GitHub profile repository
2. `almustapha-portfolio` — the website repository

## Step 1 — Create the website repository
On GitHub, create a new public repository named:

`almustapha-portfolio`

Do not add a README if you will upload these files directly.

## Step 2 — Upload the website
Upload everything inside the `site` folder:
- `index.html`
- `style.css`
- `README.md`
- `case-studies/`

The repository root should contain `index.html`.

## Step 3 — Enable GitHub Pages
Open:

Repository → Settings → Pages

Under "Build and deployment":
- Source: Deploy from a branch
- Branch: `main`
- Folder: `/ (root)`

Save.

After GitHub publishes the site, your address will normally be:

`https://YOUR_USERNAME.github.io/almustapha-portfolio/`

## Step 4 — Replace placeholders
Search the site for:
- `YOUR_EMAIL@example.com`
- `YOUR_USERNAME`

Replace them with your actual email, GitHub username and LinkedIn username.

## Step 5 — Create your profile README
Create a public repository named exactly your GitHub username.

Example:
`almustapha-yusuf`

GitHub will display its `README.md` on your profile.

Use the supplied profile README as your starting point.

## Step 6 — Add your portfolio link to applications
For a question asking for a portfolio, use:

`Portfolio: https://YOUR_USERNAME.github.io/almustapha-portfolio/`

## Important credibility rules
- Do not claim production experience for tools you only used in labs.
- Do not publish confidential Turing prompts, screenshots, datasets or client information.
- Label representative writing samples as representative.
- Keep your public claims consistent with your CV.
- Add GitHub links to actual code only when the code is genuinely yours.
