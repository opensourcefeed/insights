---
layout: post
title: "Best open-source vector graphics tools for 2027"
categories: [open-source, linux, tools]
tags: [vector-graphics, svg, inkscape, svg-edit, potrace, vtracer, svgo, penpot]
description: "Open-source vector graphics tools for 2027: draw, trace, shrink and export SVG files with Inkscape, SVG-Edit, Potrace, VTracer, SVGO and more."
image: /insights/assets/images/post-images/open-source-vector-graphics-tools.jpg
---

**TL;DR:** You can draw, trace, shrink and export vector graphics with
free, open-source software. Inkscape is the full drawing program.
SVG-Edit is a light editor that runs in a browser tab. Potrace and
VTracer turn bitmaps into vectors. SVGO makes SVG files smaller. Some of
these tools also run inside websites such as AI Vector, so you do not
have to install anything.

![A desktop monitor showing a vector drawing program with a fox illustration and visible anchor points](/insights/assets/images/post-images/open-source-vector-graphics-tools.jpg)

*Vector drawing is one of the areas where open-source tools cover the
whole job.*

Vector graphics are pictures made of shapes instead of pixels. Logos,
icons, diagrams and maps are usually vector files, and the most common
format is SVG. The good news for Linux users is that you can do every
step of this work with open-source software. This guide lists the tools
worth knowing in 2027, what each one is good at, and when a browser tool
is the easier choice.

## Inkscape: the full desktop program

[Inkscape](https://inkscape.org/) is the best-known open-source vector editor. Most Linux
distributions have a package for it. It saves SVG as its normal file
format, so other programs can open your files.

It can do almost everything an illustrator needs: draw and edit curves,
join and cut shapes, add gradients, put text on a curve and work with
layers. It also has a feature called Trace Bitmap, which turns a normal
image into vector shapes. That feature is built on Potrace, which we
will meet below.

The downside is size. Inkscape is a big program and takes time to learn.
If you only want to change one color in a logo, it can feel like too
much.

## SVG-Edit: an editor that is just a web page

[SVG-Edit](https://github.com/SVG-Edit/svgedit) is a small vector editor written in JavaScript, with an MIT
license. It runs fully in the browser. It needs no server, so other
websites can include it as a ready-made tool.

One example is the online editor on [AI Vector](https://aivector.app/), which is based on SVG-Edit. You open
an SVG file, move and reshape objects, change colors, add text, and
switch to a code view to edit the SVG by hand. You do not sign up, and
the file stays in your browser. The page is also clear about its limits:
it saves SVG only, it cannot open AI, EPS or PDF files, and it has no
auto-save, so you download your file before closing the tab.

A browser editor like this is handy on a computer where you cannot
install software, such as a work laptop, a Chromebook or a friend's
machine.

![Three panels: a pixelated leaf, the leaf with a blue outline and anchor dots, and the finished smooth leaf shape](/insights/assets/images/post-images/bitmap-to-vector-tracing.jpg)

*Tracing: the tool finds the edge of a pixel shape and replaces it with
a smooth outline.*

## Potrace and VTracer: turning bitmaps into vectors

Changing a normal image (a bitmap) into vector shapes is called tracing.
Two open-source engines do most of this work, often hidden inside other
tools.

**[Potrace](https://potrace.sourceforge.net/)** was written by Peter Selinger and has a GPL license. It
takes a black-and-white image and draws smooth outlines around the black
parts. It is a great fit for scanned signatures, line drawings and
one-color logos. A typical command looks like this:

```bash
magick drawing.png drawing.pbm
potrace drawing.pbm -s -o drawing.svg
```

The first line is there because Potrace does not read PNG or JPG files.
ImageMagick turns the PNG into a PBM file first.

**[VTracer](https://github.com/visioncortex/vtracer)** comes from the Vision Cortex project. It is written in Rust
and has an MIT license. Unlike Potrace, it works with color images, so
it is the better choice for logos with several colors and flat
illustrations:

```bash
vtracer --input logo.png --output logo.svg
```

VTracer can also run inside a web page, thanks to WebAssembly. AI
Vector uses it this way as a backup for its own tracer. The website
itself is free to use but not open source. Its [PNG to SVG
page](https://aivector.app/png-to-svg) works without an account: add
the image, choose the number of colors, and download an SVG, PDF, EPS or
DXF file.

One honest note: AI Vector says it keeps an encrypted backup of
converted images, so it is not a tool that keeps everything on your
computer. For secret artwork, the command-line tracers above are the
safest choice.

## SVGO: making SVG files smaller

Files that come out of editors and tracers contain extra data that a
browser does not need. [SVGO](https://github.com/svg/svgo), a Node.js tool with an MIT license, removes
it:

```bash
npx svgo input.svg -o output.svg
```

A traced logo often gets clearly smaller, and it looks the same. If
your SVG has to scale on a web page, check that the viewBox is still
there afterwards.

## Penpot: design for teams

[Penpot](https://penpot.app/) is an open-source design and prototyping tool with an MPL 2.0
license. You can run it on your own server. It is made for designing app
and website screens, not for illustration, but it is built around open
standards such as SVG. Teams use it when they want a shared design tool
without renting a closed service.

## VectorCraft: a new project to watch

[VectorCraft](https://github.com/storytold/vectorcraft) is an open-source editor in the style of Adobe Illustrator.
It is written in Rust by the ArtCraft team and has an MIT or Apache-2.0
license. Its makers call it alpha software, so some things are missing.
It already has a Pen tool, tools to join and cut shapes, and several
artboards. There is a desktop version and a web version.

![A laptop showing a browser window with a simple vector editor in front of a dark terminal window](/insights/assets/images/post-images/browser-vector-editor-terminal.jpg)

*Today the same job can be done in a terminal or in a browser tab.*

## The tools at a glance

| **Tool**    | **What it does**                 | **License**       | **Where it runs**        |
|-------------|----------------------------------|-------------------|--------------------------|
| Inkscape    | Full drawing program             | GPL               | Linux, Windows, macOS    |
| SVG-Edit    | Simple SVG editor                | MIT               | Any web browser          |
| Potrace     | Traces black-and-white images    | GPL               | Command line             |
| VTracer     | Traces color images              | MIT               | Command line, browser    |
| SVGO        | Makes SVG files smaller          | MIT               | Command line (Node.js)   |
| Penpot      | Interface design for teams       | MPL 2.0           | Browser, your own server |
| VectorCraft | Illustrator-style editor (alpha) | MIT or Apache-2.0 | Desktop, browser         |

## Which tool for which job?

- **Draw a logo or an illustration from zero:** Inkscape.

- **Change a color, a label or a few points in an SVG:** SVG-Edit in a
  browser tab.

- **Turn a scan or a one-color logo into a vector:** Potrace, alone or
  through Inkscape.

- **Turn a logo with several colors into a vector:** VTracer, or a
  browser tool such as AI Vector.

- **Make SVG files smaller before you publish them:** SVGO.

- **Design app screens with a team:** Penpot.

## A full workflow with free software

Here is one way to get from a small PNG logo to a clean file on a
website:

1.  Trace the PNG with VTracer or a browser converter. Use the real
    number of colors in the logo.

2.  Open the result in an editor. Delete stray shapes and check the
    corners.

3.  Run SVGO on the file.

4.  Put it on your page with an img tag, or paste the SVG code into the
    HTML if you want to style it with CSS.

None of these steps needs a license key, and all of them work on Linux.
The big change of the last few years is that steps 1 and 2 no longer
need an install. WebAssembly lets a tracer or an editor run inside a
browser tab, which helps people who never open a terminal.

The file format helps too. SVG is an open standard and plain text. A
file made in one tool opens in the next, you can compare two versions
with diff, and it fits well in a Git repository. That is why a file
moves so easily from one tool to the next.
