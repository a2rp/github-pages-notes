# Publish from a Branch Without a Custom Build

## Learning goals

Publish ready-to-serve files directly from a branch, select the branch folder, and verify the result.

## Prepare the source

Create an entry page and supporting files in the folder you plan to publish:

~~~text
repository/
  index.html
  styles.css
  images/
~~~

Commit those files to the intended branch. Pages can publish from a branch's root or a docs folder when the repository settings offer that source. The selected folder must exist on the branch.

## Select a branch source

1. Open the repository and choose Settings.
2. Open Pages.
3. Under the build and deployment source, choose deployment from a branch.
4. Select the branch and folder that contain the site.
5. Save the selection.
6. Wait for the deployment status and open the published URL.

The GitHub interface can change. If the expected option is absent, confirm your permissions, repository configuration, and current Pages documentation.

## Check the deployment

The published URL appears in Pages settings after a successful deployment. Verify the homepage, stylesheets, image links, and any additional pages. A new commit to the selected branch/folder usually triggers an updated publication.

Avoid editing generated output by hand if it is created by a build. Choose one clear source of truth; otherwise a later build may overwrite manual changes.

## Common problems

- The selected folder is missing or named differently.
- The entry file is not at the published root.
- CSS or images use paths that fail under the project's URL prefix.
- The source branch has not received the commit yet.
- The deployment is still running or has failed; inspect its status.

## Exercises

1. What are the two common folder choices for branch publishing?
2. What should be true about the folder selected in Pages settings?
3. Where can you find the deployed URL?
4. Why should generated files not be edited by hand as the source of truth?

## Challenge

Publish a basic site from the root of a practice repository. Then add a second page, commit it, and verify both pages and assets from the published URL.

## Answers

1. The root of a branch or a docs folder, depending on the available settings.
2. It must exist on the chosen branch and contain the intended ready-to-serve site files.
3. In the repository's Pages settings after a successful deployment.
4. The next build can replace those edits; changes belong in the real source and build process.
5. The deployment is complete when both pages load from the published URL and a commit triggers an updated site.

## Further reading

- [Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
