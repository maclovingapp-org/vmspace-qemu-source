# QEMU source for VMSpace

[VMSpace](https://macloving.app/apps/vmspace) includes QEMU as a separate program. QEMU is free software under the
GNU General Public License, version 2. This repository publishes the source code for the QEMU build in VMSpace.

Download the archive from [Releases](https://github.com/maclovingapp-org/vmspace-qemu-source/releases). Each release
matches one QEMU build. `11.1.4-r1` is QEMU 11.1.4, build 1. In VMSpace, Settings lists the licenses and the source
offer for the build you have.

An archive contains:

- the original source archives of QEMU and the libraries built into it (GLib, pixman, libslirp, zstd, dtc and others)
- the configure options, in `CONFIGURE.txt`
- the scripts that build it, in `build-scripts`

The upstream sources are unmodified. Each project keeps its own license, included in its source archive.

QEMU is a trademark of Fabrice Bellard. VMSpace and Macloving are not affiliated with the QEMU project.

Questions: [macloving.app/support](https://macloving.app/support)
