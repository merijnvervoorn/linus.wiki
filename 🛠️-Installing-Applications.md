This section covers all the application installation steps in the LINUS setup script — from removing unwanted default apps to installing essential and extra software, including the optional Brave browser.

---

## 🚮 Uninstalling Unnecessary Packages

LINUS helps clean your system by removing default applications you may not need. This reduces clutter and frees up resources.

### What Gets Removed?

* Thunderbird
* Totem video player
* Shotwell image viewer (and related Shotwell apps)
* Seahorse (GNOME keyring)
* Evolution calendar and related files
* GNOME clocks and calendar apps

### How It Works

The script deletes their desktop entries:

```bash
sudo rm /usr/share/applications/thunderbird.desktop
sudo rm /usr/share/applications/org.gnome.Totem.desktop
# ...and others
```

Then it runs:

```bash
sudo apt autoremove --purge
```

to remove unused packages.

---

## 📦 Installing Essential Applications

LINUS installs software to ensure your system has the tools you need. I set this up with the programs I use the most, but you can change them to reflect your needs.

### Included Software

* Command-line tools: `curl`, `wget`, `neofetch`, `samba`
* Media and productivity apps: `audacity`, `calibre`, `firefox`, `gimp`, `kdenlive`, `libreoffice`, `vlc`, etc.
* Development tools: `git`, `python3`, `python3-pip`, `gnome-tweaks`, `gnome-shell-extensions`
* Flatpak and apps from Flathub: `flatpak`, `flathub`, `Zen Browser`, `Discord`, `Spotify`
* OBS Studio and FFmpeg via PPA
* Visual Studio Code (downloaded and installed from official site)

### Cleanup

Some LibreOffice apps like Draw, Base, and Math are removed by deleting their desktop entries. I don't use these programs, so I don't feel the need to have them installed.

### How It Works

The script updates package lists, installs packages, then fetches and installs Flatpak apps and VS Code.

---

## ➕ Installing Extra Applications

For additional software that I will only need on certain systems, LINUS can install extra apps like:

* Steam
* VirtualBox
* Tailscale and EduVPN (via curl-install scripts)
* Iriun Webcam (downloaded latest `.deb` and installed)
* Lutris (downloaded latest `.deb` from GitHub releases and installed)

### How It Works

The script fetches the latest versions dynamically when possible and installs them with proper dependency fixes.

---

## 🌐 Installing Brave Browser (Optional)

If you want a third, privacy-focused browser, LINUS can install Brave via Flatpak. This could be useful if you use different browsers for certain tasks, or really like Brave Browser.

```bash
sudo flatpak install flathub com.brave.Browser
```

---

## ⚙️ How to Use These Steps

During LINUS execution, you will be prompted whether to:

* Uninstall unnecessary packages
* Install essentials
* Install extras
* Install Brave browser

Answering yes triggers the respective functions and installations.

---

## ✏️ Customization

You can edit the LINUS script functions to:

* Add/remove packages from essentials or extras
* Change or add other apps to install
* Modify which apps get uninstalled
* Use different sources or versions for applications like Brave

---

## 🛠️ Troubleshooting

* Check network connection and repositories if packages fail to install.
* Ensure you are not running LINUS itself with `sudo`.
* Run fix commands for broken dependencies if needed.
* For dynamic downloads (Iriun, Lutris), ensure URLs are reachable.

---

[[⬅️ Back to Home](https://github.com/merijnvervoorn/LINUS/wiki/Installing-Essential-Applications/_edit#)](#) | [[➡️ Next: Updating Applications](https://github.com/merijnvervoorn/LINUS/wiki/Installing-Essential-Applications/_edit#)](#)