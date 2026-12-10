# Choose a User Site or Project Site

## Learning goals

Understand the difference between a user or organization site and a project site, identify the URL shape, and avoid common path mistakes.

## Two common site types

A user or organization site represents the account itself and uses a specially named repository. A project site is attached to a regular repository and is commonly used for a project page or documentation.

Typical URL shapes on github.io are:

~~~text
User or organization site:
https://ACCOUNT.github.io/

Project site:
https://ACCOUNT.github.io/REPOSITORY/
~~~

The exact URL can be affected by a custom domain and GitHub configuration. Treat the URLs above as the common pattern, then verify the actual published URL in repository Pages settings.

## Why the distinction matters

A user site is served from the account's root URL. A project site is served under a repository path. Therefore, a link that starts at the domain root can work on a user site but fail on a project site.

For example, this root-absolute link points to the domain root:

~~~html
<link rel="stylesheet" href="/styles.css">
~~~

On a project site, the browser may request ACCOUNT.github.io/styles.css instead of ACCOUNT.github.io/REPOSITORY/styles.css. Relative links such as styles.css or ./styles.css often work when the HTML and CSS are in the same location. Static-site generators usually have a base-path setting for project sites; chapters 008 and 009 explain this in detail.

## Naming and choosing

Choose a user site when the repository is meant to publish the account's main homepage. Choose a project site for a product, portfolio project, documentation collection, or demo. Account repository naming conventions for user sites are specific; check GitHub's current setup instructions before renaming or creating a repository.

A custom domain can hide the github.io URL, but the underlying site type and path behavior still matter. Plan the URL structure before sharing permanent links.

## Exercises

1. What is the common URL pattern for a project site?
2. Why can a root-absolute CSS path break on a project site?
3. Which site type is usually suited to an account's main homepage?
4. Where should you verify the real published URL?

## Challenge

Make a two-page site with index.html and about.html. Write one relative link from the homepage to about.html and one relative link to a stylesheet. Explain how you would test both links if the site is published under a repository path.

## Answers

1. https://ACCOUNT.github.io/REPOSITORY/ is the common pattern.
2. It points to the domain root and omits the project repository path.
3. A user or organization site.
4. Check the Pages section in the repository's Settings; it reports the published site address.
5. Use links such as about.html and styles.css, then test them on the deployed project URL and inspect the browser's Network panel if a file returns 404.

## Further reading

- [About GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages)
- [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
