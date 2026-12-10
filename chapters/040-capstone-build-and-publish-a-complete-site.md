# Capstone: Build and Publish a Complete Site

## Learning goals

Create a small accessible static site, check it in a workflow, and publish it to GitHub Pages from a trusted branch. This capstone combines site structure, project paths, artifacts, workflow permissions, and deployment verification.

## Scenario and files

Create this structure in a practice repository:

~~~text
site/
  index.html
  styles.css
  about.html
.github/
  workflows/
    pages.yml
~~~

The site will be plain HTML and CSS, so no package manager or server-side runtime is needed.

Example site/index.html:

~~~html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>My Learning Site</title>
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <header>
      <h1>My Learning Site</h1>
      <nav aria-label="Main navigation">
        <a href="./">Home</a>
        <a href="about.html">About</a>
      </nav>
    </header>
    <main>
      <p>A small static site published with GitHub Pages.</p>
    </main>
  </body>
</html>
~~~

Add a site/about.html page with the same document structure and a link back to the homepage. Keep the files inside site so that the uploaded artifact has only website output.

## Add a Pages workflow

Create .github/workflows/pages.yml:

~~~yaml
name: Publish Pages site

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the repository
        uses: actions/checkout@v6

      - name: Configure Pages
        uses: actions/configure-pages@v5

      - name: Verify site files
        run: |
          test -f site/index.html
          test -f site/about.html
          test -f site/styles.css

      - name: Upload the Pages artifact
        uses: actions/upload-pages-artifact@v5
        with:
          path: site

  deploy:
    if: github.event_name != 'pull_request'
    needs: build
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy the artifact
        id: deployment
        uses: actions/deploy-pages@v5
~~~

Action releases and runner requirements can change. Before using the example, confirm current versions and compatibility in the official action repositories and GitHub's Pages workflow documentation. In repository Settings, set Pages to GitHub Actions.

The build job checks the source and uploads only the site folder. Pull requests run that build, but the deploy job is skipped. A push to main or a manual run can deploy after the artifact is ready. Configure branch rules and environment protection in repository settings if you need stronger approval controls.

## Verify the result

1. Open a pull request and confirm build checks pass without deploying.
2. Merge a reviewed change to main or use manual dispatch.
3. Check that the build and deploy jobs succeed.
4. Open the Pages URL shown in the deployment or repository settings.
5. Test the homepage, About link, CSS, narrow-screen layout, and browser console.
6. Change one heading and confirm a later deployment updates the public site.

The site uses relative links so its pages and stylesheet can work under a project repository path. For a generator-based site, configure its base path separately.

## Security and maintenance review

- Only deploy from a trusted branch or approved manual run.
- Keep the workflow's default token permission read-only.
- Give Pages and OIDC permissions only to the deployment job.
- Do not add private keys or secrets to the site folder.
- Review third-party action sources and update versions deliberately.
- Keep a rollback path: a revert to a known-good commit can rebuild and redeploy the site.

## Exercises

1. Why does the workflow upload site instead of the entire repository?
2. Which job receives pages: write and id-token: write?
3. What happens to the deploy job on a pull request?
4. Why use relative links in the sample?
5. What should you test after a successful deployment?

## Challenge

Extend the site with a custom 404 page and a responsive navigation layout. Add a basic link or HTML check to the build job. Deploy from a protected main branch, verify the Pages URL, and document how to revert a broken site.

## Answers

1. The site folder contains only the files meant to be public; uploading the whole repository could publish unrelated source or data.
2. The deploy job only.
3. It is skipped because the condition excludes pull_request events.
4. Relative links are less likely to omit the repository prefix on a project site.
5. Homepage, navigation, styles, nested URLs, mobile layout, and browser-console/network errors.
6. A complete capstone passes build checks, uploads the exact static site output, skips PR deployment, deploys a trusted commit, and documents rollback.

## Further reading

- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- [actions/configure-pages](https://github.com/actions/configure-pages)
- [actions/upload-pages-artifact](https://github.com/actions/upload-pages-artifact)
- [actions/deploy-pages](https://github.com/actions/deploy-pages)
