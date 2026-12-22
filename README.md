# RT-Style

RT-Style is the style library for Reasoning Technology documents. It is a JavaScript engine that runs in the browser and formats HTML, written with semantic `RT·` tags, as a paginated technical manuscript. The project is also where the RT conventions for naming and code format are written down; the other RT projects refer to it as the authority on both.

## How it works

An author writes the structure of a document with RT tags, and a short script block at the top of the document's head loads the engine. When the page loads, the engine runs in phases: it numbers the sections, builds the table of contents, resolves counters and cross references, places notes, lays the text out in pages, and paints the theme. Style is applied from JavaScript functions, so there is no CSS file to edit. The source of a document stays plain HTML, readable as it is written.

RT-Style uses the middle dot, `·`, as the namespace separator in tag names.

## Element

1. `<RT·article>`: the document; `<RT·title>` gives its title page.
2. `<RT·section>` holding an `<RT·name>`: a division of the document, nested for subdivisions. The engine numbers the sections and lists them in `<RT·TOC>`. A division written with a heading tag, such as `<h1>`, is left out of both.
3. `<RT·term>` and `<RT·neologism>`: a technical term and a term coined in the document. The first occurrence is emphasized, and each occurrence is anchored for an index.
4. `<RT·code>`: a code block. `<RT·math>`: TeX mathematics, rendered by the bundled MathJax.
5. `<RT·Counter·make>`, `<RT·Counter·step>`, `<RT·Counter·snapshot>` and `<RT·Counter·read>`: named counters, from which sections and cross references are built.
6. `<RT·Note·write>` and `<RT·Note·read>`: notes, with footnotes and endnotes.
7. `<RT·grid>`, with `<RT·dictionary>`, `<RT·matrix>` and `<RT·relation>`: tabular layouts.
8. `<RT·page-break>`: a forced page break.
9. `<RT·theme-selector>`: lets the reader choose among the themes `inverse_wheat`, `golden_wheat` and `wheat`.

The User Manual is the complete reference.

## Writing a document

To write a new document, copy an existing one, keep the script blocks in its head as they are, and type over the contents. The head of an article looks like this:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Title of the document</title>
    <script>
      {
        let dirpr_library = null;
        try{ dirpr_library = localStorage.getItem("RT.dirpr_library"); }catch(e){}
        window.RT = window.RT || {};
        RT.dirpr_library = RT.dirpr_library || dirpr_library || "https://style.ReasoningTechnology.com/Manuscript";
        document.write('<script src="' + RT.dirpr_library + '/Core/RT-Manuscript_make.js"><\/script>');
      }
    </script>
    <script>
      window.RT.theme_preference('inverse_wheat');
      window.RT.load('Layout/paginate');
      window.RT.load('Layout/article_tech_ref');
      window.RT.load('Element/theme_selector');
    </script>
  </head>
<body>
  <RT·theme-selector></RT·theme-selector>
  <RT·article>
    ...
  </RT·article>
</body>
</html>
```

The first script finds the engine and is not to be changed. The second sets the theme and the layout, and is the one an author customizes.

## Reading a document

With nothing set up, a document loads the engine from https://style.ReasoningTechnology.com, so it formats whenever the machine is online.

To read offline, or against a local copy of the engine, build and promote this project, as given below, and open `consumer/Manuscript/setup.html` once in Chrome, from disk. Chrome records that directory in its local storage, and from then on every local document loads the engine from it. Opening another copy's `setup.html`, then reloading a document, switches to that copy.

Read documents in Chrome or Brave. Firefox is not supported: it does eventually render a document, but too slowly to work with. A 183-page manuscript that loads in 4 seconds in Chrome takes 35 in Firefox.

## Building

RT-Style is a project on the Harmony skeleton. In the developer role, from the top of the project:

```
> ./setup developer
> build Manuscript
> promote write
```

This stages the engine and promotes it to `consumer/Manuscript/`. `build "*"` builds every namespace, the formatter included. `version` prints the version of RT-Style and of the Harmony skeleton it is on.

## What the project holds

1. `developer/authored/Manuscript.copy/`: the engine. `Core/` boots it and runs the phases, `Element/` holds one file for each element, `Layout/` holds pagination, counters and notes, `Theme/` holds the themes, and `Math/` holds MathJax. `setup.html` registers a local copy with the browser, and `server/` holds the interim HTTPS server for style.ReasoningTechnology.com, with its installer.
2. `developer/authored/RT_Formatter.copy/`: `RT-formatter`, a formatter for RT code format, with `RT-formatter.el` to run it on an Emacs buffer.
3. `developer/authored/ExampleGreet.make/`: the Harmony skeleton's example program, which the skeleton's own test runs.
4. `tester/authored/`: test documents for counters, notes, endnotes, grids, the table of contents and `setup.html`, read in the browser.

## Document

1. `developer/authored/Manuscript.copy/Document/user.html`: the User Manual, for authors.
2. `developer/authored/Manuscript.copy/Document/design.html`: the Design and Implementation Manual, for those working on the engine.
3. `developer/document/naming.html`: the one authority on how RT names things, in every language, and for files, directories and projects.
4. `developer/document/RT-code-format.html` and `RT-code-format-Lisp.html`: the RT code format, with its addendum for Lisp.
5. `document/introduction_Harmony.html`: the Harmony skeleton the project is built on.

## License

See `LICENSE`.
