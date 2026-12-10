# 🚀 Arch Sway Workstation — Cheat Sheet & Power User Guide

> **Quick Access Shortcuts:**
> * Press **`$mod + k`** anywhere in Sway to launch the **Interactive Utility Chart & Guide** (what we have, what it's for, and how to use it).
> * Press **`$mod + /`** (or **`$mod + ?`** / **`$mod + F1`**) to launch the **Searchable Keybinding Finder** (search any function or stock/custom shortcut).
> * Type **`guide`** or **`cheat`** in any terminal for instant CLI reference.

---

## ⌨️ Complete Keybinding Quick Reference

| Domain | Action / Tool | Shortcut / Keybind | Notes |
| :--- | :--- | :--- | :--- |
| **HUD** | **Utility Chart & Guide** | **`$mod + k`** | Educational chart form guide; Enter launches tool |
| **HUD** | **Searchable Keybinding Sheet** | **`$mod + /`** or **`$mod + ?`** | Search any action/shortcut; Enter triggers it |
| **Launcher**| Application Search (Wofi) | **`$mod + d`** or **`$mod + Space`** | Native Wayland application menu |
| **Terminal**| Foot Terminal | **`$mod + Return`** | Blazing-fast GPU-accelerated terminal |
| **Terminal**| Persistent Tmux Work Session | **`$mod + Alt + Return`** | Re-attaches to background workspace |
| **Clipboard**| **Universal Copy** | **`$mod + c`** | Works across terminal, browser, and all GUI apps |
| **Clipboard**| **Universal Paste** | **`$mod + v`** | Works across terminal, browser, and all GUI apps |
| **Clipboard**| **Push to Phone Bridge** | **`$mod + Ctrl + c`** | Send clipboard text or photo to phone bridge |
| **Clipboard**| Clipboard History (Cliphist) | **`$mod + Shift + v`** | Search, paste, or wipe clipboard |
| **Monitor** | System & Task Monitor (Btop) | **`$mod + Escape`** | CPU, GPU, RAM, Disks, Networks |
| **Browser** | **Default Web Browser** (Brave) | **`$mod + b`** | Default Web Browser (Brave with Shields & Sync) |
| **Browser** | **Brave Browser** (Direct) | **`$mod + Shift + b`** | Privacy browser with native Shields ad-blocking |
| **Browser** | **Chromium Browser** (Direct) | **`$mod + Shift + c`** | Clean native Wayland web browser |
| **Files**   | Graphical File Manager (Thunar)| **`$mod + Shift + f`** | Thunar GUI with MTP phone browsing |
| **Files**   | Terminal File Manager (Yazi) | **`$mod + Alt + f`** | Fast terminal file manager with image previews |
| **PDF**     | Annotate & Sign (Xournal++) | **`$mod + p`** | Lecture notes, PDF highlighting, signing |
| **PDF**     | Split, Merge & Crop (PDF Arranger)| **`$mod + Shift + p`** | Drag & drop PDF page manipulator |
| **Math**    | Scientific Calculator (Galculator)| **`$mod + =`** | GTK scientific desktop calculator |
| **Math**    | Physics, Calculus & Currency | `calc "<expr>"` | E.g. `calc "50 USD in INR"`, `calc "2.5 eV in J"` |
| **Image**   | Image Editor & Cropper (Pinta)| **`$mod + i`** | Paint.NET alternative: crop, retouch, layers |
| **Notes**   | Quick GUI Text Notes (Mousepad)| **`$mod + m`** | Fast tabbed text editor with syntax highlighting |
| **Git**     | Interactive Git TUI (LazyGit) | **`$mod + g`** | Stage lines, commit, branch, diffs (`lg`) |
| **USB**     | Disks & ISO Burner (GNOME Disks)| **`$mod + u`** | Format (FAT32/exFAT/NTFS) & flash ISO to USB |
| **USB**     | Multi-Boot USB Engine (Ventoy) | **`$mod + Shift + u`** | Drag-and-drop multiple bootable ISOs |
| **Disk**    | Interactive Storage Explorer | **`$mod + Ctrl + d`** | Arrow-key terminal storage usage (`gdu ~`) |
| **Mobile**  | Android Screen Mirror (Scrcpy)| **`$mod + a`** | 60fps low-latency mirror & PC control |
| **Mobile**  | **Phone Storage in Thunar** | **`$mod + Ctrl + m`** | Wireless phone storage in Thunar (Samsung style) |
| **Mobile**  | **Phone <> PC Clipboard Bridge** | **`$mod + Ctrl + p`** | 2-way phone & PC clipboard sync (Web QR, no app) |
| **Mobile**  | **LocalSend (AirDrop style)** | **`$mod + Alt + l`** | 1-tap open-source wireless file & text share |
| **Mobile**  | Universal Android Debloater | **`$mod + Alt + a`** | Safely remove pre-installed bloatware |
| **Web Apps**| **Google Gemini AI** | **`$mod + Alt + g`** | Google Gemini conversational assistant |
| **Web Apps**| **ChatGPT AI** | **`$mod + Alt + c`** | OpenAI ChatGPT web application |
| **Web Apps**| **Claude AI** | **`$mod + Alt + k`** or **`d`** | Anthropic Claude AI assistant |
| **Web Apps**| **WhatsApp Web** | **`$mod + Alt + w`** | Standalone WhatsApp Web client |
| **Web Apps**| **Gmail** | **`$mod + Alt + m`** | Standalone Gmail inbox client |
| **Media**   | **YT-DLP Menu** | **`$mod + y`** | Floating CLI video/audio downloader menu |
| **Web Apps**| YouTube / Music | **`$mod + Shift + y`** / **`m`** | Standalone YouTube & Music players |
| **Screen**  | Full Screenshot (Satty) | **`Print`** | Captured to `~/Pictures/Screenshots` |
| **Screen**  | Area Crop Screenshot (Satty) | **`Shift + Print`** | Select area and annotate directly |
| **Screen**  | Instant Screen OCR (Tesseract)| **`$mod + Print`** or **`Alt + Print`** | Select any area → extracted text to clipboard |
| **Special** | **Toggle Special Workspace (Omarchy)** | **`$mod + s`** | Instant dedicated workspace hidden from Waybar. Full tiling, $mod+Enter terminal, Wofi apps, and toggles back to previous workspace |
| **Special** | **Send / Eject Window (Special WS)** | **`$mod + Shift + s`** | Move active window into Special Workspace (or eject back to previous workspace) |
| **Special** | **Special Workspace Window Picker** | **`$mod + Alt + s`** | Wofi menu to focus any window currently on the Special Workspace |
| **Special** | **Toggle / Cycle Special Workspace** | **`$mod + ` `** (grave) | Quick toggle between Special Workspace and previous workspace |
| **Special** | **Pop-Out & Pin Window (Sticky)** | **`$mod + h`** | Float & pin window across all workspaces (Omarchy Pop-Out) |
| **Display** | Toggle Night Light | **`$mod + n`** | Eye-care blue light reduction filter |
| **Display** | Cycle Night Light Temperature | **`$mod + Shift + n`** | 4500K -> 3500K -> 2700K -> Off |
| **Display** | Monitor Brightness Up / Down | **`XF86MonBrightnessUp / Down`** | Hardware DDC/CI monitor brightness |
| **Audio**   | Volume Up / Down / Mute | **`Volume Keys`** | Pamixer PipeWire volume routing |
| **Audio**   | Media Play / Pause | **`XF86AudioPlay`** or **`$mod + Alt + p`** | Universal playerctl control |
| **Audio**   | Next / Previous Track | **`$mod + ]`** / **`$mod + [`** | Track skipping |
| **Health**  | Wellbeing Eye Strain Menu | **`$mod + Alt + e`** | 20-20-20 rule & break timer settings |
| **Session** | Lock Screen | **`$mod + Backspace`** or **`$mod + Ctrl + l`** | Secure Wayland swaylock |
| **Session** | Reload Sway Config | **`$mod + Shift + r`** | In-place compositor reload |
| **Session** | Power / Exit Menu | **`$mod + Shift + e`** | Direct Power Off, Reboot, or Logout |
| **Window**  | Close / Kill Window | **`$mod + w`** | Terminate active application |
| **Window**  | Toggle Fullscreen | **`$mod + f`** | Dedicated fullscreen container |
| **Window**  | Toggle Floating / Tiling | **`$mod + t`** | Float individual window |
| **Window**  | Window Focus Navigation | **`$mod + Arrows`** or **`$mod + j, l`** | Focus window direction |
| **Window**  | Window Move Navigation | **`$mod + Shift + Arrows`** or **`h, j, k, l`** | Move container direction |
| **Window**  | Center Floating Window | **`$mod + Ctrl + Space`** | Center any floating window on screen |
| **Window**  | Focus Parent / Child | **`$mod + Alt + Up`** / **`Down`** | Traverse container layout hierarchy |
| **Window**  | Keyboard Resizing Mode | **`$mod + r`** | Fine-tune window size with arrows or HJKL |
| **Layout**  | Vertical / Horizontal Split | **`$mod + -`** / **`$mod + \`** | Set container split orientation |
| **Layout**  | Toggle Split Orientation | **`$mod + e`** | Switch split direction between horizontal & vertical |
| **Layout**  | Stacking / Tabbed Layout | **`$mod + o`** / **`$mod + Shift + w`** | Tabbed or stacked container views |
| **Layout**  | Cycle All Layout Styles | **`$mod + Shift + o`** | Cycle: Split → Stacking → Tabbed |
| **Workspaces**| Switch Workspace 1–10 | **`$mod + 1 .. 0`** | Instant workspace switching |
| **Workspaces**| Move Container to Workspace | **`$mod + Shift + 1 .. 0`** | Move window to target workspace |

---

## 📱 Wireless Phone <> PC Integration (0 MB Idle RAM)

### 1. View & Browse Whole Phone Storage in Thunar (Wirelessly)
* **How it works:** Uses Thunar's native GVFS network backend over your local Wi-Fi. 0 persistent background daemons, 0 MB idle RAM.
* **On Phone (One-time):**
  1. Install any modern Android file manager with built-in Wi-Fi sharing (e.g. **Material Files** from F-Droid/Play Store, or **Cx File Explorer**, or **Solid Explorer**).
  2. Open the app and tap **"Start FTP Server"** (or "Access from network").
  3. Note the local address shown on your phone screen (e.g., `ftp://192.168.1.15:2121`).
* **On Laptop:**
  1. Press **`$mod + Ctrl + m`** (or run `phone-mount` in terminal).
  2. Enter the phone's address (it remembers it next time, so you only press Enter).
  3. **Done!** Thunar instantly opens your entire phone internal storage (DCIM, Downloads, Documents, Music, Android, etc.) right in the file manager sidebar, exactly like Samsung Quick Share or Link to Windows!
  4. *Disconnecting:* Simply tap "Stop Server" on your phone (auto-unmounts within 4s), or press **`$mod + Ctrl + Shift + m`** (`phone-mount -u`).

### 2. 1-Click Clipboard Sharing Between Phone & Laptop
We provide two zero-bloat paths:

#### Option A: Zero Apps Needed on Phone (`phone-clip`)
* **On Laptop:** Press **`$mod + Ctrl + p`**. A terminal card with a local QR code pops up.
* **On Phone:** Open camera or QR scanner and tap the link (e.g., `http://192.168.1.15:8088`).
* **What you see on phone:**
  - **📥 Current Laptop Clipboard:** Tap **"📋 Copy to Phone Clipboard"** to immediately paste on your phone.
  - **📤 Send to Laptop:** Paste or type text on phone and tap **"🚀 Send to Laptop"**. It instantly populates your Arch Sway clipboard (`wl-copy`) and shows a desktop notification preview!

#### Option B: 1-Tap Native Share Menu (`LocalSend`)
* **On Laptop:** Press **`$mod + Alt + l`** (launches `localsend`).
* **On Phone:** Install **LocalSend** (F-Droid / Play Store).
* **Usage:** Highlight any text or select any photo on your phone, tap **Share → LocalSend → Arch Laptop**. Transferred in less than 1 second!

---

## 🛡️ Safe System Updates & 1-Click Rollback (`arch-update`)

Your workstation includes a dedicated, bulletproof update management suite built specifically for **Btrfs + UKI + systemd-boot**.

### 1. Run Safe System Update
Run in terminal:
```bash
arch-update
```
* **What it does automatically:**
  1. **Single Auth & Pre-Flight:** Prompts for password once upfront, verifies connectivity, clears stale `db.lck` if orphaned, and checks `/boot` (>80MB) & `/` (>3GB) space.
  2. **Single-Sync Keyring & Check:** Refreshes `archlinux-keyring` and checks official + AUR updates cleanly (exits immediately if 0 updates).
  3. **Atomic Btrfs Snapshot & UKI Backup:** Creates a read-only root snapshot in `/.snapshots/@_<timestamp>` (retaining 5) and backs up `arch-linux.efi`.
  4. **Unattended Upgrade & Cleanup:** Upgrades official repos (`pacman -Su`) and AUR (`yay -Sua`), verifies UKIs, prunes package caches (`paccache -rk2`), and notifies if kernel reboot is recommended.

### 2. Instant 1-Click System Rollback
If an update ever causes an issue, restore your exact previous working state in seconds:
```bash
arch-rollback
# or: arch-update --rollback
```
* Select a snapshot from the interactive menu.
* **100% Personal Data Safety:** Because `/home` is on an independent Btrfs subvolume (`@home`), rolling back the system never touches your personal files, browser tabs, or downloads!

### 3. Useful Flags
```bash
arch-update --check        # Check pending official & AUR updates (no root needed)
arch-update --dry-run      # Preview pending updates without modifying anything
arch-update --interactive  # Prompt before confirming package upgrades
arch-update --reboot       # Auto-reboot via sys-power if the kernel was upgraded
arch-update --snapshots    # List all pre-update snapshots
arch-update --force        # Force maintenance/cleanup even if 0 updates are pending
```

