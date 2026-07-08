# Chicago Manual of Style 18th Edition (Author-Date, No Author in Citations)

A [CSL](https://citationstyles.org/) citation style for Zotero, based on the official [Chicago Manual of Style 18th edition (author-date)](https://www.zotero.org/styles/chicago-author-date) style, with one change: **in-text citations omit the author name by default.**

## Why

The standard Chicago author-date style always includes the author's surname in an in-text citation, e.g. `(Muffin 2026)`. This variant is for writing contexts where the author is already clear from the surrounding prose (or simply not wanted in the parenthetical), so citations default to showing only the year and, if present, the locator.

## Example output

| Default Chicago author-date | This style |
|---|---|
| (Muffin 2026a) | (2026a) |
| (Muffin 2026, 15) | (2026, 15) |
| (Sparkle and Muffin 2023) | (2023) |
| (Sparkle and Muffin 2023, 90) | (2023, 90) |

Everything else — bibliography formatting, footnotes/endnotes (if used), sorting, disambiguation by year suffix, locator formatting, etc. — is identical to the original Chicago 18th author-date style.

## Installation

1. Download [`chicago-author-date-no-author.csl`](./chicago-author-date-no-author.csl) from this repository.
2. In Zotero: **Preferences → Cite → Styles → "+" (Add Style) → Install Style from File...**
3. Select the downloaded `.csl` file.
4. The style will appear in your citation style list as **"Chicago Manual of Style 18th edition (author-date, no author in citations)"**, selectable in Zotero, the Word/Google Docs plugins, and any other Zotero-integrated word processor.

## How it works

This is a lightly modified fork of the official CSL style. The only change is to the macro that renders the author portion of an in-text citation: rather than always printing the author's name, it now checks whether the cited item has a named author.

- **If the item has an author** (a person, or a group/organization credited as author), the name is **suppressed** and only the date (and locator, if any) is shown.
- **If the item has no author** (e.g., an anonymous work, or an item that Chicago would normally identify by editor, translator, or title instead), the **original substitution behavior is preserved** — so those citations still show identifying text rather than a bare, ambiguous date.

No other part of the style was modified.

## Known limitation

Chicago's built-in disambiguation for two different authors who published in the same year normally adds initials to the in-text citation (e.g., "S. Muffin 2026" vs. "M. Muffin 2026") to tell them apart. Because author names are hidden by default in this style, that particular disambiguation cue is no longer visible in the text. Year-suffix disambiguation (2026a, 2026b, ...) for the same author's multiple works in one year is unaffected and works as normal.

## Showing the author on a specific citation

This style does not currently include a per-citation override to show the author, since Zotero's citation dialog only exposes a "Suppress Author" checkbox (there's no built-in opposite "Show Author" checkbox for styles that hide the author by default). If you need this, please open an issue or feel free to submit a pull request.

## Credits

Based on [Chicago Manual of Style 18th edition (author-date)](https://www.zotero.org/styles/chicago-author-date) by Andrew Dunning, from the [official CSL styles repository](https://github.com/citation-style-language/styles), licensed under a [Creative Commons Attribution-ShareAlike 3.0 License](http://creativecommons.org/licenses/by-sa/3.0/). This fork is distributed under the same license.

## License

[CC BY-SA 3.0](http://creativecommons.org/licenses/by-sa/3.0/), consistent with the parent style.
