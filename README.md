# benchtop-riscv guest sources

This repository publishes corresponding source for the RV32IMA Linux guest used by
[benchtop-riscv](https://github.com/yasukei/benchtop-riscv). The source releases include
the exact upstream guest sources, licenses, patches, configurations and scripts
used to build OpenSBI, Linux and the BusyBox initramfs. Their build-tool download
pins are listed in the archive's README and SHA-256 manifest.

## Linux guest 2026.02.1-2

This archive corresponds to the tickless-idle kernel built for
[benchtop-riscv issue #124][issue-124]. The OpenSBI firmware and BusyBox
initramfs are shared with 2026.02.1-1.

- [Download the complete corresponding source archive][archive-2].
- Size is 166,769,539 bytes.
- SHA-256 is `a16dc8aff1c9d15983f22320ceaa0220d9276e54347b37f1927a384530f7d0fc`.
- The corresponding `Image.gz` SHA-256 is `f34460cb7fb68427ee2a6a4d8544905ca245fdce119e2e3c7b587294b3af8fed`.

## Linux guest 2026.02.1-1

This archive corresponds to the [benchtop-riscv v0.3.0 Linux images][images-1],
which use the periodic kernel timer tick.

- [Download the complete corresponding source archive][archive-1].
- Size is 166,768,049 bytes.
- SHA-256 is `e4db8d8999d073829ca1274d25c77db4edb7b52854aefdf3d35f5055760248ae`.

The archive's README explains how to rebuild using the bundled guest sources and
fetch the pinned build tools from the official Buildroot mirror.
The [build script](scripts/build-linux-rv32.sh) and [build inputs](scripts/linux-rv32/)
on `main` rebuild 2026.02.1-2 from the official Buildroot mirror. The tagged checkout
for 2026.02.1-1 rebuilds the earlier images.

```sh
./scripts/build-linux-rv32.sh /path/to/empty-output
```

The project scripts and configuration are covered by the [MIT license](LICENSE).
The guest components carry their own licenses. The archive provides their notices.

[archive-1]: https://github.com/yasukei/benchtop-riscv-guest-sources/releases/download/linux-rv32-2026.02.1-1/linux-rv32-2026.02.1-1-corr-src.tar.gz
[archive-2]: https://github.com/yasukei/benchtop-riscv-guest-sources/releases/download/linux-rv32-2026.02.1-2/linux-rv32-2026.02.1-2-corr-src.tar.gz
[images-1]: https://github.com/yasukei/benchtop-riscv/tree/v0.3.0/tests/fixtures/linux-rv32
[issue-124]: https://github.com/yasukei/benchtop-riscv/issues/124
