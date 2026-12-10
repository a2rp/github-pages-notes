# Organize Site Files and Relative Paths

## Learning goals

Choose a simple site folder structure, write relative links for pages and assets, and diagnose 404 errors caused by incorrect paths.

## A small, clear structure

~~~text
site/
  index.html
  about/
    index.html
  css/
    site.css
  images/
    logo.svg
~~~

From root index.html, a stylesheet link can be css/site.css. A link to the nested about page can be about/. The server will usually use about/index.html for that directory URL.

From about/index.html, the same stylesheet is two levels up:

~~~html
<link rel="stylesheet" href="../css/site.css">
<img src="../images/logo.svg" alt="Site logo">
<a href="../">Home</a>
~~~

The sequence ../ means “go up one directory.” Repeat it as needed, then append the destination path. File and directory names, including capitalization, must match exactly; Linux-based hosting is case-sensitive even if your local Windows machine is not.

## Relative and root-relative paths

A relative URL such as css/site.css is resolved against the current page's URL. A root-relative URL such as /css/site.css starts at the domain root. On a project site, the root path may be above the repository prefix, so root-relative assets can fail. Chapter 009 covers setting a generator's base path.

Avoid local machine paths such as C:\Users\Name\site\images\logo.png. They cannot exist on the visitor's computer. Use paths inside the published site.

## Troubleshoot with the browser

Open Developer Tools and inspect the Network panel. A failed asset request reveals the exact requested URL and response status. Compare the URL to the repository's published folder structure. Also check the browser console for JavaScript errors and mixed-content warnings.

## Exercises

1. What does ../ mean in a relative URL?
2. From about/index.html, what relative path reaches css/site.css if css is at the site root?
3. Why may a path work on Windows but fail after deployment?
4. Which browser panel shows failed image and stylesheet requests?

## Challenge

Use the structure above. In about/index.html, add a logo, a link home, and a link to CSS. Predict each final URL, deploy the site, then confirm the browser requested those files successfully.

## Answers

1. Move up one directory level.
2. ../css/site.css.
3. The hosted filesystem is case-sensitive, or local absolute paths may not exist on the server.
4. The Network panel.
5. A correct implementation resolves the logo and CSS inside the site's published path and links home to the site's root.

## Further reading

- [MDN: URLs and paths](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links)
- [GitHub Pages URL structure](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages)
