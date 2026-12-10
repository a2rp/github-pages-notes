# Set Up a Simple HTML, CSS, and JavaScript Site

## Learning goals

Create a small static site with separate HTML, CSS, and JavaScript files, and understand which files Pages should publish.

## Create a starter structure

~~~text
my-site/
  index.html
  about.html
  styles.css
  script.js
~~~

The homepage references its stylesheet and script using paths relative to index.html:

~~~html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>My little site</title>
    <link rel="stylesheet" href="styles.css">
    <script src="script.js" defer></script>
  </head>
  <body>
    <header><h1>My little site</h1></header>
    <main>
      <p id="message">A static page served by GitHub Pages.</p>
      <a href="about.html">About this project</a>
      <button id="change-message" type="button">Change message</button>
    </main>
  </body>
</html>
~~~

Add simple CSS:

~~~css
body {
  max-width: 48rem;
  margin: 3rem auto;
  padding: 0 1rem;
  font-family: system-ui, sans-serif;
  line-height: 1.6;
}
~~~

Add a JavaScript interaction:

~~~javascript
const button = document.querySelector("#change-message");
const message = document.querySelector("#message");

button.addEventListener("click", () => {
  message.textContent = "The browser ran this JavaScript.";
});
~~~

The defer attribute lets the browser parse the HTML before running the script. This example changes only the current page in the visitor's browser; it does not save data to a server.

## Check it locally

Open index.html in a browser or run a local static server. Confirm the stylesheet loads and button works. Local file URLs can behave differently from deployed HTTP paths, so always inspect the published result too.

## Exercises

1. Which element connects the page to styles.css?
2. What does defer do for the script element?
3. Does the button save the message to a central database?
4. Why should about.html be a link target that actually exists?

## Challenge

Build a two-page personal site with a shared stylesheet and a button that changes a message. Add a clear page title and language attribute, then verify it locally.

## Answers

1. The link element with rel="stylesheet".
2. It defers script execution until the document has been parsed.
3. No. It changes content only in the current browser session.
4. A link to a missing file produces a 404 when the visitor selects it.
5. A valid solution has index.html, about.html, styles.css, and script.js connected with correct relative paths.

## Further reading

- [MDN: HTML basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
- [MDN: CSS first steps](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
- [MDN: JavaScript first steps](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting)
