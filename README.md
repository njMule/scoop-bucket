# njMule Scoop bucket

[![Tests](https://github.com/njMule/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/njMule/scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/njMule/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/njMule/scoop-bucket/actions/workflows/excavator.yml)

Official [Scoop](https://scoop.sh) bucket for [njMule](https://njmule.github.io/njMule/), a modern open-source client for the eD2K and Kad file-sharing networks, compatible with eMule.

## Install

```powershell
scoop bucket add njmule https://github.com/njMule/scoop-bucket
scoop install njmule/njmule
```

## Update

```powershell
scoop update njmule
```

## Uninstall

```powershell
scoop uninstall njmule
```

Your njMule profile stays in `%APPDATA%\njMule` and is preserved across upgrades and uninstalls.
