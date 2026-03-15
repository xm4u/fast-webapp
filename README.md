# Fast WebApp

A simple Bash script to manage web applications on Linux. Create desktop shortcuts for your favorite web apps and run them like native apps.

## Features

- Install a web app with a custom name, URL, and icon.
- Remove installed web apps.
- List installed web apps.
- Automatically detects available browsers (Chromium, Chrome, Brave, Firefox).
- Review ([https://dashboardicons.com/icons](DashboardIcons)) for PNG images.

## Dependencies

- Linux
- Bash
- curl – download app icons
- desktop-file-utils (update-desktop-database) – refresh applications menu
- A supported browser (Chromium, Chrome, Brave, Firefox)

### Installation of dependencies by distro

Debian / Ubuntu:

```bash
sudo apt update
sudo apt install curl desktop-file-utils chromium-browser
```

Fedora:

```bash
sudo dnf install curl desktop-file-utils chromium
```

Arch Linux / Manjaro:

```bash
sudo pacman -Syu curl desktop-file-utils chromium
```

(Replace **'chromium'** with your preferred browser if needed.)

## Installation of the script

1. Clone this repo.

2. Move the script to your local bin folder:

```bash
  mv webapp ~/.local/bin/
  chmod +x ~/.local/bin/webapp
```

3. Run it from anywhere:

```bash
  webapp <command>
```

## Commands

- install – Install a new web app
- remove – Remove an existing web app
- list – List installed web apps
- help – Show usage instructions

## Usage Example

```bash
webapp install
```

Follow the prompts:

```bash
Enter the application name: My WebApp
Enter the application URL: https://example.com
Enter the icon URL (PNG): https://example.com/icon.png
```

Result: A desktop shortcut is created and your web app can be launched like a native app.
