After installing software, LINUS ensures your system is up to date and free of unnecessary files by performing update and cleanup steps. These actions help maintain system stability, security, and free disk space.

---

## 🔄 Updating Installed Applications

LINUS updates all installed packages, including APT and Snap packages, plus performs a distribution upgrade.

### What Happens During Update?

* Runs:

  ```bash
  sudo apt update && sudo apt upgrade -y
  ```

  to update package lists and upgrade packages.

* Refreshes Snap applications with:

  ```bash
  snap refresh
  ```

* Performs a full distribution upgrade (handling major changes and kernel updates):

  ```bash
  sudo apt-get dist-upgrade -y
  ```

---

## 🧹 Cleaning Up the System

To remove unnecessary packages and clean cached files, LINUS runs:

```bash
sudo apt autoremove -y && sudo apt autoclean -y
```

This removes unused dependencies and cleans up downloaded package files.

---

## ⚙️ How It Works

During the setup process, you will be prompted:

```
Do you want to update the applications? (y/n)
Do you want to clean up the system (remove unnecessary packages)? (y/n)
```

Answering yes runs these functions sequentially, ensuring your system is updated and tidy.

---

## ✏️ Customization

* You can modify the `updater` function to include other package managers or custom update commands.
* The `cleanup` function can be extended to remove additional temporary files or logs.

---

## 🛠️ Troubleshooting

* If updates fail, verify your internet connection and repository configurations.

* For broken package states, try:

  ```bash
  sudo apt --fix-broken install
  sudo dpkg --configure -a
  ```

* If cleanup commands don’t free space as expected, check for large log files or manually remove cache folders.

---

[[⬅️ Back to Installing Applications](https://github.com/merijnvervoorn/LINUS/wiki/_new#)](#) | [[➡️ Next: Setting Up Networking and Git](https://github.com/merijnvervoorn/LINUS/wiki/_new#)](#)