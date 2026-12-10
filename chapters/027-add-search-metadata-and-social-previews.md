# Add Search Metadata and Social Previews

## Learning goals

Add clear page titles and descriptions, use semantic HTML, and provide preview metadata for links shared on other services.

## Useful page metadata

Search engines and social platforms use page content and metadata to understand a page. Metadata does not guarantee a particular search position or preview, but accurate descriptions help users decide whether to visit.

~~~html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Beginner Guide to My Project</title>
  <meta name="description" content="A practical guide to setting up and using this project.">
  <meta property="og:title" content="Beginner Guide to My Project">
  <meta property="og:description" content="A practical guide with examples and setup steps.">
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://example.com/guide/">
</head>
~~~

Use a unique, descriptive title for each important page. Write descriptions for people, not as a list of keywords. If you add an Open Graph image, ensure it is publicly reachable over HTTPS and uses the correct URL for the deployed path.

## Semantic headings and links

Use one clear page heading and logical subheadings. Link text such as “Read the setup guide” is more meaningful than “click here.” Semantic HTML helps assistive technology and can help tools understand page structure.

Static generators may offer helpers for canonical URLs, feeds, sitemaps, and metadata. Check how the chosen theme handles these fields so you do not add duplicate or contradictory tags.

## Validate previews

After publishing, use social link preview tools or share a test URL privately where safe. A platform may cache previews. Check source HTML for the actual generated metadata and confirm absolute image URLs are correct.

## Exercises

1. What does a meta description help a visitor understand?
2. Why should each page have a descriptive title?
3. Does adding metadata guarantee a high search ranking?
4. Why might an Open Graph image fail on a project site?

## Challenge

Add a unique title, summary description, and Open Graph title/description/URL to two pages. Validate the generated HTML and confirm all URLs point to the deployed site.

## Answers

1. It summarizes the page so a person can judge whether it is relevant.
2. It distinguishes pages in browser tabs, bookmarks, search results, and assistive contexts.
3. No. Metadata is only one part of how search and preview systems work.
4. Its URL may omit the repository base path or point to a local/nonpublic asset.
5. A complete solution uses accurate unique metadata and verifies that generated absolute URLs resolve publicly over HTTPS.

## Further reading

- [Google Search title links](https://developers.google.com/search/docs/appearance/title-link)
- [Google Search snippets](https://developers.google.com/search/docs/appearance/snippet)
- [Open Graph protocol](https://ogp.me/)
