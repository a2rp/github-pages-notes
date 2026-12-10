# Debug Custom-Domain, DNS, and HTTPS Problems

## Learning goals

Use DNS lookups and Pages settings to diagnose a custom domain that does not resolve, points to the wrong site, or lacks HTTPS.

## Start with symptoms

Different symptoms suggest different layers:

- The old site appears: DNS may still be cached or pointing to another host.
- The domain does not resolve: DNS records may be missing or incorrect.
- Pages shows a domain warning: the repository setting and DNS may not match.
- HTTP works but HTTPS is unavailable: certificate provisioning or DNS validation may still be pending.
- Homepage works but assets fail: site base paths may be wrong, not DNS.

Check GitHub Status before changing a working DNS setup during a service incident.

## Inspect DNS answers

For a subdomain, query its CNAME:

~~~sh
dig docs.example.com CNAME
~~~

For an apex, inspect A and AAAA records:

~~~sh
dig example.com A
dig example.com AAAA
~~~

On Windows, use Resolve-DnsName. Compare all answers with GitHub's current custom-domain guide. Extra stale records can cause inconsistent results. DNS propagation and resolver caches mean different devices may see different answers temporarily.

## Check repository configuration

Confirm the exact domain is entered under Pages settings, the site has a successful deployment, and GitHub reports the domain as configured. For a workflow-based deployment, a CNAME file in the repository is not required in the same way as branch publishing; follow the current Pages documentation for your source type.

After DNS is correct, allow time for certificate provisioning. Enable HTTPS enforcement only after it becomes available. If it remains blocked, inspect conflicting DNS records and follow GitHub's troubleshooting guide.

## Exercises

1. Which DNS record should you query for docs.example.com?
2. Which records are commonly checked for an apex domain?
3. If the page loads but CSS fails, what should you inspect besides DNS?
4. Why may two networks temporarily return different answers?

## Challenge

Create a diagnosis report for a domain that resolves to an old site. Include DNS answers, Pages custom-domain status, last deployment result, likely cause, and one safe corrective action.

## Answers

1. CNAME.
2. A and AAAA.
3. The generated CSS URL, site base path, and browser Network panel.
4. Resolver caches and DNS propagation delays can cause different cached answers.
5. A good report checks evidence from DNS, repository configuration, and deployment before changing records, and preserves unrelated DNS entries.

## Further reading

- [Troubleshooting custom domains and Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages)
- [Troubleshooting Pages 404 errors](https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-404-errors-for-github-pages-sites)
- [GitHub Status](https://www.githubstatus.com/)
