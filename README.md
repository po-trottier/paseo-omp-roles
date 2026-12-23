# OMP Roles

A Paseo plugin that adds an omp role picker to the composer of each OMP (Oh My Pi) agent. See [OVERVIEW.md](OVERVIEW.md).

<img alt="The OMP role picker open in the Paseo desktop app" src="assets/role-picker-desktop.png" width="330">
<img alt="The OMP role picker open in Paseo on iOS" src="assets/role-picker-mobile.png" width="300">

## Install

Requires Paseo **0.20.0 or newer** (daemon and app). On Paseo 0.13–0.19 the host already scrolls popover content, so this version's plugin-owned scroll would double-scroll there.

```sh
paseo plugin add git:po-trottier/paseo-omp-roles
```

For development, install from a local clone with `paseo plugin add <dir>`, then run `paseo plugin reload paseo-omp-roles` after each change.

## Checks

```sh
npm ci
npm run typecheck
npm test
```
