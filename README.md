# ASIAIR Station

A Windows app for the ASIAIR astrophotos that are backed up to my home server (picloud): tonight's sky, targets, a photo gallery, starting a backup, and a red night mode.

![Normal view](docs/normal.png)

![Red mode](docs/voros.png)

## Updates

At startup and every six hours the app checks the latest GitHub release. If there is a newer one, an "Update to" button appears: it downloads the new version, verifies it, replaces itself and restarts. You can also check by hand in the bottom-right corner.

New release: run `./kiadas.sh X.Y.Z` from the `main` branch. The release asset must be named `AsiairAllomas.exe`.

## Build

```
dotnet publish src/AsiairAllomas -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -p:DebugType=none -o publish
```

## Connection

HTTPS to `asiair.park.lan`, with the server's LAN address and then its Tailscale address as fallbacks. It only trusts the built-in `park-ca.crt` root certificate. The password is protected with DPAPI in `%APPDATA%\AsiairAllomas\beallitas.json`.

## Keys

- F5: refresh
- Ctrl+R: red mode
- Gallery: arrow keys and Enter

The user interface is in Hungarian.
