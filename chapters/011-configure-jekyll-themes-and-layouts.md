# Configure Jekyll Themes and Layouts

## Learning goals

Understand layouts, themes, includes, and site-wide configuration, then change the appearance of a Jekyll site without repeating markup.

## Layouts reduce repetition

A layout is a template around page content. A default layout can include the document shell, navigation, and footer once:

~~~html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>{{ page.title }} | {{ site.title }}</title>
  </head>
  <body>
    <header><a href="{{ '/' | relative_url }}">{{ site.title }}</a></header>
    <main>{{ content }}</main>
    <footer>Learning site</footer>
  </body>
</html>
~~~

Save the layout in _layouts/default.html. A page can select it using front matter. Jekyll's Liquid expressions insert page and site data when the site builds.

## Configure a theme

A theme supplies predefined styles and layouts. The configuration method depends on whether you use a supported remote theme, a gem-based theme, or a custom theme. Follow the exact current theme documentation and GitHub Pages plugin compatibility rules.

Example site configuration values:

~~~yaml
title: My Learning Site
description: Notes and tutorials
url: https://ACCOUNT.github.io
baseurl: /REPOSITORY
~~~

For a user site or a custom domain at the root, baseurl may be empty. For a project site, it often contains the repository path. Keep the values aligned with the published URL.

## Includes and navigation

A reusable include stores a small shared fragment such as a navigation list. Use includes to avoid copying the same HTML into every layout. Keep accessible labels and meaningful link text. Verify links after deployment because base URL settings affect generated paths.

## Exercises

1. What problem does a layout solve?
2. What does the content placeholder insert?
3. Why can baseurl differ between user and project sites?
4. Why should you verify a theme's Pages compatibility?

## Challenge

Create a default layout with a title, navigation, content area, and footer. Add two pages that use it. Configure site title and base path, then verify titles and links in the generated HTML.

## Answers

1. It shares the common page structure across many pages.
2. The page's rendered body content.
3. A project site is commonly published below the repository path; a user site is commonly at the domain root.
4. GitHub Pages supports a defined set of build behavior; an arbitrary plugin may not be available in the default build.
5. A correct layout is reused by both pages and generates working links under the site's actual URL prefix.

## Further reading

- [Jekyll layouts](https://jekyllrb.com/docs/layouts/)
- [Jekyll themes on GitHub Pages](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site)
- [Jekyll configuration](https://jekyllrb.com/docs/configuration/)
