# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.1.3] - 2026-12-23

### Changed

- The Alpine overlay is updated to [4.1.4](https://github.com/bfren/docker-alpine/blob/v4.1.4/CHANGELOG.md). The saved
  environment is kept in `$BF_ETC/env.d`. `BF_ETC` is `/etc/bf` in the image, so nothing changes unless you set `BF_ETC`
  yourself. Its `tzdata` changes make no difference here, as Debian already includes `tzdata`.

## [6.1.2] - 2026-12-21

### Changed

- The Alpine overlay is updated to [4.1.2](https://github.com/bfren/docker-alpine/blob/v4.1.2/CHANGELOG.md).
- Nushell is updated to 0.118.0 (build [`261221`](https://github.com/bfren/nushell/releases/tag/v261221)). The `bf`
  module works as before, but your own Nushell scripts may need changes - see the
  [Nushell 0.118.0 release notes](https://www.nushell.sh/blog/2026-12-19-nushell_v0_118_0.html).

## [6.1.1] - 2026-12-16

### Changed

- The Alpine overlay is updated to [4.1.1](https://github.com/bfren/docker-alpine/blob/v4.1.1/CHANGELOG.md).

### Security

- BusyBox 1.38.0 is now bfren-bin build [261216](https://github.com/bfren/busybox/releases/tag/v261216), which fixes a
  use-after-free in `awk` (CVE-2026-38753).

## [6.1.0] - 2026-12-05

### Changed

- The Alpine overlay is updated to [4.1.0](https://github.com/bfren/docker-alpine/blob/v4.1.0/CHANGELOG.md).
- BusyBox 1.38.0 (was 1.37.0), from bfren-bin build [261205](https://github.com/bfren/busybox/releases/tag/v261205).
- figlet 2.2.5 and Nushell 0.117.0 are rebuilt (bfren-bin builds
  [261205](https://github.com/bfren/figlet/releases/tag/v261205) and
  [261205](https://github.com/bfren/nushell/releases/tag/v261205)). Their versions are unchanged.

## [6.0.5] - 2026-12-03

### Changed

- The Alpine overlay is updated to [4.0.5](https://github.com/bfren/docker-alpine/blob/v4.0.5/CHANGELOG.md).
  As in the Alpine image, packages are now upgraded before BusyBox is installed rather than during `bf-install`. The
  installed packages are the same - unlike the Alpine image, this image was not affected by the BusyBox problem fixed
  in Alpine 4.0.5.

## [6.0.4] - 2026-12-03

### Changed

- The Alpine overlay is updated to [4.0.4](https://github.com/bfren/docker-alpine/blob/v4.0.4/CHANGELOG.md) (from
  4.0.2). This image keeps its own `apt`-based `bf pkg`, so Alpine's new `bf pkg install --fallback-revision` and
  `bf pkg installed` are not available here.

## [6.0.3] - 2026-11-25

### Changed

- Debian 13 is updated to 13.8, so the `debian13` and `trixie` tags move to it and it is published as `debian13.8`.
  Debian 12 stays on 12.15.
- BusyBox, figlet and Nushell are rebuilt (build `261125`) on Alpine 3.24.4. Their versions are unchanged -
  [BusyBox 1.37.0](https://github.com/bfren/busybox/releases/tag/v261125),
  [figlet 2.2.5](https://github.com/bfren/figlet/releases/tag/v261125) and
  [Nushell 0.117.0](https://github.com/bfren/nushell/releases/tag/v261125).

### Fixed

- README: the Quickstart is now numbered steps, and says that `bf-install` deletes the installation script after running
  it.
- README: the `docker run` example now uses the Quay.io image, like the rest of the examples.

## [6.0.2] - 2026-11-10

### Changed

- Nushell is updated to 0.117.0 (build [`261110.2`](https://github.com/bfren/nushell/releases/tag/v261110.2)). The
  `bf` module works as before, but your own Nushell scripts may need changes - see the
  [Nushell 0.117.0 release notes](https://www.nushell.sh/blog/2026-11-09-nushell_v0_117_0.html).
- The bfren platform overlay is updated to `bfren/alpine` 4.0.2 - see the
  [Alpine changelog](https://github.com/bfren/docker-alpine/blob/main/CHANGELOG.md).

## [6.0.1] - 2026-11-06

### Changed

- BusyBox, figlet and Nushell are rebuilt (build `261106.3`) on Alpine 3.24.4. Their versions are unchanged
  (BusyBox 1.37.0, figlet 2.2.5, Nushell 0.116.1), and so are BusyBox's applets and Alpine patches.
- The bfren platform overlay is updated to `bfren/alpine` 4.0.1, which makes no changes to the overlay - see the
  [Alpine changelog](https://github.com/bfren/docker-alpine/blob/main/CHANGELOG.md).

## [6.0.0] - 2026-11-05

### Changed

- **Breaking:** the bfren platform overlay is updated to `bfren/alpine` 4.0.0 - see the
  [Alpine changelog](https://github.com/bfren/docker-alpine/blob/main/CHANGELOG.md). This includes a security fix:
  the environment store `/etc/bf/env.d` is no longer writable by every user, so `bf env set` must now run as root.
- The install stage now uses `quay.io/bfren-bin/debian` instead of `debian` from Docker Hub.
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.
- `bf clean` comes from the Alpine overlay instead of a Debian copy - its default cache directories (the apt lists and
  man pages) are now `bf pkg caches`.
- BusyBox applets are installed as symlinks instead of hard links, so they cannot be split from `/bin/busybox` when
  layers are copied or cached.

[6.1.3]: https://github.com/bfren/docker-debian/compare/v6.1.2...v6.1.3
[6.1.2]: https://github.com/bfren/docker-debian/compare/v6.1.1...v6.1.2
[6.1.1]: https://github.com/bfren/docker-debian/compare/v6.1.0...v6.1.1
[6.1.0]: https://github.com/bfren/docker-debian/compare/v6.0.5...v6.1.0
[6.0.5]: https://github.com/bfren/docker-debian/compare/v6.0.4...v6.0.5
[6.0.4]: https://github.com/bfren/docker-debian/compare/v6.0.3...v6.0.4
[6.0.3]: https://github.com/bfren/docker-debian/compare/v6.0.2...v6.0.3
[6.0.2]: https://github.com/bfren/docker-debian/compare/v6.0.1...v6.0.2
[6.0.1]: https://github.com/bfren/docker-debian/compare/v6.0.0...v6.0.1
[6.0.0]: https://github.com/bfren/docker-debian/compare/v5.4.3...v6.0.0
