# Build a Site with a Static-Site Generator

## Learning goals

Understand the source-to-output build process, run a generator locally, and configure a workflow to publish generated files.

## What a generator does

A static-site generator combines source files and configuration into ready-to-serve HTML, CSS, JavaScript, and assets. Source may include Markdown, templates, data, and components. The output directory might be named dist, build, public, or _site depending on the tool.

~~~text
source + configuration + dependencies
              -> build command
              -> output directory
              -> Pages deployment
~~~

The generator does not create a server for each visitor. It creates static files before deployment.

## Build locally first

For a JavaScript project, common commands may look like:

~~~sh
npm ci
npm run build
~~~

For a Python-based generator, the commands might instead install the declared Python requirements and call that tool's documented build command. Always use the project's actual package manager and scripts.

After building, inspect the output. Confirm its homepage and assets exist. Do not assume the output folder name from another project.

## Build safely in CI

A workflow should check out the intended commit, select the required runtime, install from the lockfile, run tests, build, verify the output folder, and upload that folder for Pages. Avoid putting secrets into static output. Anything included in the published artifact can be downloaded by visitors.

Use a production build for deployment, because development servers may use different asset paths, optimizations, or environment settings. Test the project-site base path from Chapter 009.

## Exercises

1. What is the input to a static-site build?
2. Where should the workflow's Pages artifact come from?
3. Why inspect the build output before upload?
4. Is a development server's output always identical to a production build?

## Challenge

Use any static-site generator to build a small site. Record the install and build commands, the output directory, and a check that proves the output contains a homepage. Explain where to set a project-site base path.

## Answers

1. Source content, templates/components, configuration, and declared dependencies.
2. The actual generated output directory.
3. It catches build failures, wrong paths, and missing homepage/assets before deployment.
4. No. Development and production modes can differ.
5. A complete answer names the generator commands, verifies its output, and configures the generator to use the site's deployed path.

## Further reading

- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [Vite production build](https://vite.dev/guide/build)
