# HB SiDi FPGA

A long-term hobby project from Honey Badger Universe LLC to bring our operating systems to the SiDi FPGA platform.

The intention is to implement or adapt compatible hardware cores, not simply run software emulators. The existing native operating systems remain independent projects.

## Targets

| Operating system | FPGA research direction |
| --- | --- |
| Mellivora OS | Compatible x86 core; verify instruction set and memory requirements |
| Pico/OS | RP-series processor and peripheral compatibility; evaluate a source-level port if exact hardware recreation is impractical |
| Gizmo OS | 65C02-compatible core and RP6502 hardware-services interface |
| [Neo/OS](https://github.com/James-HoneyBadger/Neo_OS) | 65C02-compatible core and Neo6502 hardware-services interface |

TesseraGrid and Iago Academy are intended as reference applications where feasible.

## Status

Research and planning only. No bitstream or operating system port has been built or tested. The exact SiDi board revision and memory configuration must be confirmed before selecting build targets.

See [the roadmap](docs/ROADMAP.md) for the proposed work.

## References

- [Official SiDi FPGA repository](https://github.com/ManuFerHi/SiDi-FPGA)
- [SiDi documentation](https://github.com/ManuFerHi/SiDi-FPGA/wiki)
- [MiST project](https://github.com/mist-devel/mist-board)

This is an independent project, not affiliated with the SiDi or MiST maintainers. Preserve upstream licenses and attribution. Licensing for original HDL will be selected before implementation.
