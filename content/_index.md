---
title: LibreBraille
layout: landing
hero:
  braille: librebraille
  lede: An open-source collective working on digital braille freedom. If you use a braille display, you should be able to make it yours.
---

## Leaven

Leaven is a USB-based unlocker — a jailbreak — for HumanWare and HumanWare
white-labeled braille displays, including the Brailliant BI 20X and 40X, Braille
One, NLS eReader, APH Mantis Q40 and APH Chameleon 20. It installs SSH, a
terminal (Braille Shell) and a package manager, leaving the stock firmware in
place.

HumanWare named the embedded Linux on these displays Bread; leaven is the culture
you fold into the dough to make it rise, a little life working from the inside
until what was dense and closed turns light and open.

Leaven is considered beta and comes with no warranty. Installing it on an NLS
eReader may void your loan terms if the device is returned in an unlocked state.

[Install guide](https://github.com/LibreBraille/leaven/blob/main/docs/install.md) ·
[FAQ](https://github.com/LibreBraille/leaven/blob/main/docs/faq.md) ·
[Repository](https://github.com/LibreBraille/leaven)

## Openbread

Openbread is the community package repository for HumanWare braille displays:
speech engines, extra apps, and switches for firmware features that ship
disabled.

[Browse the feed](https://openbread.bussiere.dev/) ·
[Recipes](https://github.com/LibreBraille/openbread)

## Bread SDK

The Bread SDK is the C toolkit for native apps on these displays. Apps link
against its runtime to drive the braille cells, keys, menus and widgets, and its
menu extension lists them in the device's own menu beside the stock apps. Rust
bindings live in separate crates.

[Repository](https://github.com/LibreBraille/bread-sdk)

## Get involved

Everything is on [GitHub](https://github.com/LibreBraille). If you have a
display we haven't tested, or software you'd like packaged, say so on
[Discord](https://discord.gg/GFyGvpxPa), or reach out to me on
[Mastodon](https://hachyderm.io/@tristan).

More will be added to this page soon.
