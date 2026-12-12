# BYTE

**Small hardware. Big memories.**

An experimental, low-cost, open-source handheld gaming system by **SyntaxError Interactive**.

BYTE aims to turn inexpensive and recycled electronics into a customizable retro gaming console. Instead of designing every component from scratch, the first prototype will explore reusing parts from an old SUP Game 400-in-1 and replacing its original processing hardware with an ESP32-S3.

> Development status: **Pre-alpha — research and hardware planning.** No working BYTE prototype or firmware release is available yet.

## Features (planned)

- Custom firmware: **ByteOS**.
- Lightweight, text-based game launcher.
- Retro game emulation and classic game ports.
- microSD storage for user-provided games and saves.
- Offline operation.
- Reusable hardware, documented modifications and accessible components.
- No accounts, subscriptions or mandatory internet connection.

## Target hardware

| Component | Planned specification |
| --- | --- |
| Processor | ESP32-S3 N16R8, dual-core, up to 240 MHz |
| Flash | 16 MB |
| PSRAM | 8 MB |
| Display | Reused SUP LCD, if compatible, or a replacement TFT |
| Controls | Reused SUP buttons and directional pad |
| Storage | microSD |
| Audio | Reused speaker, if compatible |
| Enclosure | Modified SUP Game 400-in-1 shell |
| Power | USB for initial testing; portable power to be evaluated later |

The final hardware configuration may change after testing. Display compatibility, internal dimensions and performance have not yet been verified.

## Target platforms

| Platform | Status |
| --- | --- |
| NES | Planned |
| Game Boy / Game Boy Color | Planned |
| Super Nintendo | Experimental target |
| Mega Drive / Genesis | Planned |
| DOOM (1993) | Planned native port |

These are development goals, not confirmed compatibility claims. Performance and game support will depend on the selected emulators, display and hardware configuration.

## Project structure (proposed)

```text
Byte/
├── firmware/       # ByteOS firmware
├── launcher/       # Text-based interface
├── drivers/        # Display, input, audio and storage
├── emulators/      # Emulator integrations and game ports
├── hardware/       # Hardware documentation
├── simulator/      # Desktop UI prototype
├── assets/         # Branding and fonts
├── docs/           # Build guides and technical notes
└── README.md
```

## Roadmap

- [x] Define the BYTE concept and project name.
- [x] Locate a potential donor console.
- [ ] Identify and evaluate the original SUP display.
- [ ] Acquire the ESP32-S3 N16R8.
- [ ] Prototype the ByteOS launcher.
- [ ] Test display, input and storage drivers.
- [ ] Integrate the first emulator.
- [ ] Test DOOM and SNES compatibility.
- [ ] Assemble and document BYTE-01.
- [ ] Publish the first reproducible release.

## Games and copyright

BYTE does not distribute commercial games, copyrighted ROMs, proprietary BIOS files or commercial game data.

Users must supply their own legally obtained game files. Third-party emulators, libraries and game engines remain subject to their respective licenses.

## Licensing

BYTE is intended to be an open-source project. The final software license will be selected after reviewing the licenses of the upstream components. Until a license is published, public access to this repository does not automatically grant permission to reuse or redistribute its original code.

## Contributing

Ideas, bug reports, documentation improvements and technical feedback are welcome through GitHub Issues.

---

**BYTE — Build. Reuse. Play.**

*An independent project by SyntaxError Interactive.*
