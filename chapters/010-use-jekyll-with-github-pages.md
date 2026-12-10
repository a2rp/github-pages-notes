# Use Jekyll with GitHub Pages

## Learning goals

Understand what Jekyll does, recognize its core files, and choose a safe build approach for a GitHub Pages site.

## What Jekyll is

Jekyll is a static-site generator written in Ruby. It can turn Markdown pages, templates, and data into HTML files. The generated site is static, so Pages serves output rather than running Ruby for each visitor.

A minimal Jekyll project may contain:

~~~text
_config.yml
index.md
_layouts/
  default.html
~~~

A page written in Markdown can be transformed into a complete HTML page by using a layout and theme.

## Default Pages build versus custom workflow

GitHub Pages can build Jekyll from a configured publishing source when the repository and settings support that workflow. A custom Actions workflow gives you control over the Ruby version, dependencies, tests, and build command. Choose based on the project requirements and current GitHub support.

For local development, install Ruby and Bundler using the platform-specific instructions for your environment. Add a Gemfile that declares dependencies and commit the lockfile so collaborators can reproduce the setup.

A common local workflow is:

~~~sh
bundle install
bundle exec jekyll serve
~~~

The development server watches files and displays a local preview URL. Press Ctrl+C to stop it.

## Jekyll's basic build idea

Jekyll reads source content, applies layouts and includes, and writes a site to an output directory, commonly _site. Do not commit or edit generated output as your primary source unless your chosen publishing method specifically expects it.

Configuration belongs in _config.yml. For example, a site's title and description can be stored there and reused in layouts.

## Exercises

1. What does Jekyll produce?
2. Does Jekyll run on the visitor's browser after deployment?
3. What is the purpose of a Gemfile and lockfile?
4. What folder commonly contains Jekyll's generated output?

## Challenge

Create a minimal Jekyll site with a home page and layout. Run the local development server, change the page title, and confirm the generated preview updates.

## Answers

1. Static output such as HTML and assets.
2. No. Jekyll builds files before deployment; the browser receives the generated site.
3. The Gemfile declares Ruby dependencies; the lockfile records resolved versions for repeatable installs.
4. _site.
5. A working challenge has Jekyll source, a layout, a local preview, and a generated output folder.

## Further reading

- [Setting up a GitHub Pages site with Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll)
- [Jekyll documentation](https://jekyllrb.com/docs/quickstart/)
