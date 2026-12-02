# RV32 Linux guest corresponding source

This archive supplies the source for the benchtop-riscv RV32IMA Linux guest.
The images are distributed with the emulator and its fixtures.

- The original Buildroot release tarball includes the Buildroot license, build
  recipes, bundled patches and its Libtool modifications.
- `legal-info/` is Buildroot's legal-info output with source and license manifests,
  upstream tarballs, applied patches, patch order and the resolved Buildroot config.
- `downloads/` holds all the original Buildroot package downloads in their
  cache layout, including the built-from-source cross toolchain and host tools.
- `scripts/` holds the project build and verification scripts, container recipe,
  Buildroot defconfig, Linux and BusyBox config inputs, and initramfs overlay.
  The project scripts and overlay are under the accompanying MIT license.
- `configs/` holds the resolved Linux and BusyBox build configurations.
  `toolchain.txt` records the compiler, assembler toolchain and container packages.

From the extracted archive root, verify the contents and rebuild with Bash, Docker
and GNU coreutils.

```sh
sha256sum -c SHA256SUMS
./scripts/build-linux-rv32.sh ./rebuilt .
```

The script uses the cached sources and disables networking in the guest build
container. Container setup can pull the pinned Debian base image and fetch host
build dependencies from the pinned Debian snapshots in the Dockerfile. The build
writes the three gzip files, firmware memory footprint and a new corresponding
source archive into the output directory.
