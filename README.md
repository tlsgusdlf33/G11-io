# Build runner — 가족살림 체크

This public repository contains only the GitHub Actions workflow that builds
the Android app. It contains no app source code, no signing keys, and no
passwords, and a guard step fails the build if any such file appears here.

The app source lives in the private repository `tlsgusdlf33/G11` and is
checked out at build time with the `G11_TOKEN` secret. Finished APK/AAB
files are sent back to the private repository's Releases; nothing is
published from this repository.

The only other files here are the public privacy policy (`privacy.html`),
`app-ads.txt`, and `app-config.json` (force-update check), served via
GitHub Pages for the store listing and AdMob verification. They contain
no app source or secrets.
