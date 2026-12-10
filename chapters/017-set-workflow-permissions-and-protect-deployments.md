# Set Workflow Permissions and Protect Deployments

## Learning goals

Reduce workflow token access, give Pages permissions only to the deployment job, and protect production publication.

## Least privilege

The GITHUB_TOKEN is created for a workflow run. Its permissions determine what the workflow can read or change. Start with minimal access and add only the permissions a specific job needs.

A Pages workflow can keep the default workflow permission read-only and grant deployment permissions to the deploy job:

~~~yaml
permissions:
  contents: read

jobs:
  deploy:
    permissions:
      pages: write
      id-token: write
~~~

The build job should not receive pages write access if it only checks out source and compiles the site. The deploy job uses the Pages permission and OIDC token permission required by the supported deployment action.

## Protect the deployment environment

A workflow can target a named environment, commonly github-pages. In repository settings, configure deployment protection rules such as permitted branches or required reviewers when available and appropriate. The environment name in YAML must match the configured environment.

~~~yaml
environment:
  name: github-pages
~~~

Do not assume that writing an environment name in YAML automatically adds all desired approvals or branch rules. Configure and verify protection in repository settings.

## Pull requests and untrusted code

A workflow that runs on pull requests may execute contributor-controlled files. Build and test jobs should not receive production credentials. Do not deploy pull request output to the live site unless you deliberately use a safe preview system and understand its permissions.

Review repository and organization Actions policies, since they may restrict the token or actions regardless of workflow YAML.

## Exercises

1. Why grant pages: write only to the deploy job?
2. What does the environment configuration provide?
3. Does declaring an environment in YAML automatically require a reviewer?
4. Why keep deployment secrets away from pull request code?

## Challenge

Review a Pages workflow. Set repository contents permission to read, give Pages/OIDC permissions only to deployment, and configure the github-pages environment to allow the intended branch. Verify a pull request can build but cannot publish.

## Answers

1. Least privilege limits the impact if build or test code is compromised.
2. It identifies the deployment target and can apply configured protection and environment-specific secrets.
3. No. Reviewers and branch rules must be configured in settings.
4. Pull request content may be untrusted and could attempt to expose credentials or publish unwanted content.
5. The solution separates build and deploy permissions, configures environment protections in settings, and tests the PR path without a deploy.

## Further reading

- [Workflow permissions](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#permissions)
- [Using environments for deployment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)
- [Automatic token authentication](https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication)
