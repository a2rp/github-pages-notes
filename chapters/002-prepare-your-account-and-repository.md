# Prepare Your Account and Repository

## Learning goals

Prepare a repository for a Pages site, choose a practical starting point, and understand which repository settings affect publishing.

## Pick a repository

Use an existing site repository or create a new repository for the website. A repository can contain the site at its root, or the source can be in a folder such as docs. For a first plain HTML site, root-level files are easy to understand:

~~~text
my-site/
  index.html
  styles.css
  images/
~~~

Commit the files to the branch you intend to publish. Do not add passwords, tokens, private keys, customer data, or other secrets. A public website should be treated as visible to everyone, even if its source repository has access restrictions.

## Check account and repository access

You need permission to configure Pages and push changes to the repository. If this is a team repository, confirm the repository owner allows Pages and that your role can change settings. Account plans and repository visibility can affect which Pages features are available, so check current GitHub documentation and the repository settings.

Use descriptive repository names, a README that explains the site's purpose, and a license when appropriate. Keep the branch protected if several people contribute.

## Prepare the first page

Create index.html at the chosen publishing root:

~~~html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>My Pages site</title>
  </head>
  <body>
    <h1>My site is ready</h1>
  </body>
</html>
~~~

The index.html file is a common entry page. If the published folder does not contain an entry file the browser can use, visitors may see a 404 or directory-specific error.

## Configure Pages

In the repository, open Settings and find Pages. The available build and deployment choices can differ according to repository and account configuration. Later chapters cover branch publishing and custom GitHub Actions workflows. After selecting a source, make a small commit and watch the Actions or Pages status to confirm that a deployment occurred.

Do not assume the site is live immediately after a push. A build or deployment takes time; inspect the repository's deployment status and follow the URL shown in Pages settings.

## Exercises

1. What file is commonly used as the homepage entry point?
2. Why should the publishing folder be clear and documented?
3. What permissions might you need in a team-owned repository?
4. Name three kinds of data that must not be committed to a public site repository.

## Challenge

Prepare a practice repository with an index.html, a short README, and a clear publishing branch. Confirm you can open the HTML locally. Record which repository Settings page lets you select the Pages source.

## Answers

1. index.html.
2. GitHub must publish the intended generated files, and maintainers need to know where those files come from.
3. You may need permission to push changes and permission to configure Pages settings.
4. Passwords, tokens, private keys, customer data, and private API credentials are examples.
5. A prepared repository has the entry page committed, a documented source location, and Pages settings identified.

## Further reading

- [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- [Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
