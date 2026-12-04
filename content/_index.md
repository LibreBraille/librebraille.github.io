---
title: LibreBraille
layout: landing
hero:
  braille: librebraille
  lede: An open-source collective working on digital braille freedom. If you use a braille display, you should be able to make it yours.
---

## Leaven

Leaven is a USB-based unlocker -- a jailbreak -- for HumanWare and HumanWare
white-labeled braille displays, including the Brailliant BI 20X and 40X, Braille
One, NLS eReader, APH Mantis Q40 and APH Chameleon 20. It installs SSH, a
terminal (Braille Shell) and a package manager, leaving the stock firmware in
place.

HumanWare named the embedded Linux on these displays Bread; [leaven](https://en.wikipedia.org/wiki/Leavening_agent) is the culture
you fold into the dough to make it rise, a little life working from the inside
until what was dense and closed turns light and open.

Leaven is considered beta and comes with no warranty. Installing it on a loaned device (such as a device from your state's talking book library, vocational rehabilitation agency, independent living center, etc.) may void your loan terms, and we are not responsible for any damage to your device, including bricking. Please do not seek technical support from HumanWare, APH, or the company/agency that provided you with your display. Leaven is as non-destructive as possible, and almost all situations can be reversed via recovery. Nevertheless, it is advisable that you back anything important up before installing it, and always remove it before returning your device. (A clean factory reset will also safely remove Leaven.)

[Install guide](https://github.com/LibreBraille/leaven/blob/main/docs/install.md) ·
[FAQ](https://github.com/LibreBraille/leaven/blob/main/docs/faq.md) ·
[Repository](https://github.com/LibreBraille/leaven)

## Openbread

Openbread is the community package repository for HumanWare braille displays: speech engines, extra apps, and switches for firmware features that ship disabled, all open source.

[Browse the feed](https://openbread.bussiere.dev/) ·
[Recipes](https://github.com/LibreBraille/openbread)

## Bread SDK

The Bread software development kit is the C toolkit for native apps on displays running Leaven. Apps link against its runtime to send output to the braille cells, intercept keys, create menus and widgets and much more. The SDK also allows you to insert new menu items, settings panes, and even application groups, as well as add file extension hooks that let your app open files from the file manager.

[Repository](https://github.com/LibreBraille/bread-sdk)

## Get involved

Browse all code on [GitHub](https://github.com/LibreBraille). If you have feedback, problems, or would like to contribute, join our [Discord](https://discord.gg/GFyGvpxPa), or reach out to me on
[Mastodon](https://hachyderm.io/@tristan).

More will be added to this page soon.
