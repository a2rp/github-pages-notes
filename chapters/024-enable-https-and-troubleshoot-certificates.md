# Enable HTTPS and Troubleshoot Certificates

## Learning goals

Understand HTTPS for Pages, enforce secure connections, and diagnose common certificate provisioning problems.

## What HTTPS provides

HTTPS encrypts traffic between a visitor's browser and the site and helps protect against tampering in transit. GitHub Pages supports HTTPS for github.io sites and correctly configured custom domains. When the certificate is ready, repository administrators can enable HTTPS enforcement in Pages settings.

Use HTTPS links for external assets. A page served over HTTPS that loads scripts, images, or stylesheets over plain HTTP may trigger mixed-content blocking or warnings.

## Custom-domain certificate steps

For a custom domain, GitHub checks DNS and provisions a certificate after the domain is configured. DNS records must match the recommended values. Extra or conflicting records can prevent certificate generation. Provisioning may take time; check Pages settings and the troubleshooting guide before changing records repeatedly.

A CNAME record for a subdomain should point directly to the account's github.io domain, without the repository name. An apex domain uses the documented A/AAAA or supported ALIAS/ANAME values. Check current official instructions, because exact DNS configuration depends on domain type.

## Troubleshooting checklist

- Confirm the custom domain is typed correctly in Pages settings.
- Check the authoritative DNS answers for conflicting or old records.
- Confirm a CNAME points to the correct account Pages domain.
- Wait for DNS propagation and certificate provisioning.
- Remove outdated records that point to another host, without disturbing mail records.
- Check the site and all embedded assets use HTTPS.
- Enable Enforce HTTPS after GitHub makes the option available.

Do not disable HTTPS for a public site simply to hide mixed-content errors. Fix the insecure asset URLs.

## Exercises

1. What does HTTPS protect while a visitor loads a site?
2. Name two reasons a certificate may not be issued.
3. What is mixed content?
4. What should you do if Enforce HTTPS is not yet available?

## Challenge

For a test custom domain, verify DNS first, wait for GitHub's certificate status, enable HTTPS enforcement, and test the site. Check Developer Tools for any asset still requested over HTTP.

## Answers

1. It encrypts traffic and helps prevent tampering in transit.
2. DNS points to incorrect targets, extra conflicting records exist, or provisioning is still in progress.
3. An HTTPS page loading an insecure HTTP resource.
4. Verify DNS and allow the certificate provisioning process time to complete; consult current troubleshooting guidance.
5. A finished setup has correct DNS, a valid certificate, HTTPS enforcement enabled, and no mixed-content assets.

## Further reading

- [Securing your GitHub Pages site with HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)
- [Troubleshooting custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages)
