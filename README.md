# HB Odyssey

<!-- hbu-portfolio-badges -->
[![Host Checks](https://github.com/James-HoneyBadger/HB_Odyssey/actions/workflows/host-checks.yml/badge.svg?branch=main)](https://github.com/James-HoneyBadger/HB_Odyssey/actions/workflows/host-checks.yml) [![License](https://img.shields.io/github/license/James-HoneyBadger/HB_Odyssey)](https://github.com/James-HoneyBadger/HB_Odyssey/blob/main/LICENSE)
<!-- /hbu-portfolio-badges -->

[Project Wiki](https://github.com/James-HoneyBadger/HB_Odyssey/wiki)

*The journey continues.*

Odyssey is James Temple's experimental HP 620LX emulator environment, built around [SH3-Emu](https://github.com/Gadgetoid/sh3-emu) at a verified source pin. The aim is to preserve and explore the Windows CE-era palmtop without requiring the original hardware for every session.

## Demonstrated so far

On December 11, 2026, a ROM acquired from the owner's physical HP 620LX booted through the Windows CE setup wizard to the desktop on an Apple silicon Mac.

![Windows CE desktop running in SH3-Emu](docs/images/first-windows-ce-desktop.png)

Attaching virtual Ethernet also allowed Pocket Internet Explorer to load Google and FrogFind's news page that day.

![Pocket Internet Explorer displaying FrogFind news on December 11, 2026](docs/images/first-internet-news.png)

These are specific historical demonstrations, not general claims of compatibility or safe modern Internet access. NetBSD boot in the emulator, Windows/Linux host qualification, application/peripheral coverage and independently reproduced physical extractor qualification remain open.

## Getting started

- [Setup, ROM validation and launching](emulator/README.md)
- [ROM policy — bring your own](ROM_POLICY.md)
- [Experimental physical extractor](tools/romdump620/README.md)
- [Roadmap](docs/ROADMAP.md) · [Progress and evidence](PROGRESS.md) · [Provenance audit](docs/AUDIT.md)

Supply only a ROM you are legally entitled to use. No proprietary ROM, operating system, disk image or application is included. The launcher uses disposable copies of card images by default; their changes are discarded.

For development on the physical HP 620LX, including NetBSD, native Windows CE applications and storage, see [HB Wayfarer](https://github.com/James-HoneyBadger/HB_Wayfarer).

## License and third-party terms

Original Odyssey code, scripts, tests and project-authored documentation are available under the [MIT License](LICENSE), copyright (c) 2026 James Temple. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the [provenance audit](docs/AUDIT.md) for retained upstream terms and exclusions. Proprietary firmware, guest images, third-party software and demonstration screenshots are not licensed by the project.

Maintained by James Temple as a personal project; existing copyright and third-party license notices remain in effect.
