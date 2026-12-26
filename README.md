# Fission

Fission is a native macOS web browser built with SwiftUI and WKWebView, focused on clean multi-profile session isolation, fast tab management, and split-view browsing.

> **Status:** Public beta preview (`v0.4.3`). Source code is planned to be open-sourced in a future release.

## Download

Download the latest macOS preview build from the [Releases](https://github.com/EricoEC/Fission/releases) page:

- **macOS (`Fission-macOS.zip`)**: `v0.4.3 (7)` — unzip and move `Fission.app` to `/Applications` (or any local folder outside synced Desktop/iCloud folders).
- **Bundle ID**: `com.Erico.Fission`
- **Requirements**: macOS 11.0+ (persistent per-profile `WKWebsiteDataStore` isolation requires macOS 14.0+).

## Features

- **Isolated Browsing Profiles**: Each profile uses its own dedicated WebKit website data store (`WKWebsiteDataStore`), keeping cookies, `localStorage`, IndexedDB, cache, and sessions completely separate.
- **Native Tab & Window Management**: Multi-window support, draggable tabs, tear-off tab to new window, drag-to-split pane layouts, command palette (`⌘K`), bookmarks, history, downloads, and find-in-page.
- **Per-Profile Configuration**: Custom profile names, colors, icons, groups, User-Agent presets, and selective cache/site-data clearing.
- **Web Authentication (WebAuthn) & Passkeys**: Built using Apple's WebKit engine and `AuthenticationServices` (`ASAuthorizationWebBrowserPublicKeyCredentialManager`), designed to support signing in with existing passkeys and saving new passkeys in **iCloud Keychain** once the macOS browser public key credential entitlement (`com.apple.developer.web-browser.public-key-credential`) is provisioned.

## Roadmap

- Complete iCloud Keychain passkey integration on macOS via `com.apple.developer.web-browser.public-key-credential`
- Mac App Store / TestFlight distribution
- Open-source release

## License

All rights reserved during the preview period.
