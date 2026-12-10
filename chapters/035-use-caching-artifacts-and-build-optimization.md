# Use Caching, Artifacts, and Build Optimization

## Learning goals

Distinguish caches from artifacts, speed up repeatable builds without hiding failures, and keep the deployed Pages artifact traceable.

## Cache versus artifact

A cache reuses dependencies or intermediate data to make a later build faster. An artifact stores a specific build result or report so a later job or person can use that output. A Pages artifact is the output intended for deployment. Do not use a dependency cache as the published site artifact.

## Cache package downloads

A setup action can configure a package-manager cache keyed by a lockfile. For npm, a workflow may use setup-node with cache: npm and then still run npm ci. The cache is an optimization; correctness must not depend on a cache hit.

If a workflow becomes slower after adding a cache, inspect what is cached and whether the key changes on every run. Cache only stable, reusable data. Never put credentials or private generated files in a shared cache.

## Optimize the build

- Use a committed lockfile and deterministic package installation.
- Remove unused dependencies and plugins.
- Avoid rebuilding the same output in multiple jobs.
- Use a reasonable matrix, not every possible OS/version combination by default.
- Run fast tests before slower end-to-end checks when useful.
- Measure run time before and after a change.

Keep a final build check that confirms the expected output exists. A cache hit should never cause the workflow to skip required validation or use a stale site artifact.

## Exercises

1. What is the purpose of a cache?
2. What is the purpose of a Pages artifact?
3. Should a cache miss break a correct dependency install?
4. What safety concern applies to caches in public workflows?

## Challenge

Measure a site's workflow run, enable dependency caching, and compare several runs. Confirm the build still works after the cache is unavailable and that deployment uses the artifact from the current run.

## Answers

1. Reuse data such as downloaded dependencies to speed up later runs.
2. Store the exact generated static files for Pages deployment.
3. No. The workflow should install dependencies correctly without a cache.
4. Do not store secrets or untrusted data in caches that other workflows or contributors could access.
5. The optimization is successful when measured runs improve and a cache miss still builds and deploys the correct current output.

## Further reading

- [Caching dependencies in GitHub Actions](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows)
- [Storing workflow artifacts](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts)
- [GitHub Pages artifact action](https://github.com/actions/upload-pages-artifact)
