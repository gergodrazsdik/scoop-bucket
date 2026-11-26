# scoop-bucket

[![Tests](https://github.com/gergodrazsdik/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/gergodrazsdik/scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/gergodrazsdik/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/gergodrazsdik/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [toastback](https://github.com/gergodrazsdik/toastback): Windows toast
notifications for WSL and scripts, with buttons that run commands, progress bars and a drop-in `notify-send`.

## Install

```powershell
scoop bucket add gergodrazsdik https://github.com/gergodrazsdik/scoop-bucket
scoop install gergodrazsdik/toastback
```

`scoop update toastback` upgrades it and keeps your settings; `scoop uninstall toastback` removes it
(`--purge` also deletes its logs and pending notifications). How the package works is in toastback's
[ADR 0020](https://github.com/gergodrazsdik/toastback/blob/main/docs/adr/0020-scoop.md).

## Apps

| App                                | Description                                     |
| ---------------------------------- | ----------------------------------------------- |
| [toastback](bucket/toastback.json) | Windows toast notifications for WSL and scripts |

## Updates

The Excavator workflow checks for new releases every 4 hours and commits the new version and hash itself. The
manifest's template lives in toastback's repository (`packaging/scoop/toastback.json`); change it there first, then
here.

Problems with toastback itself go to its [issues](https://github.com/gergodrazsdik/toastback/issues).
