# Quode Palette BT Audio

Receive Bluetooth audio from your phone on your Windows PC (A2DP sink), built with Rust + Tauri 2.
Uses the Windows `AudioPlaybackConnection` API (Windows 10 2004 / build 19041 or newer).

<p align="center">
  <img src="docs/Screenshot.png" alt="Quode Palette Screenshot" width="100%">
  <b>Screenshot I</b>
</p>

## Build the installer
Requirements on the build machine: Rust (MSVC toolchain + VS C++ Build Tools) and NSIS (`makensis`).

   ## Behaviour
- Single instance (a second launch shows "Quode Palette BT Audio is already running." and raises the first).
- Registers itself to start with Windows, hidden in the tray (`--tray`). A manual launch opens the window.
- Minimize and close both send the window to the tray; Quit is in the tray menu (and the power button in the title bar).
- Select a device, then right-click > Open Connection / Close Connection (or double-click, Enter, or the Connect button).
- Green dot = device is connected to this PC over Bluetooth. Highlighted row = audio connection open.
- "Auto-connect last device" re-opens your last device on launch and whenever it reconnects.


## Fonts

The font is under the SIL Open Font License.

## License

Released under the [PolyForm Noncommercial License 1.0.0](LICENSE). You are free to use, modify and share it for personal, educational and other noncommercial purposes. For commercial use, please get in touch.
[Email Us](mailto:hello@quodepalette.com)
