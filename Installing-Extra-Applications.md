# 🎮 Installing Extra Applications

The **Installing Extra Applications** step in LINUS enhances your Linux experience with additional software for gaming, virtualization, VPNs, and webcam streaming. This set of installations is ideal if you want more than just the essentials.

---

## 🔎 **What Gets Installed?**

During this step, the following applications are installed:

### 🎮 **Gaming and Virtualization:**

* `Steam`: Digital distribution platform for games.
* `VirtualBox`: Virtualization software for running different OS environments.

```bash
sudo apt install -y steam virtualbox
```

### 🔐 **VPNs:**

* `Tailscale`: Zero-config VPN for secure networks.
* `EduVPN`: VPN service focused on educational networks.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
curl --proto '=https' --tlsv1.2 https://docs.eduvpn.org/client/linux/install.sh -O
bash ./install.sh
```

### 📷 **Webcam Streaming:**

* `Iriun Webcam`: Turns your phone into a webcam.

The script automatically finds the latest `.deb` package from Iriun's official site, downloads it, and installs it:

```bash
DOWNLOAD_URL=$(curl -s https://iriun.gitlab.io/ | grep -oP 'iriunwebcam-\d+\.\d+\.\d+\.deb' | head -n 1)
DEB_URL="https://iriun.gitlab.io/$DOWNLOAD_URL"
wget -O iriunwebcam.deb $DEB_URL
sudo dpkg -i iriunwebcam.deb
sudo apt-get install -f
rm iriunwebcam.deb
```

### 🎲 **Lutris:**

* `Lutris`: Open-source gaming platform for Linux.

The script fetches the latest `.deb` package from GitHub, installs it, and handles dependencies:

```bash
GITHUB_RELEASES_URL="https://github.com/lutris/lutris/releases"
LATEST_RELEASE=$(curl -s $GITHUB_RELEASES_URL | grep -oP 'lutris_\d+\.\d+\.\d+_all\.deb' | head -n 1)
DEB_URL="https://github.com/lutris/lutris/releases/download/v0.5.18/$LATEST_RELEASE"
wget -O lutris.deb $DEB_URL
sudo dpkg -i lutris.deb
sudo apt-get install -f
rm lutris.deb
```

---

## ⚙️ **How It Works**

During script execution, you will be prompted:

```
Do you want to install extra applications? (y/n)
```

If you confirm, the script executes the `install_extras` function, which installs all the software packages listed above, handles dependencies, and cleans up downloaded `.deb` files.

---

## ✏️ **Customization**

To customize this step, you can easily add or remove applications in the `install_extras` function.

For example, to add `PlayOnLinux`:

```bash
sudo apt install -y playonlinux
```

To remove `Lutris`, simply delete its installation steps from the script.

---

## 🛠️ **Troubleshooting**

If you encounter issues during installation:

1. **Package Not Found:**

   * Ensure your repositories are up to date:

     ```bash
     sudo apt update
     ```

2. **Permission Denied:**

   * Make sure you are not running the main script with `sudo`. It will prompt for permissions when required.

3. **Dependency Issues:**

   * Run:

     ```bash
     sudo apt-get install -f
     ```
   * This will fix broken dependencies.

4. **Failed Downloads:**

   * If Iriun or Lutris download URLs change, the script may fail. In that case, check their official sites for updates.

---

[[⬅️ Back to Installing Essential Applications](https://github.com/merijnvervoorn/LINUS/wiki/_new#)](#) | [[➡️ Next: Brave Browser Installation](https://github.com/merijnvervoorn/LINUS/wiki/_new#)](#)