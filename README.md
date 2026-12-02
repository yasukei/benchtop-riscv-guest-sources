# benchtop-riscv guest sources

This repository publishes corresponding source for the RV32IMA Linux guest used by
[benchtop-riscv](https://github.com/yasukei/benchtop-riscv). The source releases include
the exact upstream tarballs, licenses, patches, configurations and scripts used to
build OpenSBI, Linux and the BusyBox initramfs.

## Linux guest 2026.02.1-1

- [Download the complete corresponding source archive][archive].
- Size is 322,975,158 bytes.
- SHA-256 is `c0d8012e4507b774d3fe9d6cfaad52e98716f613c106957929ff2ba9defe42b5`.

The archive's README explains how to rebuild using its packaged source downloads.
This checkout also provides the [build script](scripts/build-linux-rv32.sh) and
[build inputs](scripts/linux-rv32/) for rebuilding from the official Buildroot mirror.

```sh
./scripts/build-linux-rv32.sh /path/to/empty-output
```

The project scripts and configuration are covered by the [MIT license](LICENSE).
The guest components carry their own licenses. The archive provides their notices.

[archive]: https://github.com/yasukei/benchtop-riscv-guest-sources/releases/download/linux-rv32-2026.02.1-1/linux-rv32-2026.02.1-1-corr-src.tar.gz
