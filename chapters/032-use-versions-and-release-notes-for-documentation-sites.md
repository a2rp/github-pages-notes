# Use Versions and Release Notes for Documentation Sites

## Learning goals

Publish versioned documentation, keep current docs discoverable, and avoid confusing readers when a product changes.

## Why version documentation?

Users of a released product may need the instructions for the version they installed, while new users need the current release. Versioned docs preserve both. A site can organize output into paths such as /v1/ and /v2/, or publish separate branches or deployments. Choose a structure that readers can understand and maintainers can update reliably.

A simple static structure might be:

~~~text
docs/
  index.html
  v1/
    index.html
  v2/
    index.html
~~~

The homepage should say which version is current and link clearly to supported older versions. Do not silently leave outdated instructions looking current.

## Release notes and navigation

For each release, record the version, date, important changes, migration notes, and links to relevant guides. Use stable URLs where possible. If a URL changes, update links and provide a transition page or redirect mechanism supported by the site generator.

For generated docs, build each version from a tagged source or maintained documentation branch. Keep the build reproducible and make it clear whether docs correspond to released code or an unreleased main branch.

## Avoid accidental mixing

Do not copy versioned pages into one directory without labeling them. Make the current version obvious in page titles and navigation. Test links inside nested version paths, especially on project sites where a repository base path also applies.

## Exercises

1. Why keep versioned docs?
2. What should a documentation landing page show about versions?
3. Name four useful pieces of information in release notes.
4. Why should each version be built from a known source revision?

## Challenge

Create a docs landing page that links to v1 and v2. Label one as current, include a short release-notes page for each, and test all navigation from a project-site URL.

## Answers

1. Different users may need documentation matching different released versions.
2. The current supported version and clear links to older supported versions.
3. Version, date, breaking changes, new features, fixes, upgrade steps, and known issues.
4. It keeps the published instructions tied to the code or release they describe.
5. A complete result labels versions consistently, links release notes, and makes the current documentation easy to identify.

## Further reading

- [Versioning documentation](https://www.writethedocs.org/guide/docs/best-practices/versioning/)
- [Semantic Versioning](https://semver.org/)
