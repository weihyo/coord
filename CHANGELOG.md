# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

## [0.3.4] - 2026-12-14

### Improvements

- Start in the Projects sidebar when visible and keep focus there while previewing projects. Use → or Enter to advance, ← or Esc to go back, and `q` to quit. Scrolling no longer moves keyboard focus.
- Remember the selected session and scroll position for each project and the All overview, separately for Active and History.

## [0.3.3] - 2026-12-14

### Notable changes

- Use `packslip:github.com/weihyo/coord` for mise and `weihyo/tap/coord` for Homebrew after the repository move.

### Improvements

- Hide project numbers in the dashboard sidebar to leave more room for names. The `0`–`9` shortcuts still work.

## [0.3.2] - 2026-12-05

### Bug fixes

- Stable releases now report a Homebrew publishing failure when the tap deploy key is missing.

## [0.3.1] - 2026-12-05

### Bug fixes

- Homebrew publishing creates the formula on its first configured run and no longer downgrades it when an older release is retried.
