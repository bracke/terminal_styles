# Changelog

Notable changes to terminal_styles. Format follows [Keep a Changelog](https://keepachangelog.com/1.1.0/);
versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

`0.1.0-dev`, no tag: adash pins this crate **by path**, so the commit is the
version. A consumer's release records which commit it was verified against.

This file starts where it was written rather than reconstructing thirteen
commits; the history is in `git log`.

## [Unreleased]

### Added

- A destination-aware colour policy: what a style becomes depends on where it
  is going, so a program writing to a pipe and the same program writing to a
  terminal do not need two code paths.
- MIT, declared in the manifest and shipped as text beside it.

### Fixed

- Bytes are printed as they were read.
- The release checker's argument aggregates are qualified, which is what let it
  compile under the pinned GNAT rather than only under the one it was written
  on.

### Changed

- The build and the suite run on macOS and Windows as well as Linux, and the
  toolchain comes through Alire rather than from the runner's own packages.

## Releasing

No procedure yet.
