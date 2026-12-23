# Changelog

Notable changes to `paseo-omp-roles`. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the version numbers
follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] — Unreleased

### Changed

- **The role picker popover now scrolls.** The header stays pinned above the list,
  and only the role list scrolls inside the host's bounded popover surface —
  440 points tall on the desktop popover, 80% of the window height on the mobile
  bottom sheet.
- **Raises the minimum Paseo version to 0.20.0.** The popover's scrolling fix needs
  plugin-owned scroll: the host only hands the plugin a bounded, non-scrolling
  canvas from 0.20.0 on. On Paseo 0.13–0.19 the host already scrolls popover
  content, so this version would double-scroll there. `@getpaseo/plugin` is pinned
  to 0.20.0 exactly.
