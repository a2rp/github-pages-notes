# Configure a Custom Domain

## Learning goals

Add a custom domain to a Pages site, understand the relationship between repository settings and DNS, and plan the change safely.

## What a custom domain changes

A custom domain lets visitors use a name such as www.example.com instead of a github.io address. You configure the domain in Pages settings and create matching DNS records with the domain provider. Both sides must agree; adding a CNAME file alone does not configure the DNS provider or complete the settings.

Use a subdomain such as www.example.com or docs.example.com, or an apex domain such as example.com. The DNS record type and values differ. Chapters 022 and 023 explain those shapes.

## Safe setup sequence

1. Choose a domain you control and decide whether to use the apex or a subdomain.
2. Confirm no existing service relies on the DNS records you plan to change.
3. Add the custom domain in the repository's Pages settings.
4. Create the documented DNS records at the domain provider.
5. Wait for DNS propagation, then use Pages settings to verify the configuration.
6. Enable HTTPS when GitHub reports the certificate is ready.
7. Test both the custom domain and the previous Pages URL.

GitHub's interface and recommended DNS values can evolve. Use the current official custom-domain guide for the exact records and verification process.

## Avoid domain takeover risks

Do not point a domain or subdomain to a Pages site you do not control. Remove stale DNS records when retiring a site. Verify the domain with the supported account or repository verification mechanism to reduce the risk that another person claims an abandoned DNS target.

## Exercises

1. What two systems must be configured for a custom domain?
2. Does a CNAME file create DNS records at your domain registrar?
3. Why check existing services before editing DNS?
4. What should you do before advertising the new URL?

## Challenge

Plan a custom domain for a documentation site. Choose apex or subdomain, list the settings and DNS steps, verify ownership, wait for HTTPS, and test the final URL without disturbing other records.

## Answers

1. The Pages repository settings and the domain provider's DNS records.
2. No. It stores a site configuration value; DNS is configured separately.
3. Changing records can break email, an existing website, or another service.
4. Verify the DNS target, Pages custom-domain status, HTTPS readiness, and page/assets.
5. A safe plan changes only the intended records, verifies the domain, waits for HTTPS, and tests the site before sharing.

## Further reading

- [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
- [Verifying your custom domain for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
