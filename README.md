# homebrew-coffeetosh

Homebrew tap for [Coffeetosh](https://github.com/prophesourvolodymyr/CoffeeTosh) — Mac session manager with Lid Closed mode, Keep Awake timer, and a background daemon.

## Install

```bash
brew tap prophesourvolodymyr/coffeetosh
brew install coffeetosh
brew services start coffeetosh
```

## Usage

```bash
coffeetosh start 8                    # Lid Closed, 8 hours
coffeetosh start 2 --mode keep-awake  # Keep Awake, 2 hours
coffeetosh status
coffeetosh stop
coffeetosh battery
coffeetosh mac-temp
```

## Requirements

- macOS 13 Ventura or newer
