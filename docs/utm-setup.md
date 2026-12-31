# UTM Virtual Machine Setup

Guide for setting up an Ubuntu 24.04 ARM64 VM in [UTM](https://mac.getutm.app/) on macOS for DevDash development.

## Why UTM?

- Native ARM64 virtualization on Apple Silicon (M1/M2/M3)
- Near-native performance for Qt/QML development
- VirtioFS for fast shared folders with macOS
- SPICE agent for clipboard sharing

## Creating the VM

### 1. Download Ubuntu Server

Download **Ubuntu 24.04 LTS Server for ARM64**:
- https://ubuntu.com/download/server/arm

Choose the ARM64 (aarch64) ISO.

### 2. Create New VM in UTM

1. Open UTM → **Create a New Virtual Machine**
2. Select **Virtualize** (not Emulate)
3. Select **Linux**
4. Browse to the Ubuntu ISO

### 3. Hardware Configuration

Recommended settings for DevDash development:

| Setting | Recommended | Minimum |
|---------|-------------|---------|
| CPU Cores | 4-6 | 2 |
| Memory | 8 GB | 4 GB |
| Storage | 64 GB | 32 GB |

### 4. Display Settings

1. In VM settings → **Display**
2. Set **Emulated Display Card**: `virtio-gpu-gl-pci`
3. Enable **Retina Mode** if on HiDPI display

### 5. Shared Folder (VirtioFS)

This allows sharing your macOS Projects folder with the VM:

1. In VM settings → **Sharing**
2. Click **Browse** and select your Projects folder (e.g., `~/Projects`)
3. Set **Share Name**: `share`
4. Enable **Read & Write**

The setup script will mount this at `/mnt/projects` and create a `~/Projects` symlink.

### 6. Network

Default NAT networking works fine. The VM can access:
- Internet for package installation
- GitHub for cloning repos

## Installing Ubuntu

1. Start the VM
2. Select **Install Ubuntu Server**
3. Follow the installer:
   - Language: English
   - Keyboard: Your layout
   - Network: DHCP (default)
   - Storage: Use entire disk
   - Profile: Create your user account
   - SSH: Enable OpenSSH server (optional but useful)
   - Snaps: Skip (we install manually)
4. Reboot when prompted
5. Eject the ISO in UTM settings

## Post-Install Setup

After Ubuntu boots:

```bash
# Run the DevDash setup script
curl -fsSL https://raw.githubusercontent.com/buildsheet-works/devdash-dev-setup/main/setup-vm.sh | bash

# Reboot to start graphical desktop
sudo reboot
```

## Tips

### Clipboard Sharing

SPICE agent enables clipboard sharing between macOS and the VM. It starts automatically when you log into the graphical session.

### File Sharing Performance

VirtioFS provides near-native file I/O performance. Building Qt projects on shared folders works well.

### Multiple Displays

UTM supports multiple displays. Add additional displays in VM settings if needed.

### Snapshots

Use UTM snapshots before major changes:
- Right-click VM → **New Snapshot**

### SSH Access

If you enabled SSH during install:

```bash
# Find VM's IP
ip addr show

# From macOS
ssh user@<vm-ip>
```

## Troubleshooting

### VM won't start with virtio-gpu-gl

Try `virtio-gpu-pci` (non-GL) or `virtio-ramfb` as fallback display options.

### Shared folder not mounting

1. Verify share name is `share` in UTM settings
2. Check `/etc/fstab` has the correct entry:
   ```
   share /mnt/projects virtiofs rw,nofail 0 0
   ```
3. Try manual mount: `sudo mount -t virtiofs share /mnt/projects`

### Slow graphics

Ensure you're using `virtio-gpu-gl-pci` display adapter for GPU acceleration.
