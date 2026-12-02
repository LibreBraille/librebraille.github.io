---
title: LibreBraille
layout: landing
hero:
  braille: librebraille
  headline: Free software for braille hardware
  lede: LibreBraille is an open-source collective working on digital braille freedom. If you use a braille display, you should be able to make it yours and get everything out of the hardware.
  buttons:
    - text: Install Cellshock
      link: https://github.com/LibreBraille/cellshock/blob/main/docs/install.md
    - text: Discord
      link: https://discord.gg/GFyGvpxPa
      style: secondary
---

A braille display is a small Linux computer, but the stock software only lets
you do so much with it. LibreBraille's software lets you run what you want on
the display, add what's missing, and reach the hardware underneath. The work
targets HumanWare's display platform, which runs the same embedded Linux across
the range, so work on one model carries to the others.

## Cellshock

Cellshock is a USB jailbreak for these displays. It installs SSH, a terminal
(Braille Shell) and a package manager, and leaves the stock firmware in place so
your books and settings stay put.

It's tested on the NLS eReader and the APH Mantis Q40. The Chameleon 20, the
Brailliant BI 20X and 40X, and BrailleOne are untested. It's beta and comes with
no warranty, and most NLS eReaders are on loan from a library, where modifying
one can break your loan terms.

[Install guide](https://github.com/LibreBraille/cellshock/blob/main/docs/install.md) ·
[If something goes wrong](https://github.com/LibreBraille/cellshock/blob/main/docs/faq.md) ·
[Repository](https://github.com/LibreBraille/cellshock)

## Openbread

Openbread is the package feed. It has speech engines, including Eloquence
(ReLoq-C) and DECtalk, and packages that switch on parts of the NLS eReader
firmware that ship disabled, such as BARD audiobook playback.

[Browse the feed](https://openbread.bussiere.dev/) ·
[Recipes](https://github.com/LibreBraille/openbread)

## Bread SDK

The Bread SDK is for writing native apps in C or Rust that appear in the
display's own menu next to the stock apps.

[Repository](https://github.com/LibreBraille/bread-sdk)

## Get involved

Everything is on [GitHub](https://github.com/LibreBraille). If you have a
display we haven't tested, or software you'd like packaged, say so on
[Discord](https://discord.gg/GFyGvpxPa).
