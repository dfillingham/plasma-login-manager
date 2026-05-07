# AGENTS.md

## Quick Start

```bash
# Build
cmake -S . -B build && cmake --build build

# Install (requires root)
cmake --install build

# Trigger system user creation after install
sudo systemd-sysusers

# Replace SDDM
sudo systemctl disable sddm && sudo systemctl enable plasmalogin
```

**Warning**: Do not install on production hardware; use a VM. Files left behind are not trivially uninstallable.

## Architecture

- **Core daemon** (`src/daemon/`): `plasmalogin` - D-Bus display manager service
- **Authentication helper** (`src/helper/`): `plasmalogin-helper` - PAM-based auth subprocess
- **Greeter** (`src/frontend/greeter/`): QML-based lockscreen/greeter (multi-monitor, layer shell on Wayland)
- **Settings/KCM** (`src/frontend/kcm/`): System Settings module for configuration
- **Wallpaper** (`src/frontend/wallpaper/`): Layer-shell wallpaper preview

## Key Dependencies

- Qt 6.10+ (Core, DBus, GUI, Qml, Quick, Test, ShaderTools)
- KDE Frameworks 6.22+ (Config, Package, WindowSystem, I18n, DBusAddons, KCMUtils, Auth, KIO, CoreAddons)
- PlasmaQuick 6.5.90+
- LayerShellQt 6.5.90+
- LibKWorkspace 6.5.90+
- LibKLookAndFeel 6.5.90+
- KF6Screen 6.5.90+
- PAM and systemd (hard requirement)

## Build/Install Directories

- Binary: `CMAKE_INSTALL_BINDIR` (e.g. `/usr/bin/plasmalogin`)
- Helper: `CMAKE_INSTALL_LIBEXECDIR` (e.g. `/usr/lib/plasmalogin-helper`)
- Data: `CMAKE_INSTALL_FULL_DATADIR/plasmalogin` (scripts, QML, QRC)
- Config: `/etc/plasmalogin.conf` (user) + `/usr/lib/plasmalogin/defaults.conf` (system)
- PAM: `/lib/pam.d/plasmalogin*`
- Systemd: `/etc/systemd/system/plasmalogin.service`
- Sysusers: `/usr/lib/sysusers.d/plasmalogin.conf`
- Runtime dir: `/run/plasmalogin` (default)

## Configuration

- `/etc/plasmalogin.conf` - user overrides
- `/usr/lib/plasmalogin/defaults.conf` - distro defaults
- `/usr/lib/plasmalogin/plasmalogin.conf.d/` - system config fragments
- PAM configuration auto-detected from `os-release` (fedora, suse, kde-linux, arch, debian) or set via `-DPAM_OS_CONFIGURATION=...`

## Code Patterns

- C++20, KConfigXT for config (`mainconfig.kcfgc` → `MainConfigLoader`)
- Qt QML for UI (greeter, KCM), loaded via `qrc:/qt/qml/org/kde/plasma/login/Main.qml`
- D-Bus: org.freedesktop.DisplayManager API (daemon) + org.freedesktop.login1 (systemd)
- On Wayland: greeter uses LayerShellQt with `LayerTop` and `Exclusive` keyboard interactivity

## Helper Binaries

- `plasmalogin-helper` - main auth helper (PAM, session startup)
- `plasmalogin-helper-start-x11user` - X11 user session helper (Xauth, VT switching)

## Testing

- Greeter supports `--test` mode (uses `MockGreeterProxy`)
- Build with `-DINSTALL_PAM_CONFIGURATION=OFF` if providing custom PAM files

## Style

- KDE Clang Format enabled via git commit hook
- `kde_clang_format()` in root `CMakeLists.txt`
