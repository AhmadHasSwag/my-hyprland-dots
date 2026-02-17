# 🧊 Hyprland Dotfiles (CachyOS + JaKooLit Base)

Personal Hyprland setup based on:

- **Distro:** CachyOS  
- **Window Manager:** Hyprland  
- **Base:** JaKooLit Hyprland script  
- **Terminal:** Kitty  
- **Shell:** Zsh  
- **Fastfetch:** Custom minimal layout + Random PNG logo system  

---

## 📦 What's Included

- Hyprland configuration
- Waybar configuration (if used)
- Kitty configuration
- Fastfetch custom configuration
- Random PNG logo system for Fastfetch

---

# 🚀 Setup Guide

## 1️⃣ Install Required Packages

```bash
sudo pacman -S hyprland waybar kitty zsh fastfetch
```

If you want the full intended base, install JaKooLit Hyprland setup first.

---

## 2️⃣ Backup Your Current Config (Recommended)

```bash
mv ~/.config/hypr ~/.config/hypr.backup 2>/dev/null
mv ~/.config/waybar ~/.config/waybar.backup 2>/dev/null
mv ~/.config/fastfetch ~/.config/fastfetch.backup 2>/dev/null
```

---

## 3️⃣ Copy the Dotfiles

From inside the extracted folder:

```bash
cp -r .config/* ~/.config/
```

---

# 🖼 Fastfetch Random PNG Logo System

This setup uses random PNG logos every time you open a new terminal.

---

## 📂 Where to Put PNG Logos

Place your PNG files inside:

```
~/.config/fastfetch/logo/
```

If the folder does not exist:

```bash
mkdir -p ~/.config/fastfetch/logo
```

Add images like this:

```bash
mv your_image.png ~/.config/fastfetch/logo/
```

That’s it.

Every new terminal will randomly select one PNG automatically.

---

## ✅ PNG Recommendations

- Must be `.png`
- Transparent background recommended
- Medium resolution works best
- Similar aspect ratios give cleaner results

---

# 🎨 Fastfetch Layout

Config file location:

```
~/.config/fastfetch/config.jsonc
```

Current layout displays:

- Distro
- Kernel
- Packages
- WM + Version
- Shell
- Terminal
- Laptop Model
- CPU + GPU
- Memory Usage
- Uptime
- Custom Signature

---

# 🧠 Important Notes

- PNG logos require **Kitty terminal**
- Fastfetch logo type used: `kitty`
- Other terminals may not display images properly

If logos don’t appear, launch:

```bash
kitty
```

---

# 🔤 Required Fonts

Install Nerd Font for proper icon rendering:

```bash
sudo pacman -S ttf-jetbrains-mono-nerd
```

---

# ⚙️ Fastfetch Random Command (Reference)

Your `.zshrc` should contain something like:

```bash
fastfetch --config ~/.config/fastfetch/config.jsonc \
--logo-type kitty \
--logo "$(find ~/.config/fastfetch/logo -type f -name "*.png" | shuf -n 1)"
```

---

# 🛠 Troubleshooting

If something looks broken:

- Ensure Hyprland is installed
- Ensure Kitty is used
- Ensure PNG files exist in the correct folder
- Restart terminal

---

# 📌 Credits

- JaKooLit and ALNOS XEN Hyprland base
- Custom modifications by AhmadHasSwag
- Random PNG Fastfetch system
