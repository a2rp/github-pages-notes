# Add Forms and Client-Side Interactivity Safely

## Learning goals

Add accessible forms and browser-side interactions, understand what a static site cannot process, and avoid collecting information without a suitable service.

## Browser-only interaction

JavaScript can validate a field for convenience, expand a menu, or filter content already downloaded:

~~~html
<label for="filter">Filter projects</label>
<input id="filter" type="search">
<ul id="projects">
  <li>Portfolio</li>
  <li>Documentation</li>
</ul>
~~~

A script can react to input events and hide nonmatching rows. This work happens in the visitor's browser and does not save private data to GitHub Pages.

## Forms need a processor

An HTML form sends data to a server endpoint. Pages does not run a server-side form handler. To receive submissions, use a trustworthy form service or build a backend. Review privacy, data retention, spam protection, and the provider's terms before collecting personal information.

A form action URL is public. Never put an API secret or private key in HTML or JavaScript. Client-side validation improves usability but does not secure or validate data on the receiving server.

## Accessibility and safety

Associate each field with a label. Explain required fields and errors in text. Do not collect more data than needed. If you use an external provider, disclose it and test its privacy and security settings. Use HTTPS and avoid putting sensitive submissions into URL query parameters.

## Exercises

1. Does client-side JavaScript store a form submission on the Pages server?
2. What component must receive and process a form submission?
3. Is browser-side validation a security boundary?
4. Name two privacy questions to ask before selecting a form service.

## Challenge

Build a contact form mockup with labels, required fields, and an accessible success/error message. Do not collect real user data yet. Then document which backend or form provider would process it and what privacy notice the site would need.

## Answers

1. No. It runs in the visitor's browser and Pages is not a form-processing backend.
2. A backend or a form-processing service.
3. No. The receiving server must validate input independently.
4. Where data is stored, who can access it, how long it is retained, and whether the provider shares it.
5. The mockup should be accessible and clearly identify its processor and data handling before collecting any real submissions.

## Further reading

- [MDN: Your first form](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Your_first_form)
- [W3C form labels tutorial](https://www.w3.org/WAI/tutorials/forms/labels/)
