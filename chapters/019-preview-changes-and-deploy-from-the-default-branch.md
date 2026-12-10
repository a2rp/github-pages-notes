# Preview Changes and Deploy from the Default Branch

## Learning goals

Separate pull request validation from production publication, understand preview options, and deploy live content only from a trusted source.

## Checks are not deployments

A pull request workflow should normally lint, test, and build the site so contributors see failures before merge. A live deployment has a public side effect and should run only after a trusted event, commonly a push to the default branch or an approved manual release.

A common event design is:

~~~yaml
on:
  pull_request:
  push:
    branches: [main]
~~~

The workflow can build both events, then use a condition so the deploy job skips pull requests. Alternatively, use separate workflows for checks and publishing. Keep the distinction clear.

## Preview options

You can preview locally by running the site's development server or production build. Teams may also configure a separate preview environment or service. A preview deployment should not overwrite the production site, expose private data, or receive credentials that untrusted code can use.

GitHub Pages can support preview patterns through additional workflows and destinations, but check current platform behavior and permissions before designing one. A branch build alone does not create an isolated preview URL automatically in every setup.

## Deploy from a trusted branch

Set branch protection or rulesets for the default branch. Require CI checks and review where appropriate. Configure the Pages environment to accept only the intended branch. A successful merge then triggers a build and deployment of the reviewed commit.

Avoid force-pushing generated output to a special branch unless the chosen publishing method requires that design and you understand its history and permissions.

## Exercises

1. What should a pull request workflow do before merge?
2. Why should a PR build usually not publish to the production Pages site?
3. Name two safe ways to preview a change.
4. What repository control can limit who changes the default branch?

## Challenge

Design a workflow with PR checks, default-branch deployment, and an optional isolated preview. List which events run build, which event can deploy production, and what protection prevents accidental publication.

## Answers

1. Run appropriate checks and build the site to provide feedback.
2. PR code may be untrusted and should not automatically change the public production site.
3. Use a local preview, or a separately configured preview environment with safe permissions.
4. Branch protection or a repository ruleset can require checks and reviews.
5. A safe design builds PRs without deployment and publishes production only from the protected default branch or an approved release.

## Further reading

- [Events that trigger workflows](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows)
- [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Pages custom workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
