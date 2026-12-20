# BAWL-STEM Newsletter

The BAWL-STEM newsletter, one issue for each month. Each issue is published
as a web page and as a tagged, accessible PDF made from the same LaTeX file.

- Website: https://jeffrey-kuan.github.io/BAWL-STEM-Newsletter/
- Made from the template https://github.com/Jeffrey-Kuan/ximera-sandbox

The site is built with the npm-based Ximera toolchain (`tex4npm` and the
`@ximera/*` packages), which turns LaTeX sources into a static website.
GitHub Actions does the build on every push; nothing has to be installed on
your own computer.

## What is here

    src/newsletter.tex         the course ("xourse") file: the site's title and the list of issues
    src/2026-12/Dec_2026_Newsletter.tex   the December 2026 issue
    src/preamble.tex           macros shared by every issue
    src/custom.css             styling, including the accessibility styles
    src/intent.cfg             MathJax setup for MathML intent (\xmunits, \xmabs, ...)
    latex/                     the style files the issues load, and the accessibility settings for the web page
    static/                    helper scripts for screen readers, copied into the site as they are
    TailorSwiftBot_Dec_2026/   the package that makes the tagged PDFs
    .github/workflows/deploy.yml   the build, and publishing to GitHub Pages

The files in `latex/`, `static/`, `src/custom.css`, `src/intent.cfg` and
`TailorSwiftBot_Dec_2026/` are copies from ximera-sandbox, where they are
developed. Change them there first and copy them here again.

## Adding an issue

1. Create a folder under `src/` named for the year and month, with the
   issue's `.tex` file in it, for example `src/2027-01/Jan_2027_Newsletter.tex`.
   The file can have any name. Copying `src/2026-12/Dec_2026_Newsletter.tex`
   is the easiest start.
2. Add the issue to `src/newsletter.tex`, after the last one, as folder and
   file name without `.tex`: `\activity{2027-01/Jan_2027_Newsletter}`.
3. Push. The Actions tab shows a green check when the site builds, or a red X
   with the LaTeX error if it does not.

An issue is an ordinary Ximera file: `\documentclass{ximera}`, the shared
preamble, a title, an abstract, and the text. It does not contain
`\DocumentMetadata` or load `TailorSwiftBot`; the build adds those when it
makes the PDF.

## Tagged PDFs

Besides its web page, each issue is published as a tagged PDF with the
same name: `2026-12/Dec_2026_Newsletter.pdf` next to
`2026-12/Dec_2026_Newsletter.html`. Each page has a link to its
PDF at the top. The build compiles the issue a second time with LuaLaTeX,
with tagging switched on and `TailorSwiftBot_Dec_2026.sty` loaded before the
class. An issue that LuaLaTeX cannot compile gets no PDF and no link, and
the build shows a warning saying why.

A picture needs a description: write `\xmalt{...}` directly after it. A
table written with `tblr` (tabularray) and the settings `rowhead`,
`xmcolhead`, `caption` and `summary` has header cells a screen reader can
announce, on the web page and in the PDF.

## Building without publishing

Every build attaches the finished site to its run as a download named
`website` (Actions tab, open the run, look under Artifacts). To build only
and never publish to GitHub Pages, create a repository variable `PUBLISH`
with the value `false` under Settings > Secrets and variables > Actions >
Variables.

## Editing in a Codespace

A Codespace is VS Code in the browser with TeX Live already installed.

1. On the repository page choose Code > Codespaces > Create codespace on main.
   The first start takes several minutes, because TeX Live is large.
2. Open a `.tex` file. Saving it compiles it; View LaTeX PDF (the icon at the
   top right) shows the PDF beside the source.
3. Commit and push from the Source Control panel on the left. The push
   starts the build that publishes the site.

To write with someone at the same time, install the Live Share extension
in the Codespace, start a session, and send them the link.

A Codespace uses your GitHub Codespaces allowance while it is running. It
stops by itself after 30 minutes without activity.

## Editing in Overleaf

1. In Overleaf, choose New project > Import from GitHub and pick this repository.
   GitHub sync needs a premium Overleaf plan.
2. Edit, then use Menu > GitHub > Push Overleaf changes to GitHub. Sync is
   manual; each push starts a build.
3. If the repository changed on GitHub since your last sync, pull those changes
   into Overleaf first (Menu > GitHub > Pull GitHub changes into Overleaf).

Overleaf's Recompile button only makes a PDF preview. It does not run the web
build, so the Actions run is the real check.

## Workarounds in this repository

These work around problems in the published 2.0.0 packages and can be removed
once fixed versions are released.

- `package.json` pins `@modulus-learning/agent` to 0.9.1. `@ximera/core` 2.0.0
  imports a `ModulusAgent` class that later agent versions replaced, so the
  build fails without the pin.
- `package.json` pins `math-expressions` to 2.0.0-alpha96, the version the
  answer checker was written against. The newer 3.0.0 alpha is a rewrite, and
  with it correct answers were marked wrong.
- The workflow patches `tex4npm` after install. Without the patch, photos
  (PNG or JPG) show as broken on the copy of each activity that sits inside a
  course folder, because the image link points one folder too high.
- The workflow patches `@ximera/answer` after install. Without the patch,
  `\answer` inside display math is not turned into an input box and shows up
  on the page as a red `\answer`.

Known limitation: `tex4npm` 2.0.0 recompiles every file on every build, so
build time grows with the size of the course.
