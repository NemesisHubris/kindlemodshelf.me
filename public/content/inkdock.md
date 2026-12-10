# InkDock

> Turn a jailbroken Kindle into an always-on e-ink dashboard for a Windows PC or Mac. Your computer renders the views; the Kindle displays them over USB or, optionally, Tailscale.

## What It Does

InkDock can display performance statistics, weather, music, calendar items, reminders, Canvas assignments, live bus information, a screen mirror, and a Claude Code view where you can tap Allow or Deny on permission requests (Codex tasks appear in the same view). Available views depend on your computer and the services you configure. An optional desktop control panel lets you preview and arrange views, and an on-Kindle Control Center (swipe down from the top) handles brightness, reconnecting, and switching between a PC and a Mac if you use both.

Images are rendered off-device and sent to the Kindle, where a small shell scriptlet downloads and paints the image with the built-in display tool. InkDock supports both tethered and wireless operation, so the Kindle does not need a persistent Wi-Fi connection. Wireless use requires a Tailscale configuration.

## Requirements

- A jailbroken Kindle running firmware 5.x with support for launching `.sh` scriptlets from the library. Follow the [Kindle Modding guide](https://kindlemodding.org/) for the jailbreak method that matches your model and firmware.
- A Windows 10/11 PC or Mac with Python 3.11 or newer.
- A data-capable USB cable.

InkDock is tested daily on a Kindle Paperwhite 3. Other models have screen layouts included, but check the project's [model and test status list](https://github.com/maheshsaiganesh/inkdock/blob/main/docs/KINDLE-MODELS.md) before installing. Linux support is untested; the preview and frame server work, while the USB helpers are for Windows and macOS.

## Install

Use the project's full [installation guide](https://github.com/maheshsaiganesh/inkdock/blob/main/docs/INSTALL.md); it covers model selection, copying the Kindle files, first launch, updates, troubleshooting, and uninstalling.

1. Clone or download the [InkDock repository](https://github.com/maheshsaiganesh/inkdock) on your computer.
2. Run the installer for your system, replacing `pw3` with your Kindle's model code:

   **macOS**
   ```sh
   ./install.sh --kindle pw3 --autostart --app
   ```

   **Windows PowerShell**
   ```powershell
   powershell -ExecutionPolicy Bypass -File install.ps1 -Kindle pw3 -Autostart -App
   ```

3. Copy `dist/inkdock/` to the Kindle's `inkdock/` folder and `dist/documents/InkDock.sh` to its `documents/` folder, then eject the Kindle.
4. Follow the guide's one-time USB network setup for your computer, then tap **InkDock** in the Kindle library.

If your Kindle has [KPM](https://kindlemodding.org/kindle-dev/kpm/), you can also install the **InkDock** package from it. KPM keeps the Kindle client and library entry up to date; the pairing files still come from your computer's install. See the project's [KPM notes](https://github.com/maheshsaiganesh/inkdock/blob/main/docs/KPM.md).

The computer's one-time USB network setup requires administrator privileges. InkDock does not change Kindle system files; uninstalling removes its folder and library scriptlet.

## Security

The Kindle makes outbound HTTPS requests to the computer and does not open an inbound port. InkDock uses a per-install token and pinned certificate. Read the project's [security notes](https://github.com/maheshsaiganesh/inkdock/blob/main/SECURITY.md) before enabling wireless access or sharing a Kindle.

## Project Links

- [Source code and features](https://github.com/maheshsaiganesh/inkdock)
- [Installation](https://github.com/maheshsaiganesh/inkdock/blob/main/docs/INSTALL.md)
- [Kindle model support](https://github.com/maheshsaiganesh/inkdock/blob/main/docs/KINDLE-MODELS.md)
- [KPM package](https://github.com/maheshsaiganesh/inkdock/blob/main/docs/KPM.md)
- [Configuration](https://github.com/maheshsaiganesh/inkdock/blob/main/docs/CONFIGURATION.md)
- [Troubleshooting](https://github.com/maheshsaiganesh/inkdock/blob/main/docs/TROUBLESHOOTING.md)
- [Security](https://github.com/maheshsaiganesh/inkdock/blob/main/SECURITY.md)
- [License](https://github.com/maheshsaiganesh/inkdock/blob/main/LICENSE)

Educational purposes only. Not affiliated with Amazon. Users are responsible for compliance with applicable laws.
