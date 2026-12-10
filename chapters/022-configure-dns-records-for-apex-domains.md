# Configure DNS Records for Apex Domains

## Learning goals

Recognize an apex domain, configure its DNS records for GitHub Pages, and verify resolution before troubleshooting HTTPS.

## What is an apex domain?

An apex or root domain is the bare name without a subdomain, such as example.com. It is different from www.example.com. DNS providers may label the apex record name as @ or leave the name field blank.

GitHub's documented IPv4 A record values for an apex domain are:

~~~text
@  A  185.199.108.153
@  A  185.199.109.153
@  A  185.199.110.153
@  A  185.199.111.153
~~~

GitHub also documents IPv6 AAAA values and supported ALIAS/ANAME alternatives. DNS provider capabilities differ. Check GitHub's current custom-domain guide and your provider's interface before changing records.

## Configure the repository and DNS

Add the apex domain under the repository's Pages settings, then enter the corresponding records with the domain's authoritative DNS provider. Remove conflicting old apex A or AAAA records that point to another host, but do not delete unrelated records such as mail records.

DNS changes can take time to propagate. Existing cached answers may remain visible for a while based on TTL. Do not repeatedly change records while propagation is in progress.

## Verify records

Use a DNS lookup tool or command:

~~~sh
dig example.com A
dig example.com AAAA
~~~

On Windows, PowerShell can use Resolve-DnsName:

~~~powershell
Resolve-DnsName example.com -Type A
Resolve-DnsName example.com -Type AAAA
~~~

Compare the returned records with the current GitHub documentation. A record lookup only confirms DNS answers; also verify that Pages settings recognize the domain and the website loads correctly.

## Exercises

1. Is example.com an apex domain or a subdomain?
2. What may a DNS provider use instead of @ for the apex name?
3. Why should you not delete MX records while configuring a website?
4. What is the difference between DNS resolution and a successful Pages deployment?

## Challenge

Use a domain you control or a practice DNS zone. Record existing DNS entries, add the documented apex records, verify A and AAAA answers, then check Pages status. Avoid changing records belonging to email or other services.

## Answers

1. It is the apex domain.
2. The provider may leave the name field blank.
3. MX records direct email and are unrelated to the Pages website; removing them can break mail.
4. DNS tells clients where to connect; Pages must also be configured and have a valid deployment to serve the site.
5. A complete answer records current entries, adds only the necessary apex values, checks DNS answers, and confirms Pages recognizes the domain.

## Further reading

- [Managing a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [GitHub Pages custom-domain DNS values](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
