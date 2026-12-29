# Noisargik.com — Smart Converter & Calculator

A responsive Bengali-first converter and calculator website built with React, TypeScript and Vite. Includes GitHub Pages deployment workflow.

## Included tools
- Land area converter (square metre, decimal/shatok, katha, bigha, acre, hectare, square feet)
- Weight, length and volume converters
- Age calculator with exact years/months/days and days until next birthday
- Rectangle area calculator
- Land price calculator
- Number to Bengali words
- Preliminary construction material estimator

## Run locally
1. Install Node.js 20 or newer.
2. Extract this ZIP and open the folder in Terminal.
3. Run `npm install`
4. Run `npm run dev`
5. Open the local URL shown by Vite.

## Publish on GitHub Pages
1. Create a new GitHub repository (for example `noisargik`).
2. Upload/push all files and folders from this ZIP to the repository root. Keep the `.github/workflows/deploy.yml` file.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **GitHub Actions** as the source.
5. Push to the `main` branch. The workflow automatically builds and publishes the site.
6. The site URL will be `https://YOUR-USERNAME.github.io/noisargik/`.

For a custom domain, configure `noisargik.com` DNS at your domain provider and add the domain in **Settings → Pages**. GitHub Pages custom-domain and DNS setup must be completed in your GitHub account.

## Notes
- Calculations run in the browser; no account or database is required.
- Land conversion factors are common reference approximations. Local land-unit conventions can vary by region; verify before legal or financial use.
- Construction estimates are rough planning estimates, not engineering specifications.
- The UI currently includes a Bengali/English language toggle; the tool labels and calculation experience are Bengali-first in this initial release.
