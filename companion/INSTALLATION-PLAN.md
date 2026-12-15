# Companion installation plan — not current installation instructions

No companion download is currently supplied by this showcase. Do not install an unsigned local build or disable macOS security protections. These steps describe what a future qualified release guide must confirm.

1. Verify that your Mac and macOS version appear in that release's tested compatibility table. Do not borrow the desktop app's requirements.
2. Obtain the separately published, signed and notarized package only from the owner-approved release link. Compare the downloaded file's checksum with the published checksum and verify the expected publisher.
3. Follow that release's tested installation flow. If a `.saver` bundle opens the system installation dialog on the qualified OS, use the verified per-user flow. If it requires a signed installer, follow its reviewed instructions instead. Neither flow is promised before qualification.
4. Open macOS System Settings and select the companion in Screen Saver using the labels for that tested OS. Preview it, choose another saver and switch back to confirm the selection behaves normally.
5. Test idle activation and exit on your own setup. Locked-session behavior must be explicitly qualified before it is advertised. Keep normal password and lock settings intact.
6. To remove it, select a different screen saver and follow the release's verified per-user removal guide. Back up any existing saver before installation; do not replace the owner's personal saver, write global preferences or delete unrelated files.

The final guide must name the exact artifact, installation location, tested UI labels, upgrade/collision behavior and removal steps. If macOS rejects the signature, stop and use official support; no Gatekeeper-bypass instructions will be provided.
