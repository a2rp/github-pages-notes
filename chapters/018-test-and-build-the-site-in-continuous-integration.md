# Test and Build the Site in Continuous Integration

## Learning goals

Run checks before publishing, detect broken links and missing output early, and keep pull request validation separate from deployment.

## What site CI can check

A useful site workflow can check formatting, validate HTML, run tests for interactive JavaScript, check links, and build the production site. The right checks depend on the project. Start with checks that catch likely mistakes without making contributions unnecessarily difficult.

For a Node site, declare commands in package.json:

~~~json
{
  "scripts": {
    "test": "node --test",
    "build": "vite build"
  }
}
~~~

Then CI can install from its lockfile, run tests, build, and verify the output folder. Add an HTML or link checker only after checking its behavior with the site's internal URL base and external links.

## Pull request workflow

~~~yaml
name: Site checks

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm

      - run: npm ci
      - run: npm test
      - run: npm run build
      - run: test -f dist/index.html
~~~

This job only checks and builds. It has no Pages deployment permissions. A separate deploy workflow or job can publish after a trusted push passes. For a plain HTML project, replace the Node steps with appropriate checks and verify the selected folder contains index.html.

## Preview carefully

A passing build does not guarantee visual quality. Preview the generated site locally or through a controlled preview environment. Check navigation, keyboard operation, mobile layout, image loading, and console errors.

## Exercises

1. Why run a production build in CI?
2. What does checking for dist/index.html catch?
3. Should a test-only pull request job have Pages write permission?
4. Name two user-visible checks beyond a green build.

## Challenge

Add a pull request check that runs the project's test command, builds the site, and verifies the homepage exists. Create a deliberately broken link on a branch and add a link check that catches it.

## Answers

1. It catches build errors before a change is merged or deployed.
2. It catches a missing or incorrectly named output directory or homepage.
3. No, it only needs read access and should not be able to deploy.
4. Check keyboard navigation, responsive layout, links, images, and browser console errors.
5. The workflow should fail when tests/build fail or the homepage is missing and should not grant deployment permissions.

## Further reading

- [Building and testing in GitHub Actions](https://docs.github.com/en/actions/automating-builds-and-tests)
- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
