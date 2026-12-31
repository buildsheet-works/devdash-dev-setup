# Automated VM Installation with Autoinstall

Ubuntu Server supports **autoinstall** for fully automated installation. You can create a custom ISO or use cloud-init to run the DevDash setup automatically.

## Option 1: Cloud-Init User Data

UTM supports passing cloud-init user data to the VM. This runs automatically on first boot.

### Create cloud-init ISO

```bash
# Create the user-data file
mkdir -p /tmp/cidata
cat > /tmp/cidata/user-data << 'EOF'
#cloud-config
users:
  - name: dev
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    ssh_authorized_keys:
      - ssh-ed25519 YOUR_SSH_PUBLIC_KEY_HERE

package_update: true
package_upgrade: true

packages:
  - git
  - curl

runcmd:
  - |
    # Download and run DevDash setup as the dev user
    su - dev -c 'curl -fsSL https://raw.githubusercontent.com/buildsheet-works/devdash-dev-setup/main/setup-vm.sh | bash'
    # Reboot to start graphical desktop
    reboot
EOF

# Create empty meta-data (required)
touch /tmp/cidata/meta-data

# Create the ISO (on macOS)
hdiutil makehybrid -o /tmp/cidata.iso -hfs -joliet -iso -default-volume-name cidata /tmp/cidata/
```

### Attach to UTM VM

1. In UTM VM settings → **Drives**
2. Add a new drive → **Import**
3. Select the `cidata.iso`
4. Set interface to **USB**

On first boot, cloud-init will run the setup script automatically.

## Option 2: Ubuntu Autoinstall (Full Automation)

For completely hands-free installation, create a custom autoinstall configuration.

### autoinstall.yaml

```yaml
#cloud-config
autoinstall:
  version: 1
  locale: en_US.UTF-8
  keyboard:
    layout: us

  identity:
    hostname: devdash-vm
    username: dev
    # Password: devdash (change this!)
    password: "$6$rounds=4096$xyz$hashedpassword"

  ssh:
    install-server: true
    allow-pw: true

  storage:
    layout:
      name: direct

  late-commands:
    # Download setup script for first login
    - |
      curtin in-target --target=/target -- bash -c '
        mkdir -p /home/dev/devdash-setup
        curl -fsSL https://raw.githubusercontent.com/buildsheet-works/devdash-dev-setup/main/setup-vm.sh -o /home/dev/devdash-setup/setup-vm.sh
        chmod +x /home/dev/devdash-setup/setup-vm.sh
        chown -R dev:dev /home/dev/devdash-setup
        echo "Run ~/devdash-setup/setup-vm.sh after first login" > /home/dev/README
        chown dev:dev /home/dev/README
      '
```

### Using Autoinstall

1. Boot from Ubuntu Server ISO
2. At GRUB menu, edit boot entry and add:
   ```
   autoinstall ds=nocloud-net;s=https://raw.githubusercontent.com/buildsheet-works/devdash-dev-setup/main/autoinstall/
   ```
3. Installation proceeds automatically

## Option 3: Pre-built VM Image (Recommended)

The easiest approach for sharing with others:

1. Set up a VM manually with the setup script
2. Clean up the VM:
   ```bash
   sudo cloud-init clean
   sudo rm -rf /var/lib/cloud/*
   history -c
   ```
3. Shut down the VM
4. In UTM, export the VM (creates a `.utm` bundle)
5. Share the `.utm` file

Others can import it directly into UTM.

## Future: Packer + UTM

[Packer](https://packer.io) can automate VM image creation, but UTM support is still experimental. This could enable:

```bash
packer build devdash-vm.pkr.hcl
```

To create a ready-to-use VM image automatically.

## Quick Reference

| Method | Effort | Best For |
|--------|--------|----------|
| Manual + Script | Low | One-time setup |
| Cloud-init ISO | Medium | Repeatable setups |
| Autoinstall | High | Fully automated CI |
| Pre-built Image | Low (for users) | Sharing with team |
