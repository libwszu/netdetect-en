# SZU Network Monitor

Standalone English edition · [中文项目](https://github.com/libwszu/netdetect)

**[Download English EXE — Windows 64-bit, no installation](https://github.com/libwszu/netdetect-en/releases/latest/download/SZU-Net-Monitor-EN.exe)**

[Portable ZIP](https://github.com/libwszu/netdetect-en/releases/latest/download/SZU-Net-Monitor-EN-Windows-x64.zip) · [All releases](https://github.com/libwszu/netdetect-en/releases) · [Developer source ZIP](https://github.com/libwszu/netdetect-en/archive/refs/heads/main.zip)

## Download and run

**You do not need Python.** Download the EXE above, put it in a folder you can write to, and double-click it. Alternatively, download the portable ZIP, extract it, and run the EXE inside.

On first launch, open **Settings**, enter your own campus account and password, save, and select **Start monitoring**. Personal settings and logs stay next to your executable. Published packages contain no personal credentials. Supports 64-bit Windows 10 / 11.

Windows may identify an unsigned application as an unknown publisher. Check that the download comes from this repository's Releases, or verify it against `SHA256SUMS.txt`; do not disable Windows security protections.


A Windows network monitor for Shenzhen University (SZU) students and staff, including international users. It checks connectivity and can sign in to the campus SRUN portal with your own account when the connection drops.

**Version 4.7 — standalone English edition.** The interface, activity messages, account setup wizard and documentation are in English. This is an independent project, not an official SZU application. It is configured for SZU's campus SRUN service; it is not a general VPN or a sign-in tool for arbitrary networks.

## Features

- Desktop interface for network status, account settings, manual sign-in / sign-out and activity logs.
- Automatic sign-in after repeated connectivity failures, with configurable retry settings.
- HTTP connectivity checks with ping as a fallback, plus system-proxy bypass for SRUN requests.
- A background monitor that can start when you sign in to Windows.
- Optional sleep prevention while monitoring; locking the screen is still allowed.
- A dedicated English interface and documentation for international SZU users.

The default check interval is **600 seconds**. Reconnection time depends on this interval, retry settings and the campus service response.

## Run from source (developers)

Use Windows 10 or 11 with **Python 3.11+**, including tkinter. In PowerShell:

```powershell
git clone https://github.com/libwszu/netdetect-en.git
Set-Location netdetect-en
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe net_monitor_gui.py
```

1. Connect to the relevant SZU wired network or campus Wi-Fi.
2. Open **Settings** and enter your campus account (student or staff ID) and the password accepted by the official campus sign-in page. This is not your Wi-Fi passphrase.
3. Select **Save settings**, then **Start monitoring**.
4. Use **Check now**, **Sign in** or **Sign out** for manual actions.

Credentials are optional for connectivity checks, but required for automatic campus sign-in. This standalone edition always uses English, even when an older configuration contains a different language preference.

## Separate editions

This repository contains the English project. The [Chinese project](https://github.com/libwszu/netdetect) is maintained separately. No language flag or language switch is needed.

Each project reads configuration and logs from its own working / application directory. The English background monitor uses a distinct Windows startup-task name so it does not replace the Chinese monitor's task. Use one monitor at a time for the same campus account.

Existing logs and messages received directly from Windows or the authentication server retain their original language.

## Command-line and background modes

For the console monitor, run the setup wizard first from the project directory:

```powershell
python setup_config.py
python net_monitor.py
```

The wizard hides password input. Press Enter to keep an existing setting; stop console monitoring with **Ctrl+C**.

For monitoring without a window:

```powershell
python net_monitor_gui.py --daemon
```

`--daemon-once` runs one real connectivity check and returns `0` if online or `2` if offline. With a fresh one-check run, automatic sign-in is not triggered because reconnection requires two consecutive failures.

To start monitoring automatically after Windows sign-in, use **Settings → Background monitor → Install**. The application first tries a scheduled task, then a per-user startup entry if necessary. Use **Start now** or **Uninstall** in the same section. Uninstall before moving the program, then reinstall from its new location.

Closing the GUI stops its own monitoring. A separately installed background monitor runs independently. Sleep prevention cannot maintain connectivity while the computer is shut down, and cannot prevent campus service outages or network adapter power-saving behavior.

## Configuration and privacy

The GUI creates `net_monitor_config.json` in the program directory. An empty [configuration example](net_monitor_config.example.json) is provided; copy it only if you do not already have a configuration:

```powershell
Copy-Item net_monitor_config.example.json net_monitor_config.json
```

| Setting | Default | Meaning |
| --- | --- | --- |
| `username`, `password` | empty | Your own campus account credentials |
| `check_interval` | `600` | GUI / background check interval, in seconds; minimum 30 |
| `auto_login_enabled` | `true` | Enable automatic sign-in after repeated failures |
| `reconnect_retries` | `3` | Maximum sign-in attempts; minimum 1 |
| `reconnect_wait_seconds` | `20` | Reconnection wait setting; actual delays vary by retry path |
| `prevent_sleep_enabled` | `true` | Prevent system sleep while monitoring |

GUI and background modes use the program directory; the console monitor and setup wizard use the current working directory. The console interval is controlled by `CHECK_INTERVAL` in `net_monitor.py`.

**Credentials are stored in plain text on your own device.** Keep the configuration private. Configuration files, activity logs, daemon state, executables and old local distribution packages are excluded by `.gitignore`. Remove accounts, passwords, IP addresses and authentication responses before sharing diagnostic output. Use only an account you are authorized to use and follow campus network rules.

The default authentication service is `http://net.szu.edu.cn`, with `ac_id = 12` and the default account domain `@hlw`. These remain defined in the source. The legacy `login_url` configuration field does not replace these constants. Availability in other campus zones depends on their authentication settings.

## Build a Windows executable

From the project directory, using the environment above:

```powershell
.\.venv\Scripts\python.exe -m pip install pyinstaller
.\.venv\Scripts\python.exe -m PyInstaller --clean --noconfirm SZU-Net-Monitor.spec
```

Output: `dist/SZU-Net-Monitor.exe`. The executable supports the same background-mode arguments. The Chinese project has its own source and build specification. Keep the executable in a writable directory.

Git contains source and required resources; downloadable EXE and portable ZIP packages are provided through Releases. Personal configuration, data and runtime logs stay on your own device.

## Troubleshooting

- **Sign-in fails:** confirm your account works on the official campus portal, check account status and verify that your network uses the configured `ac_id`.
- **A VPN interferes:** add a direct-connection rule for the campus authentication server in your VPN client. Bypassing system proxy settings cannot override every VPN routing policy.
- **Background installation fails:** check the message in Settings and your Windows task / startup permissions.

## Development and validation

Offline regression checks use synthetic credentials and mocked network calls:

```powershell
python -m unittest discover -s tests -v
```

The tests cover translation formatting, the fixed English interface, legacy configuration compatibility, hidden password entry, GUI messages, background startup identity and unchanged SRUN payloads across the GUI and CLI. Real campus sign-in and Windows startup-task installation require validation in the target environment.

## License and acknowledgements

[MIT License](LICENSE). SRUN implementation reference: [lossinwind/szu-auto-login](https://github.com/lossinwind/szu-auto-login).

Campus logo resources belong to their respective rights holders and do not imply official endorsement. Report issues through [GitHub Issues](https://github.com/libwszu/netdetect-en/issues), with private information removed.

## Release builds

GitHub Actions builds the portable app from public source on a clean Windows runner. It runs offline tests, checks packaged startup and embedded modules, then publishes the EXE, portable ZIP, SHA-256 checksums and build metadata. Maintainers can dispatch “Build portable Windows app” or push a version tag.
