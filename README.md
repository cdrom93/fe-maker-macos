# FE Maker for macOS: builds

[FE Maker](https://gitlab.com/cdrom93/fe-maker) is an easy editor for Fire Emblem: The Sacred Stones, built on the
fireemblem8u decomp. Its code lives on GitLab; this public repository only runs its macOS builds on GitHub's macOS
runners (Apple Silicon), as nobody on the team has a Mac yet.

- `Toolchain` workflow: builds FE Maker's macOS toolchain (`tools/build_toolchain_macos.sh` of FE Maker: GNU make,
  Arm GNU Toolchain, agbcc, the decomp's tools) and publishes it as a release `toolchain-macos-arm64-<version>`, with
  the sources of the GPL programs.

Nothing here contains a ROM or anything taken from the game.
