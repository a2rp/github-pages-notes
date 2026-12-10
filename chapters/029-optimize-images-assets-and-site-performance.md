# Optimize Images, Assets, and Site Performance

## Learning goals

Reduce unnecessary page weight, choose appropriate image formats and sizes, and measure performance changes.

## Why performance matters

Large images, unused scripts, and render-blocking resources can make a site feel slow, especially on mobile networks. Pages serves static files, so optimization mainly happens when you prepare the HTML, CSS, JavaScript, fonts, and media that will be published.

## Optimize images

Choose a format suited to the image: photographs often compress well as modern raster formats; logos and diagrams may work better as SVG or PNG depending on their contents. Resize images to approximately the largest display dimensions instead of uploading a huge source photo for a small card.

Use width and height attributes to reserve space:

~~~html
<img
  src="images/team-photo.webp"
  alt="Project team at a workshop"
  width="960"
  height="640"
  loading="lazy">
~~~

Lazy-load images below the initial viewport when appropriate. Do not lazy-load the main hero image by default if it is important to initial rendering.

## Load code thoughtfully

Remove unused dependencies and avoid loading a large framework for a small interaction. Minify and bundle production assets using the chosen build tool. Load scripts with defer or module semantics when appropriate. Fonts can be large; use a small set of weights and subsets.

## Measure before and after

Use browser Developer Tools and performance auditing tools to measure loading and rendering. Record a baseline, change one important issue, rebuild and deploy, then measure again. A smaller file does not always mean a faster user experience if it creates extra requests or blocks rendering.

## Exercises

1. Why provide image width and height?
2. When can loading="lazy" help?
3. Should every small site add a large JavaScript framework?
4. Why measure before and after an optimization?

## Challenge

Choose one slow-loading page. Record its largest images and scripts, optimize one oversized asset, deploy the change, and compare performance measurements. Keep image text alternatives meaningful.

## Answers

1. It lets the browser reserve layout space and reduces unexpected layout shifts.
2. For images below the initial viewport that do not need to load immediately.
3. No. Use only the code and dependencies the site needs.
4. Measurement shows whether the change improved actual performance and prevents guesswork.
5. A complete report identifies one measurable bottleneck, makes a targeted improvement, and compares the resulting behavior.

## Further reading

- [web.dev: Learn performance](https://web.dev/learn/performance/)
- [MDN: Responsive images](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_images#responsive_images)
- [PageSpeed Insights](https://pagespeed.web.dev/)
