# benchtop-riscv guest sources

This repository publishes corresponding source for the RV32IMA Linux guest used by
[benchtop-riscv](https://github.com/yasukei/benchtop-riscv). The source releases include
the exact upstream guest sources, licenses, patches, configurations and scripts
used to build OpenSBI, Linux and the BusyBox initramfs. Their build-tool download
pins are listed in the archive's README and SHA-256 manifest.

## Linux guest 2026.02.1-1

- [Download the complete corresponding source archive][archive].
- Size is 166,768,049 bytes.
- SHA-256 is `e4db8d8999d073829ca1274d25c77db4edb7b52854aefdf3d35f5055760248ae`.

The archive's README explains how to rebuild using the bundled guest sources and
fetch the pinned build tools from the official Buildroot mirror.
This checkout also provides the [build script](scripts/build-linux-rv32.sh) and
[build inputs](scripts/linux-rv32/) for rebuilding from the official Buildroot mirror.

```sh
./scripts/build-linux-rv32.sh /path/to/empty-output
```

The project scripts and configuration are covered by the [MIT license](LICENSE).
The guest components carry their own licenses. The archive provides their notices.

[archive]: https://github.com/yasukei/benchtop-riscv-guest-sources/releases/download/linux-rv32-2026.02.1-1/linux-rv32-2026.02.1-1-corr-src.tar.gz
