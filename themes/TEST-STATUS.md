# Theme interoperability test status

Development evidence recorded December 15, 2026. **Release clarification, December 16: theme-file import/export is a future feature and is not included in released v1.0.**

| Check | Evidence and limitation |
| --- | --- |
| Eight example files and v1 schema | Portfolio-local schema and strict parser validation; no private preset export |
| Import → apply → export → re-import | D3 development reports all eight passing in local build 24, all 16 v1 fields matching |
| Scope of changes | Development reports selected-display visual changes while preserving saved presets, wallpaper, personal text, pause state and Matrix Rain on/off |
| Export name | Development reports the chosen filename becomes the exported theme name |
| Native Open, Preview, Apply and Save | D3 development reports passing for DIL Black Gold on a test display; not all eight themes were reported through native UI |
| Finder reopening | D3 development reports reopening the exported DIL Black Gold file in the running app |
| Cold launch and actual theme rendering | Unverified |
| Released v1.0 support | Theme-file import/export is not included; future feature only |
| Visual appearance of eight recipes | Palette illustrations only; no authentic theme captures supplied |
| Cross-version support and all failure/cancel paths | Not independently verified by this portfolio |

Development reports all native-exported values matching except the intentionally renamed theme name. The portfolio received these development reports; it did not inspect app source, run a private binary, or independently repeat those tests. Use the manual recipes until a released version explicitly supports v1 import/export.
