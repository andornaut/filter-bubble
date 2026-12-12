# Filter Bubble

[![Chrome Web Store](https://img.shields.io/chrome-web-store/v/cdfnpgngpkmlogkkeaafpdahppapgnoo)](https://chromewebstore.google.com/detail/filter-bubble/cdfnpgngpkmlogkkeaafpdahppapgnoo)
[![Firefox Add-ons](https://img.shields.io/amo/v/filter-bubble)](https://addons.mozilla.org/en-CA/firefox/addon/filter-bubble/)
[![Test](https://github.com/andornaut/filter-bubble/actions/workflows/test.yml/badge.svg?branch=main&event=push)](https://github.com/andornaut/filter-bubble/actions/workflows/test.yml)
[![Release](https://github.com/andornaut/filter-bubble/actions/workflows/release.yml/badge.svg)](https://github.com/andornaut/filter-bubble/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/MIT)

Filter Bubble is a Chrome and Firefox browser extension that hides web content matching topics you don't want to see.

- [Install for Chrome](https://chromewebstore.google.com/detail/filter-bubble/cdfnpgngpkmlogkkeaafpdahppapgnoo)
- [Install for Firefox](https://addons.mozilla.org/en-CA/firefox/addon/filter-bubble/)

[![Filter out topics](./resources/screenshots/screenshot-topics.png)](./resources/screenshots/screenshot-topics.png)

## How it works

1. Add the **topics** you want to hide.
1. For each website, add [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Selectors) targeting the content blocks or feed items that might contain those topics.
1. When a topic appears inside a targeted element, the element is hidden or removed.

A handful of websites are configured out of the box. Adding others means writing the selectors yourself and granting Filter Bubble access to them.

Topic phrases match as whole words, case-insensitively, and literally: punctuation is punctuation, not a pattern. All text inside a targeted element counts, including text hidden by CSS, except the contents of `<script>`, `<style>` and `<noscript>`.

Filtering marks elements in the page itself, so a website can see what was filtered, and from that infer which topics you filter.

| Feature       | What it does                                                                                       |
| ------------- | -------------------------------------------------------------------------------------------------- |
| Remove / hide | Per website: the block goes, or keeps its space                                                    |
| Highlight     | While the popup is open, matches stay on screen, highlighted                                       |
| Badge         | Counts the blocks filtered on the current tab                                                      |
| Off switch    | Pauses filtering in this browser, changing nothing you configured                                  |
| Sync          | Topics and websites sync between browsers signed into the same profile; the off switch stays local |
| Export/Import | Moves a configuration between browsers as a JSON file                                              |

[![Per-website selectors](./resources/screenshots/screenshot-websites.png)](./resources/screenshots/screenshot-websites.png)

## Developing

Install [Node](https://nodejs.org/en) (version in [`.nvmrc`](.nvmrc)), then:

```bash
npm install
npm start
```

Use `make check` for the complete automation gate with stock Node.js and ShellCheck
images. It does not build a project image.
It runs formatting, Markdown, lint, Jest, development and production builds, bundle size limits, extension validation, and packaging.

Optional `make build` runs the build checks and exports `dist/` and `web-ext-artifacts/`.
Other checks keep generated files in disposable scratch.

Native npm commands in [`package.json`](./package.json) run locally and do not
delegate to Make. Select the Node.js version in `.nvmrc` and install the lockfile
dependencies with `npm ci`.

```bash
make check
make build
npm test -- src/helpers.test.js
npm run lint
npm run build
npm run format
npm run test:watch
npm run watch
```

The pre-commit hook runs `npx lint-staged --concurrent false` with local Prettier
and ESLint. It automatically fixes staged files while preserving partial staging.

### Temporary dependency overrides

<!-- CLEANUP (added 2026-12-12): Remove the scoped glob overrides when the installed Jest and test-exclude releases select a patched glob natively. -->
<!-- WORKAROUND: https://github.com/advisories/GHSA-qxr8-q827-836c -->

The Jest reporters, configuration, runtime, and coverage tooling pin `glob` 14.0.9
while their declared ranges select older lines affected by [security advisories](https://github.com/advisories/GHSA-qxr8-q827-836c).
Remove these overrides when the installed upstream packages select a patched
version on their own. Regenerate the lockfile and run `npm ls glob --all` and
`make check` to verify the replacement.

<!-- CLEANUP (added 2026-12-12): Remove the scoped css-what override when the installed extension linter consumers select a patched css-what natively. -->
<!-- WORKAROUND: https://github.com/advisories/GHSA-9j36-46c5-8qff -->

The extension lint toolchain pins `css-what` 8.1.0 for `cheerio-select` and
`css-select` under `web-ext` to address [selector parser and serializer advisories](https://github.com/advisories/GHSA-9j36-46c5-8qff).
Remove the override when those consumers select a patched version on their own.
Check `npm ls css-what --all` and run `make check`, including extension lint and packaging.

### Android

`npm run start:android` runs the extension on a USB-connected device. See the [Extension Workshop guide](https://extensionworkshop.com/documentation/develop/developing-extensions-for-firefox-for-android/) for the full walkthrough:

1. Enable Android developer options and USB debugging, and turn on "Remote Debugging via USB" in Firefox for Android.
1. Install `adb`: `sudo apt install adb`
1. On Linux, grant USB access with a udev rule (replace `idVendor` with the value from `dmesg`):

   ```bash
   echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666", GROUP="plugdev"' \
     | sudo tee /etc/udev/rules.d/50-android-usb.rules
   ```

1. Connect the device, run `adb devices`, and authorize the computer when prompted.

### Publishing

Tagged releases (`vX.Y.Z`) build a packaged extension via [GitHub Actions](.github/workflows/release.yml):

1. Match `version` in [`package.json`](./package.json) and [`manifest.json`](./manifest.json).
1. Commit, then tag and push:

   ```bash
   git tag v0.x.x
   git push && git push --tags
   ```

Build locally with `npm run package`, then `npm run zip` from the tagged commit for the source archive Firefox review asks for (both output to `web-ext-artifacts/`). Store dashboards: [Chrome](https://chromewebstore.google.com/devconsole/), [Firefox](https://addons.mozilla.org/en-US/developers/addons).
