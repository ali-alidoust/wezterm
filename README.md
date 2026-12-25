# Wez's Terminal

<img height="128" alt="WezTerm Icon" src="https://raw.githubusercontent.com/wezterm/wezterm/main/assets/icon/wezterm-icon.svg" align="left"> *A GPU-accelerated cross-platform terminal emulator and multiplexer written by <a href="https://github.com/wez">@wez</a> and implemented in <a href="https://www.rust-lang.org/">Rust</a>*

User facing docs and guide at: https://wezterm.org/

![Screenshot](docs/screenshots/two.png)

*Screenshot of wezterm on macOS, running vim*

## Fork notes: RTL rendering without BIDI

This is a fork of [wezterm](https://github.com/wezterm/wezterm) that changes
how right-to-left text (Arabic, Hebrew, ...) is rendered: **RTL characters are
mirrored and everything flows left-to-right — there is no BIDI reordering at
all.** Glyph bitmaps for strong RTL characters are flipped horizontally, while
the terminal cells keep their logical (input) left-to-right order, so the
cursor, selections, and copy/paste all behave predictably.

This behavior is controlled by the `mirror_rtl_runs` config option (disabled
by default) and is only active when the built-in bidi engine is turned off
(`bidi_enabled = false`). With both enabled, RTL runs are shaped with
HarfBuzz for proper ligatures/joining, then laid out and mirrored per glyph in
the cell grid.

![Rubai screenshot](docs/screenshots/rubai.png)

*A Khayyam rubai in Farsi with English and Spanish translations, rendered via
glow with `mirror_rtl_runs = true` and `bidi_enabled = false`*

## Installation

https://wezterm.org/installation

## Getting help

This is a spare time project, so please bear with me.  There are a couple of channels for support:

* You can use the [GitHub issue tracker](https://github.com/wezterm/wezterm/issues) to see if someone else has a similar issue, or to file a new one.
* Start or join a thread in our [GitHub Discussions](https://github.com/wezterm/wezterm/discussions); if you have general
  questions or want to chat with other wezterm users, you're welcome here!
* There is a [Matrix room via Element.io](https://matrix.to/#/#wezterm:matrix.org)
  for (potentially!) real time discussions.

The GitHub Discussions and Element/Gitter rooms are better suited for questions
than bug reports, but don't be afraid to use whichever you are most comfortable
using and we'll work it out.

## Supporting the Project

If you use and like WezTerm, please consider sponsoring it: your support helps
to cover the fees required to maintain the project and to validate the time
spent working on it!

[Read more about sponsoring](https://wezterm.org/sponsor.html).

* [![Sponsor WezTerm](https://img.shields.io/github/sponsors/wez?label=Sponsor%20WezTerm&logo=github&style=for-the-badge)](https://github.com/sponsors/wez)
* [Patreon](https://patreon.com/WezFurlong)
* [Ko-Fi](https://ko-fi.com/wezfurlong)
* [Liberapay](https://liberapay.com/wez)
