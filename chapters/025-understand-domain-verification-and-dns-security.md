# Understand Domain Verification and DNS Security

## Learning goals

Verify that you control a custom domain, understand stale DNS risks, and avoid configurations that can allow a domain takeover.

## Why verification matters

A DNS record can point a domain at a hosting service even after the original site or account is gone. If someone else can claim that unconfigured hosting target, they may serve content at the abandoned name. Domain verification associates ownership with your GitHub account and helps reduce this risk.

Follow GitHub's current verification flow. It typically involves adding a TXT record to the domain's DNS, then confirming the record in account or organization settings. Verification is separate from adding the domain to a repository's Pages settings.

## Avoid dangling DNS

When retiring a site, remove or update DNS records that point to it. Do not leave a CNAME that references a Pages target unless you still control the corresponding site. Avoid wildcard DNS such as *.example.com because it can create takeover risk for names that were never individually configured.

Keep a record of which team owns each domain and DNS zone. For important domains, use multi-person access and protect the registrar and DNS provider accounts with strong authentication.

## Check DNS carefully

Use DNS lookup tools to inspect records and compare them with the official Pages configuration guide. A domain may have multiple A, AAAA, or CNAME records; a single unexpected value can cause inconsistent behavior. Do not remove unrelated records without understanding their use.

A domain verification TXT record proves control for a GitHub account; it does not automatically make the site publish or establish HTTPS.

## Exercises

1. What risk does verifying a custom domain help reduce?
2. Does domain verification create the website deployment?
3. Why are wildcard records discouraged?
4. What should happen to a DNS record when a Pages site is retired?

## Challenge

Write a domain ownership checklist for a team: verify account ownership, record DNS provider access, inspect current records before changes, configure Pages, enable HTTPS, and define a process to remove stale records when the site is retired.

## Answers

1. It helps prevent another user from claiming an abandoned domain target.
2. No. It proves control; Pages publishing must still be configured separately.
3. A wildcard can direct unclaimed subdomains to a service another party may claim.
4. Remove or update the record so it no longer points to an unclaimed hosting target.
5. The checklist should identify owners, verify control, preserve unrelated DNS, configure and test Pages, and include decommissioning steps.

## Further reading

- [Verifying your custom domain for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
- [About custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages)
- [DNS security guidance](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages)
