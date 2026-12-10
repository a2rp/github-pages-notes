# Understand Site Visibility, Privacy, and Limitations

## Learning goals

Understand the relationship between source repository visibility and published site visibility, avoid publishing private data, and recognize Pages' intended use and current limits.

## A website is public content

A Pages site is intended to publish website content. Do not place passwords, private files, personal records, confidential documents, or secret keys in the published output. Repository visibility and site visibility are separate concepts: a private source repository does not automatically make its Pages site private. Private Pages publishing availability depends on GitHub plan and configuration.

If the site contains authentication, private records, or access-controlled content, choose a platform designed to protect that data. Hiding a link or using client-side JavaScript to conceal a page does not provide access control.

## Appropriate use

Pages is designed for static websites such as portfolios, project documentation, and blogs. It is not designed to run a general application backend, process high-volume transactions, host a database, or serve as a commercial content delivery network. Check GitHub's current terms and acceptable-use policies before using Pages for a business-critical or high-traffic service.

## Current published limits

GitHub's official Pages limits documentation currently lists a recommended source repository limit of 1 GB, a maximum published site size of 1 GB, a 10-minute deployment timeout, a soft bandwidth limit of 100 GB per month, and a soft limit of 10 builds per hour for the standard build process. The build-frequency limit does not apply when publishing through a custom GitHub Actions workflow. These policies can change; verify the official page before planning around a limit.

## Exercises

1. Does a private source repository necessarily make the Pages site private?
2. Is hiding a page link an access-control system?
3. Name two workloads that need more than static hosting.
4. Why should you check the current limits page rather than relying on memory?

## Challenge

Review a site before publication. List every file and data source that will be public, remove confidential content, decide whether Pages fits the site's traffic and functionality, and document any platform limits relevant to the project.

## Answers

1. No. Site visibility is separate and private publishing availability depends on plan/configuration.
2. No. A visitor may still request or discover the URL; hidden links do not protect files.
3. A database-backed authenticated app or transaction-processing service are examples.
4. GitHub can change limits and terms over time.
5. A sound review inventories the published artifact, removes private data, confirms appropriate use, and checks current platform limits.

## Further reading

- [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- [GitHub Pages terms and policies](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [Changing the visibility of a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site)
