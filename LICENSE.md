# Licence requirements: plugin-platform-claude

## This repository's code

Everything in this repository is Liminal's own code, released under the **BSD Zero Clause License (0BSD)**. The full
text is in [LICENSE](LICENSE). You may use, copy, modify and distribute it for any purpose, with or without a fee, and
nothing is asked of you in return: no notice to keep, no credit to give, no conditions. It comes with no warranty.

The copyright holder (the Liminal authors, pcxmac-dev) may release *future* versions under a stricter licence if that is
ever needed. Every version already released stays 0BSD: a copy you have under 0BSD stays yours under 0BSD.
Contributions from outside are accepted only under 0BSD terms that keep that freedom: by offering one, you license it
under 0BSD, so it can go on with the code whatever licence a later version takes.

## Third-party parts in this repository

None. Every file here is Liminal's own. The plugin names the icon `claude`, which liminal-libs' icons.js draws; that drawing, and the maker's mark it stands for, are covered in liminal-libs' LICENSE.md. The names Claude and Anthropic are Anthropic's trademarks, used only to say what the plugin talks to.

## Dependencies (installed, not included)

None of these is in this repository: pip installs them when the plugin is installed. Versions marked "here" are the ones installed in Liminal's environment on 2026-12-03, where each licence was read from the package's metadata.

- **liminal-libs** (>=1.49.0): Liminal's own library (pcxmac-dev/liminal-libs), 0BSD under the same decision (D21). It brings its own dependencies and a few third-party files, listed in its own LICENSE.md. Among them is **certifi** (through requests), whose CA bundle is MPL-2.0: see below.

All of these are notice-only: installing and using them asks nothing of you. Whoever redistributes them (in
a frozen executable, an installer or an image) keeps their licence and notice files with them. None of the packages
this repository declares is copyleft. One package that comes in through liminal-libs is not purely notice-only:
**certifi** (MPL-2.0, a file-level copyleft). Unchanged, it only needs its notice kept; a changed copy of its files
would have to be offered under MPL-2.0.

Tests only (the `dev` extra, never part of the installed plugin): pytest (MIT, 9.2.0 here).

CI only: `.github/workflows/ci.yml` runs GitHub's `actions/checkout` and `actions/setup-python` on GitHub's runners. Nothing of them is in this repository or in the installed plugin.

## Software and services it drives

These are separate programs, images and services. The user installs them, or the user's own container engine
pulls them through the container plug-in the user picked, and the user accepts their terms. Liminal does not ship,
bundle, link or re-publish any of them, so their licences put no duty on Liminal or on anyone who copies this
repository. Duties such as a GPL source offer fall on whoever redistributes those programs or images.

- **Anthropic's Claude API** (api.anthropic.com), reached over HTTPS through liminal-libs, on the user's own API key. No Anthropic SDK or code is included or imported. Its use is governed by Anthropic's Commercial Terms of Service (https://www.anthropic.com/legal/commercial-terms, linked in `apis.py`) and usage policy, accepted by the key holder. Their current text was not read here: UNKNOWN (to check). What it means: no code licence applies; the terms bind the person whose key is used, so one key is not to be shared with other people or resold through Liminal.

Nothing of theirs is copied into this repository.

## Data terms

- Prices, rate limits and model names in the plugin's tables are facts copied from Anthropic's public pages. The weekly CI check (`tests/test_vendor_pages.py`, `LIMINAL_VENDOR_PAGES=1`, on a schedule only) reads those pages again by program. Whether the site's terms allow these automated reads: UNKNOWN (to check).
- What the API answers belongs to the exchange between the user and Anthropic, under the terms above. Liminal keeps no copy elsewhere.

Liminal's master licence summary: https://github.com/pcxmac-dev/liminal/blob/main/LICENSES.md
