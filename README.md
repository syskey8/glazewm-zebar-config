## GlazeWM Configuration Setup

This repository contains a custom setup for **GlazeWM**. Follow these steps to clone the repository and apply the configuration to your Windows user profile.

---

### 📥 1. Clone the Repository

Open your terminal (PowerShell, CMD, or Git Bash) and run the following command to download the configuration files:

```bash
git clone https://github.com/syskey8/glazewm-zebar-config.git
```

---

### 📂 2. Replace the Configuration Folder

GlazeWM look for its settings in a specific folder named `.glzr` located in your user home directory.

1.  **Open your User Profile:**
    * Press `Win + R`.
    * Type `%userprofile%` and press **Enter**.
    * This will open `C:\Users\<YourUsername>\`.

2.  **Backup (Optional but Recommended):**
    * If you already have a `.glzr` folder, rename it to `.glzr_backup` so you don't lose your old settings.

3.  **Copy & Paste:**
    * Go into the folder you just cloned.
    * Copy the `.glzr` folder.
    * Paste it directly into `C:\Users\<YourUsername>\`.

> **Check:** Ensure the final path is `C:\Users\<YourUsername>\.glzr\config.yaml`.

---

### 🔄 3. Reload or Relaunch

To apply the new look and keybindings, you must tell GlazeWM to read the new file.

* **To Reload:** Use the default shortcut `Alt` + `Shift` + `R`.
* **To Relaunch:** 1. Right-click the GlazeWM icon in your **System Tray** (near the clock).
    2. Select **Exit**.
    3. Open your Start Menu, search for **GlazeWM**, and launch it again.

---

### ⚠️ Troubleshooting
* **Fonts:** If icons in the bar look like boxes, ensure you have a **Nerd Font** installed (e.g., *JetBrainsMono Nerd Font*).
* **Pathing:** Make sure you didn't accidentally create a double folder like `.glzr/.glzr/`.

---