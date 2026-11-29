# ميزانيتي — Android (TWA)

Thin Trusted Web Activity (TWA) wrapper around the ميزانيتي PWA, built
with [Bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap).
The web app is the single source of truth — this wraps it in a native
shell; it doesn't reimplement anything.

## What's committed vs. generated

Only `twa-manifest.json` is committed. Everything else — the Gradle
project (`app/`, `gradlew`, `build.gradle`), `manifest-checksum.txt` and
`android.keystore` — is regenerated fresh by `bubblewrap build` on every
run and is gitignored. Don't hand-edit the generated project; edit
`twa-manifest.json` and rebuild instead.

## How the APK is built

`.github/workflows/build-apk.yml` runs on every push to
`android/twa-manifest.json` (and manually via workflow_dispatch). It:

1. Installs JDK 17, Node 20 and the Android SDK (API 36).
2. Generates a fresh throwaway signing keystore inside the runner.
3. Runs `bubblewrap update` then `bubblewrap build` from
   `android/twa-manifest.json`.
4. Uploads `mizaniyati-v1.0.0.apk` as a workflow artifact and attaches it
   to the `apk-v1.0.0` GitHub Release.

## Signing

There is no stable release key yet. Each build signs with a new throwaway
key, so installing a newer APK over an older one will fail with a
signature mismatch — uninstall the old APK first. If a stable Play Store
key is ever created, store the keystore + passwords as GitHub Actions
secrets and decode them in the workflow instead of generating a keystore.

## Full-screen TWA vs. Custom Tab

A true full-screen TWA (no address bar) needs Digital Asset Links
verification: a `.well-known/assetlinks.json` on the site listing the
signing key's SHA-256 fingerprint. With a throwaway key per build there
is no stable fingerprint, so this first APK opens the PWA in a Chrome
Custom Tab (the address bar may show). The app still installs, launches
from its own icon, and works offline the same way. Once a stable key
exists, add its fingerprint to `assetlinks.json` to get the full-screen
TWA.
