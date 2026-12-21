# steam-monitoring

Offset TOML files for `OpenSteamTool.dll` (byte patterns and IPC specs), keyed by the SHA-256 of Steam's DLLs.

## Layout

- Branch `pattern`
  - `steamclient/<sha256>.toml`
  - `steamui/<sha256>.toml`
- Branch `ipc`
  - `steamclient/<sha256>.toml`

The DLL fetches them from:

```
https://raw.githubusercontent.com/SLYZZ-U/steam-monitoring/{channel}/{component}/{sha256}.toml
```

(jsDelivr mirror: `https://cdn.jsdelivr.net/gh/SLYZZ-U/steam-monitoring@{channel}/{component}/{sha256}.toml`)

## Updating

To support a new Steam build, commit the new TOML on the matching branch (`pattern` or `ipc`) with the DLL SHA-256 as file name. No DLL release is needed.
