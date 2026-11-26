# scoop-bucket

[![Tests](https://github.com/gergodrazsdik/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/gergodrazsdik/scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/gergodrazsdik/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/gergodrazsdik/scoop-bucket/actions/workflows/excavator.yml)

A [Scoop](https://scoop.sh) bucket for gergodrazsdik's tools.

## Install

Add the bucket once, then install any app from it:

```powershell
scoop bucket add gergodrazsdik https://github.com/gergodrazsdik/scoop-bucket
scoop install gergodrazsdik/<app>
```

`scoop update <app>` upgrades an app, `scoop uninstall <app>` removes it.

## Apps

| App                                | Description                                                                         |
| ---------------------------------- | ----------------------------------------------------------------------------------- |
| [toastback](bucket/toastback.json) | Windows toast notifications for WSL and scripts, with callbacks and a `notify-send` |

Problems with an app itself go to that app's repository; problems with a manifest go to this repository's issues.

## Adding an app

1. Add `bucket/<app>.json`, 4-space indented as Scoop formats it (`bin/formatjson.ps1`), with `description`,
   `license`, `checkver` and `autoupdate`, so Excavator can keep it current. Keep the manifest's source in the app's
   repository if it has one, as toastback does (`packaging/scoop/toastback.json`).
2. Add it to the table above.
3. Open a pull request. Scoop's checks comment on it: format, description and license, hashes, checkver and
   autoupdate. Comment `/verify` to run them again after a fix (owner and collaborators only).
4. Before merging, install it from the branch: `scoop install <path-to>\bucket\<app>.json`.

## How it stays current

- **Excavator** (every 4 hours) runs each manifest's `checkver`, and for a new version rewrites the manifest through
  `autoupdate`, hashes included, and commits it to `master`.
- **CI** runs Scoop's manifest tests on every push and pull request.
- Every action is pinned to a full-length commit SHA, and the repository requires it.
