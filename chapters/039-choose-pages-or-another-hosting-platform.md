# Choose Pages or Another Hosting Platform

## Learning goals

Decide whether Pages fits a project, compare hosting needs, and recognize when a backend or different platform is required.

## Compare the workload to the service

Pages is a good fit for static output: documentation, portfolios, project pages, blogs, and front-end demos. A different platform may be more appropriate when the product needs server-side rendering, a long-running application server, database access, background jobs, private content, or high-volume dynamic behavior.

A static front end can still call a separate backend or API. That architecture needs its own authentication, security, uptime, and cost plan.

## Questions to ask

- Is the site entirely static after build?
- Does it need a server-side runtime for each request?
- Does it store or process private user information?
- How much traffic and bandwidth should it support?
- Does the team need preview deployments, edge functions, or advanced routing?
- What are the platform's current usage terms and operational limits?
- Who will maintain domains, deployment credentials, and incident response?

Compare providers using current official documentation and pricing rather than relying on old comparisons. Requirements may change as the project grows.

## Example decisions

A class portfolio with HTML, CSS, and a small browser script is a good Pages candidate. A dashboard that requires confidential data from a database needs a backend and an access-control design. A documentation site generated from Markdown may use Pages if its build and publishing needs fit.

## Exercises

1. Name one site type that is a natural fit for Pages.
2. What requirement indicates that Pages alone is insufficient?
3. Why is hiding a private API key in JavaScript not a valid solution?
4. Name three criteria for comparing hosting options.

## Challenge

Write a short architecture recommendation for a project of your choice. State whether Pages is sufficient, what stays static, which services form the backend if any, and how secrets and user data are protected.

## Answers

1. A portfolio, static project site, blog, or documentation site.
2. Server-side processing, private data, database access, or long-running jobs.
3. Browser-delivered code is visible to visitors.
4. Runtime capabilities, security, deployment previews, custom domains, limits, support, and current cost.
5. A sound recommendation ties platform choice to concrete requirements and explains where dynamic or private responsibilities live.

## Further reading

- [What is GitHub Pages?](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- [GitHub Pages documentation](https://docs.github.com/en/pages)
