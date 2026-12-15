# Companion release requirements

This is a preparation plan, not a release record. There are no binaries, installers, signing identities, credentials or source archives in this showcase.

| Gate | Evidence needed before a download |
| --- | --- |
| Product boundary | Separate free companion identity and artifact; personal saver and paid app excluded |
| Rights | Owner-approved binary usage terms, dependency/asset notices, original artwork/text, product-name review |
| Compatibility | Actual OS and architecture coverage tested in the ScreenSaver host, separately from the desktop app |
| Installation | Fresh per-user install, existing-saver name collision, upgrade, downgrade policy and clean removal |
| Behavior | Preview, idle activation/exit, sleep/wake, display changes, multiple displays, lock/unlock and reduced-motion/comfort checks |
| Resource use | Defined measurements with hardware, settings, duration and limits; no invented “low impact” result |
| Distribution integrity | Final container and nested code correctly signed; independent signature and Gatekeeper checks; notarization accepted and ticket handling verified |
| Independent test | Tester other than package preparer verifies the exact downloaded candidate hash on a clean account/device |
| Release contents | Only approved compiled artifact, checksum, versioned notes, usage terms and notices |
| Approval | Owner approves the exact release files, destination and customer instructions before posting |

Apple distinguishes Developer ID distribution from Mac App Store signing. Direct Mac distribution should follow Apple's current signing guidance, and notarization is a separate automated check rather than App Review. Packaging a screen saver also needs validation in its actual host; a desktop-app success does not prove this extension is ready. See [distribution signing](https://developer.apple.com/documentation/xcode/creating-distribution-signed-code-for-the-mac) and [notarization](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution).

Use a supported notary workflow, inspect its result, and verify the final delivered container and any supported stapled ticket. Decide and test the signing/runtime requirements for the actual saver/package with current Apple documentation. A local ad-hoc signature is not distribution qualification.

Create any future GitHub release only from a clean documentation/distribution repository. Automatically generated source archives must contain only that public repository's approved documentation/data, never private application history. Keep the companion's release tag and change log separate from the paid app.
