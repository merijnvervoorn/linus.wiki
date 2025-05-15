# 🌐 Installing Brave Browser

The **Brave Browser** installation step in LINUS allows you to add a third web browser to your system, offering a privacy-focused browsing experience. This is useful if you want a dedicated browser for specific tasks or enhanced security.

---

## 🔎 What Gets Installed?

* **Brave Browser** via Flatpak from Flathub.

```bash
sudo flatpak install flathub com.brave.Browser
```

---

## ⚙️ How It Works

During the script run, you'll be asked:

```
How about a third browser (Brave)? (y/n)
```

If you agree, the script runs the `brave` function, which installs Brave Browser through Flatpak.

---

## ✏️ Customization

You can change this installation to use a different version or source by modifying the command inside the `brave` function.

---

## 🛠️ Troubleshooting

* **Flatpak not installed**: Make sure you have Flatpak set up, which is covered in the essentials installation.
* **Permission issues**: The script uses `sudo` to install Brave, so it will prompt for your password.
* **Network problems**: Ensure your internet connection is stable to download packages from Flathub.

---

[[⬅️ Back to Installing Extra Applications](https://github.com/merijnvervoorn/LINUS/wiki/_new#)](#) | [[➡️ Next: Updating Applications](https://github.com/merijnvervoorn/LINUS/wiki/_new#)](#)