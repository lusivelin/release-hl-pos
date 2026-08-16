# HL POS — downloads

**[Download the latest version →](https://github.com/lusivelin/release-hl-pos/releases/latest)**

| Your machine | File |
|---|---|
| **Windows** | `hl-pos-<version>-setup-x64.exe` |
| **Windows**, no install | `hl-pos-<version>-portable-x64.exe` |
| **Mac**, M1/M2/M3/M4 | `hl-pos-<version>-arm64.dmg` |
| **Mac**, Intel | `hl-pos-<version>-x64.dmg` |
| **Linux** | `hl-pos-<version>-x86_64.AppImage` |
| **Linux**, Debian/Ubuntu | `hl-pos-<version>-amd64.deb` |

Not sure which Mac you have: **Apple menu → About This Mac**. "Apple M1/M2/M3/M4"
means arm64, "Intel" means x64.

Ignore the `.blockmap` and `latest*.yml` files — the app uses those itself.

## Installing

**Windows** — run the setup file. If Windows asks, choose **More info → Run anyway**.

**Mac** — open the `.dmg`, drag **HL POS** into Applications, then open it. If it
does not open, run this once in Terminal and try again:

```bash
xattr -cr "/Applications/HL POS.app"
```

**Linux** — `chmod +x` the AppImage and run it, or install the `.deb` with
`sudo apt install ./hl-pos-<version>-amd64.deb`.

## Updating

Two ways:

1. **The app updates itself.** It checks for new versions and offers
   **Restart and install** when one is ready.
2. **Download it yourself** from the link above, and install it over the old
   version.

Either way your data is kept — items, history and settings are stored outside
the app:

| | |
|---|---|
| Windows | `%APPDATA%\HL POS` |
| Mac | `~/Library/Application Support/HL POS` |
| Linux | `~/.config/HL POS` |
