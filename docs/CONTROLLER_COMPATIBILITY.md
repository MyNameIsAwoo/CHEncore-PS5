# Controller compatibility

This page tracks physical PS5 results separately from code profiles and protocol-based expectations. **A profile in the source is not proof that a controller has been tested or will enumerate on every console/mode.** “Direct” means Encore reads the controller itself; it does not mean Sony officially certifies the device.

Last reviewed: 2026-11-21 · Source/catalog snapshot: v1.5.2

## Confirmed working

| Controller and mode | Connection | Evidence | Status |
| --- | --- | --- | --- |
| PDP Riffmaster, PS5 mode (0e6f:0249) | Direct PS5 controller path | Project-owner test on PS5 Pro, firmware 11.00: 64-byte input reports received; Options, frets and strum navigated menus. | **Owner tested** |
| Wii Les Paul with RetroCultMods Revival Kit | USB adapter, PS3 Guitar Hero-style mode | A user reported it working in the [Beta 1.0.1 Reddit release thread](https://www.reddit.com/r/PS5_Jailbreak/comments/1y05a38/release_clone_hero_encore_beta_101_for_ps5_ingame/); the owner confirmed this is the same adapter type. The report does not identify adapter firmware or provide a log. | **User reported** |

These entries describe the tested configuration only. Other firmware modes or similar-looking devices may report differently.

## Profiles included; physical PS5 test still needed

Encore includes report mappings for the following documented device modes. They are expected to work when the device appears through a supported direct USB/HID or PS5 controller path and its reports match the profile. Bluetooth pairing, vendor-specific receivers and alternate firmware modes can need a separate transport or remapping.

| Device family / mode | Profile IDs or selectors | Notes |
| --- | --- | --- |
| PDP Riffmaster, PS4 mode | 0e6f:024a | Profile included; PS5 hardware test pending. |
| Mad Catz RB4 Stratocaster, PS4 mode | 0738:8261 | Experimental native special-port discovery. See the reported failure below. |
| PDP RB4 Jaguar, PS4 mode | 0e6f:0173 | Profile included; PS5 hardware test pending. |
| CRKD Gibson SG, wired/wireless PlayStation modes | 3651:1500, 3651:1600, 3651:5500, 3651:5600, 3958:5500 | Profile mappings included; physical PS5 tests pending. Xbox/XInput mode is a separate case. |
| Guitar Hero / Rock Band PS3 and Wii USB instruments | 12ba:0100, 12ba:0200, 12ba:0210, 1bad:0004, 1bad:0005, 1bad:3010, 1bad:3110 | Includes PS3 GH five-fret guitar and several Rock Band guitar/drum reports. 12ba:0100 is also the profile used by the RCM PS3-GH-style mode. Physical results vary by adapter/output mode. |
| Santroller / RetroCultMods HID modes | 1209:2882, selectors 0300, 0400, 0500, 0600 | Selectors identify GH guitar, RB guitar, GH five-lane drums and RB Pro Drums layouts. Console-emulation modes use the emulated device profile instead. |
| Guitar Hero World Tour PC receiver | 1430:474c | Profile included; receiver and guitar need physical validation. |
| Guitar Hero Live USB dongles | 1430:07bb, 12ba:074b | Six-fret device mappings included; physical PS5 test pending. |
| Xbox 360 wired instruments | 1430:4748, 1bad:0002, 1bad:0003, 1bad:0130 | USB transport and mappings are implemented; no physical receiver/controller test has been completed. |
| Xbox 360 wireless receivers | 045e:0719, 045e:0291, 045e:02a9 | Multi-channel receiver path is implemented; hardware and paired instruments remain untested. |

Unlisted standard USB HID rhythm controllers may be configurable with the in-game remapper if PS5 exposes their reports to the title. That is a possibility, not a compatibility guarantee. USB MIDI drum kits are tracked separately as experimental; physical MIDI kits have not been validated.

## Reported not working / needs retest

| Controller and setup | Result | Current status |
| --- | --- | --- |
| Mad Catz PS4 RB4 Stratocaster paired by Bluetooth to PS5, Beta 1.0.1 | Tester said the console detected connection changes, but Start and gameplay buttons produced no input. | A later build revised discovery, but there is no confirming hardware retest yet. Do not treat this as working. Please attach userdata/logs/encore-test.log and name the guitar's manufacturer/mode if retesting. |

This is one report for that specific setup, not a claim that all RB4 guitars fail.

## Mentioned, but not confirmed

| Controller / mode | What is known |
| --- | --- |
| CRKD guitar in Xbox/XInput mode | A prior Reddit discussion mentioned this combination, but the current profile catalog contains PlayStation-mode CRKD profiles only. The Xbox/GIP/XInput transport is not established for this mode. Treat it as unsupported/unverified unless the device presents a supported USB HID or PS5 controller interface. |
| Xbox 360 receiver and instruments | The transport and mappings are in the code, but neither the owner nor a tester has verified a physical receiver/controller setup. |

## Add or update a report

1. Search this page for the manufacturer, model, adapter and mode before opening a report.
2. If the exact model/configuration is already listed, update that entry with another result. Do not create a second row for the same setup. Add a separate row only for a genuinely different model, connection path or firmware mode.
3. Use [Report controller compatibility](https://github.com/MyNameIsAwoo/CHEncore-PS5/issues/new?template=controller_compatibility.yml). Include the controller/adapter model, wired/Bluetooth/receiver connection, console and firmware, Encore version, controller mode, instrument, and which buttons were checked.
4. Mark the evidence accurately: **owner tested**, **user reported**, **profile included / untested**, or **reported failure / needs retest**. A log or reproducible test is helpful; never include songs, credentials, keys or firmware dumps.

A report changes the status only for the configuration actually tested. Confirmed and unconfirmed reports stay visibly separate.

## Implementation references

- [Automatic controller catalog and transport notes](controller-catalog.md)
- [RB4 Bluetooth and RetroCultMods input notes](rb4-bluetooth-and-rcm.md)
- [Drum menu navigation and input isolation](drum-menu-navigation.md)
- [Bug report diagnostics](beta-diagnostics.md)
