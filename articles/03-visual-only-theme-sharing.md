# Share a look without sharing your Mac

A theme should describe a look. It should not contain a person's wallpaper path, display identity, login preference or private phrase library. That is the starting point for D3's proposed `.d3theme` v1 interchange format.

The local candidate has a small, explicit field set: a format/version, a readable name, one motion choice, three colors, five integer percentages and four effect toggles. Every field is required; extra fields are rejected by the validation rules. The eight original examples are authored from scratch rather than exported from anyone's preferences. D3 development reports that these examples passed automated round-trip checks in local build 24; native Open/Preview/Apply/Save and Finder reopening were later reported for DIL Black Gold, while cold launch and actual theme rendering remain unverified. Theme-file import/export is a future feature, not included in released v1.0.

A schema is only part of the work. A production importer must also bound file size, reject duplicate keys and malformed input, validate types without silently coercing them, and show the complete change before applying it. It must not fetch a URL, load a wallpaper, interpret text as code or restore unrelated preferences.

The proposed interaction is a preview for the display the user selected, followed by an explicit apply decision and a way back to the previous visual settings. Failed or cancelled imports should leave settings alone. These are requirements for app development and testing, not claims about a shipped feature.

The current gallery therefore includes manual recipes alongside the files. You can discuss a palette and try the visible controls without depending on an importer. The preview illustrations use the recipe's palette, but they do not prove that an app round trip or display mapping works.

Before a community recipe is featured, review the file, title, image and rights separately. Publish a person's display name only if they chose to provide it. Seasonal collections should remain optional and should not silently replace anyone's existing look.

Small files are easier to understand, but a short JSON document is not automatically safe. Validation, an honest preview, explicit scope and independent tests are what turn a sharing idea into a trustworthy feature.

[Format proposal](../themes/SPECIFICATION.md) · [Submission guide](../themes/COMMUNITY.md)
