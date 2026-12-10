# Use Supported Jekyll Plugins and Dependencies

## Learning goals

Declare Jekyll dependencies, understand why the default Pages build supports a limited plugin set, and choose a custom workflow when a plugin is not supported.

## What a plugin does

A Jekyll plugin can add build behavior such as a sitemap, feed, or other generated content. A plugin runs during the build, so it can read source files and execute code in the build environment. Use dependencies from trusted sources and keep them maintained.

## Default Pages build

When GitHub builds a Pages source with the default Jekyll pipeline, it supports a documented set of plugins and build behavior. An arbitrary plugin declared in a local Gemfile may work on your computer but not in the default remote build. Check the current GitHub Pages dependency and plugin documentation before selecting this path.

A Gemfile declares gems, for example:

~~~ruby
source "https://rubygems.org"

gem "jekyll"
gem "github-pages"
~~~

The github-pages gem helps reproduce the GitHub Pages Jekyll environment locally. Use the dependency versions recommended by the current docs and commit the generated Gemfile.lock when the workflow expects reproducible dependencies.

## When to use a custom Actions build

If a site needs a plugin outside the default supported set, use a custom workflow that installs the project's declared dependencies and builds the site. This provides control but also makes you responsible for Ruby versions, dependency updates, build failures, and security review.

A build should be repeatable. Keep plugin declarations in the project, avoid installing unpinned arbitrary packages during every run, and review security alerts. Do not run an untrusted pull request with deployment credentials.

## Example configuration

~~~yaml
plugins:
  - jekyll-sitemap
~~~

The configuration name alone does not install a plugin. It must be available to the build environment through the correct dependency setup.

## Exercises

1. Why may a plugin work locally but fail in the default Pages build?
2. What does a Gemfile declare?
3. What responsibility comes with a custom Jekyll workflow?
4. Why is a lockfile useful?

## Challenge

Pick a plugin for a practice site. Check whether it is supported by the default Pages build. If it is unsupported, outline the custom workflow steps required to install dependencies and build it safely.

## Answers

1. The default build has a defined supported plugin set and may not install arbitrary project gems.
2. Ruby gem dependencies for the project.
3. Maintaining the runtime, dependency installation, build, and security of that custom pipeline.
4. It records resolved versions so builds can be more repeatable.
5. A valid plan verifies plugin support first; for a custom build it declares the gem, installs from the lockfile, builds, and uploads only generated static output.

## Further reading

- [Jekyll plugins on GitHub Pages](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-plugins-to-a-github-pages-site)
- [GitHub Pages dependency versions](https://pages.github.com/versions/)
- [Jekyll plugins](https://jekyllrb.com/docs/plugins/)
