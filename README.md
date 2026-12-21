# GenPresence OS: downloads

Installers for GenPresence OS, a private, local-first workspace for brand, marketing and sales. It runs on your own computer and you bring your own AI key. This repository holds downloads only, no source code.

**Latest:** see [Releases](https://github.com/Gateway-Digital/genpresence-os-releases/releases).

## Install on a Mac (Apple Silicon)
1. Download the `.dmg` from the latest release and drag **GenPresence OS** into Applications.
2. The builds aren't signed yet, so macOS blocks the first launch. Run this once in Terminal:
   ```sh
   xattr -dr com.apple.quarantine "/Applications/GenPresence OS.app"
   ```
3. Open the app, then add your OpenRouter key in Settings (and a Firecrawl key if you want the website import).

## Download from the command line
```sh
gh release download --repo Gateway-Digital/genpresence-os-releases --pattern "*.dmg"
```

## Check your download
```sh
shasum -a 256 -c SHA256SUMS.txt
```

All builds are pre-release and unsigned, for testing only.
