# NetEase Cloud Music 3.1.36 crash workaround for Wine/Proton

NetEase Cloud Music for Windows `3.1.36.205322` (32-bit) may create an interactive main window and then close a few seconds later under Wine/Proton.

A Proton log shows the application loading its bundled `winrt_utils.dll`, requesting WinRT media interfaces that Wine does not fully implement, receiving `E_NOINTERFACE`, and then crashing at `winrt_utils.dll+0x3156` with `0xc0000005` and `eax=0`.

Renaming `winrt_utils.dll` allows the client to start and remain running.

## Tested environment

- Arch Linux
- Hyprland / Wayland
- Linux `7.1.3-arch1-3`
- Steam Proton Hotfix `hotfix-20260710`
- NetEase Cloud Music `3.1.36.205322`, 32-bit

## Relevant failure sequence

1. `winrt_utils.dll` is loaded.
2. The application requests `Windows.Media.Playback.MediaPlayer`.
3. Wine returns `E_NOINTERFACE` for an unimplemented interface.
4. The application requests `Windows.Media.SystemMediaTransportControls`.
5. Wine again reports an unimplemented interface.
6. An access violation occurs at `winrt_utils.dll+0x3156`, with `eax=0`.

See [`logs/minimal-crash.log`](logs/minimal-crash.log).

The likely explanation is that the application does not safely handle unavailable WinRT media interfaces and later dereferences a null object. This is an inference from the log and the successful workaround, not a source-level proof.

## Manual workaround

Find the DLL in the Steam Proton prefix:

```bash
find ~/.local/share/Steam/steamapps/compatdata \
  -type f \
  -path '*/pfx/drive_c/Program Files (x86)/NetEase/CloudMusic/winrt_utils.dll' \
  -print
```

Rename it:

```bash
mv \
  "/path/to/CloudMusic/winrt_utils.dll" \
  "/path/to/CloudMusic/winrt_utils.dll.disabled"
```

Then launch the client again through Steam.

To restore it:

```bash
mv \
  "/path/to/CloudMusic/winrt_utils.dll.disabled" \
  "/path/to/CloudMusic/winrt_utils.dll"
```

## Automatic wrapper

Install the wrapper:

```bash
install -Dm755 scripts/netease-proton-wrapper \
  ~/.local/bin/netease-proton-wrapper
```

Set the Steam launch option to:

```bash
~/.local/bin/netease-proton-wrapper %command%
```

The wrapper uses `STEAM_COMPAT_DATA_PATH` when available and falls back to searching local Steam Proton prefixes.

## Expected functional impact

Disabling this DLL may remove Windows system media-session integration, including some `SystemMediaTransportControls` functionality, media overlays, or system-level media-key integration.

The workaround has been verified to prevent the startup crash. Other client features should be tested individually.

## Status

This is a compatibility workaround, not a Wine patch. A permanent fix likely requires either:

- Wine implementing the requested WinRT media interfaces; or
- NetEase Cloud Music safely degrading when those interfaces are unavailable.

## License

Documentation and scripts are released under the [MIT License](LICENSE). The log excerpt is included only for compatibility debugging.
