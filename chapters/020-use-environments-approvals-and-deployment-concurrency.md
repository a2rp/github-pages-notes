# Use Environments, Approvals, and Deployment Concurrency

## Learning goals

Target a GitHub environment from a deployment job, configure approval and branch protections, and avoid overlapping deployments.

## What an environment provides

A GitHub Actions environment names a deployment target such as preview or production. Settings for that environment can restrict branches, require reviewers, and hold environment-specific secrets, depending on repository plan and configuration.

~~~yaml
jobs:
  deploy:
    environment:
      name: production
~~~

The YAML names the environment; repository settings define its protection rules. Confirm the name matches exactly. A job that targets an environment waits for required protection rules before it can proceed.

## Require approval

For a production environment, configure required reviewers and deployment branch rules in repository settings when available. Keep staging less restrictive if rapid testing is useful. Do not rely only on a comment in the workflow file to enforce approvals.

A reviewer should know what commit is being deployed, what tests passed, and how to recover if the release is unhealthy.

## Prevent deployment races

Two production deploys at once can race and leave an unexpected version live. Use a shared concurrency group for the production target:

~~~yaml
concurrency:
  group: production-pages
  cancel-in-progress: false
~~~

With cancel-in-progress false, an active deployment is not interrupted by a newer run. Decide if pending runs should be replaced or allowed to queue according to the deployment process and current GitHub concurrency behavior.

## Exercises

1. What does environment: production do in the job?
2. Where are required reviewers configured?
3. Why serialize deployments to a shared site?
4. Should an active production deploy usually be canceled when a new commit arrives?

## Challenge

Create a Pages deployment job that targets a protected production environment, uses a shared concurrency group, and does not cancel an active deployment. Write down which branch is permitted in environment settings.

## Answers

1. It associates the job with the named deployment environment and its configured rules.
2. In the repository's environment settings.
3. To prevent overlapping updates from racing or publishing an unexpected order.
4. Usually no; interrupting a partial deployment can create uncertainty. Configure safe retry and recovery.
5. Configure the environment rules in settings, target that environment from YAML, and use a stable production concurrency group with cancellation disabled.

## Further reading

- [Using environments for deployment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)
- [Workflow concurrency](https://docs.github.com/en/actions/using-jobs/using-concurrency)
