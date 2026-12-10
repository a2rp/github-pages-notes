# Create a Custom GitHub Actions Pages Workflow

## Learning goals

Build and deploy a Pages artifact with GitHub Actions, understand job permissions, and keep pull request checks separate from publishing.

## Deployment stages

A reliable Pages workflow separates building from deployment:

1. Check out source.
2. Install the required toolchain and dependencies.
3. Run tests and generate production output.
4. Upload the output as a Pages artifact.
5. Deploy that artifact from a trusted event.

The Pages settings in the repository must use GitHub Actions as the publishing source. The deploy job needs the Pages and OIDC permissions required by the official deployment action.

## Example workflow

This sample assumes an npm site whose build output is dist. Verify action versions in their official repositories before adopting or updating them.

~~~yaml
name: Build and deploy Pages

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Configure Pages
        uses: actions/configure-pages@v5

      - name: Set up Node
        uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Test and build
        run: |
          npm test
          npm run build

      - name: Upload Pages artifact
        uses: actions/upload-pages-artifact@v5
        with:
          path: dist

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
      - name: Deploy
        id: deployment
        uses: actions/deploy-pages@v5
~~~

The build job has read-only repository permission and creates the artifact. The deployment job runs only for a push to main or a manual dispatch, not for a pull request. Give publishing access only to the deploy job. Use the versions in the current official GitHub workflow template if they differ from this learning example.

For a plain HTML site, remove dependency setup and the build command; upload the directory containing index.html. For another framework, change the setup commands and artifact path to match its production build output.

## Configure and verify

In repository Settings, set Pages to GitHub Actions. Push the workflow on the default branch, watch each job, then open the published URL. Check the deployment status and test pages and assets. For pull requests, confirm build checks run without publishing.

## Exercises

1. Why upload a Pages artifact rather than ask the deploy job to rebuild?
2. Why does the deploy job skip pull requests in this example?
3. Which two permissions does the deployment job need in this sample?
4. What must match the framework's build output?

## Challenge

Adapt the workflow to your project. Run tests on pull requests but deploy only from a trusted default-branch push. Confirm the uploaded artifact contains index.html at its root and configure the repository Pages source.

## Answers

1. It makes the tested build output explicit and transfers the same artifact to the deploy job.
2. Pull request code can be untrusted and should not automatically publish a site.
3. pages: write and id-token: write.
4. The artifact path must point to the directory that contains the generated site.
5. A correct solution keeps build/test available on PRs, conditionally deploys trusted events, and uploads the exact output folder.

## Further reading

- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [actions/upload-pages-artifact](https://github.com/actions/upload-pages-artifact)
- [actions/deploy-pages](https://github.com/actions/deploy-pages)
