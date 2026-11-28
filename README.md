<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.png">
    <img src="images/banner-light.png" width="800" alt="Armenian For JetBrains Mono: the Armenian alphabet in capital and small letters, over typographic guide lines">
  </picture>
</p>

A set of Armenian glyphs designed to match JetBrains Mono.

To match it closely, the letters reuse parts of JetBrains Mono's own glyphs wherever possible.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/code-window-dark.png">
    <img src="images/code-window-light.png" width="560" alt="A short Python program in an editor window, with Armenian text next to JetBrains Mono's Latin letters">
  </picture>
</p>

Like JetBrains Mono, it supports:

* Italic
* Variable weight, from Thin to ExtraBold

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/weight-demo-dark.gif">
    <img src="images/weight-demo-light.gif" width="800" alt="The word Հաստություն changing from Thin to ExtraBold, then to ExtraBold Italic, Thin Italic and back to Thin">
  </picture>
</p>

The Armenian letter ու, for the sound "u", is made of two characters: ո and ւ.
To make reading flow better, the font joins them into a ligature.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/ligature-dark.png">
    <img src="images/ligature-light.png" width="640" alt="The words ուռուգլուխ and ուսուցում, first without and then with the ու ligature">
  </picture>
</p>

## Installation

1. Download this repository with **Code → Download ZIP**, then unzip it.
2. Install the two fonts at the top of the folder, `JetBrainsMonoArmenian[wght].ttf` and `JetBrainsMonoArmenian-Italic[wght].ttf`:
   - **macOS:** select both and double-click them, then click **Install Font**.
   - **Windows:** select both, right-click either of them, then choose **Install**.
   - **Linux:** copy both into `~/.local/share/fonts`, then run `fc-cache -f`.
3. Choose **JetBrains Mono Armenian** as the font in your editor or terminal.
   Turn on ligatures, if the app has that setting, to see the ու ligature.

The font installs next to JetBrains Mono and replaces nothing.

Two folders hold other versions:

* `static/` has the same font as 16 files, one per weight, for apps that don't handle variable fonts. Install either these or the two files above, not both.
* `armenian-only/` has only the Armenian letters, for apps that let you add a fallback font next to your usual one.

## Nerd Fonts

Use a Nerd Font for icons in your terminal? You can add the same icons to this font with Nerd Fonts' own [font patcher](https://github.com/ryanoasis/nerd-fonts#font-patcher).
Patch the files in `static/`, one per weight: the patcher turns a variable font into Regular only.
The ու ligature survives patching.

Or keep this font as it is and take the icons from Nerd Fonts' Symbols Only font through [font fallback](https://github.com/ryanoasis/nerd-fonts#option-7-font-fallback).

## License

The fonts are licensed under the [SIL Open Font License 1.1](OFL.txt).
They are based on [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) by JetBrains, with Armenian glyphs by Daniil Hayrapetyan.

This project is not affiliated with or endorsed by JetBrains. JetBrains Mono is a trademark of JetBrains s.r.o.
