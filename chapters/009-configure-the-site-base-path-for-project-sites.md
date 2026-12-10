# Configure the Site Base Path for Project Sites

## Learning goals

Explain the repository prefix in a project-site URL, configure a static-site generator's base path, and test generated asset links.

## Why a base path matters

A project site commonly lives under a path like /repository-name/. If a generated page requests /assets/main.css, the browser looks at the domain root. The actual stylesheet may live under /repository-name/assets/main.css.

The built HTML must use URLs that match the published location. Many generators provide a base URL or base path option to add the repository prefix during the build.

## Example: Vite

For a project site with repository name my-project, a Vite config may use:

~~~javascript
import { defineConfig } from "vite";

export default defineConfig({
  base: "/my-project/"
});
~~~

The exact configuration depends on the tool and deployment URL. For a user site or a custom domain served at the root, the base value is often different. Do not copy a project-name value to a differently named repository.

## Example: links in plain HTML

If files are deployed under /my-project/, relative references are often safer for pages stored alongside one another:

~~~html
<link rel="stylesheet" href="./assets/site.css">
<a href="./about.html">About</a>
~~~

For nested pages, relative paths need adjustment or a deliberate site-wide URL strategy. Static generators can provide helpers that prepend the configured base URL.

## Validate the built files

After building, search the output HTML for CSS, script, and image URLs. Test the deployed site from its project URL, open the Network panel, and verify every asset request returns successfully. Also test a nested page after refreshing it directly.

A local development server often serves the project from /, which can hide a wrong production base path. Test a production build under the same prefix when your tool supports it.

## Exercises

1. What is a base path for a project site?
2. Why may a leading slash in /assets/site.css point to the wrong location?
3. What must match the configured base in the Vite example?
4. Why is testing only on localhost insufficient?

## Challenge

Build a small Vite site for a repository named demo-site. Configure the project base, create a CSS and image reference, inspect the production output, and explain what would need to change for a user site at the domain root.

## Answers

1. The URL prefix under which generated site files are published.
2. A leading slash starts at the domain root and omits the repository path prefix.
3. The repository path segment in the deployed project URL.
4. A local server often uses a root path and can hide incorrect production URLs.
5. Use base: "/demo-site/" for that project-site path, then verify built asset URLs. For a site served at the domain root, use the root configuration appropriate to the generator and hosting setup.

## Further reading

- [Vite public base path](https://vite.dev/guide/build#public-base-path)
- [About GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages)
