# FE Maker for macOS: builds

[FE Maker](https://gitlab.com/cdrom93/fe-maker) is an easy editor for Fire Emblem: The Sacred Stones, built on the
fireemblem8u decomp. Its code lives on GitLab; this public repository only runs its macOS builds on GitHub's macOS
runners (Apple Silicon and Intel), as nobody on the team has a Mac yet.

- `Toolchain` workflow: builds FE Maker's macOS toolchain (`tools/build_toolchain_macos.sh` of FE Maker: GNU make,
  Arm GNU Toolchain, agbcc, the decomp's tools) and publishes it as releases `toolchain-macos-arm64-<version>` (Apple Silicon) and `toolchain-macos-x64-<version>` (Intel), with
  the sources of the GPL programs.
- `Package` workflow: builds FE Maker.app (`tools/make_macos_package.py`), tries it without the game
  (`tools/try_macos_package.py`) and, for a release, publishes it as `v<version>` here; FE Maker's GitLab release
  links to it.

Nothing here contains a ROM or anything taken from the game.
