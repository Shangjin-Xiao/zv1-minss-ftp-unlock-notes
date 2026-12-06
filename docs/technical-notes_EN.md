# Technical Appendix: ISO AUTO Min. SS (Fingerprints and Verification)

This page provides checkable information only: file fingerprints, verification methods and the underlying reasoning. Anyone can verify their own camera's state read-only, without modifying anything. No write procedures or write parameters are included.

## 1. File fingerprint (SHA-256, firmware 2.01)

Enabling ISO AUTO Min. SS touches exactly one file:

| File | Before (stock) | After |
|---|---|---|
| viewUnified2.so | `6df626f5ea17970ddd48aeca52eeb924d119b22b8ed491ee643c907b033a840e` | `47cea9e2da31dfce7a2e0955f2dc8725df77f47f348829692f319659aea98d73` |

Change size: 13 bytes across 8 edit points. The modified file's dynamic dependencies and exported symbol set were compared against stock and are unchanged.

Note: the file finally written on this unit hashes to `6f7c719f8d3828c690843c326b564fbd33f8c95e4f624421f59f61989c54b82f`, because the same session also merged one FTP status-icon resource byte (1 byte) into it, which is unrelated to Min SS. For a Min SS-only change, the target hash is `47cea9e2…` from the table above.

**Min SS needs no donor libraries.** The feature itself (how the AE engine uses the shutter floor) already exists in the ZV-1 firmware; only the menu entry was hidden. The change only rewires the menu program's composition and value-list source — nothing is added. (The FTP feature in this same repository is a different story: it lacks its entire engine library set and needs 5 donors; that is ZAKE-Z's patch set's territory and is not covered by this appendix.)

## 2. Verification checklist (read-only operations only)

- "ISO AUTO Min. SS" appears in the exposure menu (page 7/12 on this unit), with the other five items on that page (exposure compensation, ISO, ND filter, metering mode, face-priority metering) intact.
- The value list has 26 entries: 5 relative steps (SLOWER/SLOW/STD/FAST/FASTER) plus fixed speeds from 1/32000 to 1/4.
- AE behaviour test: A mode + ISO AUTO, same scene and aperture, shoot one frame at each of two far-apart floor settings; playback info should show the shutter respecting the floor and ISO compensating in the opposite direction. Measured on this unit: floor 1/500 → 1/500, F1.8, ISO 400; floor 1/125 → 1/125, F1.8, ISO 125.

A visible menu entry alone does not count as verified — the AE engine must be shown to actually consume the new floor in real shots (the menu program and the AE engine are two separate layers; lighting up the entry does not prove the engine follows it).

## 3. Reasoning and boundaries

- **Why the factory firmware lacks this item**: sibling models share one menu-program composition dataset, and the ZV-1's product definition dropped this entry from the menu layout. Only the entry was dropped — the value-list source data and the AE-side consumption logic are fully present in the firmware.
- **Where the change lands**: the menu page's item-composition array and the value-list reference, both inside viewUnified2.so. The model selector is not involved (the byte it shares with the 5GHz unlock sits on a different branch; changing it does not enable Min SS).
- **WBI (warm-boot image)**: after this write a normal reboot sufficed, with no snapshot clearing (unlike the 5GHz session). Whether clearing is needed depends on what was changed — it is not a universal step.
- **Coexistence**: this unit had already been 5GHz-unlocked before the write; the 13 Min SS bytes overlap neither the 5GHz change nor the same session's FTP changes. All three coexist.
