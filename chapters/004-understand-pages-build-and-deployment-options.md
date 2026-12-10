# Understand Pages Build and Deployment Options

## Learning goals

Choose between branch publishing and a custom Actions workflow, understand where the build happens, and match the publishing method to the site.

## Two publishing approaches

GitHub Pages can publish from a selected branch and folder, or deploy files produced by a GitHub Actions workflow. Branch publishing is convenient for a plain site or a supported Jekyll setup. A custom workflow is useful when the site needs a specific toolchain, build command, tests, or a deliberate deployment pipeline.

### Branch publishing

You select a branch and either its root or a supported docs folder in repository Settings. GitHub builds and publishes from that location. A new commit to the chosen source can trigger publication.

### Custom Actions workflow

A workflow checks out the repository, builds the site if necessary, uploads the generated directory as a Pages artifact, then deploys that artifact. The workflow can run tests before publication and can use protected deployment environments.

The important distinction is source versus output. Source may include templates and source code; output is the final static site that visitors receive.

## Decision guide

Choose branch publishing when the source is already ready-to-serve files and a basic build is sufficient. Choose custom Actions when you need an unsupported generator, a controlled dependency setup, linting/tests, or separate build and deploy steps.

Avoid adding a complicated workflow just because Actions exists. Use the simplest method that reliably builds the files you intend to publish.

## A mental picture

~~~text
Repository source
   -> selected branch/folder or workflow checkout
   -> optional build and tests
   -> published static files
   -> visitor's browser
~~~

A successful workflow does not guarantee a correct visual site. Check the deployment URL, pages, links, and assets after publication.

## Exercises

1. What is the advantage of branch publishing for a plain HTML site?
2. When might a custom Actions workflow be useful?
3. What is the difference between source and generated output?
4. Does a green workflow prove every page looks correct in a browser?

## Challenge

For each case, choose a publishing approach and explain why: (a) one index.html and CSS file; (b) a site generator that must be installed at a pinned version and tested; (c) a simple docs folder containing ready-to-serve files.

## Answers

1. It requires little workflow configuration when files are already ready to serve.
2. When you need controlled build tools, tests, custom generators, or a multi-stage deployment.
3. Source is what developers edit; output is the generated static files that visitors receive.
4. No. Open the deployed site and verify routes, links, styling, and assets.
5. (a) branch publishing is simple; (b) custom Actions offers toolchain and test control; (c) branch publishing from docs can be appropriate if the files are ready.

## Further reading

- [Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
