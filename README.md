# PS5 Payloads Mirror

This repository contains an automated mirror of useful payloads for the PlayStation 5.

## Available Payloads

<!-- PAYLOADS_START -->
| Payload | Version | Description | Last Updated | Source | Download |
| --- | --- | --- | --- | --- | --- |
| **LPZ Framegen** | `v1.3.6` | 30 to 60 FPS frame generation for PPSA38500 on jailbroken base PS5 | `2026-12-08` | [Source](https://github.com/Lilpez/LPZ-Framegen/releases) | [Download](https://github.com/srbraboo/ps5-payloads-mirror/releases/download/payloads-mirror/lpz-framegen_v1.3.6.elf) |
| **ps5-mvfg auto-baseps5** | `v0.8` | Frame generation for base PS5 - auto-launcher that arms mvfg at every game launch (requires Lossless.dll) | `2026-12-02` | [Source](https://github.com/Swordpdf/ps5-mvfg/releases) | [Download](https://github.com/srbraboo/ps5-payloads-mirror/releases/download/payloads-mirror/ps5-mvfg_v0.8.elf) |
| **ProsperoMgr** | `v1.2.1` | File manager, PKG installer, media library and autoloader for jailbroken PS5 | `2026-11-15` | [Source](https://github.com/notmaj0r/ProsperoMgr/releases) | [Download](https://github.com/srbraboo/ps5-payloads-mirror/releases/download/payloads-mirror/prosperomgr_v1.2.1.elf) |
<!-- PAYLOADS_END -->

## Support & Suggestions

If you have suggestions for a new payload to be added or if there's an important issue with some payload, please report them in the [Issues section](https://github.com/srbraboo/ps5-payloads-mirror/issues/new).

## Catalog schema & icons

`payloads.json` provides the legacy bare array format for compatibility with older tooling.
`payloads_v2.json` provides the newer catalog schema containing repository metadata (`name` and `icons_url: "icons.json"`).
Payloads reference an `icon_key`; `icons.json` maps those keys to base64 PNG,
JPEG or SVG data URIs under its `icons` object. Keys are content hashes, so
identical images share one entry. Images stay below 12,288 characters and remain
compatible with PS5 WebKit. `set_icon.py` and `add_payload.py` publish the image
data before saving the catalog reference. Updating payload releases preserves
these references. Payload Manager caches icon catalogs separately for seven days.
