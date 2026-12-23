# steam-monitoring

Offset TOML files for `OpenSteamTool.dll` (byte patterns and IPC specs), keyed by the SHA-256 of Steam's DLLs.

## Supported versions

```
Steam client      : 1797911173
steamclient64.dll : 86733271337f4da121be79dbf1112373ffe1dc96484e4f5d8882f4bdafe0a8b1
steamui.dll       : 8f56c8bc2de00ebc5768a3eedc3220a762f80a492d27a485f58e1379fb3c9145
```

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
