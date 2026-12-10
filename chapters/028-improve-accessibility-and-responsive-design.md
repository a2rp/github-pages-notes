# Improve Accessibility and Responsive Design

## Learning goals

Build Pages sites that work with keyboards, screen readers, and narrow screens, and test common accessibility issues.

## Start with semantic HTML

Semantic elements describe purpose: header, nav, main, section, article, and footer. Use buttons for actions and links for navigation. Provide useful alternative text for informative images; use an empty alt value for decorative images so assistive technology can skip them.

~~~html
<nav aria-label="Main navigation">
  <a href="./">Home</a>
  <a href="about.html">About</a>
</nav>
<main>
  <h1>Project guide</h1>
  <img src="images/diagram.png" alt="Diagram showing the site publishing steps">
</main>
~~~

Headings should form a clear outline. Every input should have an associated label. Ensure interactive controls can be reached and operated by keyboard.

## Make the layout responsive

Use the viewport meta element and flexible layout rules:

~~~css
img {
  max-width: 100%;
  height: auto;
}

.container {
  width: min(100% - 2rem, 70rem);
  margin-inline: auto;
}

@media (max-width: 40rem) {
  .navigation {
    flex-direction: column;
  }
}
~~~

Test with a narrow viewport and zoom. Avoid fixed widths that force horizontal scrolling. Ensure text contrast and visible focus indicators.

## Test and improve

Use keyboard-only navigation, browser zoom, and an accessibility audit tool as starting checks. Automated tools find some issues but cannot judge every label, reading order, or whether alt text is meaningful. Ask real users to test when possible.

## Exercises

1. Which element should contain the main unique content of a page?
2. What should useful alt text describe?
3. Why is a visible focus style important?
4. Name two ways to test responsiveness.

## Challenge

Improve a page with a logical heading structure, labeled form field, accessible navigation, image alt text, and responsive CSS. Test keyboard navigation and a narrow screen.

## Answers

1. The main element.
2. The informative content or purpose of the image, in context.
3. Keyboard users need to see which control currently has focus.
4. Resize the browser or use its responsive design mode; also test zoom and a real device if available.
5. A strong solution supports keyboard navigation, conveys image meaning, avoids horizontal overflow, and keeps content readable on small screens.

## Further reading

- [MDN: Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [W3C Web Accessibility Tutorials](https://www.w3.org/WAI/tutorials/)
- [MDN: Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
