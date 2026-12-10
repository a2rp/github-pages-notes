# Maintain Dependencies, Themes, and Workflows

## Learning goals

Keep the site's toolchain and workflow healthy, update dependencies in small changes, and review published output after maintenance.

## Maintain the toolchain

A site can depend on a static generator, theme, plugins, package manager, build action, and deployment actions. Each dependency can change. Keep a lockfile when the ecosystem supports one, review security updates, and document the runtime versions the project supports.

Do not blindly accept every automated dependency update. Check release notes, compatibility, permissions, and build output. A major version may require configuration changes.

## Maintain workflow actions

Review action publishers and source repositories. Choose a clear policy for version tags or immutable commit SHAs and keep it maintained. Update a small related set at a time, run workflow checks in a pull request, and inspect the deployed artifact before release.

Separate dependency updates that affect build output from action updates that affect workflow behavior when that makes failures easier to diagnose.

## Keep documentation current

Update setup instructions when commands or settings change. Remove old DNS examples and unsupported plugins. Revisit domain ownership and contact details. If the project is no longer maintained, state that clearly and decide whether to archive the repository or remove the published site and DNS records.

## Exercises

1. Why commit a dependency lockfile?
2. What should you inspect before accepting an action major-version update?
3. Why update dependencies in small groups?
4. What should happen to DNS when a site is retired?

## Challenge

Create a maintenance schedule for the site: dependency review, action updates, security alerts, link checks, theme compatibility, custom-domain ownership, and deployment verification. Include who is responsible for each item.

## Answers

1. It records dependency resolution so the build is more reproducible.
2. Release notes, breaking changes, permissions, action source, and compatibility.
3. Smaller changes make regressions easier to identify and revert.
4. Remove or change records that point to the retired site to avoid dangling-domain risks.
5. A useful schedule assigns an owner and verification step to each area rather than relying on an unowned reminder.

## Further reading

- [GitHub Actions security hardening](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [Dependabot version updates](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates)
- [Jekyll documentation](https://jekyllrb.com/docs/)
