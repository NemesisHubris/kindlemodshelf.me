# Foundation Archival Terminal

> An offline SCP archive reader for jailbroken Kindles. Reads the full articles, logs and supplements from your own EPUBs, or from the bundled catalog, with nothing on the network.

## Download

  - [Foundation-Terminal-Kindle-1.1.1.zip](https://github.com/Jasonilization/kindle-foundation-terminal/releases/latest): the core, about 91 MB
  - [Foundation-Terminal-Artwork-1.1.1.zip](https://github.com/Jasonilization/kindle-foundation-terminal/releases/latest): optional article photographs, about 261 MB

The release page always has the newest version. Unzip the core onto your Kindle drive. The artwork zip is optional: without it the archive is complete and simply shows no photographs.

## Requirements

  - Jailbroken Kindle with a touchscreen. The author has run it on a Paperwhite 11 only; other models are fitted by code and are not tested yet
  - KUAL, or the bundled launcher in `documents/` for firmware where KUAL will not open
  - About 400 MB free on the device, plus space for any EPUBs you add
  - No Wi-Fi, no account, no network

## Installation

  1. Download the release zip and unzip it.
  2. Plug the Kindle in over USB and copy the two folders onto the Kindle drive:
     - `extensions/foundation_terminal/`
     - `documents/Foundation Terminal.sh`
  3. Eject, then on the Kindle: **KUAL -> Foundation Terminal -> Foundation Terminal**.
  4. First boot asks for a name and a 4-digit access code. That is the whole install.

For the photographs, unzip the artwork archive into `extensions/foundation_terminal/bin/` as well.

## Features

  - 10,779 SCP records, 6,327 designations with readable text, plus tales, sites, personnel, task forces and the SCP-001 proposals, all offline.
  - Full EPUB chapters: drop your SCP `.epub` files into `documents/`, run **KUAL -> Index SCP EPUB**, and case files switch from the bundled snapshot to the book's complete chapter with its nested logs in the book's own order. The books are opened read-only and never modified.
  - Numeric lookup: type `7179` and ENTER, or `96` for SCP-096.
  - Two-column case files with designation, object class, containment procedures, description, page totals, references and cited-by.
  - O5 council plate, thirteen seats, each opens to a dossier.
  - Frontlight and warmth sliders on the margins of a case file, straight to powerd.
  - Drawn once at 1236×1648 and fitted to whatever panel the device reports, so a Paperwhite 12 or a Scribe gets the same frame resampled to its own pixels.

## Usage

  - Tap the panel to move through boot, then the home screen lists the eight sections.
  - **SCP #** on the bottom bar, then a number and ENTER, jumps straight to that record.
  - Tap the left margin of a case file for frontlight intensity, the right margin for amber warmth.
  - The power button sleeps and wakes; each sleep cycles the artwork.

A desktop preview runs the same framebuffer if you want to see it before installing:

```sh
go run ./cmd/terminal -preview :4179 -demo
```

## Credits

  - [SCP Wiki contributors](https://scp-wiki.wikidot.com/): the articles, titles and excerpts, CC BY-SA 3.0
  - [Jasonilization](https://github.com/Jasonilization): the terminal, MIT licensed
  - Fonts: Public Sans, Liberation Serif, Liberation Mono (SIL OFL)