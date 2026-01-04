# BP_HTML_09TWND

A clean and minimal starter template for building static HTML projects using **Tailwind CSS**.  
This repo is designed for simple prototypes, landing pages, student projects, or any environment where you want Tailwind without complex frameworks.

---

If you don’t want to use Git, you can download the project as a ZIP:

1. Go to the repository page  
   https://github.com/bureaupixel/BP_HTML_09TWND
2. Click the green **Code** button  
3. Choose **Download ZIP**  
4. Extract the ZIP file on your computer  

Now you have the project folder ready to use.

---

# 📦 Install Dependencies

Open the extracted folder in your terminal:

cd BP_HTML_09TWND

Then install everything needed:
npm install

## Build Tailwind (Watch Mode)
Run:

npm run build

- Watch for changes in your HTML/CSS files
- Keep this running while you're working

Using terminal


How Tailwind Works Here

You write classes directly in `index.html`.
Tailwind scans the project based on:
content: ["./*.html"]

Tailwind outputs the generated CSS into:

`dist/output.css`

The HTML links to this file:

`<link href="./dist/output.css" rel="stylesheet">`

Customization

Edit Tailwind Settings

Modify `tailwind.config.js` to:

- Add custom colors
- Extend fonts
npm install
npm run build
# or for live reload + build:
npm run dev

Troubleshooting — Node / npm

If `npm run build` fails with `command not found: npm` or `node` is missing, follow these steps:

- Quick install with Homebrew (macOS):

```bash
brew install node
```

- Recommended: install via nvm (lets you manage Node versions):

```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
# then open a new shell and run:
nvm install --lts
```

Project quick-check script

There's a small helper script at `scripts/check-env.sh` that verifies whether `node` and `npm` are available and prints next steps. Make it executable and run it:

```bash
chmod +x scripts/check-env.sh
./scripts/check-env.sh
```

Once Node/npm are installed, run in the project root:

```bash
npm install
npm run build    # starts tailwind in watch mode
# or for live reload + build:
npm run dev
```

If you want, run the above and paste the terminal output here; I will continue and verify the build and open `index.html` for you.

## Deploying to Netlify

This project can be deployed to Netlify as a static site. I added a `netlify.toml` file that runs `npm run build:once` before publishing the repo root (so `dist/output.css` is generated at deploy time).

Quick steps on Netlify:

1. Create a new site from Git and connect your repository.
2. Netlify will detect the `netlify.toml` build command. If it doesn't, set the Build command to:

```
npm run build:once
```

and the Publish directory to:

```
.
```

3. Trigger a deploy. After the build step completes, all HTML pages and assets will be available at their normal URLs (e.g. `/index.html`, `/3-schetsen.html`, etc.).

Netlify & GitHub Actions (automatic deploy)

If you want builds and deploys to happen automatically on push, I added two files:

- `.github/workflows/ci-build.yml` — builds and runs checks on push/PR.
- `.github/workflows/netlify-deploy.yml` — builds and (optionally) deploys to Netlify on push to main/master.

To enable Netlify deploys via GitHub Actions you need to add two repository secrets:

1. `NETLIFY_AUTH_TOKEN` — your Netlify personal access token.
2. `NETLIFY_SITE_ID` — the Site ID of the Netlify site (found in Site settings > Site details).

Once the secrets are set, pushes to `main` will automatically build and deploy the site.

Running the image rename script (optional, recommended)

If you prefer clean filenames (no spaces/special chars) you can run a helper locally that renames files in `assets/images` and updates all HTML references.

Make it executable and run:

```bash
chmod +x scripts/rename-images.sh
./scripts/rename-images.sh
```

This will write a `scripts/rename_map.json` file with a mapping of original -> new filenames so you can review changes.

Add a Netlify badge to the README (optional)

Once your site is connected to Netlify you can add a build/deploy status badge to the top of this README. Use the following markdown and replace <SITE_ID> and <SITE_NAME> with values from your Netlify Site settings:

```
[![Netlify Status](https://api.netlify.com/api/v1/badges/<SITE_ID>/deploy-status)](https://app.netlify.com/sites/<SITE_NAME>/deploys)
```

To find your Site ID: go to your Netlify site, open Site settings -> Site details -> Site information -> Site ID. Or use the Netlify CLI (`netlify sites:list`) if you have it configured.

### Netlify status badge (optional)

After your site is deployed you can add a Netlify status badge to the top of this README. Replace <SITE_ID> and <SITE_NAME> with your values:

```
[![Netlify Status](https://api.netlify.com/api/v1/badges/<SITE_ID>/deploy-status)](https://app.netlify.com/sites/<SITE_NAME>/deploys)
```

Example usage (replace values):

```
[![Netlify Status](https://api.netlify.com/api/v1/badges/12345678-aaaa-bbbb-cccc-1234567890ab/deploy-status)](https://app.netlify.com/sites/my-site-name/deploys)
```

## About the "vertical-align" lint warning

You may see a linter warning like: "Property is ignored due to the display. With 'display: block', vertical-align should not be used." — this comes from tools (e.g. stylelint) flagging Tailwind's base styles. Tailwind intentionally sets replaced elements (images, videos, svg, etc.) to `display: block` and also includes `vertical-align: middle` in the preflight (CSS Remedy). This pairing is deliberate and safe, but can trigger linters.

What I changed in this repo to address it:

- I added `class="inline-block align-middle"` to image elements across the HTML where inline alignment is useful. That makes those images `display:inline-block` and avoids the lint warning for the elements that need inline layout.
- I added a small override in `src/input.css` so you can target images with the class if you prefer a CSS-based approach:

   ```css
   img.inline-block, img.align-middle, img.inline-block.align-middle {
      display: inline-block;
      vertical-align: middle;
   }
   ```

- I added `.stylelintignore` with `dist/` so stylelint will ignore the generated Tailwind CSS in `dist/output.css` (that file is machine-generated and contains the intentional pairing).

Options you can still choose:

- Leave Tailwind as-is and ignore the lint warning (safe).
- Add `class="inline-block align-middle"` only where you need inline behavior (already applied across the site).
- Remove the override in `src/input.css` and instead run a local rebuild if you prefer the original Tailwind base.

If you want, I can instead remove the `inline-block align-middle` additions and rely solely on linter config; tell me which you prefer.

## Manually run the GitHub Actions workflows

If you want to trigger the CI build or the Netlify deploy from the GitHub UI (without pushing a commit), you can run the workflows manually:

1. Go to the repository on GitHub → Actions.
2. Select the workflow you want to run ("CI - Build & Check" or "Deploy to Netlify").
3. Click the green **Run workflow** button on the right. Choose the branch (usually `main`) and click **Run workflow**.

Note: the Netlify deploy workflow will only attempt to deploy if the repository secrets `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` are set in **Settings → Secrets and variables → Actions**.
