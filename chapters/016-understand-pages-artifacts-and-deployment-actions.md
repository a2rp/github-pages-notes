# Understand Pages Artifacts and Deployment Actions

## Learning goals

Explain why Pages deployments use an artifact, prepare the correct artifact root, and keep build and deploy jobs connected.

## What an artifact is

A workflow artifact is a bundle of files produced by one job and made available to another job or to a maintainer. For Pages, the artifact contains the static site output that the deployment action publishes.

The artifact should represent the site root. If the build created dist/index.html, upload dist as the Pages artifact so index.html appears at its root. Do not upload the entire repository unless the repository root itself is the finished site.

## Build and upload

~~~yaml
- name: Build site
  run: npm run build

- name: Check homepage exists
  run: test -f dist/index.html

- name: Upload Pages artifact
  uses: actions/upload-pages-artifact@v5
  with:
    path: dist
~~~

The upload action validates the artifact according to Pages requirements. Check its official documentation for path rules, hidden-file behavior, and current compatible versions. Never intentionally include secrets, environment files, local credentials, or private source data in a public Pages artifact.

## Deploy in a dependent job

The deploy job should depend on a successful build and deploy the artifact produced by that run. The official deploy action consumes the Pages artifact. If build fails, dependency ordering prevents deployment.

~~~yaml
deploy:
  needs: build
  permissions:
    pages: write
    id-token: write
~~~

Do not create a separate build of the site inside the deploy job unless the documented deployment model requires it. One artifact makes it easier to understand exactly what was reviewed and published.

## Troubleshooting

If deployment says the artifact is missing, check that upload succeeded, the job names are connected with needs, and the upload action is the Pages artifact action. If the deployed homepage is missing, inspect the artifact root and uploaded path.

## Exercises

1. What files belong in a Pages artifact?
2. If dist/index.html exists, what path should usually be uploaded?
3. Why should the deploy job depend on build?
4. Name two sensitive file types that must never enter the artifact.

## Challenge

Build a site into output/, verify output/index.html exists, upload output as the Pages artifact, and deploy it in a separate dependent job. Inspect the workflow logs to confirm each stage succeeded.

## Answers

1. The ready-to-serve generated static files.
2. The dist folder, so its contents form the artifact root.
3. It prevents deployment from starting before the build and upload finish successfully.
4. Credential files, .env files containing private keys, or private data files.
5. The challenge is complete when the artifact contains the site root and the deploy job consumes it only after build succeeds.

## Further reading

- [Upload Pages artifact action](https://github.com/actions/upload-pages-artifact)
- [Deploy Pages action](https://github.com/actions/deploy-pages)
- [GitHub Actions artifacts](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts)
