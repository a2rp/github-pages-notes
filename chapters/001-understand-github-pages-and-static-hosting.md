# Understand GitHub Pages and Static Hosting

## Learning goals

By the end of this chapter, you can explain what GitHub Pages publishes, distinguish static hosting from a web server, and choose a small first site to publish.

## What is GitHub Pages?

GitHub Pages is a hosting service for static websites stored in GitHub repositories. A static site is a collection of files such as HTML, CSS, JavaScript, images, and fonts. When a visitor opens a page, the browser downloads those files and displays them.

A basic page can be as simple as:

~~~html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>My first Pages site</title>
  </head>
  <body>
    <h1>Hello from GitHub Pages</h1>
    <p>This page is an HTML file served to a browser.</p>
  </body>
</html>
~~~

Save this as index.html. The browser reads the markup and renders a page. CSS can change its appearance, and JavaScript can add client-side interactions.

## Static hosting versus a backend

A static host serves files that have already been generated. It does not run your PHP, Python, Java, or Node server code for each visitor. For example, a browser can run JavaScript that filters a list already loaded on the page, but the site does not automatically have a private database or server-side login system.

If a site needs a database, private credentials, or server-side processing, use a backend service or a hosting platform designed for that work. A static page can call an external API, but any key embedded in browser-delivered code is public.

## How a Pages site gets published

At a high level:

1. Store the site's source in a GitHub repository.
2. Choose how Pages should build or publish the files.
3. GitHub creates a deployment from the selected source or workflow artifact.
4. Visitors open the published URL.

The publish source can be a branch and folder, or a custom GitHub Actions workflow. The right choice depends on whether the site needs a build step. Later chapters compare both approaches.

## When Pages is a good fit

Pages works well for portfolios, documentation, project guides, blogs, event pages, and small front-end demos. It is not a general-purpose server. Review GitHub's current Pages terms and usage limits before publishing a high-traffic or business-critical site.

## Exercises

1. Name four types of files a static site may contain.
2. Does GitHub Pages execute a PHP file as a server program for every visitor?
3. A browser-side JavaScript file contains an API key. Should the key be considered secret?
4. Give one example of a suitable Pages site and one need that requires a backend.

## Challenge

Create an index.html with a page title, one heading, a short paragraph, and a link to another page. Open it locally in your browser and identify which parts are HTML content and which are browser-rendered output.

## Answers

1. HTML, CSS, JavaScript, images, and fonts are common examples.
2. No. Pages serves static output; server-side PHP execution requires a server environment.
3. No. Visitors can inspect downloaded JavaScript, so embedded keys are public.
4. A portfolio is suitable. A private account system that validates passwords against a database requires backend services.
5. The challenge is complete when index.html opens locally and contains all requested elements.

## Further reading

- [GitHub Pages documentation](https://docs.github.com/en/pages)
- [What is GitHub Pages?](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
