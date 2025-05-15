# 🗑️ Uninstalling Unnecessary Packages

When setting up a fresh Linux environment, it's common to find pre-installed applications that you may not need. The **Uninstall Unnecessary Packages** step in LINUS lets you clean up your system by removing these applications, freeing up space, and decluttering your desktop environment.

---

## 🔎 **What Gets Removed?**

The script removes desktop entries and performs a purge for the following applications:

* Thunderbird (Email client)
* Totem (Video player)
* Shotwell (Photo manager)
* Seahorse (Password and encryption key manager)
* Evolution Alarm Notify and OAuth2 Handler (Calendar and notifications)
* GNOME Clocks (Time manager)
* GNOME Calendar (Calendar app)

These applications are removed from the applications menu, and `apt autoremove --purge` is executed to clear out any unnecessary dependencies.

---

## ⚙️ **How It Works**

During script execution, you will be prompted:

```
Do you want to uninstall the unnecessary packages? (y/n)
```

If you confirm, the script executes the `uninstall` function, which:

1. **Removes desktop entries** from `/usr/share/applications/` to declutter your app list:

   ```bash
   sudo rm /usr/share/applications/thunderbird.desktop
   sudo rm /usr/share/applications/org.gnome.Totem.desktop
   sudo rm /usr/share/applications/org.gnome.Shotwell-Viewer.desktop
   sudo rm /usr/share/applications/org.gnome.Shotwell.desktop
   sudo rm /usr/share/applications/org.gnome.Shotwell.Auth.desktop
   sudo rm /usr/share/applications/org.gnome.seahorse.Application.desktop
   sudo rm /usr/share/applications/org.gnome.Evolution-alarm-notify.desktop
   sudo rm /usr/share/applications/org.gnome.evolution-data-server.OAuth2-handler.desktop
   sudo rm /usr/share/applications/org.gnome.clocks.desktop
   sudo rm /usr/share/applications/org.gnome.Calendar.desktop
   ```

2. **Runs Autoremove:**

   ```bash
   sudo apt autoremove --purge
   ```

This clears out leftover dependencies and optimizes disk space.

---

## ✏️ **Customization**

To customize this step, you can add or remove desktop entries or packages in the `uninstall` function of the script.

For example:

```bash
sudo rm /usr/share/applications/org.gnome.Maps.desktop
```

Add the above line if you want to remove GNOME Maps during the uninstallation process.

---

## 🛠️ **Troubleshooting**

If you encounter issues during the uninstallation:

1. **File Not Found Errors:**

   * Some desktop entries may already be removed in certain distributions. You can safely ignore these warnings.

2. **Permission Denied:**

   * Make sure you are not running the main script with `sudo`. It prompts for elevated permissions when required.

3. **Broken Dependencies:**

   * You can fix broken dependencies using:

     ```bash
     sudo apt --fix-broken install
     ```

---

[[⬅️ Back to Home](https://github.com/merijnvervoorn/LINUS/wiki/_new#)](#) | [[➡️ Next: Installing Essential Applications](https://github.com/merijnvervoorn/LINUS/wiki/_new#)](#)