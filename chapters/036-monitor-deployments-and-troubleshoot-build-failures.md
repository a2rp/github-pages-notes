# Monitor Deployments and Troubleshoot Build Failures

## Learning goals

Find Pages deployment status, read build logs, and diagnose common failures involving dependencies, output paths, and Jekyll.

## Follow a deployment from source to site

A deployment starts with a commit or workflow event, runs a build if configured, publishes output, and updates the Pages deployment. Check the repository's Actions page and deployment status rather than assuming a push succeeded. Pages settings show the current published URL and source.

## Read the first useful error

In a failed Actions run, open the failing job and identify the first meaningful error. Later messages may be consequences. Common causes include a dependency install failure, invalid configuration, unsupported plugin, test failure, missing index.html, wrong artifact path, or insufficient permissions.

For a branch-based Jekyll build, check the build error details and configuration. For a custom workflow, inspect each step: checkout, setup, install, build, output verification, upload, and deploy.

## A simple diagnosis checklist

- Did the workflow trigger for the intended branch/event?
- Did dependencies install from the expected lockfile?
- Did the build command return success?
- Is the expected output directory present?
- Does its root contain index.html?
- Did the artifact upload and deployment steps run?
- Are the site's base URL and asset paths correct?
- Is GitHub reporting a service incident?

Use safe diagnostics such as tool versions and directory listings. Never print all environment variables or tokens to debug a build.

## Exercises

1. Where should you inspect a failed custom workflow?
2. What should the root of the uploaded Pages artifact contain?
3. Why may a successful build still show a broken site?
4. Name two safe pieces of debugging information.

## Challenge

Simulate a wrong artifact path in a test branch. Use workflow logs to identify the failure, fix the path, and verify the deployed homepage and stylesheet. Record the error and resolution in a short troubleshooting note.

## Answers

1. The failing job and first meaningful error in its step logs.
2. The site's root files, usually including index.html and its assets.
3. Links can have the wrong base path, assets may be missing, or the browser may hit a different route.
4. Tool versions, current directory, repository status, and generated file listing.
5. The solution should link the failure evidence to the incorrect upload path, correct it, and confirm Pages deployment.

## Further reading

- [Troubleshooting Pages build failures](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-jekyll-build-errors-for-github-pages-sites)
- [Viewing workflow run logs](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/viewing-workflow-run-logs)
- [GitHub Status](https://www.githubstatus.com/)
