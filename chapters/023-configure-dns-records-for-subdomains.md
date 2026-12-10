# Configure DNS Records for Subdomains

## Learning goals

Configure a subdomain such as www.example.com, understand the CNAME target, and avoid dangerous wildcard or stale DNS records.

## Subdomains and CNAME

A subdomain is a name below the apex domain, such as www.example.com or docs.example.com. GitHub's documented setup uses a CNAME record from the chosen subdomain to the account's default Pages domain:

~~~text
Host/name: www
Type:      CNAME
Target:    ACCOUNT.github.io
~~~

Replace ACCOUNT with the GitHub user or organization name. Do not append the repository name to the CNAME target. The Pages repository setting associates the domain with the intended site.

DNS provider fields differ: one provider may ask for just www, while another may accept www.example.com. Follow that provider's instructions and GitHub's current guide.

## Avoid unsafe DNS patterns

Do not point a custom domain at another person's Pages site. Remove a stale CNAME when retiring the site. GitHub strongly recommends avoiding wildcard records such as *.example.com because they can enable subdomain takeover risks.

If you use both an apex and www name, configure the exact records GitHub documents for both and choose the canonical domain in Pages settings. Do not make www CNAME to the apex as a substitute unless the DNS provider and GitHub's guide explicitly support the resulting setup.

## Verify with DNS tools

~~~sh
dig www.example.com CNAME
~~~

Expected answers should lead to ACCOUNT.github.io. DNS updates can take time. Once DNS resolves correctly, check the Pages custom-domain status, wait for HTTPS certificate provisioning, and open the site.

## Exercises

1. What record type usually points a subdomain to a Pages account domain?
2. Should the CNAME target include the project repository name?
3. Why are wildcard DNS records discouraged?
4. What should you remove when retiring a Pages subdomain?

## Challenge

Plan docs.example.com for a project site. Configure the subdomain in Pages settings, create a CNAME to the account's default Pages domain, verify it with a DNS lookup, and check HTTPS. Use a practice domain rather than changing production records without review.

## Answers

1. CNAME.
2. No. It points to ACCOUNT.github.io; the repository is selected by Pages configuration.
3. A wildcard can leave nested names pointing at an unclaimed service and create takeover risk.
4. Remove or update the stale CNAME so it no longer points at an unclaimed Pages target.
5. The setup is correct when Pages lists the intended custom domain and the CNAME resolves to the account Pages domain without a repository suffix.

## Further reading

- [Managing a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [About custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages)
- [Troubleshooting custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages)
