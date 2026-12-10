# Understand the Pages Source Folder and Output

## Learning goals

Distinguish a source folder from a published output folder, choose the correct artifact path, and recognize why folder mistakes create 404 pages.

## Source and output are different ideas

For a hand-written site, the source files may already be the output: index.html, styles.css, and images can be served directly. For a generated site, source might contain Markdown, templates, configuration, and component code. The build tool transforms those inputs into a directory such as _site, dist, build, or public.

A simple transformation looks like:

~~~text
Markdown and templates -> site generator -> _site/index.html and assets
~~~

The Pages deployment must receive the generated output, not necessarily the repository root. If the build writes to dist but the workflow uploads public, the upload may be empty or incomplete.

## Inspect output before deployment

Run the project's build command locally. Then inspect the directory:

~~~sh
npm run build
find dist -maxdepth 2 -type f
~~~

On Windows PowerShell, you can inspect it with:

~~~powershell
Get-ChildItem dist -Recurse -File
~~~

Confirm that the output contains an index.html and the assets referenced by that page. Check the generator configuration to learn the output path rather than guessing.

## Pages artifact shape

A custom Pages workflow uploads a folder as a Pages artifact. The upload action's supported inputs and artifact rules should be checked in its current official documentation. The folder usually represents the root of the site, so the homepage should be at the artifact root, not one directory deeper.

For example, if your build produces dist/index.html, the artifact should contain index.html at its top level. Uploading the parent directory may produce a site whose homepage is unexpectedly at /dist/.

## Exercises

1. What is the output folder of a generated site?
2. Where should index.html appear inside the Pages artifact?
3. If a workflow uploads the wrong path, what symptoms might you see?
4. Name a command to inspect generated output on Windows.

## Challenge

Build a small static site, identify its output directory, inspect the first few levels, and write down the exact folder your Pages workflow should upload. Confirm the artifact root contains index.html.

## Answers

1. The folder containing generated, ready-to-serve static files; common names include _site, dist, build, or public.
2. At the artifact root.
3. Missing homepage, 404, missing styles, empty deployment, or URLs that include an unwanted extra directory.
4. Get-ChildItem dist -Recurse -File.
5. The right path is the generated directory whose top level contains the site's index.html and referenced assets.

## Further reading

- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [Upload Pages artifact action](https://github.com/actions/upload-pages-artifact)
