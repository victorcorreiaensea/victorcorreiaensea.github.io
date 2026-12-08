Portfolio source for https://Vickycorreia.github.io/

## Authentication and publishing

Visitors request static HTML pages and their assets from GitHub Pages. Project
links in `index.html` open the corresponding HTML files directly. The site has
no application accounts, password flow, session cookies, or access tokens.
`assets/language.js` and `assets/site-audio.js` use local storage for visitor
preferences. The audio script's internal tokens track pending audio operations.

GitHub Actions builds the site with Jekyll, uploads the build artifact, and
deploys it to GitHub Pages. In the standard Pages deployment flow,
`GITHUB_TOKEN` authorizes the deployment API call and a job-scoped OIDC token
attests to the workflow and Git ref. These credentials are used by the
deployment job. See the [GitHub Pages deployment action](https://github.com/actions/deploy-pages#oidc)
for the permission and token details.
