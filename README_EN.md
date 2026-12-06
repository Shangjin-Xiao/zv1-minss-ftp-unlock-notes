中文版：[README.md](README.md) ｜ Evidence & method details (Chinese): [docs/evidence.md](docs/evidence.md) ｜ Min SS technical appendix (fingerprints/verification): [docs/technical-notes_EN.md](docs/technical-notes_EN.md)

# Sony ZV-1: Unlocking ISO AUTO Minimum Shutter Speed (Min SS) and FTP Transfer — Verified Notes

Verified on real hardware on 2026-12-06 on a China-market Sony ZV-1 running firmware 2.01. This repository contains documentation only.

## Results

Two features gated off by model configuration in the ZV-1 firmware were enabled and verified working on real hardware:

1. **ISO AUTO Minimum Shutter Speed (Min SS)**: The "ISO AUTO Min. SS" entry appears in the exposure menu with the full 26-item value list (up to 1/32000). It is not just a menu entry—real test shots in A mode + ISO AUTO on the same scene with different Min SS settings produced `1/500 F1.8 ISO 400` vs `1/125 F1.8 ISO 125`, confirming the shutter floor responds to the setting and ISO compensates accordingly.
2. **FTP transfer**: The FTP patch set comes from ZAKE-Z's already-public [sony-zv1-ftp-unlock](https://github.com/ZAKE-Z/sony-zv1-ftp-unlock); this note adds only two things: how to reuse just its patch data through an independent pipeline on a **camera already modified for 5GHz** (which its turnkey tool refuses), and the result upstream left untested — **RAW (ARW) transfers successfully**. Verified on hardware: the FTP menu, all 9 server profile slots, and the status-bar FTP icon light up, and over home Wi-Fi the camera connected to an FTP server on a phone and transferred both JPEG and RAW. Note that FTP is camera-push only: images must be selected on the camera (or sent automatically), with no phone-side browsing—this is how FTP works on factory FTP-enabled bodies as well.

No WBI warm-boot snapshot clearing was needed this time; both features became active after a normal reboot (unlike the earlier 5GHz unlock).

![FTP transferring DSC04315.ARW](images/ftp-transfer-raw.jpg)

![ISO AUTO Min. SS in the exposure menu](images/minss-menu.jpg)

## What Was Missing

- **Min SS**: The feature code is already complete in the firmware; only the menu wiring is missing. An offline-built candidate of the menu library reuses an unreferenced menu slot array and adds one relocation plus a count update, expanding the exposure page to 6 items: `Exposure Comp. / ISO / Min SS / ND / Metering / Face Priority`. All analysis and patching were done offline, with no experimental writes to the camera.
- **FTP**: Beyond the menu gate, the FTP engine library itself and several network dependencies are absent from the firmware. Five donor libraries from same-generation bodies were added, and four existing libraries received byte-level patches (menu entry, deferred initialization, icon, and input/DNS handling). The FTP patch set comes from ZAKE-Z's open-source project [sony-zv1-ftp-unlock](https://github.com/ZAKE-Z/sony-zv1-ftp-unlock). Because its turnkey tooling checks stock file hashes and refuses a camera already modified for 5GHz, only its patch data was used through an independent offline merge-and-verify pipeline; its deploy and restore scripts were not run.

## Method & Safety

- **Full backup first**: Dual-pass verified full-device backup on SD card before writing, archived separately.
- **In-place point writes only**: Only changed bytes are written, with an original-byte assertion before each write, read-back afterward, and a full-file SHA-256 check. Never overwrite a running shared library wholesale—on this platform (journal-less ext2 with live mmap mappings), whole-file replacement and unflushed power loss have both corrupted libraries before. Every modified file was `fsync`'d + `sync`'d, followed by remounting `/usr` read-only and a software reboot rather than a battery pull.
- **Space & dependencies**: The five donor libraries total ~0.6 MiB against ~9.8 MiB free in `/usr`; no SD-card symlink workarounds were used.
- **Symbol & patch isolation**: Pre-write checks confirmed that all four modified libraries keep identical `DT_NEEDED` entries and dynamic symbol sets to stock (no new cross-library dependencies). The Min SS bytes, FTP bytes, and the earlier 1-byte 5GHz patch do not overlap.

## Risks & Disclaimer

- **Trademarks**: This is an independent technical record; Sony, ZV-1 and related marks belong to their respective owners.
- **No verified recovery path**: Modifying system files can void warranty, cause data loss, or brick the camera. BootROM readout fails on this unit, so treat this as having no safety net. This is a single-unit record, not a guarantee for any other camera (including other ZV-1 units); you proceed entirely at your own risk, and the author accepts no liability for any damage or loss.
- **Firmware & profiles**: An official firmware update will overwrite these changes (same as the 5GHz unlock). FTP server host and credentials are stored encrypted—create profiles through the camera menu rather than raw-writing the settings area.

## Acknowledgements

- The research analysis and documentation for these notes were prepared with AI assistance; all on-device operations and verification were performed by the author.
- ZAKE-Z: FTP patch set and donor provenance research ([sony-zv1-ftp-unlock](https://github.com/ZAKE-Z/sony-zv1-ftp-unlock)).
- [dino2048](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock) and the ZV-E10 reverse-engineering community: model-gate and menu-wiring analysis methods built on their published work.

## License

This document is released under CC BY 4.0.
