# Eclipsed Arc Splitter

A separate, local tool for splitting a huge story transcript into arcs
automatically, even when the transcript has no arc names in it.

## Why separate

The whole transcript file is too large to upload into chat. This tool runs
entirely in the browser tab on your own computer. The file is read locally,
never uploaded anywhere, so size does not matter. Only the small arc files
you choose to download ever leave the page.

## What it does

1. Two splits. Level 1 is lifetimes, the big units. Known Eclipsed era
   cutoffs are built in, with Aetheris at line 224,969 verified against
   the text. Level 2 is arcs inside each lifetime.
2. Automatic arc segmentation with no arc names needed. It compares word
   distributions before and after candidate boundaries, adds heading and
   time jump signals, and picks boundaries with dynamic programming.
   Arc sizes are derived automatically from each lifetime's length,
   calibrated against the hand-built arc library. There are no size
   numbers to guess, only a plain Coarse, Normal, or Fine detail choice.
3. Auto titles from headings, people, and distinctive keywords.
4. Download the current arc, any single arc, all arcs as a zip, or a JSON
   manifest. Search inside the arcs.

Validated against the hand-built Original Timeline arc library: at the
default sensitivity it recovers most known boundaries within about 600
lines. Boundaries are evidence based, not canon rulings. Titles are labels.

## Put it on GitHub Pages, same setup as SPUR

1. Create a public repo named `eclipsed-arc-splitter` on GitHub, empty,
   no README.
2. In VS Code or Git Bash, clone it, unzip this package into the folder so
   `docs/index.html` sits at that path, then commit and push.
3. Repo Settings, Pages, Source: Deploy from a branch, Branch: main,
   Folder: /docs.
4. The tool goes live at
   `https://infinitecloud686.github.io/eclipsed-arc-splitter/`

The repo contains only the tool code. No transcript text is in it, and the
page sends nothing anywhere when you use it.

## Or just open it

`docs/index.html` also works as a standalone file. Double click it, drop in
the transcript, split, download the current arc, and upload that small file
to Muse instead of the whole transcript.
