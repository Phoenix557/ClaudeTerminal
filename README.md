# Claude Terminal

**A fifine Control Deck plugin that opens an admin terminal running [Claude Code](https://docs.claude.com/en/docs/claude-code) with one key press.**

Works with the fifine AmpliGame deck and other hardware that runs fifine Control Deck (MiraBox StreamDock SDK). Written in C# on .NET 8.

> Unofficial community plugin, not affiliated with Anthropic or fifine.

## Features

| Action | Starts Claude in |
|---|---|
| **Open Claude (Admin Terminal)** | the folder set on the key (default: your user folder) |
| **Open Claude Here (Explorer Folder)** | the folder File Explorer is showing (the front window, and its active tab on Windows 11). The key's folder is used when no Explorer window is open or it shows a virtual place like *This PC*. |

- Choose the terminal: Windows Terminal, Windows PowerShell, PowerShell 7 or Command Prompt.
- Run as administrator (UAC prompt) or as a normal user.
- Set the folder, command and arguments for each key. Put several keys on the deck, each set to a different project.
- The key shows a check mark when the terminal opens, or a warning triangle if it fails.

## Requirements

- Windows 10 or 11 (x64)
- fifine Control Deck 2.9 or newer
- [.NET 8 Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Claude Code](https://docs.claude.com/en/docs/claude-code) installed

## Install

1. Download `com.phoenix557.claudeterminal.sdPlugin.zip` from the [latest release](../../releases/latest).
2. Extract it into `%APPDATA%\HotSpot\StreamDock\plugins\`. You should end up with `...\plugins\com.phoenix557.claudeterminal.sdPlugin\manifest.json`.
3. Restart fifine Control Deck.

## Use

1. In fifine Control Deck, find the **Claude Terminal** category in the action list.
2. Drag **Open Claude (Admin Terminal)** or **Open Claude Here (Explorer Folder)** onto a key.
3. Press the key. For the *Here* key, browse to the folder in File Explorer first. Accept the UAC prompt, and a terminal opens and runs `claude`.

## Settings (per key)

| Setting | Default | What it does |
|---|---|---|
| Terminal | Windows Terminal | Windows Terminal, Windows PowerShell, PowerShell 7 (`pwsh`) or Command Prompt. If `wt.exe` is missing, Windows Terminal falls back to PowerShell. |
| Run as admin | on | Elevates through the UAC prompt. Turn it off for a normal terminal. |
| Folder | your user folder | Where Claude starts. On the *Here* key it's only used when no Explorer folder is found. `%ENV%` variables work. If the folder doesn't exist, the default is used. |
| Command | `claude` | The program to run. Use a full path if `claude` isn't on your PATH. |
| Arguments | none | Passed to Claude, e.g. `--continue` or `--resume`. |

## Troubleshooting

- **Log:** `%APPDATA%\HotSpot\StreamDock\logs\ClaudeTerminal.log`. Every launch logs the exact command line.
- **Warning triangle, and no terminal opened:** check the log. The usual causes are a declined UAC prompt or a terminal that isn't installed.
- **The terminal says `claude` is not recognized:** set **Command** to the full path, e.g. `C:\Users\<you>\.local\bin\claude.exe`. This also applies if the UAC prompt asks for a *different* admin account's password, because that account has its own PATH.
- **The *Here* key opens the wrong folder:** it uses the Explorer window that was most recently in front. Click the Explorer window you want, then press the key. The log line `No usable Explorer folder` means it used the key's folder instead.
- **The plugin doesn't appear:** check the folder layout from step 2 of Install, then restart fifine Control Deck.

## Building from source

Needs the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```powershell
.\build.ps1            # build -> com.phoenix557.claudeterminal.sdPlugin\bin\ClaudeTerminal.exe
.\build.ps1 -Install   # build, copy into the plugins folder, restart fifine Control Deck
.\release.ps1          # clean release zip -> dist\com.phoenix557.claudeterminal.sdPlugin.zip
```

`release.ps1` builds from a clean copy of the source and leaves this machine's file paths out of the exe. It packs only the files the plugin needs. Before zipping, it checks every file for the local username, user-profile path, computer name and git email, and stops if it finds any of them.

To redraw the icons, delete `com.phoenix557.claudeterminal.sdPlugin\images\*.png` and build again.

## How it works

fifine Control Deck is built on the MiraBox StreamDock SDK, which uses the Elgato Stream Deck plugin protocol.

- The host starts `bin\ClaudeTerminal.exe -port … -pluginUUID … -registerEvent … -info …`.
- The plugin connects back over a local WebSocket and registers (`src/StreamDockConnection.cs`).
- On `keyDown` it reads that key's settings (`src/LaunchSettings.cs`) and starts the terminal (`src/TerminalLauncher.cs`).
- The *Here* action first asks `src/ExplorerFolder.cs` for the Explorer folder:
  1. It takes the frontmost `CabinetWClass` window by z-order, since pressing a deck key doesn't move focus.
  2. It finds the matching view in `Shell.Application.Windows()`.
  3. It picks the active tab by comparing each view's `IShellBrowser` window with the frontmost `ShellTabWindowClass` child.
- Elevation uses ShellExecute's `runas` verb. An elevated process always starts in `System32`, so the folder is passed to the shell itself (`wt -d`, `Set-Location`, `cd /d`).
- `pi/index.html` is the settings panel. It saves with `setSettings`, and its keys must match `LaunchSettings.cs`.

```
ClaudeTerminal/
├─ build.ps1                         build / install
├─ release.ps1                       clean release zip + privacy scan
├─ tools/make-icons.ps1              draws the PNG icons
├─ src/                              C# plugin (.NET 8, WinExe, single file)
│  ├─ Program.cs                     entry point, argument parsing
│  ├─ StreamDockConnection.cs        WebSocket protocol
│  ├─ ClaudeTerminalPlugin.cs        event handling, OK/alert feedback
│  ├─ LaunchSettings.cs              per-key settings + defaults
│  ├─ ExplorerFolder.cs              finds the active File Explorer folder
│  ├─ TerminalLauncher.cs            command lines + elevation
│  └─ Log.cs                         file log
└─ com.phoenix557.claudeterminal.sdPlugin/   the installable plugin folder
   ├─ manifest.json
   ├─ pi/index.html                  settings panel
   ├─ images/                        key and action icons
   └─ bin/                           build output (not committed)
```

## License

[MIT](LICENSE) © 2026 Phoenix557
