# Qt 6.10+ Installation Guide

The **qml-gauges** library requires Qt 6.10+ for:
- `QtQuick.Effects` module (MultiEffect for glow/shadow effects)
- CurveRenderer for smooth needle animations
- Improved Shape rendering performance

The system Qt 6.2 (from Ubuntu repos) works fine for the main **devdash** application, but you'll need to install Qt 6.10+ separately for qml-gauges development.

## Installation via Qt Online Installer

### 1. Download the Qt Online Installer

```bash
# Download for ARM64 Linux
wget https://d13lb3tujbc8s0.cloudfront.net/onlineinstallers/qt-online-installer-linux-arm64-4.8.1.run
chmod +x qt-online-installer-linux-arm64-4.8.1.run
```

### 2. Run the Installer (GUI Required)

The Qt Online Installer requires a graphical session. Log into the LXQt desktop first.

```bash
./qt-online-installer-linux-arm64-4.8.1.run
```

During installation:
1. Log in with your Qt account (free account works)
2. Select **Custom Installation**
3. Under Qt 6.10.x, select:
   - **Desktop gcc ARM64** (the main Qt libraries)
   - **Qt Quick Effects** (if available as separate option)
   - **Sources** (optional, for debugging)
4. Complete the installation

Default installation path: `~/Qt/6.10.1/gcc_arm64`

### 3. Install Additional Modules

After Qt is installed, add the WebSockets module (needed for MCP server communication):

```bash
~/Qt/MaintenanceTool install qt.qt6.6101.addons.qtwebsockets --accept-licenses --confirm-command
```

## Building qml-gauges with Qt 6.10

```bash
cd ~/Projects/personal/devDashProject/qml-gauges

# Configure with Qt 6.10
cmake -B build -G Ninja -DCMAKE_PREFIX_PATH=$HOME/Qt/6.10.1/gcc_arm64

# Build
cmake --build build

# Run the explorer
./build/explorer/qml-gauges-explorer
```

## QML Linting

Use the Qt 6.10 qmllint for proper support of QtQuick.Effects:

```bash
~/Qt/6.10.1/gcc_arm64/bin/qmllint -I build/qml src/**/*.qml
```

## Environment Variables

For convenience, add to your `~/.bashrc`:

```bash
# Qt 6.10 for qml-gauges
export QT6_DIR="$HOME/Qt/6.10.1/gcc_arm64"
export PATH="$QT6_DIR/bin:$PATH"
```

Then use `qmake`, `qmllint`, etc. directly.

## Troubleshooting

### "Could not find Qt6" during cmake

Ensure you're passing the correct prefix path:
```bash
cmake -B build -DCMAKE_PREFIX_PATH=$HOME/Qt/6.10.1/gcc_arm64
```

### "Unknown module QtQuick.Effects"

This module requires Qt 6.5+. Verify your Qt version:
```bash
~/Qt/6.10.1/gcc_arm64/bin/qmake --version
```

### Installer fails to start

Ensure you have these X11 dependencies:
```bash
sudo apt install libxcb-cursor0 libxcb-xinerama0
```

## Using Both Qt Versions

- **devdash**: Uses system Qt 6.2 (default cmake finds it automatically)
- **qml-gauges**: Uses Qt 6.10 (pass `-DCMAKE_PREFIX_PATH`)

The two don't conflict - cmake's `CMAKE_PREFIX_PATH` tells it which Qt to use.
