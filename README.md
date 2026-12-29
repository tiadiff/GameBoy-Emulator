# GBZ: Game Boy emulator for Windows in C#

[![Latest release](https://img.shields.io/github/v/release/tiadiff/GameBoy-Emulator)](https://github.com/tiadiff/GameBoy-Emulator/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

GBZ puts a Game Boy on your desktop: a window with the shape of the handheld, a volume slider on the shell, and your Xbox controller for the buttons. It opens `.gb` and `.gbc` files.

<img src="docs/images/game-boy-emulator-windows.png" width="360" alt="GBZ, a Game Boy emulator for Windows: a game on the screen of a window shaped like the original handheld">

**[Download](https://github.com/tiadiff/GameBoy-Emulator/releases/latest)** · [Controls](#controls) · [Good to know](#good-to-know) · [Build from source](#build-from-source)

## Features

- **The shape of the real thing.** No title bar and no menus. Drag the shell to move it.
- **Xbox controller,** also with the left stick.
- **Stereo sound** at 48 kHz, with a short buffer.
- **Sharp pixels.** The picture is enlarged without smoothing.

## Get started

1. Download the ZIP from the [latest release](https://github.com/tiadiff/GameBoy-Emulator/releases/latest), extract it and start `gbz.exe`. It needs the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) (x64).
2. Click *ROM*, at the bottom left of the shell, and choose a `.gb` or `.gbc` file.

GBZ comes without games. Use copies of cartridges that you own.

## Controls

| Game Boy | Xbox controller |
| :--- | :--- |
| D-pad | D-pad or left stick |
| A | A |
| B | B or X |
| Start | Menu (Start) |
| Select | View (Back) |

The **X** at the bottom left closes the emulator.

## Good to know

- **The buttons need a controller.** The keyboard is not supported yet.
- **Progress is not saved.** The battery saves of the cartridges are not written to disk yet.

## Build from source

You need Windows and the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

```powershell
git clone https://github.com/tiadiff/GameBoy-Emulator.git
cd GameBoy-Emulator
dotnet run --project gbz/gbz.csproj -c Release
```

The emulation is done by the `GonFox.GameBoy.Core` package, the sound by [NAudio](https://github.com/naudio/NAudio), the controller by SharpDX.XInput. The window is Windows Forms.

## Contributing

Keyboard support and battery saves are the most useful things to add. See [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md) for security problems.

## Related projects

- [DSZ](https://github.com/tiadiff/Nintendo-DS-Emulator), a Nintendo DS emulator for Windows with the melonDS core.
- [VB-GBA](https://github.com/tiadiff/GBA-Emulator-HelpWanted), a Game Boy Advance emulator written from scratch in VB.NET.

## License

[MIT](LICENSE). Game Boy is a trademark of Nintendo. This project is not affiliated with Nintendo.
