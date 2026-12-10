# Create a Custom 404 Page and Redirects

## Learning goals

Create a useful not-found page, understand Pages' static routing behavior, and choose safe strategies for changed URLs.

## A custom 404 page

A site can include a file named 404.html in the published root. Pages can serve it when a requested path does not match a published file. Keep the design consistent with the site, explain that the page was not found, and provide working navigation.

~~~html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Page not found</title>
  </head>
  <body>
    <main>
      <h1>We couldn't find that page</h1>
      <p>Check the address or return to the homepage.</p>
      <a href="/">Go to the homepage</a>
    </main>
  </body>
</html>
~~~

On project sites, a root-relative link may leave the repository path. Use a generator's base URL helper or a suitable relative link for the site.

## Static redirects

Pages does not provide general server-side rewrite rules like a configurable web server. A static 404 page can suggest a new location, and some static generators or tools can create redirect pages. A client-side redirect page can help visitors but may not preserve server status codes or search behavior the same way as a server redirect.

When changing URLs, keep old pages when practical, update internal links, and use canonical links or generator-supported redirect mechanisms where appropriate. Test the final deployed behavior.

## Exercises

1. What filename is commonly used for a custom Pages not-found page?
2. Why might a link to / leave a project site?
3. Can a static host apply arbitrary server rewrite rules?
4. Name two actions to take when a URL changes.

## Challenge

Create a branded 404.html with a homepage link that works for a project site. Request a nonexistent URL after deployment and verify that the custom not-found page is shown.

## Answers

1. 404.html at the published root.
2. A leading slash targets the domain root and may omit the repository prefix.
3. No. Pages serves static output and does not provide a general server configuration layer.
4. Keep a compatibility page where possible, update internal links, and use a generator-supported redirect approach.
5. A valid page explains the error, provides a site-correct home link, and is confirmed from a real missing URL.

## Further reading

- [Creating a custom 404 page](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-custom-404-page-for-your-github-pages-site)
- [Jekyll redirects and URL management](https://jekyllrb.com/docs/permalinks/)
