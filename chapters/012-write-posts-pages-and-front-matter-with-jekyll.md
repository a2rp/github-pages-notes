# Write Posts, Pages, and Front Matter with Jekyll

## Learning goals

Create Markdown pages and blog posts, add YAML front matter, and understand how Jekyll turns source content into published URLs.

## Front matter

Front matter is a YAML block at the top of a Jekyll file, surrounded by three dashes. It can set a title, layout, permalink, or other page data:

~~~yaml
---
layout: default
title: About this site
permalink: /about/
---
~~~

Below the closing dashes, write Markdown or HTML content:

~~~markdown
# About

This site collects beginner-friendly examples.
~~~

Jekyll reads the front matter during the build and inserts the content into the selected layout. Keep indentation valid because YAML treats whitespace as structure.

## Pages and posts

Pages are usually stable sections such as About, Contact, or documentation pages. Posts are dated entries stored under _posts, with filenames conventionally starting with a date such as 2026-12-10-first-post.md. A post usually includes front matter:

~~~yaml
---
layout: post
title: My first note
date: 2026-12-10
---
~~~

The generated URL depends on the site's permalink configuration and build settings. Check the output rather than assuming a URL pattern.

## Link between pages

Use Jekyll's relative_url filter when generating site-local links so the configured base path is respected:

~~~liquid
<a href="{{ '/about/' | relative_url }}">About</a>
~~~

Avoid hardcoding the github.io domain throughout the content if the site may later use a custom domain.

## Exercises

1. What marks the start and end of YAML front matter?
2. Give one example of a page and one example of a post.
3. Why use a relative_url filter in a project site?
4. What does the layout field select?

## Challenge

Add an About page with front matter and Markdown content, create one dated post, and add a homepage link to the About page. Build the site and inspect the generated URLs.

## Answers

1. A line containing three dashes begins and ends front matter.
2. About is a page; a dated article in _posts is a post.
3. It prepends the configured base path so project-site links work.
4. It chooses the layout template used to render the page.
5. A complete solution creates both source files, uses valid front matter, and verifies the output links after building.

## Further reading

- [Jekyll pages](https://jekyllrb.com/docs/pages/)
- [Jekyll posts](https://jekyllrb.com/docs/posts/)
- [Jekyll front matter](https://jekyllrb.com/docs/front-matter/)
