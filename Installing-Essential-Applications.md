# 🛠️ Installing Essential Applications

The **Installing Essential Applications** step in LINUS sets up your Linux system with key software to enhance productivity and functionality. This includes command-line tools, multimedia applications, office software, and more.

---

## 🔎 **What Gets Installed?**

During this step, the following applications are installed:

### 🖥️ **Command-line Utilities:**

* `curl`: Command-line tool for transferring data with URLs
* `wget`: Network downloader for files
* `neofetch`: Displays system information in the terminal
* `samba`: File sharing service compatible with Windows

### 🌐 **System Update:**

The script performs a full system update to ensure all packages are current:

```bash
sudo apt update && sudo apt upgrade -y
```

### 📦 **Applications Installed via Apt:**

* `audacity`: Audio editor
* `calibre`: eBook manager
* `firefox`: Web browser
* `flatpak`: Software deployment and package management
* `flathub`: Centralized repository for Flatpak apps
* `gimp`: Image editor
* `git`: Version control system
* `gnome-tweaks`: Customize GNOME desktop settings
* `gnome-shell-extensions`: Extensions for GNOME desktop
* `kdenlive`: Video editor
* `libreoffice`: Office suite
* `onedrive`: Microsoft OneDrive client
* `python3` & `python3-pip`: Python and its package manager
* `vlc`: Media player

### 🗑️ **Office Applications Removed:**

* LibreOffice Draw
* LibreOffice Base
* LibreOffice Math

These applications are deleted to streamline the office suite.

```bash
sudo rm /usr/share/applications/libreoffice-draw.desktop
sudo rm /usr/share/applications/libreoffice-base.desktop
sudo rm /usr/share/applications/libreoffice-math.desktop
```

### 🛠️ **Flatpak Applications Installed:**

* `Zen Browser`
* `Discord`
* `Spotify`

```bash
sudo flatpak install flathub app.zen_browser.zen
sudo flatpak install flathub com.discordapp.Discord
sudo flatpak install flathub com.spotify.Client
```

### 🌐 **Internet Tools:**

* `OBS Studio`: Streaming and screen recording
* `FFmpeg`: Multimedia framework

```bash
sudo add-apt-repository -y ppa:obsproject/obs-studio
sudo apt install -y ffmpeg obs-studio
```

### 💻 **Visual Studio Code**

The script fetches the latest stable version of VS Code and installs it:

```bash
wget -q --content-disposition -O code_latest.deb "https://code.visualstudio.com/sha/download?build=stable&os=linux-deb-x64"
sudo apt install -y ./code_latest.deb
rm -f code_latest.deb
```

---

## ⚙️ **How It Works**

During script execution, you will be prompted:

```
Do you want to install essential applications? (y/n)
```

If you confirm, the script executes the `install_essentials` function, which installs all the software packages listed above, performs system updates, and removes unwanted LibreOffice components.

---

## ✏️ **Customization**

To customize this step, simply add or remove package names in the `install_essentials` function of the script.

For example, to add `htop`:

```bash
sudo apt install -y htop
```

To remove `vlc`, simply delete it from the list in the script.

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

3. **Partial Upgrades or Held Packages:**

   * Resolve held packages with:

     ```bash
     sudo apt --fix-broken install
     sudo dpkg --configure -a
     ```

---

[[⬅️ Back to Uninstalling Unnecessary Packages](https://github.com/merijnvervoorn/LINUS/wiki/Installing-Essential-Applications/_edit#)](#) | [[➡️ Next: Installing Extra Applications](https://github.com/merijnvervoorn/LINUS/wiki/Installing-Essential-Applications/_edit#)](#)