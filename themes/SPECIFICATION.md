# `.d3theme` v1 — visual-settings interchange candidate

**Future feature · Local development contract · Theme-file import/export is not included in released v1.0**

The portfolio examples use the exact v1 field set supplied by D3 development on December 15, 2026. This document is a proposal for sharing visual settings, not an instruction to restore raw app preferences.

| Field | Required value or range |
| --- | --- |
| `format` | String `d3theme` |
| `version` | Integer `1` |
| `name` | 1–64 nonblank printable ASCII characters |
| `motion` | Exactly `Sub Zero`, `Calm`, `Storm`, `Dynamic`, `Drift`, `Pulse`, `Downpour` or `Overdrive` |
| `code`, `head`, `words` | Six-digit RGB hex strings, including leading `#` |
| `rate`, `glyphMutation`, `density` | Integer percentages 10–200 |
| `transparency`, `visibilityBoost` | Integer percentages 0–100 |
| `lightning`, `water`, `discharge`, `glitches` | Booleans |

Every field is required. Extra fields, nested structures, executable text, external references, personal phrases, image paths, account data, display IDs, preference keys and login settings are outside this format. Colors use sRGB hex notation; imported settings must be mapped and tested by the app rather than written as raw preferences.

[JSON Schema](schema/d3theme-v1.schema.json) follows the development contract's printable ASCII name limit. Names must not be blank. Broader international names would require an explicit future format decision; the v1 field set stays unchanged.

## Proposed importer behavior

- Accept one UTF-8 JSON object no larger than 16 KiB; reject duplicate keys, invalid encoding, non-finite numbers, invalid types, unknown versions and out-of-range values. Do not coerce strings to numbers or truncate data. The local portfolio validator rejects a BOM; the app must explicitly test its own handling.
- Validate locally; fetch no network resource and load no asset from a theme. The file has no schema URL or link field.
- Preview every visual setting before applying. Explain any unavailable control and reject unsupported semantics rather than silently importing a partial look.
- Apply only to the display the user selected after explicit confirmation. Never import display identity or touch wallpaper, phrases, login or lock preferences.
- Preserve previous visual settings for cancel/revert. Malformed input, failed validation and cancelled previews must not mutate preferences.
- Export a fresh allowlisted object, never an existing preference dictionary. Show the same values in the export preview.

The eight examples have been locally validated as data candidates. D3 development reports automated import, apply, export and re-import checks passing in local build 24, with all 16 fields matching and unrelated settings preserved. The portfolio has not independently rerun those native tests. Development later reported native Open, Preview, Apply and Save plus Finder reopening for DIL Black Gold in the running app. Cold launch, actual theme rendering, remaining failure/cancel paths and cross-version behavior still need their own qualification. The gallery renderer is an illustration and cannot supply that evidence. See [test status](TEST-STATUS.md).

The development report says exports use the chosen filename as the theme name. Confirm the name shown before exporting; do not assume a new filename preserves the previous embedded name.

For now, use the [manual recipes](GALLERY.md). [Community and seasonal guidance](COMMUNITY.md).
