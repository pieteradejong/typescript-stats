# Changelog

All notable changes to this project are documented here, in
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) shape.

## [Unreleased]

### Changed

- CI runs `./test.sh` (type check and compile) instead of an ESLint job (D108); dependencies are
  pinned exactly.
- `test.sh` runs on the verbose runner (dotfiles D111): preamble, [n/N] steps, last output lines, state emoji; `-v` streams (default under CI), `-q`, `--list`, `<step>`, `NO_EMOJI=1`.

### Fixed

- CI is green again (red since 2026-10-22: the ESLint job read an `.eslintrc.js` that never existed).
