# Manage Secrets and Sensitive Data in Static Sites

## Learning goals

Recognize that static output is public, prevent secret leakage during builds, and respond safely if a credential is exposed.

## Anything published can be downloaded

Visitors can inspect every HTML, CSS, JavaScript, image, source map, and other file served by the site. A private repository does not turn a published website into a private place for secrets. Do not include passwords, access tokens, private keys, unpublished customer data, or confidential exports in source or build output.

A secret in a CI environment is not automatically safe. A build tool can copy variables into its output, print them in logs, or include them in source maps.

## Protect build and repository data

- Keep credentials out of files committed to Git.
- Use workflow secrets only when a step truly needs them.
- Do not pass private values into public client bundles.
- Avoid publishing local configuration files and source maps that reveal sensitive information.
- Review the artifact before deployment when the build handles sensitive inputs.
- Use a backend to perform private operations.

A .gitignore file helps prevent accidental commits but does not remove a secret already committed. If a credential is exposed, revoke or rotate it immediately; deleting the visible file alone is not enough.

## Handle an incident

If you discover a secret in a published site, remove the exposure and rotate the credential at its provider. Check logs, artifacts, caches, forks, and Git history as appropriate. Assess whether the credential was used. Follow the organization's incident process and avoid reposting the secret while asking for help.

## Exercises

1. Is a secret safe if the repository is private but the Pages site is public?
2. Why can a build-time environment variable still leak?
3. What is the first action after discovering an active credential was published?
4. Does .gitignore remove a secret already pushed to history?

## Challenge

Create a pre-deployment checklist that scans the files intended for publication, checks workflow logs for accidental output, and verifies secrets are not copied into generated assets. Explain a response plan for an exposed token.

## Answers

1. No. Published files are visible to site visitors regardless of source repository visibility.
2. The build may embed its value into generated JavaScript, HTML, logs, or artifacts.
3. Revoke or rotate the credential, then remove the exposure and investigate.
4. No. It only ignores files going forward; exposed credentials must be rotated and history/exposure addressed.
5. A good checklist inspects artifacts and logs and has a credential rotation and investigation procedure.

## Further reading

- [GitHub security: keeping secrets safe](https://docs.github.com/en/code-security/getting-started/keeping-your-account-and-data-secure)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [GitHub Actions secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
