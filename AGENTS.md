# Agent guidance for `paseo-omp-roles`

Adds a role pill to the composer of each OMP (Oh My Pi) agent. The pill shows
the active omp role, and its popover lists every role in `modelRoles` of
`~/.omp/agent/config.yml`.

## Popover scroll

- The popover (`client/role-picker.tsx`) pins its header above the list. Only the
  role list scrolls, inside the host's bounded popover surface: 440 points tall
  on the desktop popover, 80% of the window height on the mobile bottom sheet.
- Use the host's documented pattern: a `flex: 1` + `minHeight: 0` root, then a
  `flex: 1` `ScrollView` from `@getpaseo/plugin/client/ui` with
  `keyboardShouldPersistTaps="handled"`. Do not add `maxHeight` to the
  `ScrollView` — the host bounds the surface itself.
- This plugin-owned scroll only works from Paseo 0.20.0 on, where the host
  hands popovers a bounded, non-scrolling canvas. On Paseo 0.13–0.19 the host
  already scrolls and pads popover content, so this version would double-scroll
  there. Keep `requirements.paseo` at `>=0.20.0` and `@getpaseo/plugin`
  pinned to `0.20.0` exactly; re-check the pin when raising the minimum again.
- There is no search, detail view, or Markdown rendering in this plugin. Do not
  import fixes for those from other plugins.

## Checks

```sh
npm ci
npm run typecheck
npm test
```

Install from a local clone with `paseo plugin add <dir>`, then run
`paseo plugin reload paseo-omp-roles` after each change.
